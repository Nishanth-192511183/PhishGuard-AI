# Publish PhishGuard AI online

## 1. Upload to GitHub
Create a GitHub repository and upload the contents of this folder. Do not upload `node_modules` or `.venv`.

## 2. Deploy backend on Render
Create a Web Service connected to this GitHub repository:
- Root Directory: `backend`
- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Add environment variable `FRONTEND_ORIGINS` temporarily as `http://localhost:5173`
Deploy and copy the backend URL, e.g. `https://phishguard-api.onrender.com`.

## 3. Deploy frontend on Vercel
Import the same repository:
- Root Directory: `frontend`
- Framework: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Environment variable `VITE_API_URL`: paste the backend URL only, without `/api`.
Deploy and copy the public Vercel URL.

## 4. Allow the hosted frontend
In Render, change `FRONTEND_ORIGINS` to the exact Vercel URL, e.g. `https://phishguard.vercel.app`, then save/redeploy.

Your friend can use the Vercel URL on their device. Neither of you needs localhost.

## Important
The backend must stay online. Free services may sleep while idle. This prototype stores history in SQLite; free hosting may erase local database files during restarts or redeployments. Use persistent storage or a managed database if history must be retained. This is an academic prototype, not a production security service.
