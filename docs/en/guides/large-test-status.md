# Status and infrastructure (options 4 and 6)

[Generate large test databases](large-test-databases.md) · **[4] Check status** and **[6] Manage infrastructure**

## Option 4 — Check status

```text
[4] Check status
    Container, JDBC, meshes, properties, features, and defects
```

It does not change data. It shows the **CONNECTION** block and, if Postgres is up, the counts.

### CONNECTION

| Field | Typical value |
|-------|----------------|
| Container | `dsp-source-fake-brasil` (`running` / `stopped` / `absent`) |
| Database | `fake_brasil_source` |
| User / Password | `fake_brasil` / `fake_brasil` |
| Host port | `20659` |
| JDBC on the host | `jdbc:postgresql://localhost:20659/fake_brasil_source` |
| JDBC on the Docker network | `jdbc:postgresql://dsp-source-fake-brasil:5432/fake_brasil_source` |
| psql | `docker exec -it dsp-source-fake-brasil psql -U fake_brasil -d fake_brasil_source` |

DSP jobs on `dsp_network` use the **Docker** URL. DataGrip and `psql` on your machine use the **host** URL.

If the container is not up: *Postgres is not up. Use [1] Initialize environment.* If the container exists but the database is not accepting connections yet, status says so and does not count tables.

### Counts

| Block | Rows | Meaning |
|-------|------|---------|
| Territorial meshes | Countries / Federative units / Municipalities | Result of option **1** (usually 1 / 27 / thousands of municipalities) |
| Properties (AOI) | Total | Rows in `geo.limite_imovel` |
| | With an IBGE municipality | Join to `geo.municipio` — option **2** linking worked |
| Environmental features | Consolidated area / Native vegetation / River | Features from step 07 |
| Defects | Log rows | Rows in `geo_sample.defect_apply_log` (0 if option **3** never ran) |

Tables that do not exist yet show as **0**, not as an error.

If there are no meshes: *No meshes. Use [1] Initialize environment.* If there are meshes and zero properties: *No properties. Use [2] Manage properties (AOI).*

### DataGrip

1. Data source: host `localhost`, port `20659`, database `fake_brasil_source`, user/password from status.
2. Under **Schemas**, enable `geo` and `geo_sample` as well as `public`, then **Refresh**.
3. Fast views in `public` (no geometry in the grid): `v_geo_pais`, `v_geo_unidade_federativa`, `v_geo_municipio`, `v_geo_limite_imovel`.
4. Full polygons: `geo.*`. DataGrip does not draw a map; export `ST_AsGeoJSON(geom)` if you need it.

![DataGrip on geo.limite_imovel in the fake Brazil JDBC source](../assets/images/large-test-datagrip-source.png)

*Caption: source on port `20659`. Names are land + bird + adjective + color + two digits.*

## Option 6 — Manage infrastructure {#option-6-manage-infrastructure}

```text
[6] Manage infrastructure
    Stop the environment or remove data
```

| Choice | Effect |
|--------|--------|
| **1** | Stops the container; volume `fake_brasil_source_data` **stays**. Starting again (option **1**) reopens the same data. |
| **2** | Stops the container and **deletes** the volume. Meshes and properties are gone. The IBGE ZIP in `cache/` **stays**. |
| **0** | Back to the menu. |

There is a confirmation (Y/n). Network `dsp_network` is **not** removed (the DSP stack uses it too).

After deleting the volume, start again from [option 1](large-test-initialize.md).
