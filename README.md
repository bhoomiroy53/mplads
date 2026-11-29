# MPLADS Insight

MPLADS Insight is a full-stack project oversight and expenditure review application for Member of Parliament Local Area Development Scheme (MPLADS) works. It combines a React dashboard, a FastAPI application, a SQLite data store, and a hybrid rules-and-ML risk analysis pipeline. The backend serves both the JSON API and the compiled frontend from one origin.

[![Deploy on Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/bhoomiroy53/mplads)

> **Public demo:** The Render Blueprint starts in demo mode and uses synthetic sample records. The demo is shared and editable, and its local database is ephemeral. Do not enter real, sensitive, or operational government records.

## What it does

- Presents project, regional, sector, fund-utilization, and risk dashboards.
- Tracks sanctions, initial estimates, physical progress, itemized payments, and completed-asset handovers.
- Flags potential schedule, expenditure, estimate, duplicate-work, and peer-group anomalies for human review.
- Manages alert review notes and project activity history.
- Imports and exports project registers as CSV, with scope checks and transactional validation.
- Provides Ministry, state, district, and constituency-scoped accounts; constituency/MP accounts are read-only.

## Architecture

![MPLADS Insight runtime architecture: browser, React client, FastAPI API, analysis engine, and SQLite data store](mplads-insight/docs/architecture.svg)

### Runtime and request flow

1. A browser loads the React production bundle from the same FastAPI origin. In development, Vite serves the frontend and proxies `/api` requests to FastAPI.
2. The frontend API helper sends same-origin requests with cookies. Mutating requests also send the session-bound `X-CSRF-Token`.
3. FastAPI middleware checks cross-origin writes, applies security headers, and marks API responses `no-store`.
4. Route handlers authenticate the session, apply role and geographic-scope checks, validate request models, then perform domain operations.
5. SQLite persists application state. Project changes that affect risk trigger a fresh analysis in the same serialized write path; Ministry users can also run analysis explicitly.
6. FastAPI serves `/assets/*` from the production build and returns the application entry point for frontend routes.

### Main building blocks

| Area | Implementation | Responsibility |
| --- | --- | --- |
| Browser UI | `mplads-insight/src/App.jsx`, `components.jsx`, `forms.jsx` | Dashboard, project register/detail, alerts, analytics, data tools, reports, and workspace settings |
| API client | `mplads-insight/src/api.js` | Same-origin fetch, cookies, CSRF header, JSON/form handling, and user-facing API errors |
| API and application rules | `mplads-insight/backend/main.py` | Authentication endpoints, validation, permissions, project workflows, CSV, reporting, and static-file fallback |
| Identity and authorization | `mplads-insight/backend/security.py` | Password hashing, session lookup, CSRF verification, role requirements, and row-scope predicates |
| Persistence | `mplads-insight/backend/db.py` | SQLite schema, foreign keys, WAL mode, transaction lifecycle, and audit writes |
| Analysis | `mplads-insight/backend/analysis.py` | Feature preparation, deterministic model fitting, risk reasons, scores, alert state, and run history |
| Demo data / bootstrap | `mplads-insight/backend/seed.py` | Demo users and synthetic project records, or initial administrator provisioning |
| Production image | `mplads-insight/Dockerfile` | Builds the React bundle with Node, installs the Python service, then runs the service as an unprivileged user |
| Verification | `mplads-insight/tests/test_workflows.py` | Authentication, scope permissions, project workflows, import atomicity, alert review, and exports |

### Application data model

The SQLite database is created and minimally migrated when the FastAPI lifespan starts. Foreign-key enforcement and WAL mode are enabled. Database files live at `DATA_DIR/insight.sqlite3`.

| Table | Contents and relationships |
| --- | --- |
| `users` | Account identity, password hash, role, and optional geographic scope |
| `sessions` | Hashed session token, user reference, CSRF secret, and expiry |
| `projects` | Work register, sanction and expenditure totals, completion, location, calculated risk, and provenance |
| `payments` | Individual payment entries linked to a project; payment references are unique |
| `assets` | Optional handover record linked one-to-one with a completed project; asset references are unique |
| `alerts` | Current active/inactive risk case for a project |
| `reviews` | Append-only reviewer decisions and notes linked to an alert |
| `audit` | Activity records for project, access, analysis, and review operations |
| `analysis_runs` | Timestamped run summaries and model version |

SQLite is appropriate for this small, single-process demonstration deployment. The app serializes write-and-analysis operations with a process-local lock and the container runs one Uvicorn worker. This is not a horizontally scaled or high-concurrency database design.

### API surface

All application endpoints are under `/api`. Interactive OpenAPI documentation is disabled in the application.

| Group | Routes | Purpose |
| --- | --- | --- |
| Health and configuration | `GET /api/health`, `GET /api/config` | Service health and frontend runtime configuration |
| Session | `POST /api/auth/login`, `POST /api/auth/demo`, `GET /api/auth/me`, `POST /api/auth/logout` | Sign-in, demo role selection, current session, and sign-out |
| Project data | `GET /api/options`, `GET /api/projects`, `GET /api/projects/{id}`, `POST /api/projects`, `PATCH /api/projects/{id}/progress` | Scoped register, details, and project changes |
| Financial / asset records | `POST /api/projects/{id}/payments`, `POST /api/projects/{id}/asset` | Record a payment or completed-asset handover |
| Dashboards and cases | `GET /api/overview`, `GET /api/alerts`, `POST /api/alerts/{id}/review` | Aggregates, active cases, and review history |
| Risk analysis | `GET /api/analysis`, `POST /api/analysis/run` | Model metadata/history and Ministry-triggered analysis |
| Data exchange | `GET /api/import/template`, `POST /api/import`, `GET /api/export` | CSV template, validated batch import, filtered register export |
| Governance | `GET /api/audit`, `GET /api/users`, `POST /api/users` | Scoped audit feed and Ministry account administration |

The API uses Pydantic models for input validation. Project imports accept UTF-8 CSV files up to 5 MB and 1,000 project rows. The complete file is validated before any imported record is committed. Duplicate rows within a file and projects already in the register are rejected.

### Risk analysis and review lifecycle

For each project, the analysis engine creates features from log sanctioned cost, expenditure-to-sanction ratio, physical completion, overdue days, and expenditure-to-progress gap. It adds rule-based reasons for:

- expenditure overrun and sanction-to-estimate variance;
- overdue completion and spending/progress mismatch;
- similar project names at the same state, district, and location;
- unusually high sanctioned cost relative to a sufficiently populated sector;
- Isolation Forest outliers and distance from K-Means clusters.

For fewer than 10 projects, the model-based signals are skipped and rules still run. At 10 or more projects, robust-scaled features feed a seeded Isolation Forest and K-Means model. The same dataset and analysis date produce deterministic model fitting. Reason points are summed and capped at 99; scores of 35+ are Medium and 65+ are High. These are prioritization signals, not findings of wrongdoing or a validated predictive model. Reviewers must verify the underlying records.

An analysis updates project risk and current alert state, then appends an `analysis_runs` summary. Review decisions are stored separately as review records and included in project/audit history.

### Identity and request security

- Passwords use PBKDF2-HMAC-SHA256 with a per-password random salt and 310,000 iterations.
- Session tokens are random, stored in the database as SHA-256 hashes, and expire after eight hours.
- The session cookie is HTTP-only and SameSite strict; `SECURE_COOKIES=true` marks it Secure for HTTPS.
- Unsafe requests require the CSRF token associated with that session.
- Server-side scope predicates restrict state, district, and constituency records. MP accounts cannot write; Ministry-only operations are explicitly guarded.
- The middleware applies CSP, frame, MIME-sniffing, referrer, and permissions headers.
- `DEMO_MODE=true` exposes role selection and shared synthetic records; it is for demonstrations only, never private data.

## Public demo deployment on Render

The root [`render.yaml`](render.yaml) Blueprint builds the Docker app from `mplads-insight/`, enables synthetic demo mode, sets secure cookies, and uses `/tmp/mplads-demo` for the database.

1. Open the [Render Blueprint deploy page](https://render.com/deploy?repo=https://github.com/bhoomiroy53/mplads) and sign in to Render.
2. Connect `bhoomiroy53/mplads`, review the `mplads-insight-demo` web service, and apply the Blueprint.
3. Wait for the first Docker build to finish. Render will display the generated `*.onrender.com` address; open it and verify the app and `/api/health`.
4. Enable automatic deploys from `main` in the Render service settings if they are not enabled.

The free demo uses ephemeral local storage: edits are shared between visitors while the instance remains alive, and may be lost when Render restarts or redeploys it. The free instance may also spin down when idle. This setup is intentionally not a durable data service.

### Self-hosted or private deployment

For real records, use `DEMO_MODE=false`, provision `ADMIN_EMAIL` and a unique `ADMIN_PASSWORD` (at least 12 characters) through the host's secret manager, and mount a persistent, access-controlled volume at `/data`. Configure HTTPS and `SECURE_COOKIES=true`, back up SQLite consistently, and verify restore procedures. Use one application worker for this SQLite setup. Do not make a public demo's shared demo account a private-data boundary.

Build and run locally with Docker from the repository root:

```powershell
docker build -t mplads-insight .\mplads-insight
docker run --name mplads-insight -p 127.0.0.1:7860:7860 `
  -e DEMO_MODE=true -e DATA_DIR=/data `
  mplads-insight
```

For a private deployment, use a persistent volume and supply `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `SECURE_COOKIES=true` instead of enabling demo mode.

### Configuration

| Variable | Default / use |
| --- | --- |
| `DEMO_MODE` | `false`. `true` seeds synthetic records and enables unauthenticated demo-role selection. |
| `DATA_DIR` | `data/private` in private mode, or `data` in demo mode. Container uses `/data`; the Render demo overrides this with `/tmp/mplads-demo`. |
| `ADMIN_EMAIL` | Optional initial Ministry administrator email in private mode. |
| `ADMIN_PASSWORD` | Optional initial administrator password; must be at least 12 characters. Never commit it. |
| `ADMIN_NAME` | Optional administrator display name. |
| `SECURE_COOKIES` | `false` in local source runs; Docker defaults to `true`. Set `true` behind HTTPS. |
| `DEV_ORIGIN` | Optional exact development origin accepted for write requests through Vite's proxy. |

## Local setup and verification

Requirements: Python 3.11 and Node.js 22.12+ or 24+. On Windows, double-click `mplads-insight/Launch MPLADS Insight.cmd` to install dependencies, build the frontend, and start the local demo at `http://127.0.0.1:7860`.

From the repository root, run backend tests and build the frontend:

```powershell
Set-Location .\mplads-insight
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
npm ci
npm run build
```

For frontend development, start FastAPI with `DEMO_MODE=true` and `DEV_ORIGIN=http://127.0.0.1:5173`, then run `npm run dev`. Vite proxies `/api` to `http://127.0.0.1:7860`.

## Accounting assumptions and limitations

- Imported opening expenditure is represented as one opening-balance payment at the supplied start date. Historical trends inherit this assumption. For an exact payment timeline, import with zero expenditure and record dated payments.
- CSV amounts are INR and dates are ISO-8601. `estimated_cost` is optional. Import constraints and field requirements are enforced by the API model.
- The demo data is synthetic and pre-seeded; public MPLADS data feeds and external government system integrations are not included.
- Risk-model accuracy has not been evaluated against official MPLADS outcomes. Model output should support, not replace, evidence-led human review.
- SQLite and a single application process are intended for a prototype/demo or modest single-instance use, not a multi-region or high-availability production system.
