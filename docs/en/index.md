# DSP — Documentation

Documentation portal for the [**Data Sharing Platform (DSP)**](https://www.digitalpublicgoods.net/r/rer-dsp-rural-environmental-registry-data-sharing-platform): a platform that synchronizes, visualizes, and publishes geospatial data from a JDBC source, without querying the production database in real time.

## What the DSP is

The [**DSP**](https://www.digitalpublicgoods.net/r/rer-dsp-rural-environmental-registry-data-sharing-platform) (*Data Sharing Platform*) is a digital public good (DPG) that **shares, visualizes, and publishes** geospatial data for the general public or for partners. The source is a PostgreSQL/PostGIS database; the platform does not require a specific schema or domain. Its architecture combines a REST API, a web frontend, PostgreSQL/PostGIS databases, GeoServer, and data migration and synchronization jobs.

In the **Brazilian context**, the DSP corresponds to the [CAR public consultation](https://consulta.car.gov.br/): an interface where anyone consults declared environmental data on registered rural properties on a map, with filters, indicators, and geographic layers.

![DSP home screen — map and filters](assets/images/dsp-home.png)

*Caption: DSP home screen—map, territorial hierarchy, and property search (equivalent to CAR public consultation in the Brazilian context).*

## A relevant application: RER

[**RER**](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) (*Rural Environmental Registry*) is the DPG for registering geospatial environmental information on rural properties; the DSP publishes that data for consultation and download. In the Brazilian context, registration corresponds to the **Rural Environmental Registry national system (CAR — *Cadastro Ambiental Rural*)**, enhanced in partnership with Dataprev. In November 2025, at COP30, Brazil’s Ministry of Management and Innovation (MGI) [recognized CAR as a digital public good](https://www.gov.br/gestao/pt-br/assuntos/noticias/2025/novembro/na-cop30-mgi-lanca-o-car-como-primeiro-bem-publico-digital-do-brasil) — the first from the federal government in the Digital Public Goods Alliance (DPGA) catalog — under the international name *Rural Environmental Registry* (RER).

In the **Brazilian context**, the [RER](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) registration module corresponds to the [**Pre-filled Registration Module**](https://www.gov.br/car/pt-br/assuntos/sicar-federal-orientacoes-de-uso#modulo-de-cadastro-pre-preenchido) of [SICAR](https://www.car.gov.br/): owners and responsible parties register and update rural properties with pre-filled data and integration across public databases.

![RER registration module — map on the property registration screen](assets/images/rer-register-property-map.png)

*Caption: [RER](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) registration module UI (pre-filled registration), with a map to locate and register the rural property.*

## Software architecture

```mermaid
flowchart LR
  browser["BROWSER<br/>Public map consultation."]
  gw["GATEWAY<br/>nginx · single HTTP entry.<br/>/dsp/ · /dsp-backend/ · GeoServers."]

  srcDb[("YOUR DATABASE<br/>Your organization's DB to migrate from.<br/>Source for the DSP.")]
  jobMig["JOB-DATA-MIGRATION<br/>Spring Batch ETL.<br/>source → dsp-db + geoserver-db."]
  jobGeo["JOB-GEO-FILE-GENERATION<br/>Pre-generates download files.<br/>"]
  core["CORE<br/>CONFIG · SETUP · START.<br/>Prepares DBs and orchestrates modules."]

  dspDb[("DSP DB<br/>Operational: business + bbox/centroid.")]
  gsDb[("GEOSERVER DB<br/>Full geometry dsp.*<br/>Read by both GeoServers.")]
  objStor[("OBJECT STORAGE<br/>SeaweedFS S3.<br/>")]

  be["DSP BACKEND<br/>REST API and business rules."]
  fe["DSP FRONTEND<br/>Web platform UI.<br/>Consultation, maps, sharing."]

  gsEx["GEOSERVER-EXHIBITION<br/>Publishes layers for viewing.<br/>WMS/WFS map service."]
  gsDl["GEOSERVER-DOWNLOAD<br/>WFS for download export.<br/>Used by the backend."]

  browser --> gw
  gw -->|/dsp/| fe
  gw -->|/dsp-backend/| be
  gw -->|/geoserver-exhibition/| gsEx

  jobMig -->|read| srcDb
  jobMig -->|"business + bbox/centroid"| dspDb
  jobMig -->|"full geom"| gsDb
  core -.config/schema/build.-> jobMig
  core -.-> jobGeo
  core -.-> dspDb
  core -.-> gsDb
  core -.-> objStor
  core -.-> gw
  core -.-> be
  core -.-> fe
  core -.-> gsEx
  core -.-> gsDl

  dspDb --> be
  gsDb --> gsEx
  gsDb --> gsDl
  gsDb --> jobGeo
  jobGeo -->|"pre-generated CSV and GPKG"| objStor
  be -->|WFS downloads| gsDl
  be -->|CSV and GPKG when available| objStor

  classDef app fill:#0f766e22,color:#115e59,stroke:#0f766e,stroke-width:2px
  classDef geoCls fill:#16653422,color:#14532d,stroke:#166534,stroke-width:2px
  classDef db fill:#b4530922,color:#92400e,stroke:#b45309,stroke-width:2px
  classDef job fill:#7c2d1222,color:#7c2d12,stroke:#9a3412,stroke-width:2px
  classDef coreCls fill:#312e8122,color:#312e81,stroke:#4338ca,stroke-width:2px
  classDef entryCls fill:#1e3a5f22,color:#1e3a5f,stroke:#2563eb,stroke-width:2px
  classDef storageCls fill:#4c1d9522,color:#4c1d95,stroke:#7c3aed,stroke-width:2px

  class fe,be app
  class gsEx,gsDl geoCls
  class dspDb,gsDb,srcDb db
  class jobMig,jobGeo job
  class core coreCls
  class browser,gw entryCls
  class objStor storageCls
```

!!! tip "Where to start"
    The operational entry point is the `dsp-core` repository: use `./config.sh`, `./setup.sh`, and `./start.sh` to bring up the stack with Docker Compose (PostgreSQL/PostGIS databases, nginx gateway, Exhibition and Download GeoServers, backend, frontend, and migration job).

    With a real JDBC source, the core also starts object storage (SeaweedFS) and the geo-file job (pre-generated download CSV and GeoPackage), via the Compose profile `object-storage`. In [Quick start](guides/quick-start.md) (demo with synthetic seed) those two services are not included—downloads use GeoServer Download.

## Where to start

| Goal | Page |
|------|------|
| Understand what the DSP is and whether it fits your organization | [What is the DSP](what-is-the-dsp.md) |
| Learn about the 6 modules and how they connect | [DSP modules](dsp-modules.md) |
| Try the DSP: run a local demo in minutes (synthetic seed, evaluation only) | [Quick start](guides/quick-start.md) |
| Install everything on your own infrastructure | [Full installation](guides/full-installation.md) |
| Generate a large Brazil source and test ETL, map, and jobs at that size | [Generate large test databases](guides/large-test-databases.md) |

## Documentation map

| Section | Content |
|---------|---------|
| [What is the DSP](what-is-the-dsp.md) | Purpose, problem solved, use cases |
| [DSP modules](dsp-modules.md) | Responsibility and technology of each module |
| [Quick start](guides/quick-start.md) | Local demo for testing—synthetic seed, no external database |
| [Installation guides](guides/full-installation.md) | Full installation with a real JDBC source |
| [Architecture](architecture/overview.md) | Layers, data flow, databases |
| [Module reference](modules/core.md) | Technical detail per repository |
| [Generate large test databases](guides/large-test-databases.md) | Fake Brazil JDBC source — generate volume and test migration (menu options 1–6) |

---

This documentation (`dsp-docs`) is the **single technical documentation source** for the DSP ecosystem—other repositories do not maintain their own `docs/` folders.
