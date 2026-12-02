# PhishGuard AI — Full-stack dashboard prototype

A browser-based cybersecurity dashboard aligned with the capstone workflow: input → preprocessing/static indicators → contextual threat assessment → risk classification → explainable dashboard and scan history.

## Technology
- Frontend: React + Vite
- Backend: Python + FastAPI
- Storage: SQLite
- Detection: explainable static URL checks and contextual rule indicators

> Important: This is an academic prototype. This full-stack version uses transparent rule-based checks; it does not claim validated machine-learning accuracy. It does not open submitted URLs. It cannot guarantee detection or prove that a message/link is safe. The 40-row demo dataset and earlier 80% score are not representative of real-world performance.

## Requirements
- Python 3.10+
- Node.js 18+
- Internet connection for the first `npm install` (frontend dependencies)

## Run on Windows (VS Code)
Open the `PhishGuard-AI-Fullstack` folder in VS Code.

### Terminal 1 — backend
```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```
If PowerShell blocks activation, run the backend without activating the environment:
```powershell
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m uvicorn main:app --reload
```
Backend API: http://127.0.0.1:8000
API docs: http://127.0.0.1:8000/docs

### Terminal 2 — frontend
```powershell
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite, usually http://localhost:5173.

Keep both terminals running while using the dashboard.

## Features
- Overview dashboard with live database counts, risk distribution and recent activity
- Email/message scanner with sender context
- URL static analysis (never visits the submitted URL)
- Explainable Low / Medium / High risk output
- SQLite scan history
- CSV report export
- Backend/system status page

## Notes
- Dashboard figures are real counts from the local SQLite database, not fabricated demo analytics. They start at zero until scans are run.
- Current detector uses transparent heuristic rules. It is suitable for demonstrating the workflow, not production security use.
- For a defensible ML evaluation, obtain a properly licensed and representative dataset, split it without leakage, train and evaluate separately, and report precision, recall, F1 and confusion matrix. Do not present the tiny starter dataset score as real-world performance.
