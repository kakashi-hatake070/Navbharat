# T-Project — earlier working copy (reference only)

This folder is the **older, heavier working copy** of the same project. It is kept so the trained model files and the working `.env` are not lost, but **do not run the app from here**.

## Why it exists

| | `cityshield-ai/` (repo root) | `T-Project/cityshield-ai/` (here) |
| :--- | :--- | :--- |
| Size | ~4 MB | ~762 MB |
| `node_modules`, `venv` | not included | included |
| Trained model files | not included | in `ai-service/models/` |
| `.env` with real values | no (only `.env.example`) | yes |
| Role | **run and deploy this** | reference / recovery |

The code in the two copies is nearly identical. Where they differ, the root copy is the newer one.

## What is only here

- `CityShield_AI_Project_Report.pdf` — the full project report (5.8 MB)
- `ai-service/models/`, `ai-service/config/`, `ai-service/utils/`
- `backend/.env`, `backend/uploads/`, `backend/utils/`
- `frontend/.env`, `frontend/dist/`, `frontend/public/`, icon and image assets
- `16.9 ratio video.mp4` and several reference photos

## If you need something from here

Copy the single file you need into the root `cityshield-ai/` copy. Do not copy `node_modules` or `venv` — reinstall instead:

```bash
cd cityshield-ai && npm run install:all
```

## Empty folder

`T-Project 2/` (one level up) is empty and git-ignored. Safe to ignore or delete.

---

See the [main README](../README.md) for what the project is, and [cityshield-ai/README.md](../cityshield-ai/README.md) for how to run it.