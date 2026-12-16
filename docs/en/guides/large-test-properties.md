# Manage properties (option 2)

[Generate large test databases](large-test-databases.md) · option **[2] Manage properties (AOI)**

This is where you **set the size** of the source. Meshes from option **1** must already exist.

```text
[2] Manage properties (AOI)
    Create, append, or update rows
```

The wizard lists JDBC, a snapshot of what is already in the database, and steps **01–08**. Enter keeps the value in brackets. At the end there is a summary, a time estimate (except in Update mode), and **Confirm load**. Create/Replace warns that current properties will be deleted.

## Operation modes (01)

| Choice | Name | What it does | What “count” means |
|--------|------|----------------|-------------------|
| **1** | Create/Replace | Truncates `geo.limite_imovel` and CAR features and generates the load from scratch | Total properties in the table |
| **2** | Append | Keeps rows; inserts new ones after the largest `cd_imovel` | How many **new** rows |
| **3** | Update | Picks existing properties (seed), expands geometry by **15 m**, sets `dt_atualizacao = now()` | How many rows to **change** (cannot exceed the current total) |

One mode per run. For a volume test, use **Create/Replace**. Update does **not** grow the table and does **not** ask complexity, vertices, or molds.

## Count (02)

Each property is an area of interest (AOI) in `geo.limite_imovel`. That number is the main lever for disk, RAM, and time. Start with a few thousand to validate; then run Create/Replace again with the volume-test count.

## Geometry (03–05)

Points are drawn uniformly (seeded) inside the Brazil ring from the demo seed. The circle is **not** clipped to the coast: a point at sea becomes a property in the ocean.

**Circles (majority):** a **200–1,000 m** buffer around the point.

**Complex outline (percent in step 03):** diameter **500 m–5 km**, up to 6 spikes. The coarse ring has 80 vertices; then a wave on each edge up to the vertex range (step **04**, default 5,000–15,000; the maximum includes the closing vertex). If the wave self-intersects, it retries at half amplitude, then vertices on the straight edge. Only if the coarse ring also fails does it fall back to a circle.

**Molds (05):** how many precomputed complex shapes (default 100). Each complex property **shifts a copy** to its center. **0** draws a unique outline per property (much slower). The time estimate adds a fixed **~15 s** to build 100 molds.

![Close-up of a complex property outline generated for volume tests](../assets/images/large-test-complex-outline.png)

*Caption: dense border. **Geometry complexity** sets the share; **Vertices** sets how dense the wave is.*

## Municipality link (06)

By default the property id is two random letters plus a sequence (`QK-000000012345`) and `cd_mun` is a 7-digit sequence — **not** an IBGE code.

With **Link municipality = Yes**, the centroid looks up `geo.municipio`: `cd_mun` becomes the IBGE code and the two letters become the UF acronym. A centroid outside every municipality **keeps** the synthetic code.

With **No**, the synthetic code stays. In menu option **5**, do **not** filter by municipality, or migration returns **zero** rows. Detail: [Generate DSP configuration](large-test-dsp-config.md).

## Complementary features (07)

With **Generate features = Yes**, each property with valid geometry gets three rows:

| Table | Id | How it is drawn |
|-------|----|-----------------|
| `geo.area_consolidada` | `{cd_imovel}-AC` | Half of the property bounding box, **minus** the river corridor |
| `geo.vegetacao_nativa` | `{cd_imovel}-VN` | The other half, **minus** the river |
| `geo.rio` | `{cd_imovel}-RIO` | A **10 m** corridor across the property on a seeded azimuth, **clipped** to the boundary (it does not leave the property) |

![Zoomed map with consolidated area, native vegetation, and river](../assets/images/large-test-map-car-layers.png)

*Caption: the three features on the map (**Informações ambientais** group). Consolidated area and native vegetation take halves of the box; the river crosses the property and stays inside the boundary.*

All three tables use `cd_feicao`, `cd_imovel`, `dt_criacao`, `geom` (MultiPolygon 4674). Create/Replace **empties** those tables first. Append only builds features for new properties. Update rebuilds features for touched properties.

**No** makes the load faster and leaves the tables empty (or only what was already there, on Append).

## Seed (08)

The **Seed** exists so the load is **not a different lottery on every run**. Position, shape, name, status, creation dates, and features come from a deterministic generator: seed number + property sequence. Without it, each machine (or each rerun) would produce a “similar” Brazil with different properties — and nobody could replay a bug, a volume test, or a screenshot.

**Any number works.** There is no “correct” seed. The value in brackets (usually `112233`) is only the default; press Enter, or type another integer (`1`, `42`, `20261209`…). Different seeds generate **different** bases. The same seed generates the **same** base.

If two people (or the same person, twice) answer the wizard **the same way** — Create/Replace, same count, same complexity, same vertices and molds, same municipality link, same features, and **the same seed** — the property set matches: same `cd_imovel`, names, polygons, `status`, `dt_criacao`, and CAR features. That holds on different computers, in CI, and after deleting the volume and generating again.

What else must match besides the seed:

| Must be the same | Why |
|------------------|-----|
| Count and Create/Replace mode | The seed feeds the 1st, 2nd, 3rd property…; another count is another set |
| Complexity, vertices, molds, link, features | They change geometry and columns; the seed alone does not override that |
| Meshes from option **1** (same IBGE ZIP) | Municipality linking uses real polygons; the ZIP is the same extract, not from the seed |

What does **not** match: wall-clock load time, the duration manifest, and **Update** mode (`dt_atualizacao = now()`). **Append** continues the sequence already in the table: it is reproducible only if the starting table is the same.

For the whole team to see the same map: agree on a number (the default is fine) and the rest of the wizard answers. For a second scenario on the same laptop, change only the seed.

## What each property row contains

| Column | Source |
|--------|--------|
| `cd_imovel` | Two-letter prefix + 12 digits; with linking, the letters become the UF |
| `cd_mun` | Sequence or IBGE code, per step 06 |
| `nm_imovel` | Land + bird + adjective + color + two digits (lists in `scripts/fake-source/data/`). Example: `Fazenda Sabiá Exuberante Azul 42`. Duplicate names are allowed |
| `status` | Seeded: **ATIVO** 70%, **PENDENTE** 15%, **SUSPENSO** 10%, **CANCELADO** 5% |
| `geom` | Circle or complex outline (or fallback to a circle) |
| `dt_criacao` | Determined by the seed, in the last 5 years (relative to the load) |
| `dt_atualizacao` | About 10% of rows, after `dt_criacao` (on Update, every touched row gets `now()`) |

Indexes after the load: GiST on `geom`, plus `cd_mun`, `status`, `dt_criacao`, `dt_atualizacao`.

The terminal prints time per stage (helpers, truncate, load, link, indexes; inside the load: country, point, buffer, wave) and projects 100 thousand, 1 million, and 10 million at the **same** settings — that covers **source generation only**. Full-pipeline time and disk (migration, KPIs, CSV/GPKG) are in the [reference measurement (1M properties)](large-test-measurement-1m.md). Counts by type (circle / complex / fallback) live in `geo_sample.aoi_load_stats`. The last load’s manifest is `config/db/fake-source/cache/run-manifest.json`.

## After this

[Status and infrastructure](large-test-status.md) for totals. [Generate DSP configuration](large-test-dsp-config.md) for YAML. [Inject defects](large-test-defects.md) only if you want to dirty the source **after** a clean load.
