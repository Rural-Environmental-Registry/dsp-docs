# dsp-core

This module is part of the [DSP](../index.md) — see the full documentation in [dsp-docs](../index.md). The information below covers this module only.

## Purpose

The `dsp-core` is the DSP Docker Compose orchestration hub. It **does not contain application/domain code** — its responsibility is to prepare and start infrastructure (databases, GeoServers, gateway, migration and geo-file jobs) and orchestrate builds of the other modules.

```mermaid
flowchart TD
  core["dsp-core"]
  be["dsp-backend"]
  fe["dsp-frontend"]
  job["dsp-job-data-migration"]
  geoFile["dsp-job-geo-file-generation"]
  storage["dsp-object-storage (SeaweedFS)"]
  gs["2 GeoServers + 2 Postgres/PostGIS databases"]
  gw["dsp-gateway"]

  core --> be
  core --> fe
  core --> job
  core --> geoFile
  core --> storage
  core --> gs
  core --> gw
```

## Responsibilities

- Sample adopter configuration (`config/adopter/`).
- Stack infrastructure (databases, GeoServers, gateway, object storage).
- Database initialization SQL.
- GeoServer Exhibition (map) and GeoServer Download (export WFS).
- nginx gateway (`dsp-gateway`) as the single entry point for the stack.
- SeaweedFS object storage (`dsp-object-storage`, profile `object-storage`) and geo-file job (`dsp-job-geo-file-generation`, same profile) — required for a real adopter; Brazil Demo does not start these services.
- Migration job (`dsp-job-migration`, profile `migration`).
- Three operational scripts: `./config.sh`, `./setup.sh`, `./start.sh`.
- Automatic clone of sibling repositories when missing (with a folder-structure preview before confirmation). The script looks in the short folder (`backend` and the equivalents) and, if the code is not there, in the repository-named folder (`dsp-*`). When both are missing, the download creates the `dsp-*` folder. `./config.sh` also clones the job if it is missing.

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| Bash shell | Scripts (`config.sh`, `setup.sh`, `start.sh`) are plain `bash`. Native on Linux and macOS; on Windows requires WSL2 (no native PowerShell/cmd support). |
| Git | Clone missing sibling repositories (automatic via scripts or manual); only needed if repos do not exist yet |
| Docker 24+ with Compose v2 | Used to start databases, GeoServer, and other modules |
| Python 3 | Used by the `./config.sh` wizard |

## The three scripts

### `./config.sh`

Interactive wizard that writes `config/adopter/adopter-config.yaml` and, on reapply, generates operational files (list below). Entry: `./config.sh` (no arguments).

- `dsp-backend/config/installation/installation-config.json` — hierarchy, screens, KPIs, `map.initialView`, AOI detail panel.
- `dsp-backend/config/map/mapLayersConfig.json` — WMS groups and layers, SRIDs (copies in `dsp-job-data-migration/config/map/`, `config/GeoserverExhibition/map/` and `config/GeoserverDownload/map/` in dsp-core).
- `dsp-backend/config/downloads/downloadThemesConfig.json` — Downloads screen themes (copy in `dsp-job-geo-file-generation/config/downloads/`).
- `dsp-backend/config/about/about-config.json` — About page index (when enabled); Markdown in `dsp-backend/config/about/`.
- `dsp-job-data-migration/config/application/application.yaml` — datasources and ETL mapping.
- `.env` — `DSP_SOURCE_*`, `DSP_OBJECT_STORAGE_*` (backend and geo-file job), and other keys the wizard fills.

These operational artifacts **must not be edited manually** — they are derived and **regenerated** on every reapply of `./config.sh`. Always adjust `config/adopter/adopter-config.yaml` (wizard or editor) and then reapply.

Run with no arguments (`./config.sh`). Before the wizard, the script looks for each module in the short folder (`backend`, `frontend`, `job-data-migration`, `job-geo-file-generation`) and, if the code is not there, in the `dsp-*` folder. When both are missing, it offers to clone into the repository-named folder.

The wizard does **not** ask for batch job schedule nor write `DSP_MIGRATION_CRON` or `DSP_GEO_FILE_GENERATION_CRON`. Reapply (option **1**) does not change crons in `.env`.

The script always shows a single menu, including when `adopter-config.yaml` is not on disk yet:

| Option | Action |
|--------|--------|
| 1 | Reapply existing configuration without going through the wizard again. If the file is missing, copies `adopter-config.yaml.example` to `adopter-config.yaml` and reapplies |
| 2 | Edit existing configuration (reopens the wizard prefilled with current values). If the file is missing, starts the wizard from the template, same as option 3 |
| 3 | Start over from template (`adopter-config.yaml.example`). Discards the current file when it exists |
| 4 | **Apply RER configuration and style** — replaces `adopter-config.yaml` with `rer-adopter-config.yaml`, generates the operational files without questions, and reports that the RER configuration is already correct |

!!! tip "Two ways to configure"
    You can follow the **step-by-step wizard** (recommended — each question explains the field and where the value is used, showing current/default in brackets and keeping it if you press Enter), **or edit directly** `config/adopter/adopter-config.yaml` in a text editor, using `config/adopter/adopter-config.yaml.example` as a structure reference. After editing the adopter, run `./config.sh` and choose **1 — Reapply** to regenerate operational JSON/YAML. Do **not** edit `installation-config.json`, `mapLayersConfig.json`, `downloadThemesConfig.json`, or the migration job `application.yaml` by hand.

!!! warning "Rebuild after changing configuration"
    Operational files are written to **backend**, **job** repositories and dsp-core `Geoserver*/map/` directories, and **copied into Docker images at build** (`select-runtime-config.sh` in each image build context). After `./config.sh`, run `./setup.sh` or `./start.sh` to rebuild affected containers. The geo-file job uses `application.properties` in the JAR; object storage comes from `.env` via Compose (recreate is often enough).

The wizard is split into **6 stages**. In each, the operator answers guided questions (field and impact explained) until adopter configuration and customization are covered:

| Stage | What is configured | Impact |
|-------|-------------------|--------|
| **1 — Source database** | Source JDBC URL, read user/password (`DSP_SOURCE_DB_USER` / `DSP_SOURCE_DB_PASSWORD`) | Migration job and `.env` |
| **2 — Tables, columns, and layers** | For L1/L2/L3/AOI: table, PK (**one** column; composite not supported), `parent_key` (L2/L3), name, geometry, SRID, `created_at_column` (required), `updated_at_column` (optional), `where_clause`. On AOI: `territory_level_3_column` (**optional** — if omitted or blank at source, the DSP derives `territory_level_3_id` from geometry against `dsp.territory_level_3`), `additional_columns`. Generic layers in `etl.layers[]` (ETL + map + downloads in one block) | ETL plan, `mapLayersConfig.json`, and `downloadThemesConfig.json`. Extra layers: [Generic layer migration](job-data-migration/generic-layers.md) |
| **3 — Application** | Area-of-interest KPI label (`area_of_interest`), date and date-time formats | Dashboard, listings, and detail |
| **4 — Interface** | Hierarchy labels, screen titles, AOI detail panel fields, `map.initialView` (`territorial_bbox` / `manual` / `planet`), groups and styles for fixed map layers | Frontend, layer selector, and styles published on GeoServer |
| **5 — KPIs** | Card colors, AOI area unit, count and mapping of theme KPIs (0–4) | `kpis` block in `application.yaml`, `THEME_*` cards, and `kpi-job` |
| **6 — About** (optional) | Enable About page, banner title, tabs (label + `.md` / `.markdown` file; wizard can copy from any folder to `dsp-backend/config/about/`) | `about-config.json` + content in `dsp-backend/config/about/` |

In the terminal the wizard shows **5 numbered stages** (1–5) plus the optional **About** block at the end — in documentation, About counts as **stage 6**.

**Object storage (SeaweedFS)** is not asked in the wizard. Credentials and endpoint live in `environment.object_storage` in `adopter-config.yaml` (see `adopter-config.yaml.example`); `./config.sh` copies this to `DSP_OBJECT_STORAGE_*` in `.env` on reapply. The geo-file job **schedule** (`DSP_GEO_FILE_GENERATION_CRON`) comes from `./setup.sh`, not this stage.

`./config.sh` (option **2 — edit**) reopens the same 6-stage wizard with current values filled in.

#### Jobs generated automatically

The wizard does **not** ask which fixed jobs to enable. Generated `application.yaml` always turns on L1, L2, L3, area of interest, and `kpi-job`. The `layer-jobs` flag becomes `true` when `etl.layers[]` has entries; otherwise `false`.

The area shown on KPIs does **not** come from the source: `kpiCalculationJob` computes `dsp.area_of_interest.area` and writes themes to `dsp.kpi_measure` after migration. Stage **5** sets `theme_count` (0–4), each theme `layer`, the area unit, and card colors. Detail: [KPI calculation](job-data-migration/overview.md#kpi-calculation).

#### Advanced SQL in `source_table` (fixed levels)

In the wizard, `source_table` must be `schema.table`. For SQL subqueries (JOINs, aliases), edit `adopter-config.yaml` directly with a folded YAML block (`>-`), as in `adopter-config.yaml.example`. Column names below must match `SELECT` aliases. Then `./config.sh` → **Reapply**.

#### Unified generic layers (`etl.layers[]`)

Each item feeds **three destinations** from a single configuration:

| Field in `adopter-config.yaml` | Where used |
|--------------------------------|------------|
| `source_table`, role columns, `where_clause`, `srid` | `application.yaml` → migration job |
| `layer_name`, `display_name`, `group_key`, `active_default`, `color`, `fill_color` | `mapLayersConfig.json` → map and GeoServer |
| (derived from `layer_name` + `display_name`) | `downloadThemesConfig.json` → Downloads screen (`strategy: aoi_linked`) |

The same `source_table` may appear **more than once** if `layer_name` (and thus destination table `dsp.<name>`) differs. When adding another layer with the same source in the wizard, structure fields (PK, FK, geometry, dates, SRID) are **reused** as defaults.

To **not** migrate or display a layer, remove it from `etl.layers[]` and reapply — do not use `enabled: false` in adopter YAML.

In **stage 6/6**, the adopter can decline the About page; then it stays disabled. If enabled, the wizard validates Markdown extension and file existence and generates tab ids (`tab-1`, `tab-2`, …) in `about-config.json`.

!!! tip "Protected contract"
    The generated file contains only adopter-editable fields. Internal DSP contract keys (WMS layer IDs, target table names, KPI codes) stay fixed in core templates and are not exposed in the wizard.

#### About page (`dsp-backend/config/about/`)

The `dsp-backend/config/about/` folder holds sample About page content for the frontend: `about-config.json.example` (sample index) and demo Markdown (`*.quickstart.md.example`, copied in Demonstration mode). The normal wizard flow is to point to a Markdown file anywhere on the machine, which is copied to `dsp-backend/config/about/`.

Adopter YAML (`config/adopter/adopter-config.yaml` / `.yaml.example`) has an `about` section with fields:

| Field | Purpose |
|-------|---------|
| `enabled` | Enables/disables custom About page |
| `banner_title` | Title shown on the page banner |
| `tabs` | List of `{label, file}` — in the wizard, `file` can be from any folder (copied to `dsp-backend/config/about/`); on manual YAML edit, only the filename already in `dsp-backend/config/about/` (absolute paths or paths outside the folder are rejected on apply) |

`apply_config()` generates `dsp-backend/config/about/about-config.json` with automatic ids (`tab-1`, `tab-2`, …) from tab order. The backend reads these files at `/config/about/` **inside the image** (copied at build). Variables: `DSP_ABOUT_CONFIG_FILE` and `DSP_ABOUT_CONTENT_DIR` (`.env.example`).

### `./setup.sh`

Prepares databases, GeoServer, and (real flow) the first migration. Runs with no arguments and shows a menu with **four options**:

| Option | Action |
|--------|--------|
| **1 — Demonstration** | Synthetic Brazil seed, **no** JDBC source or migration job. For exploring the UI or evaluating the stack. Not a large-volume test. |
| **2 — Real adopter (ETL via JDBC)** | Requires `./config.sh` first. Asks **when** and **how** migration should run (submenu below). Writes to `dsp-db` + `dsp-geoserver-db`. To **generate a large fake Brazil source** and point JDBC here, see [Generate large test databases](../guides/large-test-databases.md). |
| **3 — RER configuration** | Same real-adopter path, without the schedule questions. Use after `./config.sh` option 4. First migration runs during setup (`continuous`); then data re-sync and download-file generation both use `*/2 * * * *`. |
| **4 — Status / cleanup / exit** | Container status and URLs; optionally removes Docker resources for the project. Does not start or migrate. |

#### Option 2 submenu — migration plan

**1. When should the initial load run?**

| Choice | Effect |
|--------|--------|
| **Run now** | First migration **during** this `./setup.sh` |
| **Schedule for later** | Databases stay empty on setup; first load at `DSP_MIGRATION_SCHEDULED_AT` |

**2. How should migration behave afterward?**

| Choice | Run now | Schedule for later |
|--------|---------|-------------------|
| **One-time** | `once`: migrates on setup and **stops** the job container | `scheduled-once`: waits for date/time, migrates once, publishes GeoServers, and exits |
| **Continuous (periodic re-sync)** | `continuous`: migrates on setup and keeps the container with **supercronic** on `DSP_MIGRATION_CRON` | `continuous` + `DSP_MIGRATION_SCHEDULED_AT`: first load at chosen time, then cron |

In **Continuous** mode, the script asks **How often should the data be synchronized after the initial migration?**: every day at a time; every N hours; or every N minutes (1–59, useful for local testing). The *Schedule for later* time is reused if the choice is “every day”.

Next (still setup step 3, option 2), it asks for the download file **pre-generation cron** — **5-field** Unix expression for `DSP_GEO_FILE_GENERATION_CRON` (default: current `.env` value or `0 2 * * *`). It should sit in a window **after** periodic migration when `DSP_MIGRATION_CRON` exists. The adopter does not type the migration expression manually; for pre-generation, enter the cron directly or accept the default with Enter.

Migration and pre-generation values are written to `.env` at the **end** of setup (step 9), along with `DSP_MIGRATION_*`. Re-running `./setup.sh` (real adopter) repeats the questions, using `.env` as default.

Batch job timezone: `./setup.sh` asks for **dates, times, and crons in UTC** (independent of the host where you run the script). `.env` stores `DSP_MIGRATION_TZ=UTC` and `DSP_GEO_FILE_GENERATION_TZ=UTC` (supercronic wall clock and `DSP_MIGRATION_SCHEDULED_AT`). This does **not** change migration `source-timezone` in `application.yaml` (JDBC semantics at the source).

Existing installs with `America/Sao_Paulo`: the same cron numbers now mean **UTC** — adjust times or run `./setup.sh` (real adopter) again to rewrite `.env`.

| Combination | `DSP_MIGRATION_EXECUTION_MODE` | Job container after setup |
|-------------|-------------------------------|---------------------------|
| Run now + One-time | `once` | Stopped |
| Schedule + One-time | `scheduled-once` | Active until load; then exits |
| Run now + Continuous | `continuous` | Active (supercronic) |
| Schedule + Continuous | `continuous` + `DSP_MIGRATION_SCHEDULED_AT` | Active (wait, then supercronic) |

If `dsp-job-data-migration/config/application/application.yaml` is still identical to the template (`.example`), `setup.sh` stops with an error — run `./config.sh` or edit the file first.

#### Databases and layer publication

Before migrating, the script **waits for PostgreSQL full initialization** (`pg_isready` + `dsp` and `data_migration` schemas created by init SQL).

| Initial load | GeoServers at end of setup |
|--------------|----------------------------|
| **Run now** (migration on setup) | `populate_geoserver.sh` publishes layers on both GeoServers (REST) |
| **Schedule for later** | GeoServers start **without** layers; `publish_geoservers.sh` in the job entrypoint runs after the **first scheduled load** succeeds |

AOI and generic layers exist on GeoServers only after the job populated `geoserver-db`.

### `./start.sh`

Use **after** `./setup.sh`. It does not run migration, seed, GeoServer populate, or start databases/jobs — it only **rebuilds and starts** `dsp-backend`, `dsp-frontend`, and `dsp-gateway` (with `docker compose … --no-deps`, so infra is not restarted via `depends_on`).

| Script step | What it does |
|-------------|--------------|
| 1 — Prerequisites | Docker; create/validate `.env` |
| 2 — Repositories | Looks for backend and frontend in the short folder (`../backend`, `../frontend`) and then in `../dsp-backend` and `../dsp-frontend`. Writes the path it used to `DSP_BACKEND_PATH` / `DSP_FRONTEND_PATH`. |
| 3 — Config on disk | Requires `installation-config.json`, `mapLayersConfig.json`, and `downloadThemesConfig.json` (valid; typically from `./config.sh` or demo quickstart) |
| 4 — Infrastructure | **Only verifies** expected containers are running (fails with hint if not). Demo: two databases + two GeoServers. Real adopter: same core +, per `.env`, migration job, `dsp-object-storage`, and geo-file job |
| 5 — Site URL | Shows public frontend URL (`dsp_public_base_url` + `VITE_BASE_URL`) |
| 6 — Application | Build/up of backend, frontend, and gateway |
| At end | Stack summary, URLs, and tips (including geo-file when applicable) |

Map layers and first data load remain **`./setup.sh`** responsibility (or the scheduled job afterward). If you ran `docker compose down` without `-v`, `./start.sh` does **not** restart databases or GeoServers — follow the command the script prints on error or run `./setup.sh` again.

## Databases and GeoServer

Only databases publish a port on the host. HTTP services are reachable only through the gateway. The two jobs do not expose HTTP — they start via Compose profile.

| Service | Access | Role |
|---------|--------|------|
| dsp-db | port 20654 | Operational database — business + bbox/centroid. Spring Batch metadata: schema `data_migration` (migration job) and schema `geo_file_generation` (geo-file job) |
| GeoServer DB (dsp-geoserver-db) | port 20656 | Full geometry `dsp.*` |
| Migration job (`dsp-job-migration`) | profile `migration`, no HTTP port | ETL from JDBC source to dsp-db and geoserver-db |
| Object storage (`dsp-object-storage`) | profile `object-storage`, host port `8333` (optional) | SeaweedFS (`weed mini`) — DSP S3 API. Required for real adopter |
| Geo-file job (`dsp-job-geo-file-generation`) | profile `object-storage`, no HTTP port | Pre-generates download CSV and GeoPackage in SeaweedFS. Required for real adopter |
| GeoServer Exhibition | via gateway, `/geoserver-exhibition/` | Map WMS/WFS from geoserver-db |
| GeoServer Download | via gateway, `/geoserver-download/` | Download WFS (consumed by backend) |

## Dual-write flow

```mermaid
flowchart LR
  src[(Adopter JDBC source)]
  job[Migration job]
  job -->|"business + bbox/centroid"| dspdb[(dsp-db)]
  job -->|"full geometry"| exdb[(dsp-geoserver-db)]
  exdb --> gsEx[GeoServer Exhibition WMS]
  exdb --> gsDl[GeoServer Download WFS]
  exdb --> geoFile[Geo-file job]
  geoFile -->|pre-generated CSV and GPKG| s3[(dsp-object-storage SeaweedFS)]
  dspdb --> be[Backend serves API]
  be --> fe[Frontend consumes API + WMS]
  be -->|WFS downloads| gsDl
  be -->|CSV S3-first| s3
```

## Gateway (`dsp-gateway`)

nginx container that is the single entry point for the stack. Frontend, backend, and both GeoServers do not
publish a port on the host — everything enters through `DSP_GATEWAY_HOST_PORT` (default `8026`).

Configuration lives in `config/Gateway/nginx/default.conf.template`, is **copied into the image** on `docker compose build` (`/etc/nginx/templates/`) and processed by `envsubst` when the container starts, substituting only `DSP_*` variables. Volume `dsp_gateway_cache` holds cache only, not templates.

| External route | Internal target |
|----------------|-----------------|
| `/` | redirects to `/dsp/` |
| `/dsp/` | `dsp-frontend:8080` |
| `/dsp-backend/` | `dsp-backend:8080` (follows `DSP_BACKEND_CONTEXT_PATH`) |
| `/geoserver-exhibition/` | `dsp-geoserver-exhibition:8080/geoserver/` |
| `/geoserver-download/` | `dsp-geoserver-download:8080/geoserver/` |
| `/gateway/health` | local nginx response |

Both GeoServers respond at `/geoserver` internally, so each gets its own external
prefix and a `rewrite`. Each also gets `PROXY_BASE_URL` with its public URL so
GetCapabilities and web UI links are correct.

Because the gateway resolves upstreams at runtime via Docker DNS, it starts even if some service
is down — it returns `502` instead of failing on boot. That enables demo mode in
`./setup.sh`, which does not start backend or frontend.

### Cache

Cache is configured but **off** by default. It covers only WMS/WFS endpoints
(`/geoserver-exhibition/<workspace>/wms`, `/wfs` and equivalents under `/geoserver-download/`), which have
no session — GeoServer web UI and REST are excluded so admin login is not broken.

To enable, set `DSP_GATEWAY_CACHE_BYPASS` empty in `.env` and recreate the container:

```bash
# .env
DSP_GATEWAY_CACHE_BYPASS=
DSP_GATEWAY_CACHE_TTL=10m

docker compose --env-file .env up -d --force-recreate dsp-gateway
```

Header `X-Cache-Status` (`HIT`, `MISS`, `BYPASS`) is on every GeoServer response for
checking behavior. To clear cache, remove volume `dsp_gateway_cache`.

## Default URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:8026/dsp/ |
| Backend API | http://localhost:8026/dsp-backend |
| GeoServer Exhibition | http://localhost:8026/geoserver-exhibition/web/ |
| GeoServer Download | http://localhost:8026/geoserver-download/web/ |
| Gateway health | http://localhost:8026/gateway/health |

## Relevant environment variables (core `.env`)

`.env` is created automatically on first run of `./config.sh`, `./setup.sh`, or `./start.sh` (from `.env.example`). You do not need to copy it manually.

`./config.sh` writes JDBC, SRID, and `DSP_OBJECT_STORAGE_*` (from `environment` in adopter YAML) to `.env`. Migration and geo-file **schedules** come from `./setup.sh` (real adopter). Understanding the variables below helps customize the installation and troubleshoot.

| Variable | Purpose |
|----------|--------|
| `DSP_SOURCE_JDBC_URL` | Adopter data source JDBC URL (database to migrate) |
| `DSP_SOURCE_DB_USER` / `DSP_SOURCE_DB_PASSWORD` | JDBC source credentials |
| `DSP_MIGRATION_EXECUTION_MODE` | `once`: load on setup and stop job. `continuous`: supercronic on `DSP_MIGRATION_CRON`. `scheduled-once`: one load at `DSP_MIGRATION_SCHEDULED_AT` |
| `DSP_MIGRATION_CRON` | 5-field Unix cron generated by setup (e.g. `0 */6 * * *` or `*/2 * * * *`). Only `continuous` |
| (migration entrypoint) | In `continuous` mode, each supercronic tick passes `--execution-jobs.reconciliation-jobs=true` (incremental + delete + KPI in one JVM). Initial load / `once` do not pass the flag |
| `DSP_MIGRATION_SCHEDULED_AT` | Date/time of first load when setup chooses **Schedule for later** |
| `DSP_MIGRATION_TZ` | IANA timezone for cron and `DSP_MIGRATION_SCHEDULED_AT` (default `UTC` in `.env.example`; not JDBC `source-timezone`) |
| `DSP_GEO_FILE_GENERATION_EXECUTION_MODE` | `continuous` (default): supercronic on `DSP_GEO_FILE_GENERATION_CRON`. `once`: one run via `compose run` |
| `DSP_GEO_FILE_GENERATION_CRON` | 5-field Unix cron for geo-file job (e.g. `0 2 * * *`). Set in `./setup.sh` (real adopter), **not** in `./config.sh` |
| `DSP_GEO_FILE_GENERATION_TZ` | IANA timezone for geo-file supercronic (default `UTC`; own variable in `.env.example`) |
| Core 2-database credentials | User/password for dsp-db and dsp-geoserver-db |
| `DSP_GEOSERVER_WFS_BASE_URL` | GeoServer Download WFS URL on Docker network (backend → download) |
| `DSP_PUBLIC_BASE_URL` | Public stack URL (`http://localhost:8026`). Feeds WMS/WFS URLs from `./config.sh` and GeoServers’ `PROXY_BASE_URL` |
| `DSP_GATEWAY_HOST_PORT` | Gateway HTTP port (default `8026`) |
| `DSP_GATEWAY_CACHE_BYPASS` / `DSP_GATEWAY_CACHE_TTL` | Enable/disable nginx cache and TTL |
| `DSP_CORS_ALLOWED_ORIGINS` | Allowed origins for backend CORS |
| `DSP_ABOUT_CONFIG_FILE` / `DSP_ABOUT_CONTENT_DIR` | About index and Markdown folder (default `file:/config/about/…`) |
| `DSP_OBJECT_STORAGE_ENDPOINT` | When set, enables geo-file job (`profile=geo-file`) |
| Frontend build args | `VITE_BASE_URL`, `VITE_DSP_API_URL` — base path and API URL used in image build |
| `DSP_OBJECT_STORAGE_*` / `DSP_OBJECT_STORAGE_HOST_PORT` | SeaweedFS internal endpoint (`http://dsp-object-storage:8333`), bucket, credentials, and host port for diagnostics — derived from `environment.object_storage` on `./config.sh` reapply (not asked in wizard). Brazil Demo leaves endpoint empty |
| `DSP_BACKEND_PATH` / `DSP_FRONTEND_PATH` / `DSP_JOB_MIGRATION_PATH` / `DSP_JOB_GEO_FILE_GENERATION_PATH` | Path to each module's code for the build. The script looks in the short folder and then in the `dsp-*` folder, and writes the folder it used here. When both are missing, the download creates the `dsp-*` folder. |

See also: [Full installation](../guides/full-installation.md), [Databases](../architecture/databases.md).

## Generated configuration structure

`config/adopter/adopter-config.yaml` is the central file produced by the `./config.sh` wizard. From it are derived operational files consumed by the backend (`installationConfig.json`, `mapLayersConfig.json`, `downloadThemesConfig.json`, `about-config.json`) and the migration job (`application.yaml`), so each module does not need isolated manual configuration.

The `./config.sh` wizard produces a single `adopter-config.yaml` and derives all operational artifacts consumed by other modules. `downloadThemesConfig.json` enters this pipeline as the theme catalog for the Downloads screen and backend WFS proxy. `about-config.json` enters as the content index (banner + tabs) for the frontend About page.

```mermaid
flowchart LR
  configSh["./config.sh"]
  configSh --> installJson["installation-config.json"]
  configSh --> mapJson["mapLayersConfig.json"]
  configSh --> downloadJson["downloadThemesConfig.json"]
  configSh --> aboutJson["about-config.json"]
  configSh --> appYaml["dsp-job-data-migration application.yaml"]
  configSh --> dotenvStorage[".env DSP_OBJECT_STORAGE_* / DSP_SOURCE_*"]
  mapJson --> gsMap["GeoserverExhibition/Download map"]
  installJson --> build["docker compose build<br/>per-repo config"]
  mapJson --> build
  gsMap --> build
  downloadJson --> build
  aboutJson --> build
  appYaml --> build
  downloadJson --> geoJobImg["dsp-job-geo-file-generation /config"]
  dotenvStorage --> setupSh["./setup.sh writes crons to .env"]
  build --> backendImg["dsp-backend /config"]
  build --> geoserverImg["GeoServers /config"]
  build --> jobImg["dsp-job-migration /config"]
  dotenvStorage --> geoJobEnv["dsp-job-geo-file-generation env"]
```

- **`./config.sh`** — adopter entry point; wizard, reapply, or recreate `adopter-config.yaml` and generate operational JSON/YAML listed above.
- **`select-runtime-config.sh`** — on Docker build, picks active file or `.example` and copies to `/config` inside the image.
- **`installation-config.json`** — labels, hierarchy, screens, KPIs, and `screens.home.detail.fields` (`DSP_INSTALLATION_CONFIG_FILE`). That array does **not** go to the job `application.yaml`.
- **`mapLayersConfig.json`** — WMS groups and layers; published on GeoServers by `populate_geoserver.sh`.
- **`downloadThemesConfig.json`** — download themes (AOI + `etl.layers[]`); `formats` is `csv` and `gpkg`; `wfsBaseUrl` at `${DSP_PUBLIC_BASE_URL}/geoserver-download/dsp/wfs`.
- **`about-config.json`** — About index (`enabled`, `bannerTitle`, `tabs` with ids `tab-1`, `tab-2`, …).
- **`application.yaml` (migration)** — ETL plan. Copied to the migration job image at build (with entrypoint and GeoServer publish scripts).
- **`dsp-job-geo-file-generation`** — Spring Boot via `application.properties` in the JAR; Compose injects `SPRING_DATASOURCE_*`, `DSP_OBJECT_STORAGE_*`, and `DSP_DOWNLOAD_THEMES_FILE`. Only `downloadThemesConfig.json` is baked to `/config`. Cron in `.env` via `./setup.sh`. The **migration** job still uses external YAML + `SPRING_CONFIG_LOCATION`.
- **Images `dsp-backend`, GeoServers, `dsp-job-migration`, databases, and `dsp-gateway`** — app configs copied at build from each component repo (GeoServers use `config/Geoserver*/map/` in dsp-core); the migration job ships `populate_geoserver_*.sh` in its own repo; volumes hold data only (and gateway cache).
- **Image `dsp-object-storage`** — SeaweedFS (`weed mini`) with credentials in `s3.json` in the image. Volume `dsp_object_storage_data` holds objects; internal volume size and count are computed by `weed mini` from free space on the Docker volume.

See also: [Data flow](../architecture/data-flow.md) (runtime) and [dsp-backend](backend.md) (download environment variables).
