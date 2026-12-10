# Gerar configuração do DSP (opção 5)

[Gerar bases grandes para teste](large-test-databases.md) · opção **[5] Generate DSP configuration**

## O que esta opção faz

Grava `config/adopter/adopter-config.yaml` apontando o DSP para a origem fake. **Não** chama o `./config.sh`. Sem o reaplicar, backend, job e GeoServers continuam com a configuração antiga.

```text
[5] Generate DSP configuration
    adopter-config.yaml (JDBC, municipalities, environmental features)
```

Use as **mesmas** decisões da [opção 2](large-test-properties.md) (vínculo com município e feições). O assistente tenta detectar o que já está no banco e sugere o padrão.

O YAML ativo está no `.gitignore`. O molde versionado é `config/adopter/fake-brasil-adopter-config.template.yaml`.

## Perguntas do assistente

### 01 — JDBC

| Escolha | URL gerada | Quando |
|---------|------------|--------|
| **1** Docker network (recomendado) | `jdbc:postgresql://dsp-source-fake-brasil:5432/fake_brasil_source` | Job de migração e demais containers na `dsp_network` |
| **2** Host | `jdbc:postgresql://localhost:20659/fake_brasil_source` | Processo **fora** do Docker (DataGrip não precisa disto; o job no Compose **não** alcança `localhost` do host) |

Usuário e senha no YAML: `fake_brasil` / `fake_brasil`. SRID de todos os níveis: **4674**.

### 02 — Municipalities on the AOI

*Filter properties by municipality (real cd_mun)*

O terminal mostra quantos imóveis existem e quantos já têm município IBGE.

| Resposta | O que entra no YAML (AOI) | Use quando |
|----------|---------------------------|------------|
| **Yes** | `territory_level_3_column: cd_mun` e `where_clause` com `cd_mun IN (SELECT cd_mun FROM geo.municipio)` | Opção **2** com **Link municipality = Yes** |
| **No** | Sem coluna L3 no AOI; `where_clause: 1=1`. O DSP deriva o município pela geometria contra `dsp.territory_level_3` | Opção **2** **sem** vínculo |

Se a carga usou códigos sintéticos e você filtrar por município, a migração de imóveis volta **zero** linhas.

Quando a maioria dos imóveis já está vinculada, o padrão do assistente é **Yes**; caso contrário, **No**.

### 03 — Environmental features

*Include environmental features*

| Resposta | YAML | KPIs |
|----------|------|------|
| **Yes** | Três entradas em `etl.layers` (`area_consolidada`, `vegetacao_nativa`, `rio`), grupo `environmental_layers`, desligadas no mapa por padrão | `theme_count: 3` (área consolidada, vegetação nativa, rio) |
| **No** | `etl.layers: []` | `theme_count: 0` |

Se `geo.area_consolidada` já tem linhas, o padrão é **Yes**; senão, **No**. Feições no YAML com tabela vazia na origem só geram tema sem dado.

Cada camada no YAML mapeia `cd_feicao` → imóvel pai `cd_imovel`, SRID 4674. Com filtro de município, o `where_clause` das feições também exige imóvel cujo `cd_mun` exista em `geo.municipio`.

## O que o YAML descreve além disso

Níveis fixos (sempre):

| Bloco | `source_table` | PK | Pai |
|-------|----------------|----|-----|
| L1 | `geo.pais` | `cd_pais` | — |
| L2 | `geo.unidade_federativa` | `sigla_uf` | `cd_pais` |
| L3 | `geo.municipio` | `cd_mun` | `sigla_uf` |
| AOI | `geo.limite_imovel` | `cd_imovel` | município, se você filtrou |

Colunas extras do imóvel no DSP: `nm_imovel`, `status`. Hierarquia na UI: País / Estado / Município. Object storage no molde aponta para o SeaweedFS do Compose (usado depois do `./setup.sh` opção **2**, não pela origem fake).

Se o arquivo já existir, o assistente pede **Overwrite**. Senão, **Write file**.

## Depois do YAML: menus do core

Ainda na raiz do `dsp-core`:

```bash
./config.sh
```

Escolha **1 — Reaplicar**. Isso gera `application.yaml` do job, JSONs de mapa/KPI e o `.env` (`DSP_SOURCE_*`) a partir do YAML. Não edite esses arquivos gerados.

```bash
./setup.sh
```

Escolha **2 — Adotante real (ETL via JDBC)** — o mesmo caminho da [instalação completa](full-installation.md). O job **lê** a origem fake (somente leitura) e grava em `dsp-db` + `dsp-geoserver-db`.

```bash
./start.sh
```

Abra a URL do gateway (em geral `http://localhost:8026/dsp/`).

O mapa deve refletir o volume e, se as feições foram incluídas, os quatro cards de KPI:

![Mapa do DSP no Brasil após migrar uma origem fake grande](../assets/images/large-test-map-national.png)

*Legenda: grade territorial ligada; camadas ambientais desligadas.*

![Mapa aproximado com área consolidada, vegetação nativa e rio](../assets/images/large-test-map-car-layers.png)

*Legenda: **Informações ambientais** ligadas — confira que as feições da opção **2** chegaram, não só a quantidade de imóveis.*

Se o mapa estiver vazio: opção **4** (há imóveis?), opção **5** (filtro de município combinou com a carga?), `./config.sh` opção **1** depois do YAML.
