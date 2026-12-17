# Status e infraestrutura (opções 4 e 6)

[Gerar bases grandes para teste](large-test-databases.md) · **[4] Check status** e **[6] Manage infrastructure**

## Opção 4 — Check status

```text
[4] Check status
    Container, JDBC, meshes, properties, features, and defects
```

Não altera dados. Mostra o bloco **CONNECTION** e, se o Postgres estiver no ar, as contagens.

### CONNECTION

| Campo | Valor típico |
|-------|----------------|
| Container | `dsp-source-fake-brasil` (`running` / `stopped` / `absent`) |
| Database | `fake_brasil_source` |
| User / Password | `fake_brasil` / `fake_brasil` |
| Host port | `20659` |
| JDBC on the host | `jdbc:postgresql://localhost:20659/fake_brasil_source` |
| JDBC on the Docker network | `jdbc:postgresql://dsp-source-fake-brasil:5432/fake_brasil_source` |
| psql | `docker exec -it dsp-source-fake-brasil psql -U fake_brasil -d fake_brasil_source` |

Jobs do DSP na `dsp_network` usam a URL **Docker**. DataGrip e `psql` na sua máquina usam a URL **host**.

Se o container não estiver no ar: *Postgres is not up. Use [1] Initialize environment.* Se o container existe mas o banco ainda não aceita conexão, o status avisa e não conta tabelas.

### Contagens

| Bloco | Linhas | Significado |
|-------|--------|-------------|
| Territorial meshes | Countries / Federative units / Municipalities | Resultado da opção **1** (em geral 1 / 27 / milhares de municípios) |
| Properties (AOI) | Total | Linhas em `geo.limite_imovel` |
| | With an IBGE municipality | Join com `geo.municipio` — vínculo da opção **2** deu certo |
| Environmental features | Consolidated area / Native vegetation / River | Feições da etapa 07 |
| Defects | Log rows | Linhas em `geo_sample.defect_apply_log` (0 se a opção **3** nunca rodou) |

Tabelas ainda inexistentes aparecem como **0**, não como erro.

Se não houver malhas: *No meshes. Use [1] Initialize environment.* Se houver malhas e zero imóveis: *No properties. Use [2] Manage properties (AOI).*

### DataGrip

1. Fonte: host `localhost`, porta `20659`, banco `fake_brasil_source`, usuário/senha do status.
2. Em **Schemas**, marque `geo` e `geo_sample` além de `public`, depois **Refresh**.
3. Views rápidas em `public` (sem geometria no grid): `v_geo_pais`, `v_geo_unidade_federativa`, `v_geo_municipio`, `v_geo_limite_imovel`.
4. Polígono completo: `geo.*`. O DataGrip não desenha mapa; exporte `ST_AsGeoJSON(geom)` se precisar.

![DataGrip em geo.limite_imovel na origem JDBC fake do Brasil](../assets/images/large-test-datagrip-source.png)

*Legenda: origem na porta `20659`. Nomes terra + ave + adjetivo + cor + dois dígitos.*

## Opção 6 — Manage infrastructure {#opcao-6-manage-infrastructure}

```text
[6] Manage infrastructure
    Stop the environment or remove data
```

| Escolha | Efeito |
|---------|--------|
| **1** | Para o container; o volume `fake_brasil_source_data` **permanece**. Subir de novo (opção **1**) reabre os mesmos dados. |
| **2** | Para o container e **apaga** o volume. Malhas e imóveis somem. O ZIP do IBGE em `cache/` **permanece**. |
| **0** | Volta ao menu. |

Há confirmação (Y/n). A rede `dsp_network` **não** é removida (a stack do DSP também a usa).

Depois de apagar o volume, comece de novo pela [opção 1](large-test-initialize.md).
