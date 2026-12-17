# Gerar bases grandes para teste

## Como gerar uma base grande do Brasil e testar o DSP nela?

Use este guia quando precisar **gerar um banco de origem grande** e **testar** o DSP como ele roda com um adotante real: JDBC na entrada, job de migração, mapa, KPIs, downloads. Você escolhe quantos imóveis criar. Os dados são sintéticos; o **caminho na stack é o mesmo** da [Instalação completa](full-installation.md).

Isto **não** é a demo local. O [Começando rápido](quick-start.md) carrega um seed **pequeno** **direto** no `dsp-db` — sem JDBC, sem job de migração, sem teste de volume.

Todo o caminho da origem fake é o **menu** (rótulos em inglês no terminal):

```bash
./scripts/fake-source/fake-brasil.sh
```

Responda às perguntas. Cada opção tem uma página com o que é gerado e o que o assistente pergunta.

!!! warning "Não é para produção"
    Este banco **não** substitui a origem de um adotante. Não aponte um DSP de produção para ele.

    Use-o para **gerar bases grandes**, **testar infraestrutura** (disco, RAM, tempo de carga, GeoServers) e **desenvolver** com o mesmo caminho da instalação real: migração JDBC, mapa, KPIs e downloads, em escala.

Para **dimensionar disco e janela de carga** com cerca de **1 milhão de imóveis** no mesmo perfil do menu (10% de geometrias complexas, quatro temas, CSV/GPKG por UF e município), use a [medição de referência (1 milhão)](large-test-measurement-1m.md): ~**12 h 25 min** e ~**211 GB** no pipeline DSP com origem JDBC já pronta (~**13 h 40 min** / ~**249 GB** se a origem fake for gerada do zero).

## Qual caminho usar?

| Eu quero… | Use |
|-----------|-----|
| Ver a interface em poucos minutos, com poucos polígonos de exemplo | [Começando rápido](quick-start.md) (`./setup.sh` opção **1**) |
| **Gerar uma origem grande do Brasil** e **testar** ETL, mapa e jobs nesse tamanho | **Este guia** (menu fake Brasil + `./setup.sh` opção **2**) |
| Instalar com o banco real da organização | [Instalação completa](full-installation.md) |

## O que existe no final

O menu sobe um Postgres **à parte**: container `dsp-source-fake-brasil`, porta **20659**, banco `fake_brasil_source`. Isso é a **origem JDBC**. Não é o `dsp-db`.

| Schema | Papel |
|--------|--------|
| `geo` | Dados que o job de migração lê: país, UF, município, imóveis, feições ambientais |
| `geo_sample` | Telemetria da carga e log de defeitos (não entra no ETL) |
| `public` | Views leves para o DataGrip (`v_geo_*`), sem geometria pesada no grid |

Hierarquia territorial ([malhas do IBGE](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html), recorte municipal 2025, SRID **4674**):

| Nível DSP | Tabela | Chave |
|-----------|--------|--------|
| L1 | `geo.pais` | `cd_pais` (`BR`) |
| L2 | `geo.unidade_federativa` | `sigla_uf` |
| L3 | `geo.municipio` | `cd_mun` |
| AOI | `geo.limite_imovel` | `cd_imovel` |

Feições opcionais por imóvel: `geo.area_consolidada`, `geo.vegetacao_nativa`, `geo.rio`.

Usuário e senha JDBC aparecem em **[4] Check status**.

## Fluxo recomendado

1. **[1] Initialize environment** — Docker, PostGIS, malhas.
2. **[2] Manage properties (AOI)** — quantidade e geometria dos imóveis. A **semente** (qualquer número) faz a mesma carga sair igual em outro computador ou na segunda execução; detalhe em [Gerenciar imóveis](large-test-properties.md#semente-08).
3. **[4] Check status** — conferir contagens.
4. **[5] Generate DSP configuration** — YAML do adotante (não aplica no DSP).
5. `./config.sh` opção **1**, `./setup.sh` opção **2**, `./start.sh`.

```mermaid
flowchart LR
  m1["1 Initialize"] --> m2["2 Properties"]
  m2 --> m4["4 Status"]
  m4 --> m5["5 YAML"]
  m5 --> cfg["config.sh opção 1"]
  cfg --> setup["setup.sh opção 2"]
  setup --> start["start.sh"]
```

**[3] Inject defects** é laboratório (dados inválidos). **[6] Manage infrastructure** para o container ou apaga o volume (fica por último no menu).

## Páginas deste guia

| Menu / tema | Página |
|------|--------|
| **Planejamento de capacidade (1M)** | [Medição de referência (1 milhão)](large-test-measurement-1m.md) |
| **[1] Initialize environment** | [Inicializar ambiente](large-test-initialize.md) |
| **[2] Manage properties (AOI)** | [Gerenciar imóveis](large-test-properties.md) |
| **[3] Inject defects** | [Injetar defeitos](large-test-defects.md) |
| **[4] Check status** | [Status e infraestrutura](large-test-status.md) |
| **[5] Generate DSP configuration** e `./config.sh` / `./setup.sh` | [Gerar configuração do DSP](large-test-dsp-config.md) |
| **[6] Manage infrastructure** | [Status e infraestrutura](large-test-status.md#opcao-6-manage-infrastructure) |

Depois do `./start.sh`, o mapa mostra o **volume** gerado, não os poucos polígonos da demo:

![Mapa do DSP no Brasil após migrar uma origem fake grande — cerca de 1,5 milhão de imóveis](../assets/images/large-test-map-national.png)

*Legenda: consulta pública depois de migrar uma origem fake grande. Grade territorial ligada; camadas ambientais desligadas.*
