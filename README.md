# Simple Dynamic Site

A minimal Node.js/Express site that proves it's dynamic: a visit counter, live server
time, and a form that round-trips through the server — all rendered fresh on every
request. No database, no API keys, nothing to configure. Good as a Render starter.

## Run locally

```bash
npm install
npm start
```
Open http://localhost:3000

## Deploy to Render

**Option A — one click with the included blueprint**
1. Push this folder to a GitHub repo.
2. In Render, click **New → Blueprint**, connect the repo. Render reads `render.yaml`
   and creates the service on the free plan automatically.

**Option B — manual**
1. Push this folder to a GitHub repo.
2. In Render, click **New → Web Service**, connect the repo.
3. Build command: `npm install` · Start command: `npm start`
4. Pick the Free instance type and deploy.

Render gives you a live URL like `simple-dynamic-site.onrender.com`. The free tier
sleeps after 15 minutes idle, so the first hit after a quiet period takes 30-60s to wake up.

## Where to take it next
- Swap the in-memory counter for a real database once you need it to persist across restarts.
- Add more routes in `server.js` the same way `/greet` and `/api/status` are set up.
