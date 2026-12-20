# Coal India MTK Operations

The application is a Next.js frontend in `frontend/` backed directly by Supabase. There is no separate API server: the browser uses the Supabase publishable key, Auth sessions, Row Level Security, and the `mtk_save` database function. Never add a Supabase secret/service-role key to frontend environment variables.

## Local frontend

Requirements: Node.js 24.x and pnpm 11.6.0.

```powershell
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

Set these values in `frontend/.env.local`:

```text
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=YOUR-PUBLISHABLE-KEY
```

## Supabase setup

The canonical application migration is `frontend/supabase/migrations/20261119000000_mtk_backend.sql`. Review it and confirm its applied status in the intended Supabase project before running it; it creates the report schema and access policies. The backend copy is retained for isolated SQL tests. Never run the test suite against production: its fixtures truncate data.

Public account sign-up is disabled in the local Supabase config. Disable sign-ups in the hosted Supabase Auth settings too, create/confirm operator accounts administratively, then grant each account an `admin`, `operator`, or `viewer` role using the onboarding functions described in [the backend guide](./backend/mtk-backend/supabase/README.md).

## New Vercel project

Create a separate Vercel project with Framework Preset **Next.js** and Root Directory **`frontend`**. Use Node.js **24.x**, Install Command **`pnpm install --frozen-lockfile`**, Build Command **`pnpm build`**, and the default Next.js output directory. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` to both **Preview** and **Production** environments, then redeploy. Do not add a service-role key. Disable Vercel Deployment Protection for Preview/Production if the site must be publicly reachable; application sign-in and Supabase RLS remain enabled.

## Local checks

```powershell
cd frontend
pnpm lint
pnpm exec tsc --noEmit
pnpm build
```

The SQL behavioral and concurrency tests are in `backend/mtk-backend/supabase/tests/`; they require a disposable PostgreSQL 15+ database and must not be pointed at a production database.
