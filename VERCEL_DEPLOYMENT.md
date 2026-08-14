# Power Moon Construction — Vercel Deployment

## Vercel settings

This repository contains the React app in `frontend/` and the legacy FastAPI/MongoDB backend in `backend/`.

For the current app, the frontend uses Supabase directly, so deploy the React app to Vercel with:

- **Root Directory:** `frontend`
- **Framework Preset:** Create React App (or auto-detected)
- **Build Command:** `npm run build`
- **Output Directory:** `build`
- **Install Command:** `npm install --legacy-peer-deps`

The `frontend/vercel.json` already contains the build and SPA rewrite configuration.

## Required environment variables

Add these in Vercel for Production, Preview, and Development as needed:

- `REACT_APP_SUPABASE_URL`
- `REACT_APP_SUPABASE_ANON_KEY`

Use the values from your Supabase project's API settings. Never put the Supabase service-role key in the frontend.

## Supabase

Run the SQL migrations in the `supabase/` directory in the Supabase SQL Editor in the intended order.

## Backend

The `backend/` directory is retained as source code but is not configured as a Vercel service. It currently expects MongoDB (`MONGO_URL` and `DB_NAME`) and is separate from the frontend's Supabase data layer. If the FastAPI API is needed, deploy it as a separate Python service and point frontend API calls to that service.
