# Generate DSP configuration (option 5)

[Generate large test databases](large-test-databases.md) · option **[5] Generate DSP configuration**

## What this option does

It writes `config/adopter/adopter-config.yaml` pointing the DSP at the fake source. It does **not** run `./config.sh`. Without reapply, backend, job, and GeoServers keep the old configuration.

```text
[5] Generate DSP configuration
    adopter-config.yaml (JDBC, municipalities, environmental features)
```

Use the **same** choices as [option 2](large-test-properties.md) (municipality link and features). The wizard tries to detect what is already in the database and suggests defaults.

The active YAML is gitignored. The versioned template is `config/adopter/fake-brasil-adopter-config.template.yaml`.

## Wizard questions

### 01 — JDBC

| Choice | Generated URL | When |
|--------|---------------|------|
| **1** Docker network (recommended) | `jdbc:postgresql://dsp-source-fake-brasil:5432/fake_brasil_source` | Migration job and other containers on `dsp_network` |
| **2** Host | `jdbc:postgresql://localhost:20659/fake_brasil_source` | A process **outside** Docker (DataGrip does not need this; the Compose job **cannot** reach the host’s `localhost`) |

User and password in YAML: `fake_brasil` / `fake_brasil`. SRID for every level: **4674**.

### 02 — Municipalities on the AOI

*Filter properties by municipality (real cd_mun)*

The terminal shows how many properties exist and how many already have an IBGE municipality.

| Answer | What goes into YAML (AOI) | Use when |
|--------|---------------------------|----------|
| **Yes** | `territory_level_3_column: cd_mun` and `where_clause` with `cd_mun IN (SELECT cd_mun FROM geo.municipio)` | Option **2** with **Link municipality = Yes** |
| **No** | No L3 column on the AOI; `where_clause: 1=1`. The DSP derives the municipality from geometry against `dsp.territory_level_3` | Option **2** **without** linking |

If the load used synthetic codes and you filter by municipality, property migration returns **zero** rows.

When most properties are already linked, the wizard default is **Yes**; otherwise **No**.

### 03 — Environmental features

*Include environmental features*

| Answer | YAML | KPIs |
|--------|------|------|
| **Yes** | Three `etl.layers` entries (`area_consolidada`, `vegetacao_nativa`, `rio`), group `environmental_layers`, off on the map by default | `theme_count: 3` (consolidated area, native vegetation, river) |
| **No** | `etl.layers: []` | `theme_count: 0` |

If `geo.area_consolidada` already has rows, the default is **Yes**; otherwise **No**. Features in YAML with an empty source table only produce an empty theme.

Each layer maps `cd_feicao` → parent property `cd_imovel`, SRID 4674. With a municipality filter, the feature `where_clause` also requires a property whose `cd_mun` exists in `geo.municipio`.

## What else the YAML describes

Fixed levels (always):

| Block | `source_table` | PK | Parent |
|-------|----------------|----|--------|
| L1 | `geo.pais` | `cd_pais` | — |
| L2 | `geo.unidade_federativa` | `sigla_uf` | `cd_pais` |
| L3 | `geo.municipio` | `cd_mun` | `sigla_uf` |
| AOI | `geo.limite_imovel` | `cd_imovel` | municipality, if you filtered |

Extra property columns in the DSP: `nm_imovel`, `status`. UI hierarchy: Country / State / Municipality. Object storage in the template points at Compose SeaweedFS (used after `./setup.sh` option **2**, not by the fake source itself).

If the file already exists, the wizard asks **Overwrite**. Otherwise **Write file**.

## After the YAML: core menus

Still at the `dsp-core` root:

```bash
./config.sh
```

Choose **1 — Reapply**. That generates the job `application.yaml`, map/KPI JSON, and `.env` (`DSP_SOURCE_*`) from the YAML. Do not edit those generated files.

```bash
./setup.sh
```

Choose **2 — Real adopter (ETL via JDBC)** — the same path as [full installation](full-installation.md). The job **reads** the fake source (read-only) and writes to `dsp-db` + `dsp-geoserver-db`.

```bash
./start.sh
```

Open the gateway URL (usually `http://localhost:8026/dsp/`).

The map should reflect the volume and, if features were included, the four KPI cards:

![DSP map of Brazil after migrating a large fake source](../assets/images/large-test-map-national.png)

*Caption: territorial grid on; environmental layers off.*

![Zoomed map with consolidated area, native vegetation, and river](../assets/images/large-test-map-car-layers.png)

*Caption: **Informações ambientais** on — check that option **2** features arrived, not only the property count.*

If the map is empty: option **4** (are there properties?), option **5** (did the municipality filter match the load?), `./config.sh` option **1** after the YAML.
