<div align="center">

# Evangadi Forum

**A technical Q&A platform with keyword search, AI semantic search and document-grounded answers (RAG) — React + Express + MySQL.**

![React](https://img.shields.io/badge/React-18%2B-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-build%20tool-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-ES%20Modules-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8%2B-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20development-orange)

</div>

---

## Table of Contents

1. [Overview](#1-overview)
2. [Project Status](#2-project-status)
3. [Architecture](#3-architecture)
4. [Tech Stack](#4-tech-stack)
5. [Repository Layout](#5-repository-layout)
6. [Getting Started](#6-getting-started)
7. [Configuration](#7-configuration)
8. [Database](#8-database)
9. [Backend Guide](#9-backend-guide)
10. [API Reference](#10-api-reference)
11. [Frontend Guide](#11-frontend-guide)
12. [Security](#12-security)
13. [Known Gaps & Roadmap](#13-known-gaps--roadmap)
14. [Troubleshooting](#14-troubleshooting)
15. [License](#15-license)

---

## 1. Overview

Evangadi Forum is a Q&A web application built for Evangadi learners and mentors. Members post technical questions, reply with Markdown and code, and find earlier discussions through two complementary search modes:

- **Keyword search** — exact-phrase matching backed by a MySQL `FULLTEXT` index on question titles and content.
- **AI semantic search** — searching by *meaning* using vector embeddings (Gemini is the intended default provider) stored per question.

A third capability, **Retrieval-Augmented Generation (RAG)**, lets each user upload private PDF course material (readings, rubrics, lab specs). Documents are split into chunks, embedded, and later retrieved to ground AI-generated answers in the user's own sources, with page-level citations.

**Highlights**

- Clean, feature-oriented Express API (`routes → validations → controller → service`) with centralized error handling.
- Authentication with bcrypt-hashed passwords and signed, expiring JWTs.
- A complete relational schema covering users, questions, answers, embeddings and the RAG document pipeline, with cascading deletes and integrity checks.
- A polished React front end: animated landing page, combined sign-in/register screen, protected routes, responsive app shell and a reusable Markdown renderer with copy-to-clipboard code blocks.

---

## 2. Project Status

> **This repository is an early-stage foundation.** Authentication works end-to-end, and the database schema for the entire product is in place. The forum, search and RAG features are scaffolded (routes, navigation and schema) but **not yet implemented** in the API or the UI.

| Area | Database | API | UI |
|---|:---:|:---:|:---:|
| User registration & login (JWT) | ✅ | ✅ | ✅ |
| Protected routes & session restore | — | ✅ (middleware ready, unused) | ✅ |
| Landing page, app shell (sidebar, navbar, footer) | — | — | ✅ |
| Questions (create, list, detail, "my questions") | ✅ | ❌ | 🟡 placeholder pages |
| Answers / replies | ✅ | ❌ | ❌ |
| Keyword search (`FULLTEXT`) | ✅ | ❌ | 🟡 search box navigates to `?q=` |
| AI semantic search (question embeddings) | ✅ | ❌ | 🟡 "AI Search" button navigates to `?semantic=` |
| RAG: PDF documents, chunks, embeddings | ✅ | ❌ | 🟡 placeholder page + Markdown answer renderer |
| Markdown answer rendering with copy-code | — | — | ✅ |

Legend: ✅ implemented · 🟡 partially / scaffolded · ❌ not started.

**Files not included in the supplied archives** (you will need to create them — see [Getting Started](#6-getting-started)): `package.json` for both apps, the Express server entry point, `index.html` and the Vite config, and `.env` templates.

---

## 3. Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI["React SPA (Vite)<br/>React Router · Axios · Framer Motion"]
    end

    subgraph Server["Express API  (/api)"]
        ROUTER["mainRouter"] --> AUTH["auth feature<br/>routes · validation · controller · service"]
        ERR["errorHandler"]
    end

    UI -- "JSON over HTTP<br/>Bearer JWT" --> ROUTER
    AUTH -- "mysql2 pool<br/>prepared statements" --> DB[("MySQL 8<br/>evangadi_forum")]
    AUTH --> ERR

    EMB["Embedding provider<br/>(Gemini — planned)"]:::planned
    FILES["PDF file storage<br/>(planned)"]:::planned
    Server -. planned .-> EMB
    Server -. planned .-> FILES

    classDef planned stroke-dasharray: 5 5,fill:#fff7ed,stroke:#f97316;
```

### Authentication sequence

```mermaid
sequenceDiagram
    participant B as Browser (React)
    participant A as Express API
    participant D as MySQL

    B->>A: POST /api/auth/login { email, password }
    A->>D: SELECT … FROM users WHERE email = ?
    D-->>A: user row (with password_hash)
    A->>A: bcrypt.compare() · jwt.sign({ id, firstName, lastName }, 1d)
    A-->>B: 200 { user, token }
    B->>B: store token + user in localStorage
    B->>A: Authorization: Bearer <token>   (Axios request interceptor)
    A->>A: authenticateUser → req.user = { id, firstName, lastName }
```

---

## 4. Tech Stack

> `package.json` files were not included in the archives. The lists below are derived from the `import` statements in the source.

### Backend

| Concern | Library |
|---|---|
| Runtime / modules | Node.js, native ES Modules (`import` / `export`) |
| HTTP framework | `express` |
| Database driver | `mysql2` (promise API, connection pool, prepared statements) |
| Config | `dotenv` |
| Password hashing | `bcryptjs` (cost factor 10) |
| Tokens | `jsonwebtoken` |
| Input validation | `express-validator` |
| Status codes | `http-status-codes` |
| Cross-origin requests | `cors` (needed in the server entry point — see §6) |

### Frontend

| Concern | Library |
|---|---|
| UI | React 18+ (`createRoot`, `StrictMode`) |
| Build tool | Vite (inferred from `import.meta.env.VITE_*`) |
| Routing | `react-router-dom` (v6+ API) |
| HTTP | `axios` |
| Animation | `framer-motion` |
| Icons | `lucide-react` |
| Markdown | `react-markdown` |
| Styling | CSS Modules + global design tokens in `index.css` |
| Font | Inter (Google Fonts) |

### Data

| Concern | Technology |
|---|---|
| Database | MySQL **8.0.16+** (enforced `CHECK` constraints, `JSON` columns, InnoDB `FULLTEXT`) |
| Charset | `utf8mb4` / `utf8mb4_unicode_ci` |

---

## 5. Repository Layout

The three archives map to a simple two-app layout. Both the backend and the frontend archives contain a top-level `src/` folder, so extract them into **separate** directories:

```
evangadi-forum/
├── backend/
│   ├── db/
│   │   ├── config.js              # mysql2 pool + safeExecute() helper
│   │   └── schema.sql             # Full MySQL schema (7 tables)
│   ├── src/
│   │   ├── api/
│   │   │   ├── routes.js          # Root router; mounts feature routers
│   │   │   └── auth/
│   │   │       ├── routes/auth.routes.js
│   │   │       ├── controller/auth.controller.js
│   │   │       ├── service/auth.service.js
│   │   │       └── validations/auth.validation.js
│   │   ├── middleware/
│   │   │   ├── authentication.js  # authenticateUser (JWT Bearer)
│   │   │   ├── validation-handler.js
│   │   │   └── error-handler.js
│   │   └── utils/errors/index.js  # BadRequest / NotFound / Unauthenticated / ServiceUnavailable
│   ├── server.js                  # ← you create this (reference in §6)
│   ├── package.json               # ← you create this
│   └── .env                       # ← you create this
│
└── frontend/
    ├── index.html                 # ← provided by the Vite template
    ├── vite.config.js             # ← provided by the Vite template
    ├── package.json               # ← provided by the Vite template
    └── src/
        ├── main.jsx · App.jsx · index.css
        ├── pages/
        │   ├── Landing/           # Marketing page (public)
        │   ├── Auth/              # Combined sign-in / register
        │   └── Dashboard/         # Home (stub)
        ├── components/
        │   ├── Layout/            # Authenticated shell (sidebar + navbar + footer)
        │   ├── Sidebar/ · Navbar/
        │   ├── ProtectedRoute/
        │   └── RagAnswerBody/     # Markdown renderer with copyable code blocks
        ├── contexts/AuthContext.jsx
        ├── services/
        │   ├── core/api.client.js # Axios instance + interceptors
        │   └── auth/auth.service.js
        ├── lib/utils.js           # timeAgo(), isAuthoredByUser()
        └── styles/pageStates.module.css
```

> The backend imports the database module with `../../../../db/config.js`, so `db/` must sit next to `src/` at the backend root, exactly as shown.

---

## 6. Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| Node.js | 18 or newer |
| npm | 9 or newer |
| MySQL | 8.0.16 or newer (earlier versions silently ignore `CHECK` constraints) |

### Step 1 — Create the database

`schema.sql` creates tables but **does not** create or select a database.

```bash
mysql -u root -p -e "CREATE DATABASE evangadi_forum CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p evangadi_forum < backend/db/schema.sql
```

> ⚠️ **`schema.sql` is destructive.** Every table is preceded by `DROP TABLE IF EXISTS`, so re-running it **erases all data**. Use migrations before going to production (see [Roadmap](#13-known-gaps--roadmap)).

### Step 2 — Set up the backend

```bash
cd backend
npm init -y
npm pkg set type=module
npm install express mysql2 dotenv bcryptjs jsonwebtoken express-validator http-status-codes cors
```

Create `.env` (see [Configuration](#7-configuration)):

```ini
DB_HOST=localhost
DB_USER=root
DB_PASS=your_mysql_password
DB_NAME=evangadi_forum
JWT_SECRET=replace-with-a-long-random-string
JWT_EXPIRES_IN=1d
PORT=3777
CORS_ORIGIN=http://localhost:5173
```

The supplied code defines the router and middleware but **no server**. Create `server.js` — this is a reference implementation wired to the existing modules:

```js
// server.js  (reference — not part of the supplied archives)
import 'dotenv/config';                     // must be first: JWT_SECRET is read at import time
import express from 'express';
import cors from 'cors';
import { mainRouter } from './src/api/routes.js';
import { errorHandler } from './src/middleware/error-handler.js';

const app = express();

app.use(cors({ origin: process.env.CORS_ORIGIN || 'http://localhost:5173' }));
app.use(express.json());

app.get('/health', (_req, res) => res.json({ status: 'ok' }));
app.use('/api', mainRouter);                // → /api/auth/register, /api/auth/login
app.use(errorHandler);                      // must be registered last

const port = process.env.PORT || 3777;
app.listen(port, () => console.log(`API listening on http://localhost:${port}`));
```

```bash
node server.js          # or: node --watch server.js
```

### Step 3 — Set up the frontend

```bash
# From the project root
npm create vite@latest frontend -- --template react
cd frontend

# Replace the template's src/ with the supplied one
rm -rf src && cp -r /path/to/extracted/frontend-src ./src

npm install react-router-dom axios framer-motion lucide-react react-markdown
```

Create `frontend/.env`:

```ini
VITE_API_BASE_URL=http://localhost:3777
```

```bash
npm run dev             # http://localhost:5173
```

### Step 4 — Try it

1. Open http://localhost:5173 and choose **Get started**.
2. Switch to **Create an account**, register, then sign in.
3. You land on `/dashboard` with a personalized greeting. Reloading keeps you signed in (session restored from `localStorage`).

Or exercise the API directly:

```bash
curl -X POST http://localhost:3777/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Abebe","lastName":"Kebede","email":"abebe@example.com","password":"secret123"}'

curl -X POST http://localhost:3777/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"abebe@example.com","password":"secret123"}'
```

---

## 7. Configuration

### Backend (`.env`)

| Variable | Default | Required | Description |
|---|---|:---:|---|
| `DB_HOST` | `localhost` | | MySQL host |
| `DB_USER` | `root` | | MySQL user |
| `DB_PASS` | *(empty)* | | MySQL password |
| `DB_NAME` | `evangadi_forum` | | Database name |
| `JWT_SECRET` | — | ✅ | Signing key. **The process throws at startup if it is missing.** |
| `JWT_EXPIRES_IN` | `1d` | | Token lifetime (any `jsonwebtoken` expiry string, e.g. `15m`, `7d`) |
| `PORT` | `3777` | | Used by the reference `server.js`; the frontend defaults to port **3777** |
| `CORS_ORIGIN` | `http://localhost:5173` | | Used by the reference `server.js` |

> `dotenv` must be loaded **before** `auth.service.js` and `authentication.js` are imported, because both read `process.env.JWT_SECRET` when the module loads. `db/config.js` calls `dotenv.config()` itself, but `import 'dotenv/config'` as the first line of the entry point is the safest approach.

### Frontend (`.env`)

| Variable | Default | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:3777` | Base URL of the API (without `/api`; the paths include it). Inlined at build time. |

### Provider settings for planned features

The embedding provider key, model name, file-storage location and upload limits are **not yet read by any code**. Add them when the semantic-search and RAG modules are implemented.

---

## 8. Database

MySQL schema in [`db/schema.sql`](backend/db/schema.sql) — seven InnoDB tables, all `utf8mb4`.

### Entity-relationship diagram

```mermaid
erDiagram
    USERS ||--o{ QUESTIONS : posts
    USERS ||--o{ ANSWERS : writes
    USERS ||--o{ DOCUMENTS : owns
    QUESTIONS ||--o{ ANSWERS : receives
    QUESTIONS ||--o| QUESTION_VECTORS : "embedded as"
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "split into"
    DOCUMENT_CHUNKS ||--o| DOCUMENT_CHUNK_VECTORS : "embedded as"

    USERS {
        int user_id PK
        varchar email UK
        varchar password_hash
    }
    QUESTIONS {
        int question_id PK
        char question_hash UK
        int user_id FK
        varchar title
        text content
    }
    QUESTION_VECTORS {
        bigint vector_id PK
        int question_id FK
        json embedding
        varchar status
    }
    ANSWERS {
        int answer_id PK
        int question_id FK
        int user_id FK
        text content
    }
    DOCUMENTS {
        int document_id PK
        int user_id FK
        varchar storage_path
        varchar status
    }
    DOCUMENT_CHUNKS {
        bigint chunk_id PK
        int document_id FK
        int chunk_index
        int page_start
        int page_end
    }
    DOCUMENT_CHUNK_VECTORS {
        bigint chunk_vector_id PK
        bigint chunk_id FK
        json embedding
        varchar status
    }
```

### Table reference

| Table | Purpose | Notable columns & constraints |
|---|---|---|
| **`users`** | Accounts | `email` `UNIQUE`, `CHECK (email = LOWER(email))`; `password_hash VARCHAR(255)`; first/last name up to 50 chars; `created_at` / `updated_at` auto-maintained |
| **`questions`** | Posted questions | `question_hash CHAR(16) UNIQUE` (intended for public URLs); `CHECK` title ≥ 5 and content ≥ 10 characters; `FULLTEXT (title, content)`; indexed by `user_id` and `created_at` |
| **`question_vectors`** | Semantic-search embeddings | One row per question (`UNIQUE question_id`); `embedding JSON`; `source_text` records exactly what was embedded; `status` (`ready` / `pending` / `failed`, default `ready`) |
| **`answers`** | Replies to questions | Indexed by `question_id`, `user_id`, `created_at`; `content` holds Markdown incl. code |
| **`documents`** | User-owned PDFs for RAG | `storage_path`, `byte_size`, `mime_type` (default `application/pdf`); `status` (default `pending`); `error_message` for failed ingestion; index on `(user_id, created_at)` |
| **`document_chunks`** | Text segments of a document | `UNIQUE (document_id, chunk_index)`; `page_start` / `page_end` enable page-level citations |
| **`document_chunk_vectors`** | Chunk embeddings | One row per chunk (`UNIQUE chunk_id`); `embedding JSON`; `status` default `ready` |

### Integrity rules

- **Cascading deletes everywhere** — deleting a user removes their questions, answers and documents; deleting a question removes its answers and vector; deleting a document removes its chunks and chunk vectors.
- Emails must be stored lower-case (enforced by a `CHECK` constraint).
- Question titles and bodies have minimum lengths enforced in the database as well as (eventually) the API.
- Each question and each chunk can have **at most one** embedding row.

### Design notes

- **Embeddings are stored as `JSON`.** MySQL has no vector index here, so similarity (e.g. cosine) must be computed in application code across candidate rows. That is fine for a course-sized corpus; plan a vector-capable store if the dataset grows into the tens of thousands of items.
- **`status` columns** (`pending` → `ready` / `failed`) allow embeddings and document ingestion to run asynchronously without blocking requests.
- **`question_hash`** is designed for URLs such as `/question/<hash>` so internal auto-increment IDs are not exposed. The current front-end route is declared as `/question/:id`; rename the param when the detail page is built.
- `FULLTEXT` search follows InnoDB defaults: very short words (below `innodb_ft_min_token_size`, default 3) and stop-words are ignored.

---

## 9. Backend Guide

### Structure & conventions

The API is organized **by feature**. Each feature folder holds four layers:

```
api/<feature>/
  routes/        → HTTP verbs, paths, middleware chain
  validations/   → express-validator rule arrays, ending with validationErrorHandler
  controller/    → parses the request, calls the service, shapes the response
  service/       → business logic and SQL (no Express objects)
```

**Request flow**

```
Request → route → validation chain → validationErrorHandler
        → controller → service → safeExecute() → MySQL
        └─ any thrown error → next(err) → errorHandler → { msg }
```

**Adding a feature** (e.g. `questions`): create `api/questions/{routes,controller,service,validations}`, export a router, then mount it in `api/routes.js`:

```js
mainRouter.use('/questions', questionRoutes);
```

### Database helper — `safeExecute(sql, params)`

`db/config.js` exports a pooled `db` and a guarded wrapper around `db.execute()`:

- Always uses **prepared statements** (parameters are never concatenated into SQL).
- Rejects empty SQL strings and `null` / `undefined` parameters. Queries with no parameters must pass `[]`.
- Pass parameters as an **array** — named placeholders are not enabled on the pool.

### Authentication middleware

```js
import { authenticateUser } from '../middleware/authentication.js';
router.get('/my-questions', authenticateUser, handler);
// inside handler: req.user → { id, firstName, lastName }
```

It expects `Authorization: Bearer <token>` and throws `UnauthenticatedError` (401) when the header is missing, malformed, expired or invalid. It is ready to use but **no route applies it yet**.

### Error handling

Throw typed errors from services; the central `errorHandler` converts them to JSON.

| Class | HTTP status |
|---|:---:|
| `BadRequestError` | 400 |
| `UnauthenticatedError` | 401 |
| `NotFoundError` | 404 |
| `ServiceUnavailableError` | 503 |
| Any other error | 500 |
| MySQL `ER_DUP_ENTRY` | 400 — "Duplicate value entered for a unique field" |

All errors share one response shape: `{ "msg": "<human-readable message>" }`.

### Input validation rules

| Field | Rule |
|---|---|
| `firstName`, `lastName` | required, string, **minimum 3 characters** |
| `email` | required, valid email; normalized with `normalizeEmail()` and then lower-cased and trimmed in the service |
| `password` | required; registration requires **minimum 6 characters** (login only requires non-empty) |

Multiple validation failures are joined into a single message separated by `. `.

---

## 10. API Reference

- **Base URL:** `http://localhost:3777/api`
- **Content type:** `application/json`
- **Authentication:** `Authorization: Bearer <token>` (for protected endpoints, none exist yet)

### `POST /api/auth/register`

Create an account. Does **not** sign the user in.

**Request**

```json
{
  "firstName": "Abebe",
  "lastName": "Kebede",
  "email": "abebe@example.com",
  "password": "secret123"
}
```

**`201 Created`**

```json
{
  "success": true,
  "message": "User registered successfully.",
  "user": { "id": 1, "firstName": "Abebe", "lastName": "Kebede", "email": "abebe@example.com" }
}
```

| Status | `msg` |
|:---:|---|
| 400 | Validation message(s), e.g. `First name must be at least 3 characters long` |
| 400 | `User already exists with this email.` |

### `POST /api/auth/login`

Authenticate and receive a JWT.

**Request**

```json
{ "email": "abebe@example.com", "password": "secret123" }
```

**`200 OK`**

```json
{
  "success": true,
  "message": "Login successful.",
  "user": { "id": 1, "firstName": "Abebe", "lastName": "Kebede", "email": "abebe@example.com" },
  "token": "<jwt>"
}
```

The token payload is `{ id, firstName, lastName }` and expires after `JWT_EXPIRES_IN` (default one day).

| Status | `msg` |
|:---:|---|
| 400 | `Email is required` · `A valid email address is required` · `Password is required` |
| 401 | `Invalid email or password` (same message for unknown email and wrong password) |

---

## 11. Frontend Guide

### Routes

| Path | Access | Description |
|---|:---:|---|
| `/` | Public | Landing page: hero, feature highlights, "how RAG works" explainer, step-by-step guide, calls to action. Buttons adapt when the visitor is already signed in. |
| `/auth` | Public | Combined **Sign in / Create account** form with animated mode switch |
| `/dashboard` | 🔒 | Home — currently a personalized greeting; designed for the question feed and search results |
| `/questions/ask` | 🔒 | *Placeholder* — ask a question |
| `/my-questions` | 🔒 | *Placeholder* — your topics |
| `/question/:id` | 🔒 | *Placeholder* — discussion thread |
| `/rag-documents` | 🔒 | *Placeholder* — private PDF knowledge base |
| `*` | — | Redirects to `/` |

🔒 = wrapped in `ProtectedRoute` and rendered inside the authenticated `Layout`.

### Authentication on the client

- **`AuthContext`** exposes `user`, `loading`, `isAuthenticated`, `register()`, `login()` and `logout()`.
- On login, the token and user object are saved to `localStorage` (`token`, `user`) and restored on page load before any protected page renders — `ProtectedRoute` shows a "Checking your session…" loader meanwhile.
- Unauthenticated visitors are redirected to `/auth`, and after login they return to the page they originally requested.
- **`api.client.js`** — an Axios instance (`10 s` timeout) with a request interceptor that attaches the Bearer token, and a response interceptor that clears the session and redirects to `/auth` on any `401` (except from the login/register calls, so their errors can be shown inline).
- **`auth.service.js`** maps transport and HTTP errors to friendly messages (timeouts, offline, 400/401/500).
- The Auth page mirrors server rules client-side (valid email, names ≥ 3 characters, password ≥ 6 for registration).

### App shell

- **Sidebar** — branding, navigation (*Home*, *Your Topics*, *Knowledge Base*), a **New Question** button, and the signed-in user with logout.
- **Navbar** — contextual page title and subtitle, a **debounced (500 ms) keyword search** that writes `?q=` to `/dashboard`, and an **AI Search** button (appears after 3+ characters) that writes `?semantic=`. Search state lives in the URL so results are bookmarkable and survive refresh.
- **Footer** and avatar fallbacks (see external services below).

### Reusable pieces

| Piece | Description |
|---|---|
| `RagAnswerBody` | Renders AI answer text as Markdown (headings, lists, blockquotes, links opening in a new tab with `noreferrer noopener`) and fenced code blocks with a language label and **Copy** button. Raw HTML is not rendered. |
| `timeAgo(date)` | Relative timestamps (`5 mins ago`, `2 days ago`, …) |
| `isAuthoredByUser(question, user)` | Safe ownership check (IDs compared as strings) |
| `pageStates.module.css` | Shared loading / empty-state styles |

### Design system

Global tokens live in `src/index.css` (orange primary `#f97316`, slate neutrals, status colors, shadows, Inter typeface). Page and component styles are **CSS Modules** with BEM-style class names. Prefer adding tokens to `index.css` only when the whole app should share them.

### Extending the UI

1. Add a `<Route>` in `App.jsx` (wrap protected pages in `ProtectedRoute`).
2. Add a nav entry in `Sidebar.jsx` (`NAV_ITEMS`).
3. Add a title/subtitle branch in `Layout.jsx` (`getTitle` / `getSubtitle`).
4. Put API calls in `src/services/<feature>/…` using the shared `apiClient`.

### External services contacted by the browser

| Service | Used for |
|---|---|
| Google Fonts | Inter typeface |
| `ui-avatars.com` | Generated avatar when a user has no `avatar` |
| `picsum.photos` | Decorative avatars on the sign-in page |

Self-host these or adjust your Content-Security-Policy accordingly if the app must work offline or under strict privacy rules.

---

## 12. Security

### Implemented controls

- Passwords hashed with **bcrypt** (cost 10); plaintext is never stored or returned.
- **Parameterized SQL only** (`mysql2` prepared statements) — protects against SQL injection.
- JWTs are signed, **expire** (default 1 day) and are verified on every protected request; the server refuses to start without `JWT_SECRET`.
- Login returns the same error for an unknown email and a wrong password.
- Server-side validation of every input with `express-validator`; database-level `CHECK`, `UNIQUE` and foreign-key constraints as a second line of defence.
- Markdown from AI answers is rendered by `react-markdown`, which does not execute raw HTML by default.

### Hardening recommendations

| # | Area | Observation | Recommendation |
|---|---|---|---|
| 1 | Error responses | `errorHandler` returns `err.message` for **every** error, so unexpected 500s can expose internal details (e.g. SQL errors). | Return a generic message for 5xx responses in production and log the detail server-side. |
| 2 | Token storage | The JWT is kept in `localStorage`, readable by any injected script. | Prefer `httpOnly`, `Secure`, `SameSite` cookies, or keep a strict CSP and sanitize all user content. |
| 3 | Brute force | No rate limiting on `/auth/login` or `/auth/register`. | Add `express-rate-limit` (and consider account lock-out/back-off). |
| 4 | Security headers | No `helmet` in the supplied code. | Add `helmet()` to the server entry point. |
| 5 | Password policy | 6-character minimum; no email verification or reset flow. | Raise the minimum, add verification and password reset. |
| 6 | Session lifecycle | No refresh tokens or server-side revocation; logout only clears the client. | Add short-lived access + refresh tokens if you need revocation. |
| 7 | Session restore | `ProtectedRoute` trusts the stored user and does not validate token expiry; an expired token is only discovered on the first API `401`. | Add a `GET /api/auth/me` check on app start once available. |
| 8 | Registration | The "already exists" response lets someone test whether an email is registered. | Acceptable for many apps; use generic responses + email confirmation if enumeration matters. |
| 9 | Email canonicalization | `normalizeEmail()` uses library defaults, which canonicalize some providers (e.g. Gmail dots and `+tags` are removed) **before** storage. | Decide whether this is desired; pass options (`{ gmail_remove_dots: false, … }`) or drop it and rely on lower-casing. |
| 10 | Destructive schema | `schema.sql` drops tables. | Replace with versioned migrations before deployment. |
| 11 | Planned PDF uploads | File uploads are a high-risk surface. | Enforce MIME/size limits, store files outside the web root, scan if possible, and per-user authorization on every document/chunk read. |
| 12 | Planned RAG | Document text and forum posts are untrusted input to an LLM. | Treat retrieved text as data (prompt-injection awareness), restrict retrieval to the requesting user's documents, and never let model output trigger actions. |

---

## 13. Known Gaps & Roadmap

### Gaps in the supplied code

| Item | Detail |
|---|---|
| Missing project files | No `package.json` (backend or frontend), Express entry point, `index.html`/Vite config or `.env.example`. §6 explains how to recreate them. |
| Unused middleware | `authenticateUser` is implemented but no route uses it yet. |
| Placeholder UI | `/questions/ask`, `/my-questions`, `/question/:id` and `/rag-documents` render a bare heading; `Dashboard` is a greeting only. The comments in `Dashboard.jsx` refer to a `questionService` that does not exist yet. |
| Route/schema mismatch | The route is `/question/:id` while the schema provides `question_hash` for URLs. |
| Name length rule | Names must be ≥ 3 characters in both UI and API, which rejects valid short names (e.g. "Li", "Jo"), though the database imposes no such limit. |
| Tests | No automated tests in the archives. |
| Placeholder links | Footer *About / Privacy / Terms / Contact* link to `#`. |

### Suggested roadmap

**Phase 1 — Foundation**
- Add `package.json` scripts, `.env.example`, ESLint/Prettier, and a server entry point with `helmet`, rate limiting and CORS.
- Replace `schema.sql` with migrations; add seed data.
- Add tests (Jest/Vitest + Supertest) starting with the auth module.

**Phase 2 — Core forum**
- Questions API + UI: create (generate `question_hash`), paginated list, detail by hash, "my questions", edit/delete by author.
- Answers API + Markdown editor/preview using the existing renderer.

**Phase 3 — Search**
- Keyword search with `MATCH … AGAINST` on the existing `FULLTEXT` index, wired to `/dashboard?q=`.
- Semantic search: generate embeddings on create/update (status `pending → ready/failed`), cosine similarity in the service layer, wired to `/dashboard?semantic=`.

**Phase 4 — RAG knowledge base**
- PDF upload, text extraction, overlapping chunking with page ranges, chunk embeddings.
- Retrieval + answer generation with per-document citations, rendered through `RagAnswerBody`.

**Phase 5 — Quality & operations**
- Refresh tokens / cookie sessions, email verification and password reset.
- Dockerfiles + Compose (MySQL, API, web), CI pipeline, structured logging.

### Proposed API surface (design proposal — **not implemented**)

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/me` | Validate session / fetch current user |
| GET / POST | `/api/questions` | List (with `?q=` / `?semantic=`) / create |
| GET / PATCH / DELETE | `/api/questions/:hash` | Read / edit / delete (author only for writes) |
| GET | `/api/questions/mine` | Current user's questions |
| GET / POST | `/api/questions/:hash/answers` | List / create replies |
| PATCH / DELETE | `/api/answers/:answerId` | Edit / delete (author only) |
| GET / POST | `/api/documents` | List / upload PDFs |
| GET / DELETE | `/api/documents/:documentId` | Details & status / remove |
| POST | `/api/documents/:documentId/search` | Semantic retrieval within a document |
| POST | `/api/documents/:documentId/ask` | RAG answer with citations |

---

## 14. Troubleshooting

| Symptom | Likely cause & fix |
|---|---|
| `Error: JWT_SECRET environment variable is required` | `.env` is missing the variable, or `dotenv` loaded after the auth modules. Put `import 'dotenv/config'` first in `server.js`. |
| `ER_NO_DB_ERROR` / `Unknown database 'evangadi_forum'` | The database was never created — run the `CREATE DATABASE` command in Step 1 and set `DB_NAME`. |
| `ER_ACCESS_DENIED_ERROR` | Wrong `DB_USER` / `DB_PASS`. |
| `Table 'evangadi_forum.users' doesn't exist` | `schema.sql` has not been imported. |
| `SQL parameters are required` | `safeExecute()` was called without a params array — pass `[]` for parameter-less queries. |
| Browser shows a CORS error | The API must send CORS headers for the Vite origin (`http://localhost:5173`). Check `CORS_ORIGIN` / the `cors()` middleware. |
| "Unable to connect to server" on the Auth page | API not running, or `VITE_API_BASE_URL` does not match its port (default expected: `3777`). Restart Vite after changing `.env`. |
| `Cannot POST /api/auth/login` (404) | `mainRouter` is not mounted at `/api` in the entry point. |
| Email addresses with dots/`+tags` behave unexpectedly | `normalizeEmail()` canonicalization — see Security item 9. |
| Redirected to `/auth` unexpectedly | The token expired or an API call returned `401`; sign in again. |
| `CHECK` constraints are ignored | MySQL older than 8.0.16 — upgrade. |
| `Failed to resolve import "react-markdown"` (or axios, framer-motion…) | Dependency not installed — run the `npm install` command in §6 Step 3. |

---

## 15. License

No license file or license field was included in the supplied files, and the footer describes the project as *"For educational use"*. Add an explicit `LICENSE` (for example MIT for open sharing, or a proprietary notice) before distributing the code.
