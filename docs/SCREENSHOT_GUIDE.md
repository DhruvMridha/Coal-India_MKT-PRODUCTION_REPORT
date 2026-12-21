# Screenshot guide

All README images live in `docs/screenshots/`. This guide lists what is already there, what still needs to be captured, and exactly how to capture it.

## 1. Before you publish any screenshot

- **Check the numbers.** Several existing screenshots show production figures for 19 Nov 2026 (for example 28,071.49 Ton and 40,214 Cum.). If those are real operational figures, replace them with test data before the repository is public. Use values that are obviously for testing and never real production records.
- **Check for personal data:** e-mail addresses, the browser address bar, bookmarks and other tabs must not be visible.
- **Keep files small:** PNG, about 1800 px wide for desktop and about 780 px wide for phone, ideally under 300 KB each.

## 2. Status of every screenshot

| File in `docs/screenshots/` | Status | Notes |
|---|---|---|
| `dashboard.png` | ✅ Exists | From your upload. Real app, signed in as admin, data loaded |
| `dashboard-charts.png` | ✅ Exists | Lower half of the dashboard (contractor, equipment, rainfall, targets) |
| `production-entry.png` | ✅ Exists, **improve** | Shows an empty "Not started" report. A filled one is more convincing (see 3.2) |
| `production-history.png` | ✅ Exists | Historical reports list |
| `pdf-report.png` | ✅ Exists, **improve** | Only the First Shift has figures. Recapture with all three shifts filled (see 3.6) |
| `tablet-entry.png` | ✅ Exists | Compact (≤ 820 px) layout of a saved report with totals |
| `tablet-dashboard.png` | ✅ Exists | Compact layout dashboard with data |
| `login.png` | ✅ Exists | Rendered from this repository, signed-out. Fine to keep |
| `mobile-dashboard.png` | ⚠️ Stand-in | Rendered at 390 × 844 from this repository, **signed-out** (no data). Replace with a signed-in capture (see 3.7) |
| `mobile-entry.png` | ⚠️ Stand-in | Same: real phone layout, signed-out |
| `mobile-entry-fields.png` | ⚠️ Stand-in | Same: shows the 2 × 2 labelled field cards and the MTK-1 total block |
| `mobile-login.png` | ✅ Exists | Phone sign-in dialog |
| `mtk-overview.png` | ❌ **Missing** | See 3.3 |
| `shift-report.png` | ❌ **Missing** | See 3.4 |
| `analytics.png` | ❌ **Missing** (recommended) | See 3.5 |
| `settings.png` | ➕ Optional | Targets and reporting configuration |

The README currently embeds every file marked ✅ or ⚠️. The missing files are **not** referenced in the README, so nothing shows as a broken image. When you capture them, add them using the snippets in section 5.

## 3. What to capture

Use Chrome or Edge, signed in as `admin`, with **test data only**. Hide the bookmarks bar. Set the browser zoom to 100 %.

### 3.1 How to capture cleanly (all screenshots)

1. Press `F12`, then `Ctrl + Shift + M` to open the device toolbar. Choose **Responsive** and type the width × height shown below.
2. Press `Ctrl + Shift + P`, type **screenshot**, and choose **Capture screenshot** (visible area) or **Capture full size screenshot**.
3. The PNG downloads to your Downloads folder. Rename it exactly as shown and move it into `docs/screenshots/`.

### 3.2 `production-entry.png` (improve)

- **Page:** Data Entry. Pick a test date. Enter test values for several contractors and machines in the First Shift.
- **Visible:** report date, "Saved" status, shift selector, the four overview cards with numbers, the MTK-1 table with its total row.
- **Size:** 1440 × 900, visible area.

### 3.3 `mtk-overview.png` (missing)

- **Page:** Data Entry with test data entered, scrolled so that **both** "Contractor production (MTK-1)" and "Departmental production (MTK-2)" tables, their total rows and the "Production totals" grand total are on screen.
- **Purpose:** proves the automatic MTK-1 / MTK-2 / grand-total calculation.
- **Size:** 1440 × 1400, visible area (a taller window avoids scrolling).

### 3.4 `shift-report.png` (missing)

- **Page:** Data Entry with the **Second Shift** (or Third) selected and test data entered.
- **Visible:** the selected shift card highlighted, "Second Shift overview" cards with figures and the "% entered" indicator, the entry tables.
- **Size:** 1440 × 900.

### 3.5 `analytics.png` (missing)

- **Page:** Analytics, range **Last 90 days** (or a custom range that contains your test reports).
- **Important:** wait until the charts have finished drawing. Your earlier desktop capture of this page was taken before the charts loaded and shows empty axes.
- **Size:** 1440 × 1600, full-size screenshot.

### 3.6 `pdf-report.png` (improve)

- **Page:** Historical Reports → print icon (or Data Entry → PDF) on a report where **all three shifts** have test data, plus rainfall and pump values.
- **Visible:** the white A4 landscape sheet, the "Print / Save as PDF" bar, the MTK-1, MTK-2 and Grand Total rows, the rainfall and pump tables.
- **Size:** 1440 × 1000.

### 3.7 The phone set: most important for the README

Capture these at **390 × 844** (iPhone 14 size) with device pixel ratio 2, **signed in**:

| File | Page | What must be visible |
|---|---|---|
| `mobile-dashboard.png` | Dashboard | KPI cards with real test numbers, bottom tab bar |
| `mobile-entry.png` | Data Entry (top) | Date, Saved status, the three shift buttons, overview cards |
| `mobile-entry-fields.png` | Data Entry, scrolled to the first contractors | Cards with filled values, the labelled 2 × 2 grid, the MTK-1 total |
| `mobile-pdf.png` (optional) | Print preview | Shows the report is usable on a phone |

> Do not use 700–800 px wide captures for "phone" images. At that width the app shows its **tablet** layout (icon rail). The true phone layout, with the bottom tab bar and stacked field cards, begins at **620 px and below**.

### 3.8 Optional `settings.png`

- **Page:** Settings → Production targets with a test target saved.

## 4. Your original uploads: what was used and what was not

| Your file | Used as | Why |
|---|---|---|
| `coalindiamktreport_vercel_app___1_.png` | `dashboard.png` | Best desktop view, data loaded |
| `coalindiamktreport_vercel_app___2_.png` | `dashboard-charts.png` | Shows the lower charts |
| `coalindiamktreport_vercel_app___3_.png` | `production-entry.png` | Clean desktop viewport (form empty) |
| `coalindiamktreport_vercel_app___4_.png` | `pdf-report.png` | Print preview |
| `coalindiamktreport_vercel_app___6_.png` | `production-history.png` | History list |
| `coalindiamktreport_vercel_app___10_.png` | `tablet-entry.png` | Filled form with totals (compact layout) |
| `coalindiamktreport_vercel_app___12_.png` | `tablet-dashboard.png` | Dashboard with data (compact layout) |
| `coalindiamktreport_vercel_app_.png` | not used | Full-page capture taken before charts loaded: empty charts |
| `coalindiamktreport_vercel_app___5_.png` | not used | Full-page stitched capture: the sidebar and top bar stop part-way down |
| `coalindiamktreport_vercel_app___7_.png` | not used | Desktop Analytics with empty charts and the page cut off |
| `coalindiamktreport_vercel_app___8_.png`, `___9_`, `___11_` | not used | 30-day range with no data (all zeros), or duplicates of used views |

All originals were resized to fit GitHub (no content edited). Keep your full-resolution originals elsewhere if you want them.

## 5. Adding a new screenshot to the README

Put the file in `docs/screenshots/` and add a line wherever it fits, for example:

```markdown
<img src="docs/screenshots/analytics.png" alt="Production analytics for the last 90 days">
```

For a captioned pair, copy one of the `<table>` blocks under **Screenshots** in `README.md`.

PowerShell, from the repository root, to check the files exist before you commit:

```powershell
Get-ChildItem docs\screenshots | Select-Object Name, @{n='KB';e={[int]($_.Length/1KB)}}
```
