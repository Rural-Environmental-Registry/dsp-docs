# Initialize environment (option 1)

[Generate large test databases](large-test-databases.md) · option **[1] Initialize environment**

## What this option does

It starts (or reuses) the fake-source Postgres, downloads the IBGE municipal mesh if it is not already cached, imports the shapefile, and **builds the L1/L2/L3 hierarchy** in schema `geo`. Without this, option **2** has no municipality to place properties on.

Official source: IBGE [Territorial meshes](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html). The file the menu downloads is the 2025 municipal extract `BR_Municipios_2025.zip`, [available on the IBGE FTP on 9 December 2026](https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/Brasil/BR_Municipios_2025.zip). If IBGE publishes another edition, use the meshes page to find the current ZIP; the script still points at that 2025 file until it is updated.

It does not generate properties. `geo.limite_imovel` may exist empty (table stub).

## What you see in the menu

```text
[1] Initialize environment
    Docker, PostgreSQL, and IBGE territorial meshes
```

There are no follow-up questions: option **1** starts the process. The terminal shows a `LOG` and, at the end, a **RESULT** table with how many countries, federative units, and municipalities were loaded.

## How it is done

1. Ensures Docker network **`dsp_network`** (external, shared with the DSP stack). Creates it if missing.
2. **Builds** image `dsp-source-fake-brasil:local` and starts the Compose service (`config/db/fake-source/docker-compose.yml`).
3. Waits until Postgres accepts connections.
4. If the ZIP is not in the cache yet, downloads the 2025 municipal extract from IBGE [territorial meshes](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html) (`BR_Municipios_2025.zip`, [FTP on 9 December 2026](https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/Brasil/BR_Municipios_2025.zip)). Running again **does not** download again.
5. Extracts the shapefile and imports with GDAL (`ogr2ogr`) into a temporary table `geo._staging_municipio`, **EPSG:4674**, geometry promoted to multi.
6. Builds the final tables in SQL and **drops staging**.

Extensions in the container: PostGIS and schema `geo`. Named volume: `fake_brasil_source_data` (data survives if you only stop the container in option **6**).

If `ogr2ogr` is not on the machine, the script uses the `ghcr.io/osgeo/gdal` image for the import only.

## What is generated

| Table | Content | Keys and indexes |
|-------|---------|------------------|
| `geo.municipio` | One polygon per IBGE municipality. 7-digit `cd_mun`, `nm_mun`, `sigla_uf`, `geom`, `dt_criacao`, `dt_atualizacao` | PK `cd_mun`; GiST on `geom`; index on `sigla_uf` |
| `geo.unidade_federativa` | Union of municipality geometries per UF. `cd_pais` = `BR` | PK `sigla_uf`; GiST on `geom` |
| `geo.pais` | One row: `BR` / `Brasil`, union of all municipalities | PK `cd_pais`; GiST on `geom` |

Municipalities with no code, no UF, or empty geometry are dropped while building. The staging table does **not** remain.

Running option **1** again **rebuilds** country, UF, and municipality from the shapefile (`DROP` + `CREATE`). Properties already generated in option **2** are **not** deleted by this step — but new meshes can disagree with old `cd_mun` if IBGE changes. For a clean base: option **6** deleting the volume, then option **1** again.

## On-disk cache

The ZIP and extract live under `config/db/fake-source/cache/` (not in Git). Deleting the Docker volume does **not** delete that cache. Option **6** also leaves `cache/` alone.

## After this

Go to [Manage properties](large-test-properties.md) (option **2**). To check JDBC and counts: [Status and infrastructure](large-test-status.md).
