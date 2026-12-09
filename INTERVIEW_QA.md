# FileMate — Interview Questions & Answers

A curated, easy-to-read set of **technical and behavioral interview questions** tailored specifically to **FileMate**. Every answer is grounded in how your codebase actually works.

---

## Part 1: Project Overview & System Design

### Q1. Give me a 60-second overview of FileMate.
**Answer:**
FileMate is a full-stack PDF and document processing platform—similar to iLovePDF—built with **React 19, Vite, Express 5, MongoDB, Redis/BullMQ, and AWS S3**. Users can merge, split, compress, rotate, watermark, number, lock/unlock, and convert PDFs.

Because PDF operations are CPU- and memory-heavy, I decoupled the system into three parts:
1. **Direct-to-storage uploads** using presigned URLs so large binary files don't bottleneck the Express server.
2. **An Express 5 API server** (`server/src/server.js`) that handles auth, quotas, and job queuing.
3. **A separate BullMQ worker process** (`server/src/worker.js`) that executes the heavy PDF processing asynchronously and updates progress in Redis.

---

### Q2. Why did you use presigned URLs instead of uploading files directly to your Express server?
**Answer:**
Streaming 50 MB–800 MB PDFs through Express wastes Node.js memory and ties up HTTP connections. With the presigned URL pattern (`POST /api/v1/upload/presign`):
1. Express only validates the user's daily quota and generates a short-lived (300-second) upload URL.
2. The browser uploads the file directly to AWS S3 (or `/api/v1/upload/local` in local dev) via a `PUT` request.
3. The browser then sends only the lightweight `s3Key` to `/api/v1/pdf-tools/*`.

This keeps the API server fast, stateless, and free of heavy binary traffic.

---

### Q3. Why run the BullMQ worker in a separate process (`worker.js`) instead of inside `server.js`?
**Answer:**
Node.js runs JavaScript on a single main event loop. PDF manipulation (`pdf-lib`, `pdf-merger-js`) and external CLI tools (`qpdf`, `libreoffice`) are CPU- and memory-intensive.
- If they ran inside the API process, heavy jobs would starve incoming HTTP requests or crash the API on an out-of-memory error.
- Separating `server.js` and `worker.js` lets the API stay responsive and allows us to scale workers independently—for example, in `docker-compose.yml`, the `api` container is capped at `1.0` CPU / `512M` RAM, while the `worker` container gets `6.0` CPUs / `4096M` RAM.

---

### Q4. How does the frontend know when a background job finishes?
**Answer:**
The API and worker don't share memory, so they communicate through Redis:
1. When a job is queued, the controller writes an initial Redis Hash at `job:<jobId>` (`status: "queued"`, `progress: 0`, 24-hour TTL).
2. As the worker processes the job, it calls `updateJobStatus()` (`server/src/queues/pdf.queue.js`) to update `progress` and `status` (`processing` -> `completed` or `failed`).
3. The frontend (`pollJobStatus` in `client/src/services/pdfToolsService.js`) polls `GET /api/v1/download/status/:jobId` every 2 seconds until it sees `completed`, then calls `GET /api/v1/download/:jobId` to get the 60-second presigned download URL.

**Follow-up: How would you improve this at scale?**
Replace 2-second HTTP polling with **Server-Sent Events (SSE)** or **WebSockets** pushed from BullMQ's `QueueEvents` so clients get instant updates with zero wasted polling requests.

---

### Q5. How would you scale FileMate to handle 10x more traffic?
**Answer:**
1. **Horizontal Worker Scaling:** Run multiple `worker` container replicas pointing to the same Redis queue and S3 bucket. Because files live in S3, workers are completely stateless.
2. **Push-Based Progress:** Switch from polling to SSE/WebSockets via Redis Pub/Sub.
3. **CDN & S3 Lifecycle Rules:** Serve downloads through CloudFront and use S3 Lifecycle Expiration rules instead of a Node.js `setInterval` cleanup script.
4. **Separate Redis Instances / Cluster:** Separate BullMQ queue traffic from rate-limiting/cache keys if Redis throughput becomes a bottleneck.

---

## Part 2: Redis, Queues & Concurrency

### Q6. How do you prevent race conditions when enforcing daily usage limits?
**Answer:**
If a user on the `FREE` plan (limit: 30 operations/day) has 29 operations used and fires 5 requests at the exact same millisecond, a naive `GET` -> check -> `SET` would let all 5 through.

In `server/src/middlewares/usageLimit.middleware.js`, I used **Redis Optimistic Locking (`WATCH` / `MULTI` / `EXEC`)**:
1. `WATCH` the daily key (`user:usage:<userId>:<date>` or `anon:usage:<ip>:<date>`).
2. Read the current count. If it's at the limit (`30` for `FREE`, `500` for `PRO`, `1000` for `BUSINESS`), `UNWATCH` and return `429`.
3. Otherwise, execute `MULTI` (`hSet` + `expire`) -> `EXEC`.
4. If another request modified the key in between, `EXEC` returns `null`, and the loop retries up to 5 times.

---

### Q7. How do you protect the server from queue overload during traffic spikes?
**Answer:**
`uploadLimitMiddleware` (`server/src/middlewares/uploadLimit.middleware.js`) enforces **backpressure** before a job is even queued:
- It checks `waiting + active` jobs in BullMQ plus active in-flight upload reservations (`upload_reservations:list` in Redis).
- If the total reaches `MAX_TOTAL_PENDING_JOBS` (`40`), new requests fail fast with `429 Too Many Requests`.
- Reservations are automatically cleaned up when the HTTP response finishes, closes, aborts, or hits a 10-minute timeout.

---

### Q8. Why does the backend use both `ioredis` and `redis` v5?
**Answer:**
In `server/src/queues/pdf.queue.js`, BullMQ requires `ioredis` (specifically configured with `maxRetriesPerRequest: null`) for its blocking queue connections, whereas the app's rate limiters (`rate-limit-redis`), job status hashes, and usage metrics use `redis` v5 (`createClient`).

*(Good interview self-critique: Mention that consolidating both onto a single `ioredis` client pool would simplify connection management in a future refactor.)*

---

### Q9. What happens if a worker job fails partway through?
**Answer:**
1. BullMQ is configured with `attempts: 3` and exponential backoff (`delay: 10000` ms), so transient failures (like a temporary network blip) are retried automatically.
2. In the processor's `catch` block, `updateJobStatus(jobId, 'failed', 0, ...)` records the failure in Redis and increments `usageMetrics.incrementJobsFailed()`.
3. The `finally` block always deletes `/tmp/<jobId>` so failed jobs never leave orphan files on disk.

---

## Part 3: Security & Authentication

### Q10. How does authentication work in FileMate?
**Answer:**
- **Passwords:** Hashed with `bcrypt` (cost factor `10`) inside a Mongoose `pre("save")` hook (`server/src/models/user.model.js`).
- **Dual-Token JWTs:** Login issues a short-lived `accessToken` (`1d`) and a long-lived `refreshToken` (`10d`) stored in HTTP-only cookies (and `Authorization: Bearer` is also supported in `auth.middleware.js`).
- **OAuth:** Google OAuth 2.0 via `passport-google-oauth20` (`server/src/middlewares/passport.js`) either creates a new user or links `GOOGLE` to an existing email account's `loginType` array.
- **Email Verification & Password Reset:** Generates random tokens via `crypto.randomBytes`, hashes them with `sha256` before storing in Redis/MongoDB, and sends links/OTPs using `nodemailer` + `mailgen`.

---

### Q11. How do you protect against CSRF attacks?
**Answer:**
FileMate uses the **Double-Submit Cookie pattern**:
- The server sets a `csrf-token` cookie.
- On every mutating request (`POST`, `PUT`, `PATCH`, `DELETE`), the frontend Axios request interceptor (`client/src/request/request.js`) reads `csrf-token` from `document.cookie` and attaches it as the `X-CSRF-Token` header.
- On the backend, `verifyCSRF` (`server/src/middlewares/auth.middleware.js`) rejects the request with `403` if the cookie and header don't match. An attacker on a third-party site cannot read `document.cookie` to forge that header.

---

### Q12. How do you prevent command injection when running `qpdf` or `LibreOffice`?
**Answer:**
Never use `child_process.exec()` with string concatenation—if a filename contained `; rm -rf /`, the shell would execute it.

Instead, `server/src/utils/secureSpawn.js` does two things:
1. `validateCommand()` checks the executable against an explicit allowlist (`qpdf`, `soffice`, `libreoffice`, `gs`, etc.) and rejects shell metacharacters (`; & | \` $ ( ) { } [ ]`) and `..` traversal.
2. `secureSpawn()` uses `child_process.spawn(command, args, { shell: false })`, passing arguments as an array so the OS never invokes a shell.

---

### Q13. How do you protect against path traversal in local file storage?
**Answer:**
In `server/src/utils/s3.js`, `getLocalS3Path(key)` strips leading slashes, resolves the full path with `path.resolve(LOCAL_S3_DIR, safeKey)`, and verifies that the resolved path strictly starts with `LOCAL_S3_DIR + path.sep`. Any attempt like `../../etc/passwd` throws `"Invalid storage key"`.

---

### Q14. What rate limiting layers exist in FileMate?
**Answer:**
Four layers (`server/src/middlewares/rateLimit.middleware.js` and `usageLimit.middleware.js`):
1. `globalSlowDown`: Allows 100 requests per 15 min per IP, then adds `100ms * hitsOver` delay.
2. `sensitiveRateLimiter`: Hard Redis-backed limit on auth, OTP, and password-reset endpoints.
3. `downloadRateLimiter`: Caps each `jobId` at **8 downloads per 24 hours**.
4. `enforceUsageLimits`: Enforces daily operation and max file-size limits per subscription tier (`FREE`, `PRO`, `BUSINESS`).

---

## Part 4: Frontend (React 19, Redux & Vite)

### Q15. Is FileMate SSR or CSR, and why?
**Answer:**
FileMate is **100% CSR (Client-Side Rendering)**. `client/index.html` serves an empty `<div id="root"></div>`, and `client/src/main.jsx` mounts the app with React's `createRoot()`.

CSR fits FileMate well because it's an interactive tool suite relying heavily on browser-only APIs (`File`, `react-dropzone`, `fabric.js` canvas, `pdfjs-dist` Web Workers, `Blob` downloads). If SEO on public tool pages like `/merge` became a priority, we could pre-render or use SSR for marketing/landing pages while keeping the editor client-side.

---

### Q16. How does your frontend handle expired JWTs without logging the user out?
**Answer:**
In `client/src/request/request.js`, an Axios response interceptor catches `401 Unauthorized` errors:
1. It checks `originalRequest._retry` (and skips if the failing URL itself was `users/refresh`) to prevent infinite loops.
2. It calls `GET /api/v1/users/refresh-access-token` using the HTTP-only `refreshToken` cookie.
3. Once refreshed, it transparently replays the original failed request so the user never notices.

---

### Q17. What frontend performance optimizations did you implement?
**Answer:**
1. **Route-level code splitting:** All 25+ pages in `client/src/router/routes.jsx` use `React.lazy()` + `<Suspense fallback={<PageLoader />}>`.
2. **Hover prefetching:** `ToolCard.jsx` dynamically imports the target page chunk on `onMouseEnter`, so clicking a tool feels instant.
3. **Vendor chunking:** `client/vite.config.js` splits production bundles into `react-vendor`, `redux-vendor`, `ui-vendor`, `pdf-vendor`, and `utils-vendor`, and strips `console.*` (except `error`/`warn`) in production.
4. **Web Workers:** `pdfRenderer.worker.js` and `pdfSaver.worker.js` move heavy PDF rendering off the main UI thread.

---

## Part 5: Docker & DevOps

### Q18. Explain your Docker setup and why `api` and `worker` use different base images.
**Answer:**
`docker-compose.yml` runs 3 containers (`client`, `api`, `worker`) on `app-network` sharing a `shared-files` volume:
- **`client` (`Dockerfile.client`):** 2-stage build (`node:20-alpine` to build `dist/`, then `nginx:1.27-alpine` to serve static files and proxy `/api/` to `http://api:8080/api/`).
- **`api` (`Dockerfile.api`):** 2-stage `node:20-alpine` build—tiny image, non-root `USER node`, `dumb-init` as PID 1 for clean signal handling, healthchecked on `/api/v1/health`.
- **`worker` (`Dockerfile.worker`):** Uses **`node:20-bookworm` (Debian)** instead of Alpine because it installs `qpdf`, `libreoffice`, and `poppler-utils` via `apt-get`. It's hardened with `cap_drop: ALL`, `no-new-privileges:true`, and `noexec,nosuid,nodev` `tmpfs` mounts for `/tmp` and `/app/jobs`.

---

### Q19. How does `docker-compose.override.yml` work?
**Answer:**
Docker Compose automatically merges `docker-compose.override.yml` on top of `docker-compose.yml` during `docker compose up`. It switches `api` and `worker` to `NODE_ENV=development`, bind-mounts `./server` into `/app` (while preserving `/app/node_modules`), and overrides the startup command to `npm run dev:server` and `npm run dev:worker` (`nodemon`) for hot-reloading.

---

## Part 6: Debugging & Real-World Problem Solving

### Q20. Tell me about a tricky bug you debugged in this project.
**Answer (3 real examples from FileMate):**
1. **Nodemon restarting mid-upload:** When testing PDF merge locally, the upload and queue step succeeded (`200 OK`), but polling 1 second later failed with `ECONNREFUSED`. `nodemon -L` was watching the entire `server/` folder, so writing uploaded PDFs to `server/shared/` restarted both the API and worker mid-request. Fixing `server/package.json` to `nodemon -L --watch src` solved it.
2. **Zero-config local storage fallback:** Without AWS S3 credentials, `/api/v1/upload/presign` threw `500`. I added `isS3Configured` detection in `server/src/utils/s3.js` and `PUT`/`GET /api/v1/upload/local` endpoints in `upload.route.js` so every S3-backed tool works locally out of the box.
3. **React Rules of Hooks bug:** ESLint flagged `ToolCard.jsx` because `useMemo` and `useCallback` were called after an early `if (!config) return null;`. Moving all hooks unconditionally above the early return prevented potential hook-order crashes.
