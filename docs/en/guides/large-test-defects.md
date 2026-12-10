# Inject defects (option 3)

[Generate large test databases](large-test-databases.md) · option **[3] Inject defects**

## What it is for

It changes **existing rows** on the JDBC source to simulate invalid or inconsistent data. The migration job is **not** changed: you test how the DSP reacts to a dirty source.

It does not generate volume. Use it **after** a clean load in option **2**. Skip it for a “happy path” volume run.

```text
[3] Inject defects
    Apply test profiles to the data
```

## What the wizard asks

1. **Profile** — one of the four packs below (default **1**).
2. **Number of cases** — how many cases to apply, keeping the profile **ratio** (defaults: 6 / 3 / 1 / 10 depending on the profile).
3. **Seed** — **any number works** (the default in brackets is fine). The seed exists so injection is **repeatable**: the same profile + the same number of cases + the **same seed**, on the **same** option **2** load, touch the same `cd_imovel` values on any machine and on a second run. A different seed picks different properties. Without the seed, each run would dirty different rows and the test could not be compared.

The injection log goes to `geo_sample.defect_apply_log`. The last injection manifest is `config/db/fake-source/cache/defect-run-manifest.json`.

## Profiles

| Menu | Profile | What it applies (default mix) | Needs CAR features |
|------|---------|-------------------------------|--------------------|
| **1** | smoke-aoi | 2 NULL geometries, 1 empty polygon, 1 invalid ring (bowtie), 1 municipality `9999999`, 1 inverted date | No |
| **2** | smoke-car | 1 orphan feature (no parent property), native vegetation removed from one property, consolidated area shifted outside the boundary | Yes (option **2** with features **Yes**) |
| **3** | smoke-territory | 1 municipality with invalid geometry; needs **at least 3** properties linked to it | No, but municipality linking helps |
| **4** | demo-misto | Union of the three profiles | Yes |

Catalog defects the profiles do **not** use on their own (they exist in JSON, but the menu only offers the four profiles): `aoi-status-unknown`, `uf-sigla-mismatch`.

## How to undo

| What was corrupted | How to get back to clean |
|--------------------|--------------------------|
| Properties / CAR features only | Option **2**, **Create/Replace** mode |
| Municipality (`smoke-territory` or **demo-misto**) | Option **1** again (reimports IBGE meshes). Reloading AOI alone does **not** fix the municipality polygon |

Today the migration job **skips** null or empty AOI geometry in the reader. Infrastructure failures (missing table) follow the project lab rules; do not expect the DSP to “repair” the source.

## After this

[Status and infrastructure](large-test-status.md) shows **Defects / Log rows**. For a clean volume run, go back to [Manage properties](large-test-properties.md) in Create/Replace **before** [generating YAML](large-test-dsp-config.md).
