# Contexio

A second brain for recall. Save links and notes as you come across them, and months later find them again from a vague memory of what they were about.

**Live:** [contexio.vercel.app](https://contexio.vercel.app)

Contexio points you back at your own saved items and tells you why each one matched. It does not answer questions from their contents.

## Features

- **Save anything:** YouTube videos, X posts, GitHub links, any web page, or a plain text note, each with an optional personal note.
- **Background enrichment:** a worker reads the page, asks Gemini for a short summary and 6 to 10 search topics, splits the text into chunks and embeds them. The card shows "Processing…" and the list polls until it is done.
- **Two ways to search:**
  - **Plain search** in the dashboard: keyword search over title, note and topics. Free, unlimited, instant, with "did you mean" suggestions when nothing matches literally.
  - **Ask AI** page: describe what you remember in your own words. Hybrid vector and keyword search finds the closest items and the answer streams in, one line per item on why it matched.
- **Honest match counts:** AI search shows how many items cleared the relevance bar ("Found 12 matches, showing the 5 closest") and lets you expand the rest without a second AI call.
- **Works when a page can't be read:** LinkedIn, X and sites that block servers still save. The item falls back to what the URL and your note say, and the card says the page could not be read.
- **Edit, delete and retry:** editing an item re-processes it; deleting it removes its chunks too; a failed item can be retried once from its card.
- **Limits that protect a shared free tier:** a daily AI search quota per user (refunded when a search finds nothing or fails), hourly limits on saves and plain searches, and a cap on items per user.
- **Safe page fetching:** every URL and every redirect hop is checked so a saved link can't reach private or cloud metadata addresses.

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, TanStack Query, React Router, Framer Motion, Lucide |
| Backend | Node.js, Express 5, TypeScript (ESM), Zod, Helmet, express-rate-limit, JWT, bcrypt |
| Data | MongoDB Atlas with Atlas Search and Vector Search (`$rankFusion`, MongoDB 8.0+), Mongoose |
| Queue | BullMQ on Redis (ioredis) |
| AI | Google Gemini via `@google/genai`: a generation model for summaries and answers, `gemini-embedding-001` for 768-dimension embeddings |
| Extraction | Axios, Mozilla Readability, jsdom, Cheerio, YouTube Data API, X oEmbed |

## Architecture

```mermaid
flowchart LR
  UI[React app] -- REST --> API[Express API]
  UI -- SSE stream --> API
  API --> DB[(MongoDB Atlas<br/>users, contents, chunks)]
  API -- enqueue --> Q[(Redis / BullMQ)]
  Q --> W[Worker]
  W -- fetch page --> Web[(Web, YouTube API, X oEmbed)]
  W -- summary + topics, embeddings --> G[Gemini]
  W --> DB
  API -- query embedding, streamed answer --> G
```

Two Node processes share one codebase:

- **`index.ts`** is the API: auth, CRUD and both search paths.
- **`worker.ts`** is the background processor. It fetches the page, asks Gemini for a summary and topics, splits the text into chunks, embeds each one and writes them back.

Saving returns at once and the worker catches up. An item is searchable by keyword the moment it is saved, and by AI once the worker finishes with it.

With `RUN_WORKER_IN_API=true` the worker runs inside the API process, which is what free single-process hosting allows. Set it to `false` and run `npm run start:worker` to scale the two separately.

### What the worker does with one item

1. Reads the source: the YouTube Data API for videos (title, channel, description), X oEmbed for posts, a LinkedIn-specific reader, and Readability for everything else, falling back to meta tags.
2. Sends title, link, your note and the extracted text to Gemini, which returns a summary and topics as JSON. This step never fails a save.
3. Builds chunk 0 from your title, note, summary and topics, so even a bare note or an unreadable page gets one vector. The page text adds more chunks (1200 characters with 200 overlap, at most 20 per item).
4. Embeds the chunks, replaces the item's old chunks, and marks it ready.

Jobs retry with exponential backoff. A 401 or 403 is treated as final and saves at once as partial. After the last attempt the item is marked failed with one plain sentence for the card.

## How search works

There are two paths, and they are for different things.

**Plain search** is keyword search: free, unlimited, instant. It runs an Atlas text index over the item's **title, description and topics** with a clause ladder: a title phrase beats a title word beats your own note beats an AI-generated topic. Nothing is score-filtered; if Atlas matched it, you see it. When literal matching finds fewer than `FUZZY_FALLBACK_MIN` items, a fuzzy pass runs and comes back in a separate `suggestions` list, labelled as guesses rather than mixed into the results.

**AI search** is for when you cannot remember the words. It embeds your description and runs a hybrid `$rankFusion` query over chunks, 70% vector and 30% keyword, because vectors are weak on proper nouns and people search their saved items by name constantly. It returns one page: the closest few items, each with a line on why it matched, plus an exact count of how many others cleared the relevance floor. That full list arrives with the answer, so expanding it costs no second model call. The model cites items by id, and any citation that wasn't in the retrieved set is dropped.

**Article bodies are reachable only through AI search.** The text index covers title, description and topics, not scraped page content. Indexing full bodies on M0 is not affordable, and a keyword hit deep inside a 30,000-character article is usually noise. To find a phrase from the middle of an article, use AI search.

## API

All routes are under `/api/v1`. Everything except sign-up and sign-in needs an `Authorization: Bearer <token>` header (tokens last 7 days).

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/auth/signup` | Create an account and return a token |
| POST | `/auth/signin` | Sign in and return a token |
| GET | `/auth/me` | Current user's name |
| GET | `/content` | All of your items, newest first |
| POST | `/content` | Save an item and queue it for processing |
| PUT | `/content/:contentId` | Edit an item and re-process it |
| DELETE | `/content/:contentId` | Delete an item and its chunks |
| POST | `/content/:contentId/retry` | Re-queue a failed item |
| GET | `/search?query=` | Plain search |
| GET | `/search/quota` | AI searches used today and the daily limit |
| POST | `/search/chat` | AI search, streamed as server-sent events (`token`, `done`, `error`) |

`GET /health` reports the API status and the job queue counts.

Sign-up and sign-in allow 10 attempts per 15 minutes. Passwords need 8+ characters with upper case, lower case, a number and a symbol.

## Data model

- **users:** email, hashed password, username, and the day's AI usage count.
- **contents:** one row per saved item: title, note (`description`), link, type (`youtube`, `twitter`, `github`, `text`, `others`), extracted text, AI summary, topics, `status` (`pending`, `processing`, `ready`, `failed`), `partial`, failure reason and manual retry count.
- **chunks:** the embedded text of each item, with its vector, `userId` and `contentId`.

Every query on `contents` and `chunks` is scoped by `userId`, and embeddings are never sent to the client.

## Project structure

```
backend/
  atlas-indexes/        JSON definitions for the three Atlas Search indexes
  src/
    index.ts            API entry point (can start the worker too)
    worker.ts           Worker entry point
    app.ts              Express app, CORS, Helmet, routes, health check
    config/             env validation (Zod), MongoDB, Redis
    routes/             auth, content, search
    controllers/        request validation and responses
    services/           search, AI, scraper, worker job, quota
    models/             User, Content, Chunk
    queues/             BullMQ queue and enqueue helper
    prompts/            Gemini system prompts
    lib/                chunking, URL safety guard, social URL parsing
    scripts/            preflight, reprocess, retry-failed, reset-db
frontend/
  src/
    pages/              Landing, Signin, Signup, Dashboard, Search (Ask AI)
    components/         layout (sidebar, top bar) and UI (cards, modals)
    hooks/              content list with polling, debounced plain search
    lib/                API client (axios + SSE reader), auth helpers
    router/             routes and the protected-route guard
    store/              content context
    types/              shared response types
```

## Setup

### Prerequisites

- Node 20 or newer
- A MongoDB Atlas cluster on 8.0 or newer. `$rankFusion` does not exist before 8.0. The free M0 tier works.
- A Redis instance
- A Gemini API key from Google AI Studio
- A Google Cloud API key with the YouTube Data API enabled

### Atlas search indexes

Three indexes, defined in `backend/atlas-indexes/`:

| Index                | Collection | Purpose                                      |
| -------------------- | ---------- | -------------------------------------------- |
| `content_text_index` | `contents` | Plain search over title, description, topics |
| `chunk_text_index`   | `chunks`   | The keyword half of AI search                |
| `chunk_vector_index` | `chunks`   | The vector half of AI search                 |

Create all three in the Atlas UI by pasting in the matching JSON file. Several details cannot be read back from the UI afterwards (whether a vector filter path was saved, whether a multi-analyzer or the autocomplete mapping took), so verify them with `npm run preflight`, which reads the live definitions and repairs any that have drifted from the files.

### Environment

Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`, then fill them in. Every backend variable is validated at startup and the process exits if one is missing or malformed.

**Frontend**

| Variable | What it does |
| --- | --- |
| `VITE_API_URL` | Base URL of the API, including `/api/v1` |

**Backend**

| Variable                                                         | What it does                                                              |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `PORT`                                                           | API port                                                                  |
| `DATABASE_URL`                                                   | Atlas connection string, including the database name                      |
| `JWT_SECRET`                                                     | Signs session tokens. Generate a real one; do not ship the placeholder    |
| `ALLOWED_ORIGINS`                                                | Comma-separated CORS allow-list. Empty rejects every cross-origin request |
| `REDIS_URL`                                                      | BullMQ connection                                                         |
| `GEMINI_API_KEY`                                                 | AI Studio key                                                             |
| `GEMINI_MODEL_PRIMARY` / `GEMINI_MODEL_FALLBACK`                 | The fallback is tried only for errors a different model could survive     |
| `GEMINI_EMBEDDING_MODEL`                                         | Embedding model                                                           |
| `GEMINI_EMBEDDING_DIMENSIONS`                                    | Must match `numDimensions` in `chunk_vector_index`                        |
| `GEMINI_TIMEOUT_MS`                                              | Per-call timeout                                                          |
| `WORKER_CONCURRENCY`                                             | Jobs processed in parallel                                                |
| `WORKER_MAX_ATTEMPTS` / `WORKER_BACKOFF_MS`                      | Retry policy for a failed job                                             |
| `WORKER_RATE_LIMIT_MAX` / `WORKER_RATE_LIMIT_DURATION_MS`        | Job throughput ceiling, sized to the Gemini free tier                     |
| `RUN_WORKER_IN_API`                                              | Run the worker inside the API process                                     |
| `AI_CHAT_DAILY_LIMIT`                                            | AI searches per user per day                                              |
| `MAX_ITEMS_PER_USER`                                             | Hard cap on saved items                                                   |
| `CONTENT_WRITE_RATE_MAX`                                         | Content writes per user per hour                                          |
| `PLAIN_SEARCH_RATE_MAX`                                          | Plain searches per user per hour                                          |
| `YOUTUBE_API_KEY`                                                | Fetches video title, channel and description                              |
| `SCRAPER_TIMEOUT_MS` / `SCRAPER_MAX_BYTES` / `SCRAPER_MAX_CHARS` | Bounds on fetching and storing a page                                     |
| `CHUNK_SIZE` / `CHUNK_OVERLAP`                                   | Chunk length, and the overlap carried between them                        |
| `MAX_CHUNKS_PER_ITEM`                                            | Ceiling per item, including chunk 0                                       |
| `MAX_QUERY_CHARS`                                                | Queries are truncated to this                                             |
| `BROWSE_SEARCH_LIMIT`                                            | Plain search result ceiling, and the only cap — there is no score floor   |
| `FUZZY_FALLBACK_MIN`                                             | Below this many literal matches, the fuzzy pass also runs                 |
| `VECTOR_NUM_CANDIDATES`                                          | ANN scan depth for the display query                                      |
| `VECTOR_SEARCH_LIMIT`                                            | Chunks returned per pipeline in the display query                         |
| `RAG_TOP_K`                                                      | Items the model explains, with a reason each                              |
| `RELEVANCE_MIN_SCORE`                                            | Floor an item must clear to be returned or counted                        |
| `RELEVANCE_COUNT_LIMIT`                                          | Scan ceiling for the exhaustive count query                               |
| `ALL_MATCHES_LIMIT`                                              | Ceiling on the inline match list                                          |

`RELEVANCE_MIN_SCORE` is `0.80`. Atlas reports cosine similarity as
`(1 + cos) / 2`, and the embedding model compresses a personal library into a
narrow band, so the number is not intuitive: across a mixed 56-item corpus,
relevant items scored 0.81–0.88 while a deliberately unrelated query topped out at
0.785. Every AI search logs its top score, so the value can be revisited against
real libraries rather than one sample.

### Running

```bash
cd backend
npm install
npm run preflight
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

The API runs on `http://localhost:3000` and the app on `http://localhost:5173`. Keep `http://localhost:5173` in `ALLOWED_ORIGINS`.

`preflight` checks the Atlas version, Redis, and all three index definitions before anything else runs. Start there when something behaves strangely.

## Scripts

**backend**

| Script                               | Purpose                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------- |
| `npm run dev`                        | API with reload; includes the worker unless `RUN_WORKER_IN_API=false`     |
| `npm run dev:worker`                 | Worker alone, with reload                                                 |
| `npm run build`                      | Type-check and compile to `dist/`                                         |
| `npm start` / `npm run start:worker` | Run the compiled API or worker                                            |
| `npm run preflight`                  | Verify cluster, Redis and index definitions; repair drifted indexes       |
| `npm run reprocess`                  | Re-queue every item. Use after a prompt or chunking change                |
| `npm run retry-failed`               | Re-queue every item the worker gave up on                                 |
| `npm run reset-db`                   | Shows what would be deleted; add `-- --confirm` to empty the database and queue. Indexes are untouched |

**frontend**

| Script            | Purpose                         |
| ----------------- | ------------------------------- |
| `npm run dev`     | Vite dev server                 |
| `npm run build`   | Type-check and build to `dist/` |
| `npm run lint`    | ESLint                          |
| `npm run preview` | Serve the built app locally     |

## Deployment

- **Frontend:** a static Vite build. `frontend/vercel.json` rewrites every path to `index.html` so client-side routes work on Vercel. Set `VITE_API_URL` to the deployed API.
- **Backend:** `npm run build`, then `npm start`. With `RUN_WORKER_IN_API=true` one always-on process runs both the API and the worker. Add the frontend's URL to `ALLOWED_ORIGINS`. The app trusts one proxy hop, so rate limits see the real client IP behind a host's load balancer.

## Development notes

Conventions worth knowing before adding code:

- ESM: every relative import ends in `.js`, including from `.ts` files.
- Controllers validate with a Zod schema, call a service, and respond. They stay thin; services never touch `req` or `res`.
- Every external call has a timeout and a defined failure path. Extraction is best-effort and never fails a save.
- Every query against `contents` or `chunks` is scoped by `userId`.
- The `embedding` field is never returned to the client.
- Every tunable lives in `.env` and is validated in `config/env.ts`.
- The frontend makes all HTTP calls through `lib/api.ts`, with response shapes typed in `types/index.ts`.

`npm run build` must pass in both apps, and `npm run lint` in the frontend. There is no automated test suite yet.

## Known constraints

**Atlas M0 allows three search indexes.** All three are in use. Anything new has to replace one of them.

**The Gemini free tier is shared across every user of a deployment.** One save costs a generate call and an embed call, so the worker is rate-limited and each user is capped at `MAX_ITEMS_PER_USER` items. Without the cap, one bulk import would spend the day's quota for everybody.

**LinkedIn and X block server-side reads** from datacenter address ranges as policy, and plenty of ordinary sites return 403 to anything that is not a browser. Those items still save: extraction falls back to whatever the URL and your own note provide, the item is marked partial, and the card says the page could not be read. Pasting the text into the note field is what makes such an item findable.

**AI search is one page.** There is no pagination and no follow-up call. Browsing is plain search's job, and it does that for free.

**The AI quota resets at midnight UTC.**

## Author

Built by **Aditya Jolly**. [GitHub](https://github.com/AdityaJollyy)
