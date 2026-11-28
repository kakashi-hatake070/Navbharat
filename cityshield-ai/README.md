# CityShield AI — Setup & Run Guide

**Your City. Your Safety. Your Intelligence.**

This is the application folder. If you cloned the Navbharat repo, `cd` into `cityshield-ai` before running anything below.

> New to the project? Read the [main README](../README.md) first — it explains what the platform does. This file is only about installing and running it.

---

## 1. What you need installed

| Tool | Version | Check |
| :--- | :--- | :--- |
| Node.js | 18+ (20 recommended) | `node -v` |
| npm | comes with Node | `npm -v` |
| Python | 3.9+ | `python3 --version` |
| MongoDB | optional | — |

MongoDB is **optional**. If it is not installed or not running, the backend automatically starts an in-memory database so the demo still works.

---

## 2. Install

```bash
# from the repo root
cd Navbharat/cityshield-ai

# Node dependencies for root, backend and frontend
npm run install:all

# Python environment for the AI service
cd ai-service
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cd ..

# environment file
cp .env.example .env
```

---

## 3. Run — three terminals

```bash
# Terminal 1
npm run dev:ai          # AI service   → http://localhost:8000

# Terminal 2
npm run dev:backend     # API          → http://localhost:5001

# Terminal 3
npm run dev:frontend    # Web app      → http://localhost:5173
```

Open **http://localhost:5173**.

Verify the services:
- Backend health → `http://localhost:5001/api/health`
- AI service docs → `http://localhost:8000/docs`

Optional demo data: `cd backend && npm run seed`

Full end-to-end check: `node verify_system.js`

---

## 4. Fix the port mismatch first

`.env.example` ships with `VITE_API_URL=http://localhost:5000/api`, but the backend listens on **5001**. If the app loads but every request fails, put this in `cityshield-ai/.env` and restart the frontend:

```
VITE_API_URL=http://localhost:5001/api
VITE_SOCKET_URL=http://localhost:5001
```

---

## 5. Environment variables

| Variable | Default | Notes |
| :--- | :--- | :--- |
| `VITE_API_URL` | `http://localhost:5000/api` | change to port 5001 locally |
| `VITE_AI_SERVICE_URL` | `http://localhost:8000` | Python service |
| `VITE_SOCKET_URL` | `http://localhost:5000` | change to 5001 locally |
| `VITE_MAPLIBRE_STYLE` | Carto Positron | needs internet |
| `VITE_OSRM_URL` | OSRM public server | routing |
| `PORT` | `5001` | backend port |
| `MONGODB_URI` | local Mongo | leave unset for in-memory fallback |
| `JWT_SECRET` | placeholder | **must change in production** |
| `JWT_REFRESH_SECRET` | placeholder | **must change in production** |
| `CORS_ORIGIN` | `http://localhost:5173` | your frontend origin |
| `CLOUDINARY_*` | empty | optional media storage |
| `OPENWEATHER_API_KEY` | empty | optional weather |

---

## 6. Build for production

```bash
cd frontend
npm run build     # → frontend/dist
npm run preview   # test the build locally
```

Deploy `frontend/dist` to any static host. Backend and AI service deploy as separate Node / Python services with the environment variables set on the host.

---

## 7. Troubleshooting

| Problem | What to do |
| :--- | :--- |
| "connection refused" in the browser | backend not running, or wrong `VITE_API_URL` port |
| Mongo errors in the backend log | usually self-heals; otherwise check `MONGODB_URI` |
| `ModuleNotFoundError: fastapi` | venv not activated |
| Blank map | MapLibre needs internet for map tiles |
| `EADDRINUSE` | change `PORT` in `.env` |
| AI service returns 422 | the request body must match the models in `ai-service/main.py` |

---

## 8. Folder map

```
cityshield-ai/
├── backend/       Express API · models · controllers · routes · seeds · uploads
├── frontend/      React + Vite + Tailwind + MapLibre
├── ai-service/    FastAPI · classification · detection · severity · risk_engine
├── docs/          api_documentation.md
├── verify_system.js
└── .env.example
```

Maintainer: [Kunal Sharma](https://github.com/kakashi-hatake070)