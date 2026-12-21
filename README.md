# AI-Powered Evangadi Forum

A technical Q&A platform with semantic search, AI writing help and answers grounded in your own PDF documents.

**Stack:** React · Vite · Node.js · Express 5 · MySQL-compatible database (TiDB Cloud) · Google Gemini

---

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Database](#database)
- [API reference](#api-reference)
- [How the AI features work](#how-the-ai-features-work)
- [Deployment](#deployment)
- [Security](#security)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Team](#team)

## Features

| Area | What you can do |
|---|---|
| Accounts | Register and log in with JWT authentication |
| Questions | Post, list, view, edit and delete; filter to your own |
| Answers | Answer other people’s questions; edit and delete your answers |
| Search | Keyword search and meaning-based (semantic) search |
| Discovery | See questions similar to the one you’re reading |
| AI coaching | Get tips on a draft question; check how well a draft answer fits |
| Documents (RAG) | Upload PDFs, search them and ask questions about them |

## Architecture

```mermaid
flowchart LR
    UI["React + Vite"] -->|"REST + JWT"| API["Express API"]
    API --> DB[("TiDB / MySQL")]
    API -->|"embeddings and text"| AI["Gemini API"]
    API --> FS["PDF files on disk"]
```

The backend is organised by feature. Each request flows through:

`route → authentication → validation → controller → service → database`

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router 7, Axios, Framer Motion, Lucide, React Markdown |
| Backend | Node.js (ES modules), Express 5, express-validator, Multer, pdf-parse |
| Auth | jsonwebtoken, bcryptjs |
| Data | mysql2, TiDB Cloud Starter or MySQL 8 |
| AI | Google Gemini through `@google/genai` |

## Project structure

```text
.
├── backend/
│   ├── index.js                 # Server entry point
│   ├── db/
│   │   ├── config.js            # Connection pool and TLS
│   │   └── schema.sql           # Table definitions
│   ├── scripts/import-schema.mjs
│   └── src/
│       ├── api/{auth,question,answer,rag}/
│       ├── middleware/
│       └── utils/errors/
├── frontend/
│   └── src/
│       ├── components/
│       ├── contexts/            # Authentication state
│       ├── pages/
│       └── services/            # API client and feature services
└── tasks/                       # Task specifications and screenshots
```

## Getting started

### Prerequisites

- A recent Node.js LTS release and npm
- A TiDB Cloud Starter instance, or MySQL 8
- A [Gemini API key](https://aistudio.google.com/apikey)

### 1. Clone and install

```bash
git clone https://github.com/MekuanintT/ai-powered-forum-project.git
cd ai-powered-forum-project
(cd backend && npm install)
(cd frontend && npm install)
```

### 2. Configure

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Fill in `backend/.env` (see [Configuration](#configuration)).

### 3. Create the database

Create a database named `evangadi_forum`, then:

```bash
cd backend
node -r dotenv/config scripts/import-schema.mjs
```

### 4. Run

```bash
# Terminal 1
cd backend && npm run dev

# Terminal 2
cd frontend && npm run dev
```

| Service | Default address |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:3777 |
| Health check | http://localhost:3777/health |

## Configuration

### Backend

| Variable | Purpose | Example or default |
|---|---|---|
| `PORT` | API port | `3777` |
| `DB_HOST`, `DB_USER`, `DB_PASS` | Database credentials | required |
| `DB_PORT` | Database port | `4000` for TiDB, `3306` for MySQL |
| `DB_NAME` | Database name | `evangadi_forum` |
| `DB_SSL` | Use TLS | `true` for TiDB Cloud |
| `DB_CA_CERT` | Custom CA certificate | optional |
| `JWT_SECRET` | Token signing secret | required, long and random |
| `JWT_EXPIRES_IN` | Token lifetime | `1d` |
| `GEMINI_API_KEY` | Gemini access | required for AI features |
| `GEMINI_EMBEDDING_MODEL` | Embedding model | `gemini-embedding-001` |
| `GEMINI_TEXT_MODEL` | Text model | set to a model your key can use |
| `RECOMMEND_THRESHOLD` | Minimum semantic search score | `0.75` |
| `RAG_UPLOAD_DIR` | PDF storage folder | `uploads/rag` |
| `RAG_MAX_UPLOAD_MB` | Upload size limit | `5` in `.env.example` |
| `RAG_CHUNK_CHARS`, `RAG_CHUNK_OVERLAP` | Text chunking | `900`, `120` |
| `RAG_MAX_CHUNKS_PER_DOC` | Chunk cap | `1000` |
| `RAG_MAX_PDFS_PER_USER` | Documents per user | `20` |
| `RAG_MIN_TEXT_CHARS` | Minimum extracted text | `50` |
| `RAG_SEARCH_THRESHOLD`, `RAG_SEARCH_K` | Document search tuning | `0.45`, `10` |

### Frontend

| Variable | Purpose | Default |
|---|---|---|
| `VITE_API_BASE_URL` | API base address | `http://localhost:3777` |

## Database

```mermaid
erDiagram
    users ||--o{ questions : asks
    users ||--o{ answers : writes
    users ||--o{ documents : uploads
    questions ||--o{ answers : receives
    questions ||--o| question_vectors : embeds
    documents ||--o{ document_chunks : splits
    document_chunks ||--o| document_chunk_vectors : embeds
```

Deleting a parent record cascades to its children. Embeddings are stored as JSON.

On TiDB, `CHECK` constraints may not be enforced depending on settings, so the API validation is the primary safeguard.

## API reference

Base path: `/api`. Protected routes need `Authorization: Bearer <token>`.

### Authentication (public)

| Method | Path | Body |
|---|---|---|
| POST | `/auth/register` | `firstName`, `lastName` (3+ characters), `email`, `password` (6+) |
| POST | `/auth/login` | `email`, `password` |

### Questions (protected)

| Method | Path | Description |
|---|---|---|
| GET | `/questions?search=&mine=` | List or keyword-search questions |
| POST | `/questions` | Create: `title` (5–255), `content` (10+) |
| GET | `/questions/search?query=&k=&threshold=` | Semantic search; `query` 5+ characters |
| POST | `/questions/draft-coach` | AI tips: `content`, optional `title` |
| GET | `/questions/:questionHash` | Question with its answers |
| PUT | `/questions/:questionHash` | Update your question |
| DELETE | `/questions/:questionHash` | Delete your question |
| GET | `/questions/:questionHash/similar` | Up to 5 related questions |
| POST | `/questions/:questionHash/answer-fit` | Assess a draft: `answerText` (20+) |

### Answers (protected)

| Method | Path | Description |
|---|---|---|
| POST | `/answers` | Create: `questionId`, `content` (20+) |
| PUT | `/answers/:answerId` | Update your answer |
| DELETE | `/answers/:answerId` | Delete your answer |

### Documents (protected)

| Method | Path | Description |
|---|---|---|
| GET | `/rag/documents` | List your documents |
| POST | `/rag/documents` | Upload a PDF (multipart field `file`) |
| GET | `/rag/documents/:documentId` | Metadata and processing status |
| GET | `/rag/documents/:documentId/file` | Stream the PDF |
| GET | `/rag/documents/:documentId/search?query=` | Semantic search inside a document |
| POST | `/rag/documents/:documentId/query` | Ask a question: `query` (5+) |
| DELETE | `/rag/documents/:documentId` | Delete a document |

### Errors

Errors are returned as JSON with a matching HTTP status:

```json
{ "msg": "Question not found." }
```

## How the AI features work

**Semantic search.** Each question title is converted to an embedding. A search query is embedded the same way, and the API ranks questions by cosine similarity.

**Document Q&A (RAG).**

1. The PDF’s text is extracted and split into overlapping chunks.
2. Each chunk is embedded and stored.
3. Your question is embedded and matched against those chunks.
4. The most relevant chunks are sent to Gemini to write the answer.

AI answers can be wrong. Check important information against the source.

## Deployment

### Backend (Render)

| Setting | Value |
|---|---|
| Root directory | `backend` |
| Build command | `npm install` |
| Start command | `npm start` |

Add the backend variables in Render’s **Environment** settings. Never upload `.env` to Git.

Service address: https://ai-powered-forum-project-css6.onrender.com

### Frontend (any static host)

Use `frontend` as the root directory, `npm run build` as the build command and `dist` as the output directory. Set `VITE_API_BASE_URL` before building, and configure the host to serve `index.html` for all routes.

## Security

- Passwords are hashed with bcrypt.
- SQL values are passed as parameters.
- Edits and deletes are restricted to the owner, and documents are private to their uploader.
- TLS certificates are verified when `DB_SSL=true`.
- Keep secrets out of Git and screenshots. Replace any that are exposed.

## Known limitations

- CORS currently accepts requests from any origin, and `CLIENT_URL` is not read by the server.
- There is no rate limiting.
- Similarity is calculated in application code, which will slow down as data grows.
- Uploaded PDFs are stored on local disk. On hosts with temporary disks, they are lost on restart or redeploy.
- PDFs without selectable text (scans) are not supported.
- Free hosting can take a while to wake after inactivity.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `Access denied for user` | `DB_USER` and `DB_PASS` match the database’s Connect details |
| `Cannot find package` | Run `npm install` in that folder |
| `ECONNRESET` during install | Network connection and proxy settings |
| 401 on login | Email and password; accounts don’t carry over between databases |
| Upload rejected | File is a PDF within the size limit |
| Request timed out | Increase the Axios timeout in `services/core/api.client.js` |
| AI request fails | API key, model name and Gemini quota |

## Team

| Member | Main areas |
|---|---|
| Mekuanint | Authentication, questions, answers, RAG |
| Ermi | Questions, frontend and backend |
| Ibrahim | Authentication UI, questions, RAG |
| Damtew | Layout, authentication, semantic search, RAG |
| Yonatan | Landing page, dashboard, similarity, RAG |
| Sosi | Question posting and documents pages |

See [TEAM.md](./TEAM.md) for ownership details and [CONTRIBUTING.md](./CONTRIBUTING.md) to contribute.
