# FileMate: Architecture, Internals & Interview Handbook

Welcome to the complete guide to **FileMate**. Rather than a dry list of files, this handbook walks through the entire system like a story—starting from the problem the app solves, moving through how a user's click travels from the browser to the background worker and back, and finishing with the exact engineering decisions and trade-offs you can discuss in interviews.

---

## Chapter 1: The Big Picture

### What is FileMate?
FileMate is a full-stack web application for managing, editing, and converting PDF and document files. Users can merge multiple PDFs, split pages, compress file sizes, rotate pages, add watermarks or page numbers, lock or unlock PDFs with passwords, and convert between PDFs, images, Word documents, and PowerPoint presentations.

### Why Can't a Normal REST API Do This Alone?
In a typical CRUD app (like a to-do list or blog), an HTTP request arrives, the server reads or writes a small JSON record in a database, and responds in a few milliseconds.

PDF processing is completely different:
1. **Files are large.** A user might upload ten 20 MB PDFs at once. If all of that binary data is streamed through your Node.js API server, it consumes memory, saturates network bandwidth, and slows down every other user.
2. **Processing is heavy.** Compressing a PDF or converting a document with LibreOffice takes seconds of CPU time. Because Node.js runs JavaScript on a single main event loop, doing heavy synchronous work inside an API route would freeze the server for everyone else.

### The Core Design Idea
FileMate solves both problems by separating **coordination** from **heavy lifting**:

- **The React Frontend (`client/`)** handles the UI, validates files early, uploads files directly to storage, submits lightweight job requests, and polls for completion.
- **The Express API Server (`server/src/server.js`)** acts as the traffic controller. It authenticates users, checks rate limits and daily quotas, issues upload links, pushes jobs onto a queue, and serves status updates. It almost never touches heavy PDF bytes itself.
- **The Background Worker (`server/src/worker.js`)** is a completely separate Node.js process. It pulls jobs off the queue, downloads the input files, runs the PDF transformation, uploads the finished file, and updates the job status.

```
[ Browser (React 19) ]
       │
       ├── 1. Ask for upload link ──────► [ Express API (:8080) ] ◄──► [ MongoDB ]
       │                                           │
       ├── 2. Upload file directly                 │ 3. Enqueue job
       │         ▼                                 ▼
       │  [ AWS S3 / Local Disk ]           [ Redis + BullMQ ]
       │         ▲                                 │
       │         └──── 4. Download & Upload ───────┴──► [ Background Worker ]
       │
       └── 5. Poll status & download finished file
```

---

## Chapter 2: Life of a Request (End-to-End Walkthrough)

The easiest way to understand how all the pieces fit together is to follow a single action from start to finish. Suppose a user opens the **Merge PDF** page, selects two PDFs (`a.pdf` and `b.pdf`), and clicks **Merge**.

### Step 1: Client-Side Validation
Before any network request happens, the `usePdfTools` hook (`client/src/hooks/usePdfTools.js`) checks that files were actually selected and pass basic size/type rules.

### Step 2: Requesting Upload Links (The "Presign" Step)
Instead of sending the PDFs to `/api/v1/pdf-tools/merge`, the frontend service (`mergePdfs` in `client/src/services/pdfToolsService.js`) first calls:

> `POST /api/v1/upload/presign` (once for each file)

On the server, two middlewares run before the route handler:
1. `getUserLoggedInOrNot` checks if the user has a valid JWT cookie or header. (FileMate allows anonymous users as well as logged-in users.)
2. `enforceUsageLimits` checks Redis to make sure the user (or their IP address if anonymous) hasn't exceeded their daily operation limit.

If everything looks good, the server generates a unique storage key (like `uploads/anon/<uuid>/a.pdf`) and returns a temporary **upload URL**:
- **In production (with AWS S3 configured):** It returns an S3 presigned `PUT` URL valid for 300 seconds.
- **In local development (without AWS keys):** It falls back to a local endpoint on the same server (`/api/v1/upload/local?key=...`).


### Step 3: Uploading Directly to Storage
The browser now sends a `PUT` request with the raw PDF binary directly to that upload URL. In production, this traffic goes straight from the user's browser to Amazon S3—bypassing the Express API server entirely.

### Step 4: Submitting the Job
Once both uploads return `200 OK`, the browser sends a tiny JSON payload to the API:

> `POST /api/v1/pdf-tools/merge` with `{ s3Keys: [...], originalFileNames: [...] }`

Before the controller runs, `uploadLimitMiddleware` checks the current queue depth in Redis. If there are already 40 or more pending/active jobs and reservations, it immediately rejects the request with `429 Too Many Requests` so the server doesn't get overwhelmed.

Otherwise, `mergePdfController` (`server/src/controllers/mergePdf.controller.js`):
1. Creates a unique `jobId` (UUID).
2. Writes an initial record in Redis under `job:<jobId>` with `status: "queued"` and `progress: 0`.
3. Adds the job to the BullMQ queue (`pdf-processing-queue`), configured to retry up to 3 times with exponential backoff (starting at 10 seconds) if a transient failure occurs.
4. Immediately responds to the browser with `{ jobId, statusUrl, downloadUrl }`.

### Step 5: Background Processing
Meanwhile, the **Worker process** (`pdf.worker.js`), running with a concurrency of `10`, picks up the job and routes `operation: "merge"` to `mergeProcessor` (`server/src/workers/processors/merge.processor.js`):
1. It updates Redis `job:<jobId>` to `processing` (`20%`).
2. It downloads both input PDFs into a temporary working folder (`/tmp/<jobId>`).
3. It merges them using `pdf-merger-js`, sets PDF metadata, and writes the merged file.
4. It uploads the merged PDF to `processed/<jobId>/result.pdf` in storage.
5. It updates Redis `job:<jobId>` to `completed` (`100%`) along with `outputS3Key`.
6. In a `finally` block, it deletes `/tmp/<jobId>` so temporary files never leak disk space.

### Step 6: Polling and Downloading
While the worker is busy, the browser's `pollJobStatus` loop calls `GET /api/v1/download/status/:jobId` every 2 seconds, updating the progress bar in the UI.

As soon as `status === "completed"`, the browser calls `GET /api/v1/download/:jobId`. That endpoint is protected by `downloadRateLimiter` (maximum 8 downloads per file per 24 hours), generates a 60-second presigned download URL, and sends it back. The browser fetches the file as a Blob and triggers the save dialog.

---

## Chapter 3: Inside the Backend (`server/`)

### How the API Server Boots (`server.js` & `app.js`)
When you start the API server, `server/src/server.js` runs an ordered startup sequence so the app never accepts traffic before its dependencies are ready:
1. Connects to **MongoDB** (`connectDB` in `server/src/db/index.db.js`, defaulting to the `PDFMonster` database).
2. Initializes the **Cleanup Service** (`initCleanup` in `server/src/utils/cleanup.js`).
3. Connects to **Redis** and initializes the **BullMQ Queue** (`initializeQueue` & `healthCheck` in `server/src/queues/pdf.queue.js`).
4. Initializes **Usage Metrics** (`usageMetrics.initialize()`).
5. Starts listening on port `8080`, and registers `SIGTERM`/`SIGINT` handlers for graceful shutdown (closing the HTTP server and Redis connection cleanly).

Every incoming HTTP request passes through `server/src/app.js` in this order:
- `helmet()` for security headers.
- `cors()` configured with `credentials: true` and comma-separated allowed origins.
- `requestIp.mw()` to reliably extract the client's real IP behind proxies (`trust proxy = 1`).
- `globalSlowDown` to gently throttle abusive IPs.
- Body parsers (`express.json` and `express.urlencoded` capped at `32kb`) and `cookieParser`.
- `passport.initialize()` for Google OAuth.
- A Winston HTTP logger middleware that records method, URL, status code, and response duration.
- Route handlers (`/api/v1/users`, `/api/v1/pdf-tools`, `/api/v1/upload`, `/api/v1/download`, `/api/v1/health`).
- A centralized `errorHandler` at the end that formats all `ApiError` instances consistently and hides internal stack details when `NODE_ENV === 'production'`.

### How PDF Tools Are Implemented
FileMate uses two strategies in `server/src/workers/processors/` depending on the operation:

1. **Pure JavaScript Libraries (Fast, Self-Contained):**
   - **Merge:** `pdf-merger-js` (`merge.processor.js`)
   - **Split, Rotate, Watermark, Page Numbers:** `pdf-lib` (`split.processor.js`, `rotate.processor.js`, `addWatermark.processor.js`, `addPageNumbers.processor.js`)
   - **Images to PDF:** `pdf-lib` for PDF assembly, plus `archiver` to bundle multiple outputs into a `.zip` (`convert.processor.js`)
   - **PDF to PowerPoint:** `pptxgenjs` (`convert.processor.js`)

2. **External CLI Binaries (High-Power Transformations):**
   - **Compress, Protect (Encrypt), Unlock (Decrypt):** Calls `qpdf` (`compress.processor.js`, `protect.processor.js`, `unlock.processor.js`)
   - **Office Documents to PDF:** Calls LibreOffice (`soffice` in `convert.processor.js`)

### Storage Abstraction: S3 with Local Fallback (`s3.js`)
In `server/src/utils/s3.js`, FileMate checks whether all four AWS environment variables (`AWS_REGION`, `S3_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) are present (`isS3Configured`).
- When they **are** present, all uploads, downloads, and streams talk directly to AWS S3.
- When they **are not** present (such as local development), FileMate transparently stores files inside `SHARED_BASE_DIR/s3-local` along with a `.meta.json` sidecar file for `contentType` and `contentLength`, and serves them via `PUT` and `GET /api/v1/upload/local`.

### Automated Cleanup & Metrics
- **Cleanup (`cleanup.js`):** Runs at startup and every 3 minutes to delete expired files—keeping `uploads` and `temp` for 1 minute and `processed` files for 5 minutes.
- **Usage Metrics (`usageMetrics.js`):** Tracks `filesProcessed`, `bytesUploaded`, `bytesProcessed`, `jobsCompleted`, and `jobsFailed` in a Redis hash (`usage_metrics`), rotating and logging hourly summaries.

---

## Chapter 4: Data Modeling (MongoDB & Redis)

FileMate uses two databases because they are good at completely different jobs:

### MongoDB: Long-Term User Data (`user.model.js`)
MongoDB stores durable user records in the `User` collection:
- **Identity & Auth:** `fullName`, `email` (indexed with case-insensitive collation so `User@mail.com` and `user@mail.com` are treated as the same account), `password` (automatically hashed with `bcrypt` cost `10` in a `pre("save")` hook), `loginType` (`EMAIL_PASSWORD`, `GOOGLE`, `FACEBOOK`), `googleId`, `isEmailVerified`, `refreshToken`, and password-reset tokens.
- **Plans & Subscriptions:** `plan` (`FREE`, `PRO`, `BUSINESS`) and a nested `subscription` object (`status`, `startDate`, `endDate`, `razorpaySubscriptionId`, `razorpayCustomerId`, `autoRenew`).
- **Usage & Preferences:** Cumulative `usage` counters and UI `preferences` (`theme`, `language`, notification toggles, privacy flags).

### Redis: Fast, Ephemeral State
Redis holds everything that changes rapidly or expires automatically:
- **`job:<jobId>` (Hash, 24h TTL):** Stores live job progress (`status`, `progress`, `message`, `outputS3Key`, `error`).
- **`user:usage:<userId>:<date>` / `anon:usage:<ip>:<date>` (Hash, 24h TTL):** Tracks how many operations a user or IP has performed today.
- **`upload_reservations:list` (List) & `upload_reservation:<id>` (String, 2h TTL):** Tracks in-flight upload requests before they enter BullMQ so concurrent requests can't exceed the 40-job cap.
- **`email:verify:<email>` (Hash):** Temporarily stores SHA-256 hashed email verification link tokens and OTPs during signup.
- **`usage_metrics` (Hash):** Global operational counters.

> **Note on Redis Clients:** In `server/src/queues/pdf.queue.js`, FileMate uses `ioredis` for BullMQ (because BullMQ requires `maxRetriesPerRequest: null` for blocking commands) and `redis` v5 (`createClient`) for application hashes, rate limits, and metrics.

---

## Chapter 5: Security & Reliability

Security in FileMate is layered across HTTP, authentication, quotas, and OS process execution:

### 1. Authentication & Session Management
- **Dual-Token JWT Flow:** Logging in issues a short-lived `accessToken` (`1d`) and a long-lived `refreshToken` (`10d`), stored in HTTP-only cookies.
- **CSRF Protection (`verifyCSRF`):** State-changing endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) verify that the `csrf-token` cookie matches the `X-CSRF-Token` request header (the Double-Submit Cookie pattern).
- **Email & Password Security:** Passwords are hashed with `bcrypt`; verification and reset tokens are generated with `crypto.randomBytes` and stored as `sha256` hashes so even a database leak doesn't expose raw reset tokens.

### 2. Preventing Abuse & Race Conditions
- **Progressive Slowdown (`globalSlowDown`):** After 100 requests in 15 minutes from the same IP, each extra request is delayed by `100ms * hitsOver`.
- **Hard Rate Limits:** Login, OTP, and password-reset endpoints use `sensitiveRateLimiter`; file downloads use `downloadRateLimiter` (8 downloads per 24h per `jobId`).
- **Atomic Daily Quotas (`enforceUsageLimits`):** Daily limits (`FREE`: 30 ops / 50 MB; `PRO`: 500 ops / 400 MB; `BUSINESS`: 1000 ops / 800 MB) are updated using Redis **optimistic locking (`WATCH` -> read -> `MULTI` -> `EXEC`)** with up to 5 retries. Even if a user fires 10 requests at the exact same millisecond, they cannot race past their quota.

### 3. Preventing Command Injection & Path Traversal
- **Safe CLI Execution (`secureSpawn.js`):** Running `qpdf` or `soffice` via `exec()` with string concatenation would risk shell injection if a filename contained `; rm -rf /`. FileMate instead uses `validateCommand()` (which checks an explicit binary allowlist and blocks shell metacharacters and `..`) followed by `spawn(command, args, { shell: false })` so arguments are never interpreted by a shell.
- **Path Traversal Guard (`s3.js`):** In local storage mode, `getLocalS3Path(key)` resolves the full path and verifies it stays strictly inside `LOCAL_S3_DIR`.

---

## Chapter 6: Inside the Frontend (`client/`)

### Application Structure & Routing
The React 19 app boots from `main.jsx` -> `RootApp.jsx` (which wraps Redux `<Provider>` and `createBrowserRouter`) -> `FileMasterOs.jsx` -> `AppRouter.jsx`.

Every page in `client/src/router/routes.jsx` is loaded lazily with `React.lazy()` and `<Suspense fallback={<PageLoader />}>`, keeping the initial JavaScript download small.

### State Management (Redux Toolkit)
`client/src/redux/store.js` combines four slices:
- `auth`: Current user and login status, persisted across page refreshes via `storePersist`.
- `settings`: Global app settings.
- `pdfTools`: Stores the latest processed file URL for download/preview.
- `app`: Tracks the active tool/section based on the current route.

### Smart HTTP Client (`client/src/request/request.js`)
The Axios instance (`withCredentials: true`) has two key interceptors:
1. **CSRF Injection:** Before any `POST`, `PUT`, `PATCH`, or `DELETE`, it reads `csrf-token` from `document.cookie` and attaches it as the `X-CSRF-Token` header.
2. **Silent Token Refresh:** If any API call returns `401 Unauthorized` (and hasn't already been retried via `_retry`), the interceptor automatically calls `GET users/refresh-access-token` to get a fresh access token and transparently replays the original request.

### Performance & UX Details
- **Hover Prefetching:** In `ToolCard.jsx`, hovering over a tool card (`onMouseEnter`) dynamically imports that tool's page bundle in the background so navigation feels instantaneous.
- **Vendor Chunking:** `client/vite.config.js` splits production builds into `react-vendor`, `redux-vendor`, `ui-vendor`, `pdf-vendor`, and `utils-vendor` chunks, and strips `console.log` statements in production.
- **Off-Thread PDF Rendering:** `pdfRenderer.worker.js` and `pdfSaver.worker.js` run heavy `pdfjs-dist` rendering in Web Workers so the UI stays smooth.

---

## Chapter 7: Docker & Production Setup

In `docker-compose.yml`, the platform is packaged into three isolated containers on `app-network`, sharing a `shared-files` volume:
1. **`client`:** Built with `Dockerfile.client`, served by Nginx (`nginx.conf`) on port `5173:80` (`0.5` CPU, `256 MB` RAM).
2. **`api`:** Built with `Dockerfile.api`, runs on port `8080:8080` (`1.0` CPU, `512 MB` RAM), with a Docker healthcheck polling `/api/v1/health`.
3. **`worker`:** Built with `Dockerfile.worker`, allocated `6.0` CPUs and `4096 MB` RAM for heavy PDF jobs, and locked down with `cap_drop: ALL`, `security_opt: no-new-privileges:true`, and `noexec,nosuid,nodev` `tmpfs` mounts for `/tmp` and `/app/jobs`.

---

## Chapter 8: Real Bugs Solved During Setup

If an interviewer asks *"Tell me about a tricky bug you debugged in this project,"* here are real issues uncovered and fixed in this codebase:

1. **Nodemon Restarting the Server Mid-Upload:**
   - *What happened:* When testing PDF merge locally, the upload and job enqueue succeeded (`200 OK`), but polling 1 second later failed with `ECONNREFUSED`.
   - *Why:* `nodemon -L` was watching the entire `server/` directory, including `server/shared/`. Writing the uploaded PDF into `shared/` triggered an automatic server and worker restart right in the middle of the job.
   - *Fix:* Scoped `nodemon` to `--watch src` in `server/package.json`.

2. **Local S3 Fallback:**
   - *What happened:* Calling `/api/v1/upload/presign` without AWS credentials caused a `500` error, blocking all S3-based tools in local development.
   - *Fix:* Added `isS3Configured` detection in `s3.js` and local `PUT`/`GET /api/v1/upload/local` endpoints in `upload.route.js`.

3. **React Rules of Hooks Violation:**
   - *What happened:* ESLint flagged `ToolCard.jsx` because `useMemo` and `useCallback` were called *after* an early `if (!config) return null;` statement.
   - *Fix:* Moved all hooks unconditionally above the early return.

---

## Chapter 9: Common Interview Questions & Strong Answers

**1. Why use presigned URLs instead of uploading files directly to your Express server?**
Uploading large PDFs through Express consumes Node.js memory and ties up HTTP connections. With presigned URLs, Express only checks the user's quota and signs a 300-second URL. The browser streams the file directly to S3, keeping the API fast and stateless.

**2. Why run BullMQ in a separate `worker.js` process instead of inside `server.js`?**
PDF processing is CPU-heavy. Running it inside the API process would starve incoming HTTP requests of CPU time and risk crashing the API on an out-of-memory error. Separating them lets the API stay responsive and allows workers to scale independently with higher CPU/RAM limits.

**3. How do you prevent race conditions when checking a user's daily quota?**
In `usageLimit.middleware.js`, we use Redis optimistic locking (`WATCH` on the daily key, read the count, then `MULTI`/`EXEC` to increment). If two concurrent requests modify the key at the same time, `EXEC` returns `null` and the middleware retries up to 5 times.

**4. How do you protect against traffic spikes or queue overload?**
`uploadLimitMiddleware` checks `waiting + active` BullMQ jobs plus active Redis reservations (`upload_reservations:list`). Once the total hits 40, new requests fail fast with `429 Too Many Requests`. Reservations automatically clean up on response finish, abort, or a 10-minute timeout.

**5. How do you safely invoke `qpdf` and `LibreOffice` without risking command injection?**
`secureSpawn.js` validates the executable against an allowlist, rejects shell metacharacters and `..` path traversal, and calls `child_process.spawn(cmd, args, { shell: false })` so user input is never parsed by a shell.

**6. How does your frontend handle expired JWTs without kicking the user out?**
The Axios response interceptor in `client/src/request/request.js` catches `401` errors, calls `GET users/refresh-access-token` once (using a `_retry` flag to prevent loops), and automatically replays the original request.

**7. How would you scale FileMate to 10x traffic?**
1. Run multiple `worker` containers horizontally (completely stateless when using AWS S3).
2. Replace 2-second client polling with **Server-Sent Events (SSE)** or **WebSockets** backed by BullMQ `QueueEvents`.
3. Put **CloudFront** in front of S3 downloads and use **S3 Lifecycle Rules** instead of a Node.js `setInterval` cleanup loop.
4. Consolidate `ioredis` and `redis` v5 into a single Redis client pool.
