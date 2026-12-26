# Operation Leviathan — 3D Digital Twin & Off-Grid RV Panel

Interactive 3D digital twin and engineering documentation for the **2006 Alfa See Ya 37FD** off-grid mobile micro-grid and compute platform.

## Live Links

- **3D Digital Twin:** https://wilhewonthe.github.io/leviathan/
- **Photoreal Scan Mode (Gaussian Splat):** https://wilhewonthe.github.io/leviathan/?photoreal=1
- **Revenue Mindmap:** https://wilhewonthe.github.io/leviathan/docs/revenue-mindmap/leviathan-revenue-mindmap.html
- **Tiamat Energy Ledger & Venture Matrix:** https://wilhewonthe.github.io/tiamat/
- **MRVH Main Site:** https://mrvh.org

## Deep Links

Jump directly to a subsystem or camera preset via query parameters:

- `?open=<id>` — `panels`, `shutters`, `mast`, `genset`, `bank`, `inverter`, `compute`, `network`, `island`, `shore`, `minisplit`
- `?view=basement` — start in basement bay cutaway preset
- `?mast=0&shutters=1&night=1` — set initial toggle states
- `?photoreal=1` — start in Gaussian splat scan mode

Example: https://wilhewonthe.github.io/leviathan/?open=bank&view=basement

## Repository Structure

- `index.html` — Self-contained Three.js + Spark 3D interactive digital twin (`alfa-leviathan.html`)
- `live.json` — Optional live telemetry and local dashboard slot configuration
- `docs/offgrid-rv/` — Comprehensive off-grid RV system documentation
- `docs/revenue-mindmap/` — Interactive revenue mindmap and Cloudflare Worker source
