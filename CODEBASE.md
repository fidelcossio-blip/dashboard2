# GM2 People Dashboard — Codebase Documentation

This document covers everything a developer or manager needs to understand, deploy, and extend the **GM2 People Dashboard**. It is intended for TELUS agencies that will adapt and operate this app on Gizmos.

---

## Table of Contents

1. [What the app does](#1-what-the-app-does)
2. [Tech stack & platform](#2-tech-stack--platform)
3. [Repository file map](#3-repository-file-map)
4. [How Gizmos works](#4-how-gizmos-works)
5. [Authentication & role model](#5-authentication--role-model)
6. [Database schema](#6-database-schema)
7. [Backend (worker.js) — full API reference](#7-backend-workerjs--full-api-reference)
8. [Frontend (index.html) — architecture](#8-frontend-indexhtml--architecture)
9. [API adapter (api-adapter.js)](#9-api-adapter-api-adapterjs)
10. [Import / Export system](#10-import--export-system)
11. [Issue tier system (criticality logic)](#11-issue-tier-system-criticality-logic)
12. [Customizing for a new agency](#12-customizing-for-a-new-agency)
13. [Key extension points](#13-key-extension-points)
14. [First deploy checklist](#14-first-deploy-checklist)

---

## 1. What the app does

The GM2 People Dashboard is a manager tool for tracking the wellbeing and status of direct reports (ICs — Individual Contributors). Each manager sees only their own people. Directors and admins see everyone.

Key capabilities:

- **Global view** — all managers' teams in one wellbeing table, with highlighted risks
- **Manager view** — one manager's team with score breakdowns
- **Person view** — full history for one IC: 1:1 sessions, wellbeing scores, risks, tasks, stakeholder feedback
- **Issue tracking** — tasks and risks/opportunities with action plans and a tier-based severity system
- **1:1 form scores** — six wellbeing dimensions (Project, Team, Org, Career, Motivation, WLB) on a 1–5 scale, reported by the IC and optionally calibrated by the manager
- **Admin panel** — user management (add/remove managers, ICs, directors), project catalog, data import/export

---

## 2. Tech stack & platform

| Layer | Technology |
|---|---|
| Hosting + SSO | **Gizmos by TELUS** (`*.gizmos.run`) — TELUS SSO enforced automatically |
| Backend | **Cloudflare Worker** (`worker.js`) — plain JS `fetch` handler, no framework |
| Database | **Cloudflare D1** (SQLite) — declared in `wrangler.toml`, auto-provisioned by Gizmos |
| Frontend | **Single HTML file** (`index.html`) — vanilla JS, no build step |
| Claude integration | `[[gizmos_api_keys]]` binding — `gzak_…` bearer token for API access without SSO |

No npm, no bundler, no build pipeline. The deployable is a ZIP of 4 files.

---

## 3. Repository file map

```
gm2-people-dashboard.zip
├── index.html        ← Frontend: all HTML, CSS, and JS in one file
├── worker.js         ← Backend: REST API + auth + D1 operations
├── wrangler.toml     ← Gizmos config: D1 binding + API key declaration
└── api-adapter.js    ← Runtime bridge: loads data from /api/load, patches mutation functions
```

**Not included in the ZIP** (documentation only):

```
schema.sql            ← Reference DDL. The worker creates the schema automatically via POST /api/__init.
seed-data.json        ← Initial data exported from the previous mock version. Used for first deploy only.
DEPLOY.md             ← Step-by-step deploy guide (non-technical, for managers)
DEV.md                ← Developer handoff notes
```

---

## 4. How Gizmos works

Gizmos is TELUS's internal platform for deploying web apps. You upload a ZIP → you get a URL at `*.gizmos.run`.

The Gizmos loader sits in front of your app and:

1. **Enforces TELUS SSO** — no unauthenticated request ever reaches your code
2. **Injects identity headers** on every request to your worker:

   | Header | Value |
   |---|---|
   | `x-gizmos-user` | TELUS email (e.g. `john@telus.com`) |
   | `x-gizmos-name` | Display name |
   | `x-gizmos-sub` | Stable OIDC subject — use this as the user's permanent ID |
   | `x-gizmos-role` | `owner` \| `admin` \| `editor` \| `viewer` \| `public` \| `api` |

3. **Routes `/api/*` to `worker.js`** and serves everything else as static files from the ZIP
4. **Provisions a D1 database** automatically when the `[[d1_databases]]` binding is declared in `wrangler.toml`
5. **Handles API key auth** — requests with a `gzak_…` bearer token bypass SSO and arrive with `x-gizmos-role: api`

> **Important distinction:** Gizmos roles (`owner/admin/editor/viewer`) control access *to the app* in Gizmos. The internal roles (`admin/director/manager`) in the `users` D1 table control what data each person can see inside the app. These are two separate role systems.

---

## 5. Authentication & role model

### How a user is authenticated

On every API request (except `/api/health`, `/api/__init`, `/api/__seed`), `worker.js` runs the `authenticate()` function:

1. If `x-gizmos-role === 'api'` → caller is treated as **director** (Claude Desktop / IC Pulse integration)
2. If there's a `?key=<value>` query param → validated against `settings.claude_url_key` in D1 → also treated as director
3. Otherwise → look up `x-gizmos-sub` in the `users` table → return the user's internal role and `manager_id`
4. First login auto-link: if `gizmos_sub` not found but email matches a placeholder user → link them and update `gizmos_sub`

If no match is found → 403 "User not registered in the system."

### Internal role model

| Role | What they see/can do |
|---|---|
| `admin` | Full access to all data + user management (`GET/POST/PATCH/DELETE /api/users`) |
| `director` | Read and write all managers and people, no user management |
| `manager` | Read and write only their own people — queries scoped automatically by `manager_id` |

Scoping is enforced server-side. If a manager sends a request for another manager's person, the worker returns 403.

### First-deploy bootstrap

Before any user is in the `users` table, the app owner (Gizmos role `owner`) can call `POST /api/users` directly to create the first admin. The worker has a special bypass for `x-gizmos-role: owner` on that one endpoint.

---

## 6. Database schema

D1 is SQLite hosted by Cloudflare. The schema is created automatically via `POST /api/__init`. Here are all 8 tables:

### `managers`

One row per manager. `id` is a human-readable slug (e.g. `fidel`, `kevin`).

```sql
CREATE TABLE managers (
  id       TEXT PRIMARY KEY,  -- 'fidel', 'kevin', etc.
  name     TEXT NOT NULL,
  initials TEXT,
  email    TEXT,
  role     TEXT,              -- Display role, e.g. 'Product Manager'
  area     TEXT               -- 'prod' | 'design' | 'ai' | null
);
```

### `people`

Direct reports. Each manager has a "self-person" (`is_self = 1`) auto-injected by the frontend at runtime — not stored in D1.

```sql
CREATE TABLE people (
  id           TEXT PRIMARY KEY,  -- 'per_<timestamp>' or custom slug
  name         TEXT NOT NULL,
  initials     TEXT,
  manager_id   TEXT NOT NULL,     -- FK → managers.id
  area         TEXT,
  project      TEXT,
  prev_project TEXT,
  tenure       TEXT,
  join_date    TEXT,              -- ISO date, e.g. '2023-04-15'
  email        TEXT,
  is_self      INTEGER DEFAULT 0  -- 1 = the manager's own self-record
);
```

### `users`

Authentication registry. Managed by admin only.

```sql
CREATE TABLE users (
  id             TEXT PRIMARY KEY,
  email          TEXT NOT NULL,
  name           TEXT,
  role           TEXT NOT NULL DEFAULT 'manager',  -- 'admin' | 'director' | 'manager'
  manager_id     TEXT,              -- FK → managers.id (null for admin/director)
  gizmos_sub     TEXT,              -- OIDC subject (set on first login)
  is_placeholder INTEGER DEFAULT 1, -- 1 = registered by admin, not yet logged in
  linked_at      TEXT               -- ISO timestamp of first login
);
```

### `form_responses`

One row per 1:1 session — the IC's self-reported wellbeing scores and any manager overrides.

```sql
CREATE TABLE form_responses (
  id                 TEXT PRIMARY KEY,
  person_id          TEXT NOT NULL,   -- FK → people.id
  form_date          TEXT,            -- ISO date the form was submitted
  last_1on1          TEXT,            -- ISO date of the 1:1 meeting
  score_project      INTEGER,         -- 1–5
  score_team         INTEGER,         -- 1–5
  score_org          INTEGER,         -- 1–5
  score_career       INTEGER,         -- 1–5
  score_motivation   INTEGER,         -- 1–5
  score_wlb          INTEGER,         -- 1–5, Work-Life Balance
  score_project_text    TEXT,         -- Free-text context from IC
  score_team_text       TEXT,
  score_org_text        TEXT,
  score_career_text     TEXT,
  score_motivation_text TEXT,
  score_wlb_text        TEXT,
  overrides          TEXT DEFAULT '{}', -- JSON: manager calibration overrides
  form_free_response TEXT              -- legacy column, unused
);
```

**Manager overrides:** The `overrides` column stores a JSON object like `{ "score_career": 3, "score_motivation": 2 }`. When rendering scores, the frontend calls `effectiveScore(form, key)` which returns `overrides[key] ?? form[key]`. This allows managers to calibrate IC self-scores without altering the original data.

### `form_free_responses`

Open-ended questions linked to a form response. Supports multiple Q&A pairs per session.

```sql
CREATE TABLE form_free_responses (
  id               TEXT PRIMARY KEY,
  form_response_id TEXT NOT NULL,    -- FK → form_responses.id
  display_order    INTEGER DEFAULT 0,
  question         TEXT,
  answer           TEXT
);
```

### `manager_evaluations`

One row per 1:1 session. Links to a `form_response` and holds manager notes and project tags.

```sql
CREATE TABLE manager_evaluations (
  id               TEXT PRIMARY KEY,
  person_id        TEXT NOT NULL,   -- FK → people.id
  eval_date        TEXT,            -- ISO date
  form_response_id TEXT,            -- FK → form_responses.id
  mgr_note         TEXT,            -- Manager's session notes (markdown-style free text)
  projects         TEXT,            -- JSON array of project strings
  project          TEXT             -- Legacy column, unused (kept for schema compat)
);
```

### `issues`

Tasks and Risks/Opportunities per person. The tier/criticality system is driven by `kind`, `type`, `priority`, and `highlight`.

```sql
CREATE TABLE issues (
  id          TEXT PRIMARY KEY,
  person_id   TEXT NOT NULL,
  kind        TEXT,       -- 'task' | 'risk_opportunity'
  type        TEXT,       -- 'Task' | 'Risk' | 'Opportunity'
  priority    TEXT,       -- 'HIGH' | 'MEDIUM' | 'LOW'
  status      TEXT,       -- see status values below
  highlight   INTEGER DEFAULT 0,  -- 1 = shown in Global/Manager views
  action_plan TEXT DEFAULT '[]',  -- JSON array of { id, text, done }
  archived    INTEGER DEFAULT 0,  -- 1 = resolved
  date        TEXT,               -- ISO date created
  created_at  TEXT,               -- ISO timestamp
  reporter_id TEXT                -- gizmos_sub of creator
);
```

**Status values:**
- Tasks: `Created` → `In Progress` → `Done` → `Closed`
- Risks: `No Action Plan` → `Action Plan Ready` → `In Progress` → `Done` → `Closed`

### `feedback`

Stakeholder feedback entries per person.

```sql
CREATE TABLE feedback (
  id        TEXT PRIMARY KEY,
  person_id TEXT NOT NULL,
  source    TEXT,     -- e.g. 'Diego R. (Engineering Lead)'
  stars     INTEGER,  -- 1–5
  date      TEXT,     -- ISO date
  project   TEXT,
  text      TEXT
);
```

### `settings`

Key-value store for app-wide configuration (used by admin and Claude integration).

```sql
CREATE TABLE settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL DEFAULT 'null'  -- JSON-encoded value
);
```

Known keys:
- `projects` — JSON array of project name strings (the project catalog)
- `claude_url_key` — secret for Claude `web_fetch` tool access (no custom headers)

---

## 7. Backend (worker.js) — full API reference

All endpoints except the three public ones require authentication (see Section 5).

### Public endpoints (no auth)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Returns `{ ok: true, ts: "..." }` — useful for uptime checks |
| `POST` | `/api/__init` | Creates all 8 tables in D1. Owner or admin only. **Idempotent** — safe to run multiple times. |
| `POST` | `/api/__seed` | Bulk-inserts initial data (managers, people, issues, etc.). Owner or admin only. Body is the export JSON format. |

### Data endpoints (authenticated)

#### Bulk load
| `GET /api/load` | Returns all collections visible to the caller in one response. This is the only endpoint the frontend calls on startup. Response shape: `{ managers, people, form_responses, form_free_responses, manager_evaluations, issues, feedback, projects, caller }`. |

#### Managers
| Method | Path | Roles | Notes |
|---|---|---|---|
| `GET` | `/api/managers` | all | Returns all managers |
| `POST` | `/api/managers` | admin | Body: `{ name, email, role, area, initials }` |
| `PATCH` | `/api/managers/:id` | admin | Allowed fields: `name, email, role, area, initials` |
| `DELETE` | `/api/managers/:id` | admin | Fails with 409 if manager still has ICs |

#### People
| Method | Path | Roles | Notes |
|---|---|---|---|
| `GET` | `/api/people` | all | Scoped to caller's `manager_id` for managers |
| `POST` | `/api/people` | admin | Body: `{ name, manager_id, initials, area, project, tenure, join_date, email }` |
| `PATCH` | `/api/people/:id` | all | Managers can edit their own ICs. Director/admin can also change `manager_id`. |
| `DELETE` | `/api/people/:id` | admin | Hard delete |

#### Issues
| Method | Path | Roles | Notes |
|---|---|---|---|
| `GET` | `/api/issues` | all | Optional `?person_id=...` filter. Scoped by role. |
| `POST` | `/api/issues` | all | Body: `{ person_id, type, title, description, priority, status, highlight, action_plan }`. `kind` and `highlight` are derived server-side. |
| `PATCH` | `/api/issues/:id` | all | Allowed: `title, description, priority, status, highlight, action_plan, archived, type, kind` |
| `DELETE` | `/api/issues/:id` | all | Scoped — manager can only delete their ICs' issues |

#### Form responses
| Method | Path | Roles | Notes |
|---|---|---|---|
| `GET` | `/api/forms` | all | Optional `?person_id=...` |
| `POST` | `/api/forms` | all | Body: all score fields + `overrides` |
| `PATCH` | `/api/forms/:id` | all | Can update individual scores or `overrides` |
| `DELETE` | `/api/forms/:id` | all | Also deletes linked `form_free_responses` and unlinks from sessions |

#### Form free responses
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/form-free-responses?form_response_id=...` | |
| `POST` | `/api/form-free-responses` | Body: `{ form_response_id, display_order, question, answer }`. Uses `INSERT OR REPLACE` — idempotent if same `id` provided. |
| `DELETE` | `/api/form-free-responses/:id` | |

#### Sessions (manager evaluations)
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/sessions` | Optional `?person_id=...` |
| `POST` | `/api/sessions` | Body: `{ person_id, eval_date, form_response_id, mgr_note, projects }`. `projects` is stored as JSON array. |
| `PATCH` | `/api/sessions/:id` | Allowed: `mgr_note, eval_date, projects, form_response_id` |
| `DELETE` | `/api/sessions/:id` | |

#### Feedback
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/feedback` | Optional `?person_id=...` |
| `POST` | `/api/feedback` | Body: `{ person_id, source, stars, date, project, text }` |
| `PATCH` | `/api/feedback/:id` | Allowed: `source, stars, date, project, text` |
| `DELETE` | `/api/feedback/:id` | |

#### Users (admin only)
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/users` | Lists all users (id, email, name, role, manager_id, is_placeholder, linked_at) |
| `POST` | `/api/users` | Pre-register: `{ email, name, role, manager_id }`. Also accessible by app owner before any admin exists. |
| `PATCH` | `/api/users/:id` | Allowed: `name, role, manager_id, email` |
| `DELETE` | `/api/users/:id` | Hard delete |

#### Settings (admin/director write, all read)
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/settings/:key` | Returns `{ key, value }`. Value is JSON-decoded. |
| `PUT` | `/api/settings/:key` | Body: `{ value: <anything JSON-serializable> }`. Admin/director only. |

#### Export / Import
| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/export` | Downloads a JSON file with all visible data. Director/admin get everything. Managers get their scoped data only. |
| `POST` | `/api/import` | Upserts data from the export format. Same scoping rules. Nested sessions carry their `form_response` and `free_responses` inline. |

### Migrations (automatic)

On every cold start, `worker.js` runs `runMigrations()` which applies `ALTER TABLE` and `CREATE TABLE IF NOT EXISTS` statements idempotently. This is how new columns are added to existing deployments without manual intervention. Any migration that fails (because the column already exists) is silently caught.

---

## 8. Frontend (index.html) — architecture

`index.html` is ~7,500 lines of HTML, CSS, and vanilla JS. It was designed to work standalone (with mock data via `window.DB`) and as the Gizmos frontend (fed from the API via `api-adapter.js`).

### Global state: `window.DB`

All app state lives in a single in-memory object:

```js
window.DB = {
  managers:            [],  // Manager[]
  people:              [],  // Person[] — includes self-persons (_isSelf: true)
  form_responses:      [],  // FormResponse[]
  form_free_responses: [],  // FreeResponse[]
  manager_evaluations: [],  // Session[]
  issues:              [],  // Issue[]
  feedback:            [],  // Feedback[]
  projects:            [],  // string[] — project catalog
  _caller:             {},  // { role, manager_id, email, name }
};
```

In production, `window.DB` starts empty and is populated by `api-adapter.js` calling `GET /api/load`.

In development (mock mode), `window.DB` is seeded inline in the HTML with sample data.

### View system

The app has three main views, each a `<div class="view" id="view-*">` toggled by `showView(viewName, ...args)`:

| View | ID | Function | What it shows |
|---|---|---|---|
| Global | `view-global` | `renderGlobalView()` | All managers' teams in a wellbeing table |
| Manager | `view-manager` | `renderManagerView(managerId)` | One manager's team |
| Person | `view-person` | `renderPersonView(personId)` | Full IC detail: sessions, scores, risks, tasks, feedback |

The sidebar (`renderSidebar()`) lists managers and their ICs. Clicking one calls `showView('person', personId)`.

### Key read-only helpers

```js
getManager(id)                     // → Manager | undefined
getPerson(id)                      // → Person | undefined
peopleOfManager(mid)               // → Person[]
latestSessionOfPerson(pid)         // → Session | undefined
latestFormOfPerson(pid)            // → FormResponse | undefined
issuesOfPerson(pid)                // → Issue[]
feedbackOfPerson(pid)              // → Feedback[]
effectiveScore(formResponse, key)  // → overrides[key] ?? form[key] — the calibrated score
```

### Mutation pattern

Every mutation follows the same pattern: update `window.DB` in memory first (instant UI), then fire the API call asynchronously. The API calls are injected by `api-adapter.js` — the base HTML doesn't contain fetch calls.

This means: if you look at the mutation functions in `index.html` (`saveTaskFromModal()`, `saveFeedback()`, `saveMgrNotes()`, etc.), you'll see they write to `window.DB` and call `persistDB()`. In production, `persistDB()` is a no-op — the actual API calls are wired in by `api-adapter.js` which overrides the behavior via the `window.__GIZMOS_MODE__` flag.

### Score rendering and `effectiveScore()`

The wellbeing scores are rendered with `renderPersonFormScores()`. It reads each score dimension through `effectiveScore()`:

```js
function effectiveScore(formResponse, key) {
  if (!formResponse) return null;
  const ov = formResponse.overrides || {};
  return ov[key] !== undefined ? ov[key] : formResponse[key];
}
```

This allows a manager to calibrate a self-reported score (stored in `overrides`) without modifying the IC's original answer. The calibrated score is what appears in the Global and Manager views.

### Admin panel

The Admin Panel (`openAdminView()`) is accessible to admin, director, and manager roles. It has four tabs:

- **ICs** — add/edit/delete people under each manager
- **Managers** — add/edit/delete manager records (admin only for delete)
- **Directors** — manage director/admin user accounts
- **Projects** — edit the project catalog (stored in `settings` table as JSON)

---

## 9. API adapter (api-adapter.js)

`api-adapter.js` is the production integration layer. It runs after `index.html` loads and:

1. **Injects a loading overlay** immediately on execution
2. **Calls `GET /api/load`** → populates `window.DB` from D1
3. **Injects self-persons** for each manager (same pattern as the mock)
4. **Shows caller identity** in the UI header (`#user-identity`, `#user-role`, `#user-avatar`)
5. **Sets `window.persistDB = function() {}`** — no-op, disabling localStorage
6. **Exposes `window._apiInit()`** — called after import to reload all data

The adapter does **not** override individual mutation functions inline — that wiring is done differently per call site. The key bridge is that `api-adapter.js` sets `window.__GIZMOS_MODE__ = true`, which mutation functions check to decide whether to call the API.

The helper functions it exposes:
- `_apiFetch(path, opts)` — base fetch with JSON headers
- `_apiPost(path, body)` — POST
- `_apiPatch(path, body)` — PATCH
- `_apiDelete(path)` — DELETE

These are called directly by the mutation functions in `index.html` when `window.__GIZMOS_MODE__` is true.

---

## 10. Import / Export system

The app supports full data portability through `GET /api/export` and `POST /api/import`.

### Export format

```json
{
  "exportedAt": "2026-07-17T12:00:00Z",
  "exportedBy": "admin@telus.com",
  "managers": [ { "id": "...", "name": "...", ... } ],
  "people": [ { "id": "...", "name": "...", "manager_id": "...", ... } ],
  "issues": [ { "id": "...", "person_id": "...", "type": "Task|Risk|Opportunity", ... } ],
  "feedback": [ { "id": "...", "person_id": "...", "source": "...", "stars": 4, ... } ],
  "sessions": [
    {
      "id": "...",
      "person_id": "...",
      "eval_date": "2026-06-15",
      "mgr_note": "...",
      "projects": ["Project Alpha"],
      "form_response": {
        "id": "...",
        "form_date": "2026-06-15",
        "score_project": 4,
        "score_team": 3,
        "overrides": {},
        "free_responses": [
          { "id": "...", "display_order": 0, "question": "...", "answer": "..." }
        ]
      }
    }
  ]
}
```

Key design decisions:
- Sessions **nest** their `form_response` inline (including `free_responses`) — this keeps the import atomic
- `kind` and `highlight` on issues are **derived server-side on import** from `type` and `priority` — never read from the JSON
- Director/admin exports include `managers` and all `people`; manager exports include only their scoped people (no `managers`)
- Import is `INSERT OR REPLACE` — safe to run multiple times

### Seeding a new instance

Use `POST /api/__seed` with the same format. This is the migration path from the old Firebase mock to a new Gizmos deployment. The seed endpoint also supports legacy collections like `manager_evaluations` directly (without nesting).

---

## 11. Issue tier system (criticality logic)

Issues are displayed with color-coded severity tiers in Global and Manager views:

| Tier | Color | Condition |
|---|---|---|
| **Critical** | Red | `kind = 'risk_opportunity'` AND `priority = 'HIGH'` |
| **Caution** | Orange | `kind = 'risk_opportunity'` AND `priority = 'MEDIUM'` |
| **Watch list** | Blue | `highlight = 1` (any kind/priority not already Critical/Caution) |
| **Stable** | Green | `highlight = 0` and not Critical/Caution |

`kind` is derived from `type`:
- `type = 'Risk'` or `type = 'Opportunity'` → `kind = 'risk_opportunity'`
- `type = 'Task'` → `kind = 'task'`

`highlight` for risks is **auto-set on import/create**: if `type = 'Risk'` and `priority` is HIGH or MEDIUM → `highlight = 1` always. This ensures Critical and Caution items always appear in global views.

The `_tierChip(iss)` function in the frontend renders the correct badge based on these rules.

---

## 12. Customizing for a new agency

To deploy this app for a new TELUS agency, you need to change or verify the following:

### In `worker.js`

The CORS header is hardcoded to the GM2 deployment URL:
```js
const CORS = {
  'Access-Control-Allow-Origin': 'https://gm2-people-dashboard.telus.gizmos.run',
  ...
};
```

Change this to your own Gizmos app URL (or use `*` if you want to allow any origin during development).

### In `wrangler.toml`

The `[[gizmos_api_keys]]` binding name is fine as-is. If you rename the app in Gizmos, the URL will change but the file doesn't need to be updated.

### In `index.html`

The app title and sidebar branding reference "GM2" and "TELUS Digital". Search for these strings and replace with your agency name. Key locations:
- `<title>IC Dashboard</title>` — browser tab title
- `.sidebar-brand-text h1` — sidebar header
- Tooltip text on wellbeing score columns mentions "TD Argentina" — update to your org name
- The logo image (`logo telus.jpeg`) is embedded in the ZIP — replace with your own

### Data: managers, people, and users

These are all in D1. Use the admin panel or the `POST /api/__seed` / `POST /api/users` API calls to load your team's data.

### Wellbeing form score dimensions

The six score dimensions (Project, Team, Org, Career, Motivation, WLB) are hardcoded in the schema and frontend. To change or add dimensions you would need to:
1. Add columns to `form_responses` in D1 (via a migration in `runMigrations()`)
2. Update the `INSERT` in `handleFormsPost()`
3. Update the score rendering in `renderPersonFormScores()`
4. Update the wellbeing table headers in the Global and Manager view HTML

---

## 13. Key extension points

### Adding a new data entity (e.g. "training records")

1. Add a `CREATE TABLE` statement to the `SCHEMA` string in `handleInit()` and to `runMigrations()`
2. Add `GET`, `POST`, `PATCH`, `DELETE` handlers following the same pattern as `handleIssuesGet/Post/Patch/Delete`
3. Add the routes to the main router at the bottom of `worker.js`
4. Add the table to the `GET /api/load` response
5. Populate `window.DB.training_records` in `api-adapter.js`'s `_apiInit()` function
6. Add rendering and mutation logic in `index.html`

### Adding a new API key type (e.g. for an external tool)

Add another `[[gizmos_api_keys]]` block in `wrangler.toml`:
```toml
[[gizmos_api_keys]]
name        = "external_tool"
description = "Integration with XYZ"
paths       = ["/api/**"]
```

The worker treats all `x-gizmos-role: api` requests as director — if you need finer-grained control, add a lookup in `authenticate()` based on the key name.

### Adding a URL-based key for Claude web_fetch

The worker already supports a `?key=<value>` param validated against `settings.claude_url_key`. To set it:
```js
// In the browser console while logged in as admin/director:
await fetch('/api/settings/claude_url_key', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ value: 'your-secret-key-here' })
}).then(r => r.json())
```

Then Claude can call: `GET https://your-app.gizmos.run/api/load?key=your-secret-key-here`

---

## 14. First deploy checklist

1. **Prepare `index.html`** — apply the 3 changes described in `DEV.md`:
   - Replace `window.DB = { managers: [...], ... }` with an empty skeleton
   - Replace the `(function hydrateDB() { ... })()` IIFE with a comment
   - Add `<script src="api-adapter.js"></script>` before `</body>`

2. **Update CORS** in `worker.js` — set the correct origin URL

3. **Update branding** in `index.html` — agency name, org name in tooltips, logo

4. **Build the ZIP** — include exactly: `index.html`, `worker.js`, `wrangler.toml`, `api-adapter.js`

5. **Deploy to Gizmos** — drag ZIP to [gizmos.run/deploy](https://gizmos.run/deploy), name the app

6. **Bootstrap the schema** — in DevTools console on the live URL:
   ```js
   await fetch('/api/__init', { method: 'POST' }).then(r => r.json())
   // Expected: { ok: true, message: "Schema created..." }
   ```

7. **Load seed data** (if migrating from an existing dashboard):
   ```js
   const data = /* export JSON content */;
   await fetch('/api/__seed', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify(data)
   }).then(r => r.json())
   ```

8. **Register users** — one POST per user, starting with yourself as `admin`:
   ```js
   await fetch('/api/users', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({
       email: 'you@telus.com',
       name: 'Your Name',
       role: 'admin',
       manager_id: null
     })
   }).then(r => r.json())
   ```

9. **Issue the Claude Desktop API key** (optional) — Gizmos → App Settings → API Keys → Issue key → copy `gzak_…`

10. **Verify** — reload the dashboard, confirm data loads, test that a second manager only sees their own people

---

*Document generated for GM2 People Dashboard — version shipped July 2026 (import-export edition).*
