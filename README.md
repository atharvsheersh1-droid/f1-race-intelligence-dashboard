# F1 Race Intelligence Dashboard

Interactive Tableau Public dashboard analyzing Formula 1 driver points, team trends, DNF reasons, and host-country cross-filtering for SkillWallet.

## Live Demo
- Tableau Public: https://public.tableau.com/app/profile/atharv.sawanliya/viz/F1_Race_Intelligence_Dashboard_17988136288720/Dashboard1

## Dashboard Architecture
- Fixed `1366x768` 2x2 canvas (`Driver Points`, `Team Trend`, `DNF Reasons`, `Host Map`)
- Cross-filtering enabled via `Host Map` (`Use as Filter`)
- Compact `Team` legend and clean DNF layout

## Data Prep & Calculated Fields
- Source: Formula 1 race dataset connected via Tableau `.hyper` extract.
- Preprocessing: Standardized season/year fields, team names, driver names, and DNF categories; verified joins before building views.
- Aggregations & Calculated Fields: Standard aggregations plus any workbook calculated fields (verify exact count from Data pane).

## Performance & Verification Log
- Sheets: `Host Map`, `Team Trend`, `DNF Reasons`, `Driver Points` (+ 5-scene Story once synced)
- Rows: [Add exact count from Tableau Data Source tab]
- Calculated Fields: [Add exact count from Data pane]
- Filter Response: Verified cross-filtering in incognito Tableau Public view

## Walkthrough Video
- Link: [Add unlisted YouTube or Google Drive link after recording]

## Repository Structure
- `README.md` — Project documentation, metrics, and links
- `docs/data-prep-notes.md` — Data cleaning & calculated field notes
- `assets/dashboard-1366x768.png` — Final published dashboard screenshot
-
