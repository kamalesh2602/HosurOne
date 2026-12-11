# AGENTS.md

Guidance for coding agents working in the **HosurOne** repository (`hosurone`).

HosurOne ("Your Region. Your Community. One Portal.") is a non-commercial civic and regional information portal for the Greater Hosur region in Krishnagiri District, Tamil Nadu, India (Hosur City, SIPCOT, Mookandapalli, Bagalur, Mathigiri, Kelamangalam, Denkanikottai, Shoolagiri, Berigai, Anchetty, and Thally).

---

## 1. Repository Structure

All packages use ES modules (`"type": "module"`). Root `package.json` only holds convenience scripts; `backend/` and `frontend/` manage their own dependencies independently.

```text
HosurOne/
├── data/                   # Canonical curated JSON datasets (primary source of truth)
│   ├── atms.json
│   ├── banks.json
│   ├── contacts.json
│   ├── government.json
│   ├── hospitals.json
│   └── places.json
├── scripts/
│   └── validateData.js     # Dataset syntax, schema, ID uniqueness, URL, date, and bounds validator
├── backend/                # Node.js + Express + Mongoose API
│   ├── src/
│   │   ├── app.js          # Express app, CORS, rate limiter, middleware, /api mount
│   │   ├── server.js       # Server entrypoint
│   │   ├── config/         # env.js (dotenv), db.js (resilient MongoDB connection)
│   │   ├── data/           # Internal fallback JSON datasets (lower priority than root data/)
│   │   ├── middleware/     # auth, error, notFound, rateLimiter
│   │   ├── modules/        # auth, banks, directory, government, submissions, weather
│   │   ├── routes/         # index.js (/api/health and module routers)
│   │   └── utils/          # dataLoader.js, weatherCodes.js
│   └── tests/              # node --test integration suites (*.test.js)
├── frontend/               # React 19 + Vite + Tailwind CSS v4 + Leaflet SPA
│   ├── src/
│   │   ├── components/     # common/, home/, layout/, map/
│   │   ├── context/        # AuthContext.jsx
│   │   ├── pages/          # Home, WeatherPage, LocalDirectoryPage, BankPage, ExplorePage, etc.
│   │   ├── services/       # API clients (*Api.js) isolating network calls from UI
│   │   └── App.jsx         # Router and global SuggestModal state
│   ├── .oxlintrc.json      # oxlint config (react, oxc plugins)
│   └── vite.config.js      # Vite + Tailwind plugin + /api proxy to localhost:5000
├── CONTRIBUTING.md
├── DATA_GUIDELINES.md
└── Readme.md
```

---

## 2. Setup, Run, and Verification Commands

Install dependencies inside each package before running tests, linting, or builds:

```bash
npm --prefix backend install
npm --prefix frontend install
```

### Environment Configuration
- Backend: copy `backend/.env.example` to `backend/.env` if customizing values. `MONGODB_URI` may remain empty—the backend runs in stateless/in-memory fallback mode when MongoDB is unconfigured or unreachable. Defaults: `PORT=5000`, `CLIENT_URL=http://localhost:5173`, `WEATHER_PROVIDER=openmeteo`, `WEATHER_LAT=12.7409`, `WEATHER_LON=77.8253`, `WEATHER_CACHE_TTL=600`.
- Frontend: copy `frontend/.env.example` to `frontend/.env` (`VITE_API_BASE_URL=http://localhost:5000/api`). In dev mode, `frontend/vite.config.js` also proxies `/api` requests to `http://localhost:5000`.

### Scripts (run from repository root)
- **Validate datasets:** `npm run validate:data` (runs `node scripts/validateData.js`)
- **Run backend tests:** `npm test` (runs `npm --prefix backend test` → `node --test tests/**/*.test.js`)
- **Run backend dev server:** `npm run dev:backend` (runs `node --watch src/server.js` on port `5000`)
- **Run frontend dev server:** `npm run dev:frontend` (runs Vite on port `5173`)
- **Build frontend:** `npm run build` (runs `vite build` in `frontend/`)
- **Lint frontend:** `npm --prefix frontend run lint` (runs `oxlint`)

---

## 3. Architecture & Code Conventions

### Backend (`backend/src/`)
- **Dual-mode persistence:** Never assume MongoDB is connected. Services (`government.service.js`, `bank.service.js`, `submission.service.js`, `auth.service.js`) check `mongoose.connection.readyState === 1` and fall back to curated JSON datasets or in-memory `Map` stores. New features and tests must work without a live MongoDB instance.
- **Data loading priority (`backend/src/utils/dataLoader.js`):** `CANDIDATE_DIRS` resolves root `data/` before `backend/src/data/`. Always treat root `data/*.json` as the primary dataset (and keep `backend/src/data/` consistent if modifying seed records).
- **Module layout:** Keep routes (`*.routes.js`), HTTP handlers (`*.controller.js`), business logic (`*.service.js`), and Mongoose schemas (`*.model.js`) separated inside `backend/src/modules/<domain>/`.
- **Auth & roles (`auth.middleware.js`, `user.model.js`):** Supported roles are `guest`, `member`, `verified_contributor`, and `admin`, with account status `active` or `suspended`.
- **Duplicate protection (`submission.service.js`):** Submissions are checked against curated records using case-insensitive name + category/locality matching and Haversine proximity (`< 50m`). Preserve these checks.
- **API conventions:** Mount endpoints under `/api` in `backend/src/routes/index.js`. Return structured JSON `{ success, data }` / `{ success: false, error: { message, status } }` and route errors through `error.middleware.js` (stack traces are omitted when `NODE_ENV=production`). Note that `app.js` configures CORS methods explicitly (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`) and a 120 req/min IP rate limiter.

### Frontend (`frontend/src/`)
- **Service isolation:** Keep `fetch` calls and response parsing inside `frontend/src/services/*Api.js`, not directly inside page or UI components.
- **Maps & OpenStreetMap (`frontend/src/components/map/`):** `LocationPicker.jsx` and `MapView.jsx` use Leaflet with OpenStreetMap tiles. Keep community submissions internal to HosurOne; never automate edits or submissions to external OpenStreetMap APIs.
- **Linting:** Follow `.oxlintrc.json` rules (`react/rules-of-hooks` is an error; `react/only-export-components` is a warning).

---

## 4. Data Quality & Anti-Fabrication Policy (Strict)

Refer to `DATA_GUIDELINES.md` and `data/README.md` before modifying any dataset.

1. **Zero Fabrication:** Never invent, guess, or synthesize phone numbers, addresses, IFSC/MICR codes, opening hours, URLs, or GPS coordinates. If a field is unverified, omit it or leave it blank.
2. **Permanent Prefixed IDs:** Keep `id` values immutable once published (`gov-`, `bank-`, `hosp-`, `atm-`, `place-`, `cont-` prefixes).
3. **Dual-Schema Compatibility:** Maintain synchronized flat and nested/alias fields where used (`latitude`/`longitude` and `coordinates: { latitude, longitude }`, `phone` and `contact`, `sourceUrl` and `officialSource`), matching `dataLoader.js` normalization.
4. **Format & Bounds:**
   - `sourceUrl` / `officialSource` / `website` must start with `http://` or `https://`.
   - `lastVerified` must use `YYYY-MM-DD`.
   - Coordinates in `DATA_GUIDELINES.md` span `12.40°N–13.00°N`, `77.60°E–78.20°E` (and `scripts/validateData.js` warns outside `12.0°N–13.5°N`, `77.0°E–78.5°E`).
   - Never publish private personal phone numbers.

---

## 5. Verification Checklist Before Finishing

Run the checks relevant to your changes:
- **Any changes to `data/*.json` or `backend/src/data/*.json`:** Run `npm run validate:data` and confirm `0` errors.
- **Backend changes:** Run `npm test` (requires `backend` dependencies installed).
- **Frontend changes:** Run `npm --prefix frontend run lint` and `npm run build` (requires `frontend` dependencies installed).
