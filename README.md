# Only Creators

AI-powered YouTube analytics, comment sentiment analysis, audience and channel intelligence, competitor research, live trend discovery, and script generation built with a React 19 frontend, Express 5 backend, MongoDB, FastAPI microservices, and the DeepSeek API.

## Core features

- **Channel Analytics & Audience**: Tracks views, watch time, subscriber deltas, engagement breakdowns, top videos, country geography, and age/gender demographics via YouTube Data v3 and YouTube Analytics APIs (with synthetic demo data when YouTube is not connected).
- **Video Deep-Dive & Comment Sentiment**: Classifies viewer comments (`POSITIVE`, `NEUTRAL`, `NEGATIVE`) through DeepSeek, summarizes sentiment distributions, fetches video transcripts, and maps timestamped comments onto video chapters.
- **Channel Intelligence & Niche Competitors**: Detects channel niche, target audience, content pillars, and strengths/weaknesses, and samples up to five niche competitor channels (cached 24 hours in MongoDB) to generate Overlap, Demand, and Trend recommendations.
- **Background Competitor Research**: Researches recommended video ideas asynchronously using a MongoDB-backed worker, YouTube discovery, web/Reddit search (SearXNG or Brave), and an internal page collector to produce source-linked gap reports.
- **Live Trends**: Mines rising YouTube search topics aligned with the channel's niche pillars and scores opportunity velocity.
- **AI Script Studio**: Multi-turn script writing workspace (`Auto`, `Ask only`, `Edit script`) grounded in the creator's saved channel intelligence, competitor research, and live factual web/image research with inline figures and cited sources.

## Repository layout

| Directory | Stack / Port | Role |
| :--- | :--- | :--- |
| [frontend/](frontend/) | React 19, Vite 7, Tailwind CSS 4, Recharts, Framer Motion (`5173`) | Single-page creator dashboard, Insights, Trends, Audience, Settings, and Script Studio UI. |
| [backend/](backend/) | Node.js ESM, Express 5, Mongoose 9 (`5000`) | REST API gateway, dual-layer JWT & Google/YouTube OAuth, DeepSeek orchestration, and the background research worker ([workers/ideaResearchWorker.js](backend/workers/ideaResearchWorker.js)). |
| [sentiment_service/](sentiment_service/) | Python, FastAPI, `youtube-transcript-api` (`8000`) | YouTube transcript microservice (`/transcript`, `/health`). Directory name is retained from earlier versions; sentiment now runs in `backend/`. |
| [research_service/](research_service/) | Python, FastAPI, `aiohttp`, `trafilatura`, Playwright (`8001`) | Token-authenticated deterministic web page and image collector adapted from IntelRadar; loads no local AI models. |
| [searxng/](searxng/) | SearXNG (`8080`) | Web, Reddit, and image search configuration (local Python launcher or Docker Compose). |
| [IntelRadar-master/](IntelRadar-master/) | Next.js, FastAPI, Tauri | Unmodified upstream reference repository kept for attribution; not launched by Only Creators. |

## Sentiment analysis

YouTube comments are classified through DeepSeek directly from [backend/services/sentimentService.js](backend/services/sentimentService.js). Sentiment no longer uses RoBERTa, DistilBERT, PyTorch, Hugging Face, or rule-based/lexicon fallbacks. The local model dependencies are commented out in [sentiment_service/requirements.txt](sentiment_service/requirements.txt), and the former `/analyze` and `/analyze-batch` endpoints in `sentiment_service/` have been removed.

Results retain `POSITIVE`, `NEUTRAL`, and `NEGATIVE` labels and summary percentages. The backend validates results by request-local ID, batches up to 25 comments per API call (up to 4 concurrent calls), and deduplicates and caches identical requests for five minutes. Missing credentials or upstream failures return HTTP `503` (`SENTIMENT_UNAVAILABLE`) instead of inventing neutral labels, confidence scores, or fallback data.

## Prerequisites & environment setup

Use **Node.js 22.12+**, **Python 3.10+**, and a running **MongoDB** instance.

Environment templates:

- [backend/.env.example](backend/.env.example): server port, MongoDB URI, JWT secret, Google OAuth & YouTube API credentials, DeepSeek API config, internal service URLs/tokens, and research limits (shared by the Express API and research worker).
- [frontend/.env.example](frontend/.env.example): optional public `VITE_API_URL` when the backend is on a separate origin (leave blank locally to use Vite's `/api` proxy to `localhost:5000`).
- [research_service/.env.example](research_service/.env.example): shared `RESEARCH_SERVICE_TOKEN` when running the collector standalone.
- [searxng/.env.example](searxng/.env.example): `SEARXNG_SECRET` when running SearXNG with Docker Compose.

Copy each needed template to `.env` in the same directory and fill in your values. Keep `RESEARCH_SERVICE_TOKEN` identical across `backend/.env` and `research_service/.env` (when using standalone collector startup). The transcript service in `sentiment_service/` needs no credentials or `.env` file (`PORT` defaults to `8000`).

### Required backend credentials

- `MONGODB_URI`, `JWT_SECRET`, `DEEPSEEK_API_KEY`, and `YOUTUBE_API_KEY` (plus `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REDIRECT_URI` for Google/YouTube OAuth).
- `DEEPSEEK_MODEL` is optional and defaults to `deepseek-flash` across sentiment, channel intelligence, competitor research, and Script Studio (`DEEPSEEK_API_URL` defaults to `https://api.deepseek.com/chat/completions`).
- Credentials remain on the backend; DeepSeek API requests incur usage charges.

## Quick start

### 1. First-time dependency installation

Install dependencies for the backend, frontend, transcript service, and local research services:

```bash
# Backend + local SearXNG / page collector virtual environments
cd backend
npm install
cp .env.example .env
# Populate backend/.env before continuing
npm run research:setup

# Python transcript service
cd ../sentiment_service
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

### 2. Start all backend services (Linux desktop launcher)

From the repository root, launch all five backend services in separate terminal windows (Konsole, GNOME Terminal, or xterm):

```bash
./start-backend.sh
```

The equivalent command from `backend/` is `npm run start:all`. Use `./start-backend.sh --dry-run` to inspect the terminal commands without launching.

This opens five titled windows:
1. **OnlyCreators · API** (`backend/index.js` on port `5000`)
2. **OnlyCreators · Research worker** (`backend/workers/ideaResearchWorker.js`)
3. **OnlyCreators · SearXNG** (port `8080`)
4. **OnlyCreators · Page collector** (`research_service` on port `8001`)
5. **OnlyCreators · Transcripts** (`sentiment_service/start.sh` on port `8000`)

`Ctrl+C` stops a window's service, then `Enter` closes the window (closing a window also terminates its process group). The launcher uses PID locks in `backend/.runtime/` and leaves existing listeners alone if their configured ports are already occupied.

### 3. Start the React frontend

In another terminal:

```bash
cd frontend
npm run dev
```

Vite runs on `http://localhost:5173`.

### Running services individually (manual mode)

If you prefer to start services one by one (or on non-desktop environments):

```bash
# Terminal 1: Express API (port 5000)
cd backend && npm start

# Terminal 2: Competitor research worker
cd backend && npm run research:worker

# Terminal 3: Local SearXNG + Python page collector (ports 8080 & 8001)
cd backend && npm run research:services
# Verify search, image search, and page extraction from another terminal:
cd backend && npm run research:check

# Terminal 4: Python transcript microservice (port 8000)
cd sentiment_service && ./start.sh   # or: source venv/bin/activate && python main.py

# Terminal 5: React frontend (port 5173)
cd frontend && npm run dev
```

See [sentiment_service/README.md](sentiment_service/README.md), [research_service/README.md](research_service/README.md), and [searxng/README.md](searxng/README.md) (including the Docker Compose alternative for SearXNG and standalone collector instructions).

## Competitor research & channel strategy

Configure web search and collector settings in `backend/.env`:

- `SEARXNG_URL=http://127.0.0.1:8080` enables SearXNG web, Reddit, and image discovery.
- `WEB_SEARCH_PROVIDER=auto` prefers configured SearXNG and falls back to Brave when `BRAVE_SEARCH_API_KEY` is set. Modes `searxng`, `brave`, and `none` are also supported. Without a configured provider, reports cover YouTube only.
- `RESEARCH_SERVICE_URL` defaults to `http://127.0.0.1:8001`.
- `RESEARCH_SERVICE_TOKEN` must match the collector's token for web-page and image collection.

### How competitor research works

- **Idea research**: Saved recommendations can be researched against competing YouTube videos and general web content. Insights shows live job progress and a sourced report covering public metrics, observed topics, viewer questions, supported gap hypotheses, and a suggested angle. Script Studio uses the saved report on generation and follow-up edits, offering **Update with research** when findings arrive after a draft.
- **Metadata & evidence scope**: Competitor research does not fetch transcripts. It examines titles, descriptions, publication dates, durations, public views/likes/comment counts, and up to 20 top comments per selected video. Disabled comments and failed web requests produce explicit limitations. Opportunities require audience-question evidence and a metadata comparison across at least two channels; they are hypotheses, not proof that full videos omit a topic. Only DeepSeek performs AI inference.
- **Channel strategy & niche competitors**: Discovers up to five niche competitor channels, examining up to six recent uploads per channel and ten top comments on each channel's two most viewed sampled uploads. Selection excludes the creator, checks topical and language matches, and uses public subscriber scale when known. Snapshots are stored per owner and channel in MongoDB and reused for 24 hours by default (`RESEARCH_FRESH_HOURS`). Demo channels do not generate live competitor samples. In **Insights → Niche competitor channels**, use **Find niche competitors** or **Refresh competitors** (`POST /api/youtube/channel-competitors/refresh` with `{ "intelligenceId": "..." }`).
- **Web & Reddit discovery**: Web research includes a targeted Reddit query and reserves a page slot for an available thread. Only successfully collected page text supports report claims; search snippets do not establish comment contents. Cited community observations appear separately as anecdotal audience signals.
- **Candidate ranking & defaults**: Idea research starts from saved channels' recent uploads plus one topical search, examining up to 48 unique candidates before selecting five (ranking by title relevance, format, total views, and average views per day, capped at two videos per channel). Initial research reuses sampled top comments from the channel baseline; refreshing fetches new comments. Web collection tries up to six ranked candidates for three successful pages. Defaults: automatically research the first three unique recommendations after a live channel analysis is saved (`RESEARCH_AUTO_COUNT=3`, set `0` for manual-only), up to 20 jobs per user per UTC day (`RESEARCH_DAILY_LIMIT=20`), and 24-hour freshness.
- **Persistence & endpoints**: Jobs persist in MongoDB (`IdeaResearch`) and survive worker restarts via lease expiration. Exposed authenticated endpoints: `POST /api/idea-research`, `GET /api/idea-research`, `GET /api/idea-research/:id`, and `POST /api/idea-research/:id/refresh`.

## Script Studio web references and images

- **Channel context**: Script Studio and the idea script modal automatically supply the signed-in creator's saved channel analysis (niche, audience and voice, content pillars, strengths/weaknesses, growth advice, recommendations, sampled video performance/questions, saved trends, and a competitor overview). Linked ideas use their linked analysis; blank sessions use the user's latest completed analysis. Demo analysis is never presented as the creator's channel data. Analysis older than 24 hours is labeled for refresh.
- **Live web & image search**: Uses the configured web search providers directly during generation and follow-up requests without waiting for a competitor research job. DeepSeek plans up to two factual-source queries and one SearXNG image query. Pure wording or pacing edits can skip searches; **Find sources** and **Find images** search explicitly without modifying the draft.
- **Source & image filtering**: Source discovery ranks original research, institutional material, official documentation, and established publications ahead of commentary, trying up to six candidates for three sources from different domains (up to 6,000 characters retained per source). Image search inspects up to 60 candidates, filtering out known small raster images (under `800x450`), stock marketplaces, and unrelated logos. DeepSeek can embed up to four saved images inline under script headings with captions and source links; failed remote previews fall back through thumbnail URLs and the authenticated collector image proxy (`POST /api/youtube/script-studio/image`).
- **Workspace & persistence**: Provides **Draft**, **Sources**, **Images**, and **Activity** tabs. References persist in local script history and server-side in MongoDB (`ScriptWebResearch`) with a 30-day expiry (up to 12 sources and 8 image candidates per session). Web collection has a 45-second budget before drafting (2-minute client timeout). Unsupported claims are instructed to carry `[CHECK SOURCE]` markers.
- **Chat modes**: **Auto** classifies messages as questions, edits, or new scripts (answering questions in chat while leaving the draft untouched). **Ask only** and **Edit script** override automatic classification.

## Research logs and troubleshooting

The backend and research worker emit `[research]` JSON log events containing request/job IDs, stage names, elapsed times, providers, queries, result counts, collection outcomes, HTTP status codes, and network error codes (credentials, headers, scripts, and full page bodies are redacted). Set `RESEARCH_LOGGING=0` to disable Node research logs.

- Competitor job events appear in the **worker terminal**; interactive script events appear in the **Express backend terminal**.
- Common errors:
  - `ECONNREFUSED`: SearXNG or the Python collector is not reachable on its configured URL/port.
  - Search HTTP `403`: verify SearXNG JSON output is enabled in [searxng/settings.yml](searxng/settings.yml).
  - Collector HTTP `401`: ensure `RESEARCH_SERVICE_TOKEN` matches between `backend/.env` and the collector process.
  - Empty image results: check enabled image engines in SearXNG.
- Retries and timeouts: An empty SearXNG query gets one broader retry. Transient network errors, HTTP `429`, and `5xx` errors get one bounded retry before fallback/rescheduling. Each Node process caps active search requests at two. Query planning budgets are 8s in Script Studio and 12s in competitor discovery.

## Validation & testing

Run the automated test suites:

```bash
# Backend unit tests (mocked providers; no paid API calls)
cd backend
npm test

# Backend tests including MongoDB integration tests
TEST_MONGODB_URI=mongodb://127.0.0.1:27017 npm test

# Python research collector unit tests (offline)
cd ../research_service
python -m unittest -v test_collectors

# Frontend lint & production build
cd ../frontend
npm run lint
npm run build
```

For the mocked browser smoke test ([frontend/tests/research_smoke.py](frontend/tests/research_smoke.py)), start Vite on port `5174` (`npm run dev -- --port 5174`) and run from the repository root with Playwright installed:

```bash
CHROME_BINARY=/path/to/chrome python frontend/tests/research_smoke.py
```

Omit `CHROME_BINARY` to use Playwright's bundled Chromium. The smoke test blocks external network requests and mocks all application API responses.

## Further documentation

- [COMPETITOR_RESEARCH_PLAN.md](COMPETITOR_RESEARCH_PLAN.md): Design specification for the competitor research pipeline.
- [sentiment_service/README.md](sentiment_service/README.md): Python YouTube transcript microservice details and demo export notes.
- [research_service/README.md](research_service/README.md): Page and image collector setup, security boundaries, and IntelRadar attribution.
- [searxng/README.md](searxng/README.md): Local and Docker SearXNG setup and search behavior.
- [ARCHITECTURE.md](ARCHITECTURE.md): Earlier system architecture specification with an October 2026 DeepSeek migration note at the top (its local-model sentiment sections and legacy demo-channel references are historical).
