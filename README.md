## GitHub Clone – Custom Version Control

This project is a **full‑stack GitHub‑style platform** built with the **MERN stack** (MongoDB, Express, React, Node.js). It implements a **custom version control system from scratch**, providing repository management, file versioning, and basic collaboration features through a modern web UI.

### Features

- **Repository management**: Create and manage repositories with metadata stored in MongoDB.
- **File versioning & history**: Persist file snapshots, track changes over time, and retrieve previous versions.
- **Authentication & authorization**: Secure login and protected routes using JSON Web Tokens (JWT) and hashed passwords.
- **Real‑time capabilities**: Uses `socket.io` to enable real‑time interactions (e.g., live updates and notifications).
- **Cloud storage**: Integrates with **AWS S3** for storing repository/file data in a scalable way.
- **Modern UI**: React + Vite frontend styled with GitHub’s Primer components for a familiar developer experience.

### Tech Stack

- **Frontend**
  - React 18, React Router
  - Vite (bundler/dev server)
  - Axios for HTTP requests
  - Primer (`@primer/react`, `@primer/css`) for UI components

- **Backend**
  - Node.js, Express
  - MongoDB with Mongoose
  - JWT for authentication
  - `bcryptjs` for password hashing
  - `socket.io` for real‑time communication

- **Infrastructure & Tooling**
  - AWS S3 (`aws-sdk`) for object storage
  - Environment configuration via `dotenv`
  - ESLint for linting
  - Vitest and Testing Library for frontend tests

### Project Structure

- `frontend-main/` – React + Vite client application (UI, routing, API calls)
- `backend-main/` – Node/Express API, WebSocket server, MongoDB + S3 integration

### Getting Started

#### Prerequisites

- Node.js and npm installed
- A running MongoDB instance (local or hosted)
- An AWS account with an S3 bucket (for file storage)

#### 1. Clone the repository

```bash
git clone <your-repo-url>
cd Github
```

#### 2. Configure environment variables

Create a `.env` file in `backend-main/` (adjust names to your own setup if needed):

```bash
cd backend-main
cp .env.example .env    # if you have an example file, otherwise create .env manually
```

Typical backend `.env` variables:

- `MONGODB_URI` – MongoDB connection string
- `JWT_SECRET` – secret key for signing JWTs
- `PORT` – backend server port (e.g. `5000`)
- `CLIENT_URL` – frontend URL for CORS (e.g. `http://localhost:5173`)
- `AWS_ACCESS_KEY_ID` – AWS access key
- `AWS_SECRET_ACCESS_KEY` – AWS secret key
- `AWS_REGION` – AWS region (e.g. `ap-south-1`)
- `S3_BUCKET` – S3 bucket name (must match the bucket configured in `aws-config.js`)

If the frontend needs environment variables (e.g. API base URL), create `frontend-main/.env`:

- `VITE_API_URL` – base URL of the backend API (e.g. `http://localhost:5000`)

#### 3. Install dependencies

From the project root:

```bash
# Frontend
cd frontend-main
npm install

# Backend
cd ../backend-main
npm install
```

#### 4. Run the app in development

In one terminal, start the backend:

```bash
cd backend-main
npm start          # runs: node index.js start
```

In another terminal, start the frontend:

```bash
cd frontend-main
npm run dev
```

By default, Vite serves the frontend on `http://localhost:5173`, and the backend runs on the port specified in your `.env` (commonly `5000`).

### Scripts

- **Frontend (`frontend-main/`)**
  - `npm run dev` – start the Vite dev server
  - `npm run build` – create a production build
  - `npm run preview` – preview the production build locally
  - `npm run test` – run frontend tests with Vitest
  - `npm run lint` – run ESLint on the frontend codebase

- **Backend (`backend-main/`)**
  - `npm start` – start the backend server (`node index.js start`)

### Production Build (Frontend)

To build the frontend for production:

```bash
cd frontend-main
npm run build
```

This generates optimized assets in the `dist/` directory, which you can serve via any static file server or integrate with your backend deployment strategy.

### License

This project is licensed under the **ISC License** (see `package.json` in `backend-main/` or a top‑level `LICENSE` file if present).