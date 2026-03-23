# FileMate

A modern, full-stack file management and processing platform built for seamless user experience. Manage, edit, and convert your files efficiently with powerful tools like PDF merging, image handling, and more.

## ✨ Features

- **Advanced File Management**: Upload, organize, and manage files securely.
- **File Processing**: PDF manipulation (merge, edit), image processing, and format conversions using `pdf-lib` and `fabric.js`.
- **Cloud Storage Integration**: Seamless integration with AWS S3 and Cloudinary for media and document storage.
- **Authentication**: Secure Login / Sign-up with Email, Google OAuth, and Facebook OAuth using Passport.js.
- **Background Jobs**: Asynchronous task processing with Redis and BullMQ for heavy file operations.
- **Responsive UI**: A beautiful, modern interface powered by React 19, Ant Design, and TailwindCSS.
- **Security**: Rate limiting, Helmet, and robust validation mechanisms.

## 🛠️ Technologies Used

### Frontend (Client)
- **React 19** with **Vite**
- **Ant Design** & **TailwindCSS** for UI and styling
- **Redux Toolkit** for state management
- **React Dropzone** for drag-and-drop file uploads
- **Fabric.js** & **PDF.js** for browser-based file editing

### Backend (Server)
- **Node.js** & **Express**
- **MongoDB** & **Mongoose** for data storage
- **Redis** & **BullMQ** for background job queues
- **AWS S3 SDK** & **Cloudinary** for scalable cloud storage
- **Passport.js** for OAuth & JWT authentication
- **Nodemailer** & **Mailgen** for email notifications

## 🚀 Installation & Setup

Ensure you have **Node.js**, **MongoDB**, and **Redis** installed and running on your system.

### 1. Clone the repository
```bash
git clone https://github.com/AgamPandey133/FileMate.git
cd FileMate
```

### 2. Backend Setup
Navigate into the server directory and install dependencies:
```bash
cd server
npm install
```
Configure your environment variables:
Create a `.env` file in the `server` directory. You will need keys for MongoDB, Redis, AWS S3, Cloudinary, standard JWT secrets, and OAuth Client IDs (Google/Facebook).
Start the backend server:
```bash
npm run dev:server
```
*(Note: Use `npm run dev:worker` in a separate terminal if you need to run background worker jobs).*

### 3. Frontend Setup
Open a new terminal, navigate to the client directory, and install dependencies:
```bash
cd client
npm install
```
Start the React development server:
```bash
npm run dev
```

## 🐳 Docker Support (Optional)
A `docker-compose.yml` is included for easily spinning up Redis and other auxiliary services needed by the backend.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📜 License
This project is open-source and available under the ISC/MIT License.
