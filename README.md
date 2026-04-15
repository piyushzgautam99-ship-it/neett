# NEET Practice Pro

A full-stack NEET preparation platform for generating chapter-wise practice tests using PYQs and sample questions.

## Tech stack

- Frontend: React, React Router, Tailwind CSS, Vite
- Backend: Node.js, Express
- Data: JSON question bank

## Folder structure

```text
backend/
  data/
  package.json
  server.js
frontend/
  src/
  package.json
  vite.config.js
package.json
README.md
```

## API

- `GET /questions?subject=&chapter=&difficulty=&type=&limit=`
- `GET /meta`
- `GET /syllabus`

## Legally Safe Content Expansion

- `backend/data/questions.json` contains the active local question bank.
- `backend/data/syllabus.json` contains the official-style chapter catalog used by the UI.
- `backend/data/import-template.json` shows the safe JSON shape for adding your own licensed or original questions.
- Do not copy copyrighted question banks from random websites into the project.
- Safe sources include:
  - your own authored questions
  - licensed datasets you have permission to use
  - past papers or public-domain material only when reuse is legally allowed

## Run locally

Install everything from the project root:

```bash
npm run install:all
```

Run the full website in development mode:

```bash
npm run dev
```

This starts:

- Express API on `http://localhost:5000`
- React frontend on the Vite local URL, usually `http://localhost:5173`

Build the frontend for production:

```bash
npm run build
```

Serve the built website from Express:

```bash
npm start
```

When `frontend/dist` exists, the backend serves the full website and client-side routes directly.

If needed, set `frontend/.env`:

```bash
VITE_API_BASE_URL=http://localhost:5000
```
