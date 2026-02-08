# CyberGuard Platform

CyberGuard is a web-based cybersecurity platform with authentication, dashboards, and incident tooling. This repository contains both the React frontend and a Node/Express backend.

## Project Structure

- backend/ — Express API, MongoDB models, auth routes
- src/ — React app source
- server/ — local proxy utilities
- public/ — static assets

## Prerequisites

- Node.js 18+ and npm
- MongoDB (local or cloud)

## Environment Variables

Create a `.env` file in `backend/`:

```
PORT=5000
MONGODB_URI=<your_mongodb_uri>
JWT_SECRET=<your_jwt_secret>
```

Optional (frontend): create a root `.env` with any client-side variables used by the React app.

## Install Dependencies

From the repo root:

```
npm install
```

Backend dependencies:

```
cd backend
npm install
```

## Run Locally

Start the backend API:

```
cd backend
npm start
```

Start the frontend dev server (from repo root):

```
npm start
```

## Common Scripts

Frontend (root package.json):

- `npm start` — start React dev server
- `npm run build` — build production bundle
- `npm test` — run frontend tests

Backend (backend/package.json):

- `npm start` — start API server

## Notes

- Keep secrets in `.env` and do not commit them.
- Update `.env.example` if you add new required variables.
