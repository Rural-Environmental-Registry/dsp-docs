# Generate large test databases

## How do I build a large Brazil dataset and test the DSP against it?

Use this guide when you need to **generate a large source database** and **test** the DSP as it will run with a real adopter: JDBC in, migration job, map, KPIs, downloads. You choose how many properties to create. The data is synthetic; the **path through the stack is the same** as [Full installation](full-installation.md).

This is **not** the local demo. [Quick start](quick-start.md) loads a **small** built-in seed **straight into** `dsp-db` — no JDBC, no migration job, not a volume test.

The whole fake-source path is the **menu** (English labels in the terminal):

```bash
./scripts/fake-source/fake-brasil.sh
```

Answer the questions. Each option has a page on what is generated and what the wizard asks.

!!! warning "Not for production"
    This database is **not** a stand-in for an adopter’s real source. Do not point a production DSP at it.

    Use it to **generate large datasets**, **test infrastructure** (disk, RAM, load time, GeoServers), and **develop** along the same path as a real install: JDBC migration, map, KPIs, and downloads, at scale.

To **plan disk and load window** for about **1 million properties** with the same menu profile (10% complex geometry, four themes, CSV/GPKG per state and municipality), see the [reference measurement (1M properties)](large-test-measurement-1m.md): ~**12 h 25 min** and ~**211 GB** in the DSP pipeline with JDBC source already loaded (~**13 h 40 min** / ~**249 GB** if the fake source is generated from scratch).

## Which path should I use?

| I want to… | Use |
|------------|-----|
| See the UI in a few minutes, with a handful of sample polygons | [Quick start](quick-start.md) (`./setup.sh` option **1**) |
| **Generate a large Brazil source** and **test** ETL, map, and jobs at that size | **This guide** (fake Brazil menu + `./setup.sh` option **2**) |
| Install with the organization's real database | [Full installation](full-installation.md) |

## What you have at the end

The menu starts a **separate** Postgres: container `dsp-source-fake-brasil`, port **20659**, database `fake_brasil_source`. That is the JDBC **source**. It is not `dsp-db`.

| Schema | Role |
|--------|------|
| `geo` | What the migration job reads: country, state, municipality, properties, environmental features |
| `geo_sample` | Load telemetry and defect log (not used by ETL) |
| `public` | Light DataGrip views (`v_geo_*`), no heavy geometry in the grid |

Territorial hierarchy ([IBGE meshes](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html), 2025 municipal extract, SRID **4674**):

| DSP level | Table | Key |
|-----------|--------|-----|
| L1 | `geo.pais` | `cd_pais` (`BR`) |
| L2 | `geo.unidade_federativa` | `sigla_uf` |
| L3 | `geo.municipio` | `cd_mun` |
| AOI | `geo.limite_imovel` | `cd_imovel` |

Optional features per property: `geo.area_consolidada`, `geo.vegetacao_nativa`, `geo.rio`.

JDBC user and password appear under **[4] Check status**.

## Recommended flow

1. **[1] Initialize environment** — Docker, PostGIS, meshes.
2. **[2] Manage properties (AOI)** — property count and geometry. The **seed** (any number) makes the same load come out the same on another computer or on a second run; detail in [Manage properties](large-test-properties.md#seed-08).
3. **[4] Check status** — check counts.
4. **[5] Generate DSP configuration** — adopter YAML (does not apply it to the DSP).
5. `./config.sh` option **1**, `./setup.sh` option **2**, `./start.sh`.

```mermaid
flowchart LR
  m1["1 Initialize"] --> m2["2 Properties"]
  m2 --> m4["4 Status"]
  m4 --> m5["5 YAML"]
  m5 --> cfg["config.sh option 1"]
  cfg --> setup["setup.sh option 2"]
  setup --> start["start.sh"]
```

**[3] Inject defects** is a lab (invalid data). **[6] Manage infrastructure** stops the container or deletes the volume (last item in the menu).

## Pages in this guide

| Menu / topic | Page |
|------|------|
| **Capacity planning (1M)** | [Reference measurement (1M properties)](large-test-measurement-1m.md) |
| **[1] Initialize environment** | [Initialize environment](large-test-initialize.md) |
| **[2] Manage properties (AOI)** | [Manage properties](large-test-properties.md) |
| **[3] Inject defects** | [Inject defects](large-test-defects.md) |
| **[4] Check status** | [Status and infrastructure](large-test-status.md) |
| **[5] Generate DSP configuration** and `./config.sh` / `./setup.sh` | [Generate DSP configuration](large-test-dsp-config.md) |
| **[6] Manage infrastructure** | [Status and infrastructure](large-test-status.md#option-6-manage-infrastructure) |

After `./start.sh`, the map shows the **volume** you generated, not the handful of demo polygons:

![DSP map of Brazil after migrating a large fake source — about 1.5 million properties](../assets/images/large-test-map-national.png)

*Caption: public consultation after migrating a large fake Brazil source. Territorial grid on; environmental layers off.*
