<div align="center">

# MTK Operations | Daily Production Report

**Shift-wise mining production reporting that works as well on a phone in the field as it does on a desktop.**
Enter coal and overburden figures once. Totals, charts and the printable report build themselves.

![Next.js](https://img.shields.io/badge/Next.js-16.4-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%2B_Postgres-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-4169E1?logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000000?logo=vercel&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-11.6-F69220?logo=pnpm&logoColor=white)

<img src="docs/screenshots/dashboard.png" alt="MTK Operations dashboard showing coal and overburden production KPIs and charts" width="920">

<sub>Operations dashboard: live totals and charts computed from saved reports.</sub>

</div>

---

## Table of contents

1. [About the project](#about-the-project)
2. [Key features](#key-features)
3. [Built for the phone](#built-for-the-phone)
4. [Screenshots](#screenshots)
5. [Technology stack](#technology-stack)
6. [Architecture](#architecture)
7. [Project structure](#project-structure)
8. [Local setup (Windows PowerShell)](#local-setup-windows-powershell)
9. [Environment variables](#environment-variables)
10. [Database setup](#database-setup)
11. [Deployment (Vercel)](#deployment-vercel)
12. [Security](#security)
13. [Known limitations](#known-limitations)
14. [Roadmap](#roadmap)
15. [Credits and disclaimer](#credits-and-disclaimer)

---

## About the project

Daily production at a mine is usually reported on a spreadsheet: one sheet per day, three shifts, a block of contractors and a block of departmental machines, then rainfall and pump readings underneath. Totals are added by hand, the file lives on one person's computer, and getting a figure into it from the field means waiting until someone is at a desk.

**MTK Operations** replaces that workflow with a web application built around the *MTK Wise Shiftwise Daily Production Report* format:

- **One shared record per reporting day**, stored in a central database instead of a spreadsheet on a single machine.
- **Entry from any device.** The interface was designed phone-first, so figures can be keyed in at the site.
- **No manual arithmetic.** Contractor totals, departmental totals, grand totals, shift summaries, daily rainfall and every chart are calculated for you.
- **A permanent history.** Each date keeps its own report; opening a new day never overwrites an old one.
- **A printable report** laid out like the original sheet (A4 landscape).

The intended operational context is MTK-wise, shift-wise reporting at Dipka mines (SECL, a Coal India subsidiary). See the [disclaimer](#credits-and-disclaimer): this is an independent project and is not owned or endorsed by Coal India or SECL.

**Who can use it** (enforced by the database, not just the interface):

| Role | Can do |
|---|---|
| `admin` | Everything an operator can, plus save production targets and read the audit log |
| `operator` | View all reports and enter or edit production data |
| `viewer` | View reports, history, analytics and print. Cannot edit |

## Key features

Every feature below was checked against the source code in this repository.

**Reporting**
- **MTK-1 and MTK-2 sheets.** Four contractors (KCCDECO, KCCL, JARPL, PRTPL) and eight departmental machines (Shovel 314 / 229 / 002 / 003, PC 180 / 249 / 250, Payloader 198).
- **Three shifts**, selectable per report: First 06:00–14:00, Second 14:00–22:00, Third 22:00–06:00.
- **Four values per source and shift:** coal trips, coal quantity (Ton), OB trips, OB quantity (Cum.).
- **Rainfall** per shift in MM, with an automatic daily total.
- **Pump operation report** for LK-1, LK-2 and OLD DIPKA (Installed, Running, Initial, Final).
- **Automatic totals.** MTK-1 total, MTK-2 total, grand total and per-shift overview cards update as you type.
- **Missing is not zero.** An empty cell stays empty (stored as `NULL`); only a value you type, including `0`, is a recorded figure. Cells accept only valid numbers: whole numbers for trips, up to six decimals for quantities.

**Saving you can trust**
- **Autosave** shortly after you stop typing, plus an explicit *Save report* button.
- **Clear save status:** *Not started*, *Unsaved changes*, *Saving…*, *Saved* or *Save error*, with a "Last saved" time. A failed save keeps your draft on screen.
- **Unsaved-change protection:** the browser warns before you close the tab with unsaved edits.
- **Safe with several operators.** Every save carries a revision number. If someone else saved first you get a clear message instead of silently overwriting their work.

**History, analytics and printing**
- **Historical reports:** every saved day, searchable by date, filterable by date range, with *Open report* and one-click print.
- **Dashboard and Analytics** (7, 30, 90 days or a custom range): coal and OB production, trips, rainfall, saved-report count, daily trend, shift-wise split, contractor-wise and equipment-wise production, rainfall chart and target comparison. All figures come from saved reports.
- **Production targets:** admins can store per-day coal and OB targets in the database; the dashboard compares actual production against them.
- **Print / Save as PDF:** a print-ready A4 landscape view that mirrors the original Excel sheet. It uses your browser's print dialog, so it works on any device that can print or save to PDF.

**Access control**
- **Email and password sign-in** through Supabase Auth, with a show/hide password toggle.
- **Role-aware interface:** viewers see everything but every input is locked; the database enforces the same rules independently.

## Built for the phone

Most production figures are known at the site, not at a desk, so the phone layout is a first-class interface rather than a shrunk desktop table.

<table>
<tr>
<td width="25%" align="center"><img src="docs/screenshots/mobile-dashboard.png" alt="Phone dashboard with bottom navigation" width="200"><br><sub><b>Dashboard</b><br>Two-column KPI cards, full-width charts</sub></td>
<td width="25%" align="center"><img src="docs/screenshots/mobile-entry.png" alt="Phone daily report with shift picker" width="200"><br><sub><b>Report and shifts</b><br>One tap to switch shift</sub></td>
<td width="25%" align="center"><img src="docs/screenshots/mobile-entry-fields.png" alt="Phone data entry cards with labelled fields and an automatic MTK-1 total" width="200"><br><sub><b>Entry cards</b><br>Labelled fields, automatic total</sub></td>
<td width="25%" align="center"><img src="docs/screenshots/mobile-login.png" alt="Phone sign-in dialog" width="200"><br><sub><b>Sign in</b><br>Large fields, password toggle</sub></td>
</tr>
</table>

<sub>Phone views are rendered at 390 × 844 in the signed-out state, so no production data appears.</sub>

What changes on a phone (at 620 px wide and below):

- **Bottom navigation bar** (Dashboard, Data Entry, History, Analytics, Settings) within thumb reach; the sidebar is replaced by a menu button.
- **Each contractor or machine becomes a card** with four clearly labelled fields in a 2 × 2 grid (Coal trips, Coal quantity (Ton), OB trips, OB quantity (Cum.)). No horizontal scrolling and no zooming.
- **Numeric keypad.** Whole-number fields open the number pad and decimal fields the decimal pad.
- **Large shift picker:** First, Second and Third shift as full-width tap targets with their hours.
- **Totals stay visible** inside the card flow, so you can check the arithmetic without leaving the screen.
- **Responsive at every width:** full sidebar on desktop, an icon rail on tablets (up to 820 px), the phone layout below 620 px.

<div align="center">
<img src="docs/screenshots/tablet-entry.png" alt="Compact tablet-width layout of the daily report with entered values and totals" width="380">
<br><sub>Compact (tablet-width) layout of a saved report, with totals calculated automatically.</sub>
</div>

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/screenshots/production-entry.png" alt="Daily production report entry form"><br><sub><b>Daily production report.</b> Date, shift selector, shift overview cards and the MTK-1 contractor table.</sub></td>
<td width="50%"><img src="docs/screenshots/dashboard-charts.png" alt="Contractor-wise, equipment-wise, rainfall and target charts"><br><sub><b>Production charts.</b> Contractor-wise, equipment-wise, rainfall and target comparison.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/production-history.png" alt="Historical reports list with search and date filters"><br><sub><b>Historical reports.</b> Search by date, filter by range, open or print any saved day.</sub></td>
<td width="50%"><img src="docs/screenshots/pdf-report.png" alt="Print-ready A4 landscape report matching the original Excel layout"><br><sub><b>Print / Save as PDF.</b> A4 landscape layout with MTK-1, MTK-2 and grand totals, rainfall and pump tables.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/login.png" alt="Operator sign-in dialog"><br><sub><b>Operator sign-in.</b> Supabase email and password authentication.</sub></td>
<td width="50%"><img src="docs/screenshots/tablet-dashboard.png" alt="Compact-width dashboard with KPI cards and charts" width="260"><br><sub><b>Compact layout.</b> Icon rail navigation on tablet widths.</sub></td>
</tr>
</table>

## Technology stack

| Technology | Version | Role in this project |
|---|---|---|
| [Next.js](https://nextjs.org) (App Router) | 16.4.6 | Application framework and production build |
| [React](https://react.dev) | 19.2.0 | Interface |
| [TypeScript](https://www.typescriptlang.org) | 5.x | Type-safe code, strict mode |
| [Tailwind CSS](https://tailwindcss.com) | 4.x | Styling utilities (plus a hand-written `app/report.css` for the report layout) |
| [shadcn/ui](https://ui.shadcn.com) + Radix UI | n/a | Accessible dialogs, menus and form primitives (`components/ui`) |
| [Recharts](https://recharts.org) | 2.15.4 | Dashboard and analytics charts |
| [SWR](https://swr.vercel.app) | 2.x | Loading and caching reports and analytics |
| [Supabase](https://supabase.com) (`supabase-js`, `@supabase/ssr`) | 2.119 / 0.12 | Authentication and database access from the browser |
| PostgreSQL (hosted by Supabase) | n/a | Reports, shifts, production rows, pumps, targets, roles and audit log |
| [Lucide](https://lucide.dev) | 0.454 | Icons |
| [Vercel](https://vercel.com) | n/a | Hosting |
| [pnpm](https://pnpm.io) | 11.6.0 | Package manager (pinned in `package.json`) |

Node.js 24.x is declared in `engines`.

## Architecture

There is **no custom server or API layer**. The browser talks to Supabase directly, and the database itself enforces who may read and write.

```mermaid
flowchart LR
    U["User<br/>(phone or desktop)"] --> F["Next.js app on Vercel<br/>React UI"]
    F -->|"sign in / session"| A["Supabase Auth"]
    F -->|"read reports, history,<br/>analytics, targets<br/>(PostgREST + RLS)"| D[("PostgreSQL")]
    F -->|"mtk_save() RPC<br/>revision-checked"| D
    A -.->|"user identity"| D
    D --- P["mtk_profiles<br/>admin / operator / viewer"]
    F -->|"Print / Save as PDF<br/>(browser print)"| R["A4 landscape report"]
```

How a save works: the form keeps a flat `key → value` map of every cell. On save, that map and the report's last-known revision are sent to the `mtk_save` database function. It checks who you are and your role, validates every key and number, rejects the save if someone else changed the report in the meantime, then writes all shifts, production rows, rainfall and pump readings in a single transaction and records an audit entry.

## Project structure

```text
.
├── app/
│   ├── layout.tsx            # Root layout, metadata, fonts
│   ├── page.tsx              # Renders the workspace
│   ├── globals.css           # Design tokens and base styles
│   └── report.css            # Report layout, responsive rules, print styles
├── components/
│   ├── report-workspace.tsx  # App shell, navigation, Dashboard / Data Entry / History / Settings
│   ├── production-sheet.tsx  # MTK-1 and MTK-2 entry tables and phone entry cards
│   ├── production-analytics.tsx  # Dashboard and Analytics charts
│   ├── operator-access.tsx   # Sign-in dialog
│   └── ui/                   # shadcn/ui primitives
├── hooks/
│   └── use-production-report.ts  # Load, autosave, revision conflicts, unsaved-edit guard
├── lib/
│   ├── report.ts             # Report structure, cell keys, totals, formatting
│   └── report-store.ts       # Supabase client and database queries
├── supabase/
│   ├── config.toml           # Supabase CLI configuration
│   └── migrations/
│       └── 20261119000000_mtk_backend.sql   # Full schema, RLS, mtk_save(), views
├── backend/mtk-backend/      # Backend test suite and notes (SQL, Python, TypeScript)
├── data/                     # Original Excel template the layout is based on
├── docs/
│   ├── SCREENSHOT_GUIDE.md
│   └── screenshots/
├── public/                   # Icons and logo
├── .env.example              # Environment variable template (placeholders only)
└── package.json
```

`node_modules/`, `.next/` and `pnpm-lock.yaml` details are omitted.

## Local setup (Windows PowerShell)

**Prerequisites:** [Node.js 24 LTS](https://nodejs.org), [Git](https://git-scm.com) and a free [Supabase](https://supabase.com) project (see [Database setup](#database-setup)).

```powershell
# 1. Clone
git clone https://github.com/DhruvMridha/Coal-India_MKT-PRODUCTION_REPORT.git
cd Coal-India_MKT-PRODUCTION_REPORT

# 2. Use the pinned pnpm version
corepack enable
corepack prepare pnpm@11.6.0 --activate
#    (alternative: npm install -g pnpm@11.6.0)

# 3. Install dependencies from the lockfile
pnpm install --frozen-lockfile

# 4. Create your local environment file (never overwrites an existing one)
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
notepad .env.local      # paste your Supabase URL and publishable key

# 5. Run the development server
pnpm dev                # http://localhost:3000
```

Other commands:

```powershell
pnpm lint                 # ESLint
pnpm build                # production build
pnpm start                # serve the production build
```

`pnpm install`, `pnpm lint` and `pnpm build` complete successfully on this repository. Without the two environment variables the app still starts, shows a "Supabase environment is not configured" notice and cannot load or save reports.

## Environment variables

Copy [`.env.example`](.env.example) to `.env.local` and fill in your own values.

| Variable | Where to find it | Visibility |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase dashboard → Project Settings → API → Project URL | **Public.** Shipped to the browser by design |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase dashboard → Project Settings → API → publishable (anon) key | **Public.** Safe in the browser only because Row Level Security protects the data |

These are the only two variables the code reads. The app **does not use and must never be given** the Supabase `service_role` / secret key or your database password. Keep those out of this repository and out of Vercel's `NEXT_PUBLIC_*` variables. `.env.local` is git-ignored.

## Database setup

The whole backend is one migration: [`supabase/migrations/20261119000000_mtk_backend.sql`](supabase/migrations/20261119000000_mtk_backend.sql). It creates the tables (`mtk_reports`, `mtk_shifts`, `mtk_production`, `mtk_pumps`, `mtk_targets`, `mtk_profiles`, `mtk_audit_logs` and lookup tables for sources, sumps and shifts), the totals views, row level security policies and the `mtk_save()` function. It needs PostgreSQL 15 or newer, which every current Supabase project provides.

**Option A: SQL Editor (simplest).** Open your Supabase project → *SQL Editor* → paste the whole migration file → *Run*. Run it once, on an empty project.

**Option B: Supabase CLI.**

```powershell
npx supabase login
npx supabase link --project-ref YOUR_PROJECT_REF   # prompts for the database password
npx supabase db push
```

**Create the first admin.** The app has no sign-up page and no user-management screen; accounts are created by an administrator.

1. Supabase dashboard → *Authentication → Users → Add user*. Enter the email, set a strong password and tick *Auto Confirm User*.
2. In the *SQL Editor* run (with the real email):

```sql
-- first administrator (use the real email you just created)
select mtk_private.grant_access('admin@example.com', 'admin', 'Your Name');

-- later, other people: the role is 'operator' (can enter data) or 'viewer' (read-only)
select mtk_private.grant_access('operator@example.com', 'operator', 'Operator Name');
select mtk_private.grant_access('viewer@example.com', 'viewer', 'Viewer Name');
```

3. Sign in to the app. If you were already signed in, sign out and in again so the role is picked up.

To remove someone: `select mtk_private.revoke_access('person@example.com');`

> The repository's `supabase/config.toml` points at `./seed.sql`, which does not exist. The report layout data (sources, sumps, shifts) is inserted by the migration itself, so no seed file is needed on a hosted project.

## Deployment (Vercel)

1. Push the repository to GitHub.
2. In Vercel choose **Add New → Project** and import the repository.
3. **Framework Preset:** Next.js. **Root Directory:** `.` (the repository root).
4. **Install Command:** leave the default (Vercel detects pnpm from `pnpm-lock.yaml`). **Build Command:** `pnpm build`.
5. Under **Environment Variables** add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` for *Production* (and *Preview* if you use preview deployments).
6. Deploy.
7. In Supabase → *Authentication → URL Configuration* set **Site URL** to your production URL and add it (and any preview URL pattern you use) to **Redirect URLs**.
8. Open the site, sign in, save a test report, reload and confirm it persists.

**Public access.** The deployed site is meant to be reachable by anyone with the link, while the application's own sign-in still protects the data. If visitors are asked to log in to *Vercel*, open the project's **Settings → Deployment Protection** and review the protection level for the production domain.

> **Live demo:** `https://YOUR-PROJECT.vercel.app` *(add your URL once you have confirmed it opens without a Vercel login)*

## Security

- **Authentication:** Supabase Auth, email and password. There is no public sign-up in the interface.
- **Authorization lives in the database.** Row Level Security is enabled on every table. Signed-in users can only `SELECT`; production data is written exclusively through the `mtk_save()` function, which verifies the caller is an active `admin` or `operator`. Hiding buttons in the interface is a convenience, not the protection.
- **Roles are stored in `mtk_profiles`**, and the database reads them from there on every request, so deactivating a person blocks their next save immediately. Roles cannot be changed through the API; only `mtk_private.grant_access()` (run from the SQL editor by the project owner) sets them.
- **Safe function definitions:** `SECURITY DEFINER` functions pin an empty `search_path`, and execute rights are revoked from `anon`.
- **Validated writes:** `mtk_save()` rejects unknown cells, malformed or negative numbers, future dates and out-of-date revisions, and rolls the whole save back on any error.
- **Audit trail:** every save records who changed which cells (old and new value). The log is readable by admins only.
- **Secrets:** only the public Supabase URL and publishable key are used in the browser. No server secret exists in this codebase.
- **HTTP headers** set in `next.config.mjs`: `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options` and `Strict-Transport-Security`.
- **Tested locally, not yet against hosted Supabase.** The backend has an 88-check behavioural suite plus concurrency tests (see `backend/mtk-backend`). They ran against PostgreSQL 16 with a Supabase stand-in and PostgREST. A review on your own Supabase project is still recommended before storing real operational data.

## Known limitations

Stated plainly so nobody is surprised:

- **No user-management screen.** Accounts and roles are created from the Supabase dashboard and SQL editor (see [Database setup](#database-setup)).
- **No password reset or change page** inside the app, so invitation and recovery e-mails from Supabase have nowhere to land. Create users with a password in the dashboard.
- **PDF output uses the browser's print dialog**, not a server-generated file.
- **Dashboard and analytics treat unentered values as 0** when summing for charts and KPI cards. Reports and totals in the entry form do not.
- **Phone input text is 14 px.** iOS Safari zooms into fields below 16 px when focused; raising the size in `app/report.css` would remove that.
- **No automatic reporting-day rollover yet.** The date picker defaults to a reporting day that changes at 06:00 IST; how the Third Shift (crossing midnight) should be dated still needs a business decision.
- **No Excel export, no offline mode, no dark mode.**

## Roadmap

Planned, not built:

- **AI report import.** Photograph the paper report and have a vision model fill the entry form. Design intent: processing on the server only (the API key never reaches the browser), a mandatory review screen with per-cell confidence, no auto-saving, and saving through the existing `mtk_save()` path so roles, revision checks and audit logging still apply.
- User-management and password-reset screens for administrators.
- Excel export of historical reports.
- Month-on-month and contractor / equipment performance comparisons.
- Automated reporting-day management once the shift-date convention is agreed.
- Integration with the Control Office system, if an authorised data export or API becomes available.

## Credits and disclaimer

Designed and built by **Dhruv Mridha** ([@DhruvMridha](https://github.com/DhruvMridha)).

This is an independent project. **It is not owned, endorsed, sponsored or adopted by Coal India Limited or SECL.** The report format follows the *MTK Wise Shiftwise Daily Production Report* used as the design reference; "Coal India" and its emblem belong to their respective owners and appear only to identify the reporting context.

Questions or feedback: open a [GitHub issue](https://github.com/DhruvMridha/Coal-India_MKT-PRODUCTION_REPORT/issues).
