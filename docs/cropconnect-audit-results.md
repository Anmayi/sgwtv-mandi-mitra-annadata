Ran command: Clone CropConnect (`git clone https://github.com/sumit92669/CropConnect "C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect"`)
Viewed architecture.md:1-145

Cloning `https://github.com/sumit92669/CropConnect` into an isolated temporary audit directory outside the SGWTV repository. I'll begin the full read-only inspection once the clone completes.

Ran command: List repository structure (`$root = 'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect'
Write-Host "=== TOP LEVEL ==="
Get-ChildItem -LiteralPath $root -Force | Select-Object Mode, Name, Length | Format-Table -AutoSize
Write-Host "=== GIT LOG (last 10) ==="
git -C $root log -n 10 --oneline
Write-Host "=== FILE COUNTS BY TOP DIR ==="
Get-ChildItem -LiteralPath $root -Recurse -File -Force | Where-Object { $_.FullName -notmatch '\\\.git\\' } | Group-Object { ($_.FullName.Substring($root.Length + 1).Split('\'))[0] } | Select-Object Name, Count | Sort-Object Count -Descending | Format-Table -AutoSize
Write-Host "=== NON-NODE_MODULES FILES ==="
Get-ChildItem -LiteralPath $root -Recurse -File -Force | Where-Object { $_.FullName -notmatch '\\\.git\\' -and $_.FullName -notmatch '\\node_modules\\' } | ForEach-Object { $_.FullName.Substring($root.Length + 1) } | Sort-Object`)
Viewed README.md:1-110
Viewed LICENSE:1-22
Viewed package.json:1-13
Viewed package.json:1-28
Viewed package.json:1-30
Viewed C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect\.gitignore
Viewed server.js:1-51
Viewed auth.js:1-38
Viewed db.js:1-53
Viewed insertCrops.js:1-89
Viewed updateSpecificImages.js:1-49
Viewed db.js:1-98
Viewed App.jsx:1-314
Viewed main.jsx:1-14
Viewed CartContext.jsx:1-149
Viewed i18n.js:1-607
Viewed LanguageContext.jsx:1-488
Viewed vite.config.js:1-8
Viewed Login.jsx:1-154
Viewed Signup.jsx:1-282
Viewed Farmer.jsx:1-329
Viewed FarmerOffers.jsx:1-158
Viewed Buyer.jsx:1-267
Viewed Cart.jsx:1-767
Viewed Analytics.jsx:1-590
Viewed aboutus.jsx:1-133
Viewed CropListingModal.jsx:1-181
Viewed CropDetailModal.jsx:1-380
Viewed QuoteModal.jsx:1-362
Viewed AIChatbot.jsx:1-255
Viewed CropCard.jsx:1-800
Viewed FilterBar.jsx:1-81
Viewed MapView.jsx:1-89
Viewed FarmerMap.jsx:1-82
Viewed Navbar.jsx:1-210
Viewed Footer.jsx:1-365
Viewed CropCard.jsx:800-956
Viewed CartDrawer.jsx:1-351
Viewed CartIcon.jsx:1-50
Viewed FlyoutCart.jsx:1-177
Viewed LoadingSkeleton.jsx:1-14
Viewed SearchSuggestions.jsx:1-100
Viewed cropsData.js:1-604
Viewed index.html:1-13
Viewed README.md:1-17
Viewed eslint.config.js:1-30
Ran command: Inspect configs and secrets (`$root = 'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect'
Write-Host "=== .gitignore ==="
Get-Content -LiteralPath "$root\.gitignore"
Write-Host "`n=== frontend/.gitignore ==="
Get-Content -LiteralPath "$root\frontend\.gitignore"
Write-Host "`n=== data copy diff ==="
$a = (Get-FileHash -LiteralPath "$root\frontend\src\data\cropsData.js").Hash
$b = (Get-FileHash -LiteralPath "$root\frontend\src\data copy\cropsData.js").Hash
Write-Host "data/cropsData.js: $a"
Write-Host "data copy/cropsData.js: $b"
Write-Host "Identical: $($a -eq $b)"
Write-Host "`n=== root node_modules ==="
Get-ChildItem -LiteralPath "$root\node_modules" -Force | Select-Object Name
Write-Host "`n=== backend/node_modules top-level count ==="
(Get-ChildItem -LiteralPath "$root\backend\node_modules" -Directory -Force).Count
Write-Host "`n=== secret/env/api scan ==="
Get-ChildItem -LiteralPath $root -Recurse -File -Force | Where-Object { $_.FullName -notmatch '\\\.git\\' -and $_.FullName -notmatch '\\node_modules\\' -and $_.Name -notmatch '\.db$' } | Select-String -Pattern 'secret|api[_-]?key|password|token|bearer|jwt|render\.com|vercel\.app|localhost:|http://' -CaseSensitive:$false | Where-Object { $_.Path -notmatch 'package-lock\.json$' } | ForEach-Object { "$($_.Path.Substring($root.Length+1)):$($_.LineNumber): $($_.Line.Trim().Substring(0, [Math]::Min(120, $_.Line.Trim().Length)))" }`)
Ran command: Inspect DB schema and licenses (`python -c @"
import sqlite3, json, pathlib

root = pathlib.Path(r'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect')
db_path = root / 'backend' / 'database' / 'cropconnect.db'
print('=== DB FILE SIZE ===', db_path.stat().st_size, 'bytes')
conn = sqlite3.connect(f'file:{db_path.as_posix()}?mode=ro', uri=True)
cur = conn.cursor()
print('=== SQLITE_MASTER ===')
for row in cur.execute('SELECT type, name, tbl_name, sql FROM sqlite_master ORDER BY type, name'):
    print(row)
tables = [r[0] for r in cur.execute(\"SELECT name FROM sqlite_master WHERE type='table'\").fetchall()]
for t in tables:
    cnt = cur.execute(f'SELECT COUNT(*) FROM \"{t}\"').fetchone()[0]
    print(f'TABLE {t}: {cnt} rows')
    if t != 'sqlite_sequence':
        cols = cur.execute(f'PRAGMA table_info(\"{t}\")').fetchall()
        print('  COLUMNS:', cols)
        fks = cur.execute(f'PRAGMA foreign_key_list(\"{t}\")').fetchall()
        print('  FOREIGN KEYS:', fks)
        idxs = cur.execute(f'PRAGMA index_list(\"{t}\")').fetchall()
        print('  INDEXES:', idxs)
        sample = cur.execute(f'SELECT * FROM \"{t}\" LIMIT 3').fetchall()
        print('  SAMPLE (up to 3 rows):', sample)
conn.close()

print('\n=== LOCKFILE LICENSES (DIRECT & SUMMARY) ===')
for label, rel in [('root', 'package-lock.json'), ('backend', 'backend/package-lock.json'), ('frontend', 'frontend/package-lock.json')]:
    p = root / rel
    data = json.loads(p.read_text(encoding='utf-8'))
    pkgs = data.get('packages', {})
    root_entry = pkgs.get('', {})
    print(f'\n--- {label} ({rel}) ---')
    print('  lockfileVersion:', data.get('lockfileVersion'), 'total packages:', len(pkgs))
    print('  root license field:', root_entry.get('license'))
    direct = list(root_entry.get('dependencies', {}).keys()) + list(root_entry.get('devDependencies', {}).keys())
    print('  DIRECT DEPS:')
    for d in direct:
        info = pkgs.get(f'node_modules/{d}', {})
        print(f'    {d}: version={info.get(\"version\")}, license={info.get(\"license\")}')
    lic_counts = {}
    for k, v in pkgs.items():
        if k == '': continue
        lic = v.get('license', '<MISSING>')
        if isinstance(lic, list): lic = str(lic)
        lic_counts[lic] = lic_counts.get(lic, 0) + 1
    print('  ALL TRANSITIVE LICENSE COUNTS:', dict(sorted(lic_counts.items(), key=lambda x: (-x[1], str(x[0])))))
    unusual = [(k, v.get('version'), v.get('license')) for k, v in pkgs.items() if k != '' and v.get('license') not in ('MIT', 'ISC', 'BSD-2-Clause', 'BSD-3-Clause', 'Apache-2.0', '0BSD', 'BlueOak-1.0.0', 'CC0-1.0', 'Unlicense', 'Python-2.0', 'MPL-2.0')]
    print('  NON-PERMISSIVE / MISSING / OTHER LICENSES:', unusual[:25])
"@`)
Ran command: Check license and git history (`$root = 'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect'
Write-Host "=== leaflet.heat files & package.json ==="
Get-ChildItem -LiteralPath "$root\node_modules\leaflet.heat" -Force | Select-Object Name
Get-Content -LiteralPath "$root\node_modules\leaflet.heat\package.json"
Write-Host "`n=== backend/node_modules sqlite packages ==="
Test-Path "$root\backend\node_modules\better-sqlite3"
Test-Path "$root\backend\node_modules\sqlite3"
Test-Path "$root\backend\node_modules\sqlite"
Write-Host "`n=== .env in git history ==="
git -C $root log --all --full-history --stat -- '*.env*' '.env*'
Write-Host "`n=== total commits ==="
git -C $root rev-list --count HEAD
Write-Host "`n=== latest commit date & hash ==="
git -C $root log -n 1 --format="%H %ai %an <%ae> %s"
Write-Host "`n=== SGWTV git status ==="
git -C 'c:\Users\kulka\Downloads\agri-marketplace' status --short 2>&1
Write-Host "DONE"`)
Ran command: Verify license and API usage (`$root = 'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect'
Write-Host "=== leaflet.heat LICENSE (first 5 lines) ==="
Get-Content -LiteralPath "$root\node_modules\leaflet.heat\LICENSE" -TotalCount 5
Write-Host "`n=== backend/package-lock.json mentions better-sqlite3 ==="
(Select-String -LiteralPath "$root\backend\package-lock.json" -Pattern 'better-sqlite3').Count
Write-Host "`n=== data copy diff summary ==="
(Compare-Object (Get-Content "$root\frontend\src\data\cropsData.js") (Get-Content "$root\frontend\src\data copy\cropsData.js")).Count
Write-Host "`n=== check if frontend references /api/crops or render.com ==="
Get-ChildItem -LiteralPath "$root\frontend\src" -Recurse -File | Select-String -Pattern '/api/|fetch\(|axios|render\.com|localhost' | ForEach-Object { "$($_.Path.Substring($root.Length+1)):$($_.LineNumber): $($_.Line.Trim())" }`)
Ran command: Check LICENSE and backend commits (`$root = 'C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect'
Write-Host "=== leaflet.heat LICENSE full ==="
Get-Content -LiteralPath "$root\node_modules\leaflet.heat\LICENSE"
Write-Host "`n=== commit 81cdc7a ==="
git -C $root show --stat 81cdc7a
Write-Host "`n=== check backend/routes/auth.js & backend/server.js history for real JWT/bcrypt ==="
git -C $root log -n 10 --oneline -- backend/`)

# Read-Only Technical Audit: `sumit92669/CropConnect`

**Audit Target:** `https://github.com/sumit92669/CropConnect`  
**Audited Commit:** `1ec585d6f37ca83b301a09410e5dc94773f2286a` (2026-03-28, 97 total commits)  
**Isolated Clone Path:** `C:\Users\kulka\.gemini\antigravity\brain\f76dd0f9-182e-406a-aaf1-4da72a43e278\scratch\CropConnect` (outside the SGWTV repository)  
**SGWTV Target Architecture Reference:** [docs/architecture.md](file:///c:/Users/kulka/Downloads/agri-marketplace/docs/architecture.md) (React + TypeScript, FastAPI, Supabase Auth/Storage/PostgreSQL + PostGIS + RLS, EN/MR/HI)  
**Constraints Honored:** Read-only inspection only; no `npm install` run; no application code executed; zero files modified in either repository (`git status` confirmed SGWTV workspace untouched); SQLite DB inspected strictly with `?mode=ro`.

---

## 1. Actual Repository Structure

2,219 files were cloned, of which **2,167 are committed `node_modules/` files** (8 in root `node_modules/`, 205 top-level directories in `backend/node_modules/`). Only ~52 files are actual project source, config, database, or docs.

```text
CropConnect/
├── .gitignore                        # UTF-16LE encoded, duplicated lines; fails to ignore backend/node_modules/
├── LICENSE                           # MIT License (Copyright (c) 2026 Sumit Kumar)
├── README.md                         # Hackathon MVP description
├── package.json                      # Only lists "leaflet.heat": "^0.2.0" (no license field)
├── package-lock.json                 # lockfileVersion 3; 1 dep (leaflet.heat, license missing)
├── node_modules/                     # Committed (leaflet.heat)
├── database/
│   └── db.js                         # Root seed script using better-sqlite3 (not in root package.json)
├── backend/
│   ├── package.json                  # license: "ISC"; declares better-sqlite3, NOT sqlite/sqlite3
│   ├── package-lock.json             # OUT OF SYNC: has sqlite + sqlite3, NO better-sqlite3
│   ├── node_modules/                 # Committed (contains sqlite/sqlite3, NO better-sqlite3)
│   ├── server.js                     # Express entry point (51 lines, 4 GET/POST mounts total)
│   ├── updateSpecificImages.js       # One-off script using sqlite3
│   ├── routes/
│   │   └── auth.js                   # Hardcoded demo login/signup returning 'demo-token' (38 lines)
│   └── database/
│       ├── cropconnect.db            # Committed SQLite DB (28,672 bytes: 0 users, 28 mock crops)
│       ├── db.js                     # Legacy init script using sqlite3 (users schema differs from actual DB)
│       └── insertCrops.js            # Legacy seed script using sqlite3 + sqlite (drops crops table)
└── frontend/
    ├── .gitignore
    ├── eslint.config.js
    ├── index.html
    ├── package.json                  # "private": true, no license field; React 19 + Vite 6 + Leaflet
    ├── package-lock.json             # lockfileVersion 3; react-leaflet & @react-leaflet/core are Hippocratic-2.1
    ├── README.md                     # Default Vite template README
    ├── vite.config.js                # Default @vitejs/plugin-react config
    ├── public/vite.svg
    └── src/
        ├── App.jsx                   # Role switcher + home page (hardcoded crops, stats, testimonials)
        ├── App.css / index.css
        ├── main.jsx                  # Wraps App in LanguageProvider + imports leaflet.css
        ├── LanguageContext.jsx       # Active i18n context (en, hi, pa — NO Marathi)
        ├── i18n.js                   # Unused duplicate translation dictionary (en, hi, pa)
        ├── context/CartContext.jsx   # localStorage-backed cart state
        ├── data/cropsData.js         # Hardcoded 30-item catalog used by Buyer.jsx
        ├── data copy/cropsData.js    # Leftover backup copy (differs from data/cropsData.js by 246 lines)
        ├── pages/
        │   ├── Login.jsx             # Calls http://localhost:5001/api/auth/login
        │   ├── Signup.jsx            # Calls http://localhost:5001/api/auth/signup
        │   ├── Farmer.jsx            # Hardcoded mock listings & activity (no API calls)
        │   ├── FarmerOffers.jsx      # Hardcoded 2 mock offers; local state accept/reject/counter via alert/prompt
        │   ├── Buyer.jsx             # Uses static cropsData.js (nested duplicate CartProvider)
        │   ├── Analytics.jsx         # Hardcoded priceHistory, popularCrops, heatmapPoints + Leaflet/leaflet.heat
        │   ├── Cart.jsx              # Mock checkout collecting raw UPI/Card/CVV in state + alert()
        │   └── aboutus.jsx           # Unused, broken import path (../context/LanguageContext)
        └── components/
            ├── AIChatbot.jsx         # Regex keyword matcher with hardcoded stale 2024-25 MSP values
            ├── CartDrawer.jsx        # Slide-over cart drawer with alert() checkout
            ├── CartIcon.jsx          # Cart badge button
            ├── CropCard.jsx          # 956-line card with fake ratings/reviews/views/market-price + inline styles
            ├── CropDetailModal.jsx   # Unused modal with fabricated market price (price * 1.15)
            ├── CropListingModal.jsx  # Local-only form (9 hardcoded crop names, no API persistence)
            ├── FarmerMap.jsx         # Unused Leaflet map component
            ├── FilterBar.jsx         # Sort/price-range/location filter UI
            ├── FlyoutCart.jsx        # Duplicate unused left-side cart drawer
            ├── Footer.jsx            # Hardcoded stats & personal author contact info
            ├── LoadingSkeleton.jsx   # Simple skeleton placeholder
            ├── MapView.jsx           # Leaflet map with markers & React Popups
            ├── Navbar.jsx            # Search, cart icon, dark mode, en/hi/pa selector
            ├── QuoteModal.jsx        # Local-only quote request popup
            └── SearchSuggestions.jsx # Hardcoded suggestion list
```

---

## 2. Implemented Features vs. README Claims (Audit Areas A–D & F)

| README Claim / Audit Area | Status in Code | Evidence |
|---|---|---|
| **A. Farmer & Buyer Registration** | **Mocked / Non-functional** | `backend/routes/auth.js` hardcodes `farmer@demo.com` / `farmer123` and `buyer@demo.com` / `buyer123`, returning static `'demo-token'`. `POST /api/auth/signup` accepts any body, never hashes passwords, never writes to SQLite, and always returns `id: 3` and `'demo-token'`. `bcryptjs` and `jsonwebtoken` are never imported anywhere. |
| **A. Role Separation & Verification** | **Not implemented** | No server-side auth middleware, no role enforcement, no verification workflow or status. In `App.jsx`, anyone can click **"I am a Farmer"**, **"I am a Buyer"**, or **"Analytics"** to switch views client-side without signing in. `Login.jsx`/`Signup.jsx` redirect to `/?role=farmer` or `/?role=buyer`, which `App.jsx` never reads. |
| **B. Produce Listings** | **Read-only mock on backend; local-only UI** | `GET /api/crops` returns 28 seeded mock rows. No `POST`/`PUT`/`PATCH`/`DELETE /api/crops` routes exist. `Buyer.jsx` does not even call `/api/crops` (it reads static `frontend/src/data/cropsData.js`). `CropListingModal.jsx` only appends to local React state (lost on refresh), has no edit/delete wiring (`Edit` and `View Offers` buttons in `Farmer.jsx` have no `onClick`), no variety, no quality field, no harvest/availability date, no listing status selector, and no lat/lng fields. |
| **C. Buyer Requirements & Enquiries** | **Minimal mock UI only** | No procurement requirements board, no buyer location model, no database tables or API endpoints. `QuoteModal.jsx` collects `quantity`, `deliveryDate`, `phone`, `message`, and `CropCard.jsx` only logs it and fires `alert(...)` (it does not even pass it to `Buyer.jsx`'s unused `handleQuoteSubmit`). |
| **D. Offer & Negotiation Workflow** | **UI mock only; no persistence** | No backend endpoints or DB tables for offers, counter-offers, negotiation history, or transactions. `FarmerOffers.jsx` has 2 hardcoded offers; `handleAccept`, `handleReject`, and `handleCounter` mutate local React state and call `alert()`/`prompt()`. `Cart.jsx` simulates payment (including raw card number/expiry/CVV inputs) with `alert()`. |
| **E. Analytics & Price Intelligence** | **Fabricated static data** | `Analytics.jsx` renders SVG charts and a heatmap from hardcoded arrays (`priceHistory`, `popularCrops`, `heatmapPoints`), labeled `"Real-time market intelligence"` and `"Real geographic distribution across India"`. `CropCard.jsx` and `CropDetailModal.jsx` invent a fake "Market Price" (`crop.price * 1.15`, `"You save 15%"`), hardcoded ratings/review counts, and random view counts (`Math.floor(Math.random() * 300) + 50`). `AIChatbot.jsx` is regex matching against hardcoded 2024–25 MSP strings. |
| **F. Maps (OpenStreetMap + Leaflet)** | **Working UI prototype** | `MapView.jsx` and `Analytics.jsx` use `react-leaflet` + OpenStreetMap tiles (plus CartoDB dark tiles). No backend/PostGIS integration. |
| **F. Dark Mode, Responsive UI & i18n** | **Partially implemented** | Dark mode persists to `localStorage`. Translations exist in **duplicate** files (`LanguageContext.jsx` active, `i18n.js` unused) covering `en`, `hi`, and `pa` (**no Marathi**). Many strings remain hardcoded in English (e.g., `CropListingModal.jsx`, `Cart.jsx`, `QuoteModal.jsx`, `Analytics.jsx`). |
| **F. Backend & Frontend Connectivity** | **Broken / disconnected** | Only `Login.jsx:28` and `Signup.jsx:51` call `fetch()`, both hardcoded to `http://localhost:5001/api/auth/*`. Despite commit `81cdc7a` claiming Render backend integration, `Buyer.jsx` currently uses static `cropsData.js`. Furthermore, `backend/server.js` fails to start with the committed `backend/node_modules/` because `better-sqlite3` is missing from both `backend/node_modules/` and `backend/package-lock.json`. |
| **F. Error Handling** | **Minimal** | Only `GET /api/crops` has a `try/catch` returning HTTP 500. Frontend relies heavily on `alert()` / `prompt()` and `console.log()`. No React error boundary. `aboutus.jsx` has a broken import path. |

---

## 3. Database Schema (Audit Area E)

**Actual Technology:** SQLite file committed directly at `backend/database/cropconnect.db` (28,672 bytes).  
**Migration / Initialization Approach:** **None.** No migration tool or versioned scripts. Three conflicting ad-hoc scripts exist:
- `backend/database/db.js` (uses `sqlite3`, defines `users` with `fullName, phone, location` — **mismatches actual DB**).
- `backend/database/insertCrops.js` (uses `sqlite3` + `sqlite`, runs `DROP TABLE IF EXISTS crops` without `lat`/`lng`).
- `database/db.js` at repo root (uses `better-sqlite3`, runs `DROP TABLE IF EXISTS crops` with default Delhi coords `28.6139, 77.2090`).

### Actual Tables in `backend/database/cropconnect.db`

| Table | Rows | Columns (`name TYPE constraints`) | PK | FKs | Indexes |
|---|---:|---|---|---|---|
| `users` | **0** | `id INTEGER PRIMARY KEY AUTOINCREMENT`, `name TEXT NOT NULL`, `email TEXT UNIQUE NOT NULL`, `password TEXT NOT NULL`, `role TEXT DEFAULT 'farmer'`, `createdAt DATETIME DEFAULT CURRENT_TIMESTAMP` | `id` | **None** | `sqlite_autoindex_users_1` (`email` UNIQUE) |
| `crops` | **28** | `id INTEGER PRIMARY KEY AUTOINCREMENT`, `name TEXT NOT NULL`, `price INTEGER NOT NULL`, `quantity INTEGER NOT NULL`, `unit TEXT DEFAULT 'quintal'`, `farmer TEXT NOT NULL`, `location TEXT NOT NULL`, `category TEXT DEFAULT 'grains'`, `image TEXT`, `createdAt DATETIME DEFAULT CURRENT_TIMESTAMP`, `lat REAL`, `lng REAL` | `id` | **None** | **None** |
| `sqlite_sequence` | 1 | SQLite internal autoincrement tracker | — | — | — |

**Key schema deficiencies:**
- No `offers`, `negotiations`, `messages`, `buyer_requirements`, `orders`, `payments`, `verifications`, or `audit_log` tables.
- No relational link between `crops` and `users` (`farmer` is a plain `TEXT` name).
- Prices are stored as `INTEGER` (no currency or decimal precision); no `CHECK` constraints on `price >= 0`, `quantity >= 0`, or allowed `role`/`category`/`unit` values.
- No `variety`, `quality_grade`, `status`, `harvest_date`, `updated_at`, or `PostGIS` geometry column.
- The 28 rows in `crops` are hardcoded fake farmer listings with external stock image URLs (including Shutterstock, iStock, Dreamstime, Freepik, and Bing thumbnail URLs).

---

## 4. Important API Endpoints

There are **only 4 endpoints** in the entire backend (`backend/server.js` + `backend/routes/auth.js`):

| Method & Path | Auth Required | Behavior | Notes |
|---|---|---|---|
| `POST /api/auth/login` | None | Compares `req.body` against two hardcoded demo accounts (`farmer@demo.com` / `buyer@demo.com`) | Returns static `'demo-token'`. Does not query DB or use `bcrypt`/`jwt`. |
| `POST /api/auth/signup` | None | Echoes `fullName`, `email`, `role` with static `id: 3` and `'demo-token'` | Does not validate input, hash password, or insert into DB. |
| `GET /api/test` | None | Returns `{ "message": "Backend is working!" }` | Basic health probe. |
| `GET /api/crops` | None | Runs `SELECT * FROM crops ORDER BY createdAt DESC` via `better-sqlite3` | No pagination, filtering, search, or projection. |

**Missing endpoints:** No `POST/PUT/DELETE /api/crops`, no `/api/offers`, no `/api/requirements`, no `/api/orders`, no `/api/users`, no `/api/analytics`, no `/api/health` checking DB status.

---

## 5. Security Weaknesses (Audit Area G)

| Severity | Finding | Location |
|---|---|---|
| **Critical** | **Authentication bypass / fake auth:** Hardcoded plaintext credentials in source; static `'demo-token'` returned for all logins and signups; zero token verification middleware anywhere. | `backend/routes/auth.js:8-35` |
| **Critical** | **No access control or role separation:** Any unauthenticated user can access Farmer, Buyer, and Analytics dashboards via client-side state. Signup accepts arbitrary `role` directly from `req.body` without server-side validation. | `frontend/src/App.jsx:117-131`, `backend/routes/auth.js:29-34` |
| **High** | **Raw payment card & CVV collection in frontend state:** Payment modal accepts 16-digit card number, MM/YY expiry, and CVV directly into React state without a PCI-compliant payment provider SDK (no tokenization). | `frontend/src/pages/Cart.jsx:10-14, 634-690` |
| **High** | **Zero server-side input validation:** No schema validation (e.g., Zod/Joi/Pydantic), no type checks, no length/range limits, no rate limiting, no request body limits. Unchecked destructuring of `req.body` in `auth.js`. | `backend/routes/auth.js:6,29` |
| **Medium** | **DOM XSS risk pattern in Leaflet popup HTML:** `Analytics.jsx:38` uses HTML template string interpolation inside `marker.bindPopup(...)`. Safe *only* because current data is hardcoded; unsafe if connected to user/API data without escaping. | `frontend/src/pages/Analytics.jsx:38` |
| **Medium** | **HTTP (cleartext) API URLs & hardcoded localhost:** Frontend calls `http://localhost:5001` directly without env vars or HTTPS enforcement. | `frontend/src/pages/Login.jsx:28`, `Signup.jsx:51` |
| **Medium** | **Supply-chain / reproducibility & committed `node_modules`:** 2,167 dependency files committed directly to Git; `.gitignore` is UTF-16LE (broken on some tools) and lacks `backend/node_modules/` and `.env` rules. `backend/package-lock.json` is out of sync with `backend/package.json`. | Root `.gitignore`, `backend/node_modules/`, `backend/package-lock.json` |
| **Medium** | **External unverified image & CDN hotlinking:** Hardcoded URLs pointing to third-party stock sites (watermarked/hotlinked) and `cdnjs.cloudflare.com`/`raw.githubusercontent.com` without SRI hashes. | `cropsData.js`, `MapView.jsx:9-19`, `FarmerMap.jsx:9-19` |
| **Low** | **CORS configured with `credentials: true` and hardcoded Vercel origin:** `origin: ['http://localhost:5173', 'https://cropconnect-gamma.vercel.app']`. | `backend/server.js:16-19` |
| **Low** | **Tokens & user objects stored in `localStorage`:** Vulnerable to exfiltration if any XSS occurs. | `Login.jsx:43-44`, `Signup.jsx:70-71` |
| **Info** | **SQL injection:** Current single SQL query (`GET /api/crops`) is static and `updateSpecificImages.js`/`insertCrops.js` use parameterized queries (`?`). No active SQLi vulnerability was found, though no query layer/ORM exists to prevent future mistakes. | `backend/server.js:40`, `insertCrops.js:75` |
| **Info** | **Exposed secrets:** Scan of all non-`node_modules` files and Git history (`*.env*`, `.env*`) found **no committed `.env` files, API keys, or cloud/JWT secrets** — only hardcoded demo credentials (`farmer123`, `buyer123`) and the author's personal phone/email/social links in `Footer.jsx`. | Entire repo & Git history |

---

## 6. Dependency & Licensing Concerns (Audit Area H)

### License Discrepancies
- **Root `LICENSE`:** `MIT License` (`Copyright (c) 2026 Sumit Kumar`).
- **Root `package.json`:** **No `license` field.**
- **`backend/package.json`:** Declares **`"license": "ISC"`** — conflicts with root `LICENSE` (MIT).
- **`frontend/package.json`:** `"private": true`, **no `license` field.**
- **Third-party stock images:** `cropsData.js` and `cropconnect.db` link to copyrighted/watermarked images from Shutterstock, iStock, Dreamstime, Freepik, and Bing thumbnails — **cannot be reused legally**.

### Direct Dependencies & Lockfile Audit

| Manifest | Direct Dependencies (Declared) | Lockfile Status | License Findings |
|---|---|---|---|
| **Root `package.json`** | `leaflet.heat@^0.2.0` | `package-lock.json` v3 (2 pkgs total) — `leaflet.heat` has **no `license` field** in lockfile or its own `package.json` | Inspected `node_modules/leaflet.heat/LICENSE` directly: **BSD-2-Clause** (Vladimir Agafonkin, 2014). |
| **`backend/package.json`** | `bcryptjs@^3.0.3`, `better-sqlite3@^9.0.0`, `cors@^2.8.5`, `dotenv@^16.3.1`, `express@^4.18.2`, `jsonwebtoken@^9.0.3`; dev: `nodemon@^3.0.1` | **Out of sync!** `backend/package-lock.json` v3 (234 pkgs) contains **0 matches for `better-sqlite3`**, and instead pins `sqlite@5.1.1` (MIT) and `sqlite3@5.1.7` (BSD-3-Clause). `backend/node_modules/` also lacks `better-sqlite3`. | Direct deps: `bcryptjs` (BSD-3-Clause), `cors` (MIT), `dotenv` (BSD-2-Clause), `express` (MIT), `jsonwebtoken` (MIT), `nodemon` (MIT). Transitive notable dual-licenses: `expand-template@2.0.3` (`MIT OR WTFPL`), `rc@1.2.8` (`BSD-2-Clause OR MIT OR Apache-2.0`). |
| **`frontend/package.json`** | `leaflet@^1.9.4`, `react@^19.2.0`, `react-dom@^19.2.0`, `react-leaflet@^5.0.0`; dev: `@eslint/js`, `@types/react`, `@types/react-dom`, `@vitejs/plugin-react`, `eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`, `globals`, `vite` | `frontend/package-lock.json` v3 (210 pkgs) | **`react-leaflet@5.0.0` and `@react-leaflet/core@3.0.0` use `Hippocratic-2.1`!** This is an ethical-source license, **not OSI-approved open source**, and imposes behavioral/use restrictions requiring legal review before commercial/production use. `caniuse-lite` is `CC-BY-4.0` (attribution required). Remaining direct deps are MIT / BSD-2-Clause. |

> **Important:** The root MIT license covers only the author's own code and does **not** override `Hippocratic-2.1` (`react-leaflet`), `CC-BY-4.0` (`caniuse-lite`), or third-party copyrighted image URLs.

---

## 7. Features Suitable for SGWTV (Design Inspiration Only)

Because CropConnect uses plain JS React + Express + SQLite (incompatible with SGWTV's React + TypeScript + FastAPI + Supabase/PostGIS stack) and violates SGWTV's data integrity rules, **no code should be copied directly**. However, a few **UI/UX patterns** are reasonable references:

- **Marketplace filter controls concept** (`FilterBar.jsx`: sort order, price range min/max, location text filter, category pills).
- **Grid vs. Map view toggle** (`Buyer.jsx` + `MapView.jsx`: Leaflet with OpenStreetMap attribution and declarative React `<Popup>` components rather than raw HTML strings).
- **Farmer listing modal field structure** as a minimal baseline to expand (needs variety, grade, harvest/availability dates, coarse location picker, status, and backend persistence).
- **SVG price-trend chart layout concept** (`Analytics.jsx`'s `PriceTrendChart` visual design — *only* if driven by real, provenance-tracked AGMARKNET data from FastAPI with proper reporting dates and empty/stale states).

---

## 8. Features We Should Build Ourselves (Aligned with SGWTV Rules)

1. **Authentication, RBAC & Verification:** Supabase Auth + FastAPI JWKS verification + immutable role table (`farmer`, `retailer`, `verifier`, `admin`) + explicit verification records and badges derived only from completed verifications (never self-assigned roles).
2. **Relational Database Schema & Migrations:** Versioned SQL migrations in `supabase/migrations/` with PostgreSQL + PostGIS (`geography(Point, 4326)` + GiST), FK relationships, `CHECK` constraints, numeric/decimal money types, `created_at`/`updated_at`, and strict Row Level Security (RLS) on every table.
3. **Produce Listings (Full CRUD):** Real persistence, commodity + variety + grade/quality + unit + harvest/availability dates + coarse public location (protecting exact farm coordinates) + listing lifecycle status (`draft`, `active`, `reserved`, `sold`, `expired`).
4. **Buyer Procurement Requirements & Enquiries:** First-class tables and APIs for buyer demand posts (commodity, variety, quantity, quality spec, target location, delivery window).
5. **Offer & Negotiation Engine:** Server-side state machine (`pending`, `countered`, `accepted`, `rejected`, `withdrawn`, `expired`), immutable negotiation history table, concurrency-safe quantity reservation, and order lifecycle tracking.
6. **Market Intelligence & Data Provenance:** Backend-only AGMARKNET ingestion (`data.gov.in`) retaining raw payloads, reporting dates, retrieval timestamps, and licences — never fake price comparisons (`price * 1.15`), never mock charts, never random view counts.
7. **Localization (`en`, `mr`, `hi`):** Structured locale files in `frontend/src/locales/{en,mr,hi}` with Marathi support (missing in CropConnect) and tracking of unreviewed translations.
8. **Payments (if in scope later):** Integrate a PCI-DSS-compliant gateway SDK (never collect raw card numbers or CVV in app state).
9. **AI Assistant (only after evaluation):** Documented model licence, grounded strictly in stored backend data, clearly labeled AI-generated, never inventing or calculating prices.

---

## 9. Component-by-Component Reuse Decision

| Component | Decision | Rationale |
|---|---|---|
| Backend (`server.js`, `routes/auth.js`) | **REJECTED** | Hardcoded demo auth, static `'demo-token'`, zero validation/authorization, wrong stack (Express/SQLite vs. FastAPI/Supabase), cannot start due to missing `better-sqlite3`. |
| Database (`cropconnect.db`, `database/db.js`, `insertCrops.js`) | **REJECTED** | SQLite with 2 flat tables, 0 FKs, 0 users, 28 fake rows, conflicting init scripts, schema drift vs. actual `.db` file, watermarked external image URLs. |
| Auth UI (`Login.jsx`, `Signup.jsx`) | **REJECTED** | Hardcoded `localhost:5001`, fake token in `localStorage`, broken redirect (`/?role=...` unread by `App.jsx`), no Supabase Auth integration. |
| Farmer Dashboard & Offers (`Farmer.jsx`, `FarmerOffers.jsx`) | **REJECTED** | 100% hardcoded mock state, dead buttons, `alert()`/`prompt()` negotiation flow, no persistence or history. |
| Cart & Payment (`Cart.jsx`, `CartContext.jsx`, `CartDrawer.jsx`, `FlyoutCart.jsx`) | **REJECTED** | Raw card number/CVV collection (PCI-DSS risk), duplicate nested `CartProvider` bug, fake `alert()` checkout, duplicate unused drawer components. |
| Data & Chatbot (`cropsData.js`, `data copy/`, `AIChatbot.jsx`, `aboutus.jsx`) | **REJECTED** | Fabricated listings/ratings/stats/team, copyrighted stock URLs, stale hardcoded MSP regex bot, broken unused `aboutus.jsx`. |
| Crop Cards & Detail Modal (`CropCard.jsx`, `CropDetailModal.jsx`) | **REJECTED** | Violates SGWTV data integrity rules (`price * 1.15` fake market price, hardcoded ratings/reviews, `Math.random()` view counts, `'1234567890'` fallback phone), 956-line inline-style monolith. |
| Listing Modal (`CropListingModal.jsx`) & Quote Popup (`QuoteModal.jsx`) | **CONDITIONAL** | UI field layout only as rough inspiration for SGWTV forms; must be rebuilt in TypeScript with FastAPI validation, i18n, variety/quality/status/availability fields, and proper error handling. |
| Marketplace Filter Bar (`FilterBar.jsx`) | **CONDITIONAL** | Clean conceptual reference for filter controls; rebuild in TypeScript with URL/query-synced server-side filtering and EN/MR/HI locale keys. |
| Maps (`MapView.jsx`, `FarmerMap.jsx`, `Analytics.jsx` map) | **CONDITIONAL** | **Do not reuse code directly** (note `react-leaflet` is `Hippocratic-2.1` — review license or use plain `leaflet` BSD-2-Clause directly!). Safe pattern reference: OSM attribution + React Popup (avoid `Analytics.jsx`'s HTML template string `bindPopup`). |
| Analytics SVG Chart (`PriceTrendChart` in `Analytics.jsx`) | **CONDITIONAL** | Visual layout idea only; discard all hardcoded `priceHistory`/`popularCrops`/`heatmapPoints` and rebuild against real provenance-tracked backend data with honest empty/stale states. |
| i18n (`LanguageContext.jsx`, `i18n.js`) | **REJECTED** | Duplicated files, lacks Marathi (`mr`), non-standard interpolation, hardcoded strings across pages. |

*Note: Zero components are rated `APPROVED` for direct code reuse.*

---

## Concise Recommendation

**Do not adopt or copy code from `sumit92669/CropConnect` into SGWTV – Mandi Mitra Annadata.** CropConnect is a student hackathon UI prototype with mocked authentication (`'demo-token'`), hardcoded frontend datasets, fabricated pricing/analytics metrics, an unnormalized 2-table SQLite file with no FKs/migrations, an out-of-sync backend dependency lockfile (`better-sqlite3` missing), a PCI-unsafe mock card form, conflicting licenses (`MIT` root vs. `ISC` backend vs. `Hippocratic-2.1` on `react-leaflet`), and no Marathi support. Use it solely as a lightweight **UX/layout reference** (filter bar, grid/map toggle, basic modal structure) and build SGWTV cleanly on our approved FastAPI + Supabase (PostgreSQL/PostGIS/RLS) + React/TypeScript architecture.
