# Navbharat — CityShield AI

**Your City. Your Safety. Your Intelligence.**

An AI-powered civic intelligence and urban safety platform built for Indian cities. Citizens report civic problems (waterlogging, potholes, garbage, broken street lights, stray animals, public toilet issues) with a photo, and the platform classifies the issue, estimates severity, detects duplicate reports of the same problem, plots everything on a live GIS map with hazard scores, and suggests safer routes around flooded or damaged stretches. Municipal officers get a separate command centre with ward-wise metrics, SLA tracking and mandatory photo proof to close a report.

Built as a college/tech-fest project under the **Navbharat** umbrella.

---

## What it does

| Capability | Where it lives |
| :--- | :--- |
| Anonymous citizen identity (auto-generated pseudonym, EXIF stripped, coordinates fuzzed ±65 m on public layers) | `backend/controllers/authController.js` |
| File a report with up to 5 photos | `POST /api/reports` |
| Live hazard map with colour-coded markers, clustering, GeoJSON flood polygons | `frontend/src/components/MapComponent.tsx` |
| Hazard-aware safe route planner (penalises paths passing within 120 m of waterlogging/craters) | `POST /api/routing/safe-route` |
| AI: issue classification, hazard detection, duplicate matching, severity / water-depth estimation, area risk scoring | `ai-service/` (Python FastAPI, port 8000) |
| Government command centre: dashboard, wards, departments, reports, audit logs, analytics | `frontend/src/pages/government/` |
| Community feed with voting and comments | `POST /api/community/posts` |
| Weather + hazard context | `GET /api/weather/current` |

---

## Tech stack

- **Frontend** — React 18, TypeScript, Vite, Tailwind CSS, MapLibre GL JS, React Router 6, Socket.IO client
- **Backend** — Node.js, Express, Socket.IO, JWT auth, Multer uploads, Helmet, rate limiting
- **Database** — MongoDB + Mongoose with 2dsphere geospatial indexes. No MongoDB installed? It falls back to an in-memory `mongodb-memory-server` automatically.
- **AI microservice** — Python 3.9+, FastAPI, Uvicorn, Pillow, NumPy
- **Maps / routing** — MapLibre GL, Carto Positron tiles, OpenStreetMap, OSRM

---

## Prerequisites

- **Node.js 18 or newer** (tested on 20) — check with `node -v`
- **npm** (comes with Node)
- **Python 3.9 or newer** — check with `python3 --version`
- MongoDB is **optional** (the in-memory fallback works out of the box)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/kakashi-hatake070/Navbharat.git
cd Navbharat/cityshield-ai

# 2. Install all Node dependencies (root + backend + frontend)
npm run install:all

# 3. Set up the Python AI microservice
cd ai-service
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cd ..

# 4. Create your environment file
cp .env.example .env
```

The default `.env` values work for local development as-is. See [Environment variables](#environment-variables) before deploying.

---

## Running the project

You need **three terminals**, all started from the `cityshield-ai` folder.

```bash
# Terminal 1 — AI microservice  →  http://localhost:8000
npm run dev:ai

# Terminal 2 — Backend API      →  http://localhost:5001
npm run dev:backend

# Terminal 3 — Frontend         →  http://localhost:5173
npm run dev:frontend
```

Then open **http://localhost:5173** in your browser.

Health checks: `http://localhost:5001/api/health` and `http://localhost:8000/`

### Optional: load demo data

```bash
cd backend && npm run seed && cd ..
```

### Production build of the frontend

```bash
cd frontend
npm run build      # outputs to frontend/dist
npm run preview    # serve the build locally
```

---

## Environment variables

Copy `.env.example` to `.env` and fill in what you need. Nothing here is required for local demo runs except the defaults.

| Variable | Purpose |
| :--- | :--- |
| `VITE_API_URL` | Backend base URL (default `http://localhost:5000/api`) |
| `VITE_AI_SERVICE_URL` | Python service URL (default `http://localhost:8000`) |
| `VITE_SOCKET_URL` | Socket.IO server URL |
| `VITE_MAPLIBRE_STYLE` | Map tile style (Carto Positron) |
| `VITE_OSRM_URL` | Routing engine |
| `PORT` | Backend port (default `5001`) |
| `MONGODB_URI` | Your MongoDB connection string, or leave blank for the in-memory fallback |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | **Change these before any public deployment** |
| `CORS_ORIGIN` | Allowed frontend origin (default `http://localhost:5173`) |
| `CLOUDINARY_*` | Optional media storage |
| `OPENWEATHER_API_KEY` | Optional weather fallback |

> **Note on ports:** the example file lists `VITE_API_URL` on port 5000, but the backend actually listens on **5001** by default. If you see connection-refused errors in the browser, set `VITE_API_URL=http://localhost:5001/api` in your `.env` and restart the frontend.

---

## API overview

Base URL: `http://localhost:5001/api`

| Method | Endpoint | What it does |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Create a citizen account |
| `POST` | `/auth/login` | Citizen login |
| `GET` | `/auth/me` | Current user |
| `POST` | `/reports` | File an issue (multipart, up to 5 photos) |
| `GET` | `/reports` | List reports |
| `GET` | `/reports/:trackingId` | Track a report by its ID |
| `POST` | `/reports/:trackingId/upvote` | Upvote an existing report |
| `POST` | `/reports/:trackingId/verify` | Community verify |
| `POST` | `/routing/safe-route` | Hazard-aware route |
| `GET` | `/explore/area` | Area intelligence summary |
| `GET` | `/weather/current` | Weather + active hazards |
| `GET` | `/community/posts` | Community feed |
| `POST` | `/government/login` | Officer login |
| `GET` | `/government/dashboard/stats` | Officer dashboard |
| `PATCH` | `/government/reports/:trackingId/status` | Update report status |
| `GET` | `/government/wards` | Ward list |
| `GET` | `/government/departments` | Department list |
| `GET` | `/government/audit-logs` | Audit trail |

AI service, base URL `http://localhost:8000`:
`POST /ai/classify-issue`, `/ai/detect-hazards`, `/ai/detect-duplicates`, `/ai/estimate-severity`, `/ai/calculate-risk`

Full detail in [`docs/api_documentation.md`](docs/api_documentation.md).

---

## Project structure

```
Navbharat/
├── cityshield-ai/              ← the application (this is the folder to run)
│   ├── backend/                Express API, models, controllers, routes, seeds
│   ├── frontend/               React + Vite + Tailwind + MapLibre app
│   ├── ai-service/             Python FastAPI microservice
│   ├── docs/                   API documentation
│   ├── .env.example            copy to .env
│   └── verify_system.js        end-to-end system check
├── nav Bharat dataset/         labelled images: road issue, flood, garbage,
│                               animal, public toilet, street light
├── video/                      stock footage and reels (not tracked by git)
├── Tutedude.pptx               project deck
└── T-Project/                  earlier working copy with the trained models
```

`T-Project/` holds a heavier, earlier copy of the same app (with `venv`, `node_modules`, trained model files and a `.env`). It is kept for reference — **run from `cityshield-ai/`**, not from there.

---

## Dataset

`nav Bharat dataset/` contains labelled reference images per category, used to build and sanity-check the classifier:

| Category | Images |
| :--- | :--- |
| road issue | 10 |
| flood | 7 |
| animal | 6 |
| garbage | 5 |
| public toilet | 4 |
| street light | 4 |

---

## Deployment notes

- **Frontend** builds to static files — deploy `frontend/dist` to Vercel or any static host.
- **Backend** runs on Render / Railway / any Node host. Set `MONGODB_URI`, `JWT_SECRET` and `JWT_REFRESH_SECRET` in the host's environment settings.
- **AI service** runs on any Python host with Uvicorn.
- Point the frontend's `VITE_*` variables at the deployed backend and AI URLs.
- **Rotate the JWT secrets** and set `NODE_ENV=production` before exposing anything publicly.

---

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Frontend shows network / connection refused | Backend not running, or `VITE_API_URL` pointing at the wrong port (see the note above) |
| Mongo connection error | Expected to self-heal via the in-memory server; if it persists, check `MONGODB_URI` |
| `ModuleNotFoundError` from the AI service | The venv is not activated — `source ai-service/venv/bin/activate` |
| Map is blank | MapLibre needs internet access for Carto tiles |
| Port already in use | Change `PORT` in `.env`, or stop the other process |

---

## Privacy

Citizen reports are public but pseudonymous: names are generated (`CityGuardian_4821`), photo EXIF metadata is stripped on upload, and exact coordinates are fuzzed on the public map layer. Do not upload anything you would not want your neighbours to see.

---

## Maintainer

**Kunal Sharma** — [github.com/kakashi-hatake070](https://github.com/kakashi-hatake070)

Submitted under **Tutedude / Navbharat**. Questions and pull requests welcome.