# Data flow

## How does data flow between components?

```mermaid
sequenceDiagram
  participant Src as Adopter JDBC source
  participant Job as dsp-job-data-migration
  participant JobGeo as dsp-job-geo-file-generation
  participant DspDb as dsp-db
  participant ExDb as geoserver-db
  participant S3 as SeaweedFS (object storage)
  participant GsEx as GeoServer Exhibition
  participant GsDl as GeoServer Download
  participant Be as dsp-backend
  participant Fe as dsp-frontend

  Job->>Src: Reads attributes + geometry (watermark filter)
  Job->>DspDb: Writes business + bbox/centroid (UPSERT)
  Job->>ExDb: Writes attributes + full geom (UPSERT)
  Job->>DspDb: Metadata + watermark (data_migration schema)
  Job->>ExDb: Reads geom (kpi-job)
  Job->>DspDb: Updates area + kpi_measure (kpi-job)
  GsEx->>ExDb: Publishes WMS/WFS layers (map)
  GsDl->>ExDb: Publishes the same layers for WFS (downloads)
  JobGeo->>ExDb: Reads geometry to build territorial CSV and GeoPackage
  JobGeo->>S3: Writes file and metadata (S3 API)
  JobGeo->>DspDb: Batch metadata (geo_file_generation schema)
  Be->>DspDb: Reads business data (no full geometry)
  Fe->>Be: GET /config/installation (KPI cards)
  Fe->>Be: POST /totalizer/ (KPI values)
  Fe->>Be: Consumes REST API (search, downloads)
  Fe->>Be: POST /downloads/search and GET /downloads/file
  alt search and the theme object exists
    Be->>S3: HEAD (availability and dates)
  else search without an object
    Be->>GsDl: WFS GetFeature (availability and updated_at)
  end
  alt pre-generated file exists in the bucket
    Be->>S3: Streams the object
  else file fallback
    Be->>GsDl: WFS GetFeature (CSV or GPKG)
  end
  Fe->>GsEx: Consumes WMS/WFS directly for maps and AOI geometry
```

## Step-by-step explanation

1. **Job reads the adopter JDBC source.** `dsp-job-data-migration` connects to the source database (datasource `source`) and reads attributes and geometries within the **watermark** window (`creation-date-column` + optional `updated-at-column`) and the `where-clause`.
2. **Dual-write to both destinations.** Each delta run writes simultaneously to:
   - `dsp-db` (datasource `target`): business data, `boundary_box`, and `centroid_coordinates` — **without** full geometry.
   - `geoserver-db` (datasource `geo-target`): the same attributes, but **with** full `geom`.
   The watermark advances in `data_migration.BATCH_JOB_EXECUTION_SYNC_STATE` only if the job finishes `COMPLETED`.
3. **Post-migration KPI job.** `kpiCalculationJob` reads geometries in `geoserver-db`, computes each AOI area (`ST_Area`), and writes `dsp.area_of_interest.area` on `dsp-db`. For each configured theme it sums areas per layer and writes `dsp.kpi_measure` (`area_of_interest_id`, `value`, `kpi_name`). It runs after AOI and layers (`@Order(3)`). It does not change geo-target. Detail: [KPI calculation](../modules/job-data-migration/overview.md#kpi-calculation).
4. **Two GeoServers read geoserver-db.** Both publish FeatureTypes from the same `dsp-geoserver-db` and the same `mapLayersConfig.json`:
   - **GeoServer Exhibition** — WMS/WFS for map navigation.
   - **GeoServer Download** — WFS used by the backend for exports when there is no pre-generated CSV or GeoPackage.
5. **Geo-file job and SeaweedFS (real adopter).** `dsp-job-geo-file-generation` runs on a schedule (setup) when the `object-storage` profile is active. It does **not** read the watermark directly — the migration job owns the watermark. After each **successful** migration run, migration compares what changed since the previous watermark (same temporal window as the delta) and sets `requires_s3_file_regeneration` on affected level 2 and 3 territories in `dsp-db` — including parent municipalities when areas of interest changed. On first load (no watermark stored yet), all relevant territories are marked pending. On the next geo-file round, it lists only territories with that flag, reads features in `geoserver-db`, generates CSV and GeoPackage files per configured theme and format, and publishes to **SeaweedFS** (`dsp-object-storage`, S3 API); when each territory finishes, it clears the flag and sets `last_generated_s3_file_at`. Spring Batch metadata for geo-file lives in the `geo_file_generation` schema on `dsp-db` (isolated from `data_migration`). If migration fails, flags are **not** changed — avoiding publishing downloads from incomplete data. In local demo without JDBC, object storage and geo-file are usually off; steps below that mention S3 do not apply.
6. **Backend serves the API from dsp-db.** `dsp-backend` reads only `dsp-db` for business data; because that database has no full geometry, the API does not expose whole polygons — only bounding box and centroid, plus operational attributes. Home cards use `TotalizerService`: count/sum of AOI `area` and sums in `kpi_measure` by `kpi_name`, according to `installation-config.json`. Click/selection interactions that use these lightweight representations may be slightly less precise than the map drawing (performance trade-off; see [Architecture — Data flow](overview.md#data-flow)).
7. **Downloads go through the backend.** The UI calls `POST /downloads/search` and `GET /downloads/file`. The backend validates the territory in `dsp-db`. On search, when the theme object exists in SeaweedFS, one `HeadObject` sets availability and both dates; otherwise search uses the WFS. On file download, when the object exists, the backend streams the body; otherwise it queries GeoServer Download via WFS (internal URL on the Docker network). The browser does **not** download files directly from GeoServer or the bucket.
8. **Maps still consume GeoServer Exhibition directly.** `dsp-frontend` consumes WMS/WFS from Exhibition to draw layers and load AOI geometry — separate from file downloads.

With object storage, heavy export usually leaves the critical path of GeoServer Download; Download WFS remains the fallback. Full geometry stays in a single PostGIS (`geoserver-db`).

Full column contract per database: [Databases](databases.md).
