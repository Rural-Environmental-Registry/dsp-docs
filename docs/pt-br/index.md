# DSP — Documentação

Portal de documentação da [**Data Sharing Platform (DSP)**](https://www.digitalpublicgoods.net/r/rer-dsp-rural-environmental-registry-data-sharing-platform): plataforma para sincronizar, visualizar e publicar dados geoespaciais a partir de uma fonte JDBC, sem consultar o banco de produção em tempo real.

## O que é o DSP

O [**DSP**](https://www.digitalpublicgoods.net/r/rer-dsp-rural-environmental-registry-data-sharing-platform) (*Data Sharing Platform*) é um bem público digital (DPG) que **compartilha, visualiza e publica** dados geoespaciais para o público geral ou para parceiros. A fonte é um banco PostgreSQL/PostGIS; a plataforma não exige um schema ou domínio específico. A arquitetura combina uma API REST, um frontend web, bancos PostgreSQL/PostGIS, GeoServer e rotinas de migração e sincronização.

No **contexto brasileiro**, o DSP equivale à [consulta pública do CAR](https://consulta.car.gov.br/): interface em que qualquer pessoa consulta no mapa os dados ambientais declarados nos imóveis rurais cadastrados, com filtros, indicadores e camadas geográficas.

![Tela inicial do DSP — mapa e filtros](assets/images/dsp-home.png)

*Legenda: tela inicial do DSP — mapa, hierarquia territorial e busca de imóveis (equivalente à consulta pública do CAR no contexto brasileiro).*

## Uma aplicação relevante: o RER

O [**RER**](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) (*Rural Environmental Registry*) é o DPG de cadastro de informações ambientais geoespaciais em imóveis rurais; o DSP publica esses dados para consulta e download. No contexto nacional, o cadastro corresponde ao **Cadastro Ambiental Rural (CAR)**, aprimorado em parceria com a Dataprev. Em novembro de 2025, na COP30, o MGI [reconheceu o CAR como bem público digital](https://www.gov.br/gestao/pt-br/assuntos/noticias/2025/novembro/na-cop30-mgi-lanca-o-car-como-primeiro-bem-publico-digital-do-brasil) — o primeiro do governo federal no catálogo da Digital Public Goods Alliance (DPGA) — com a denominação internacional *Rural Environmental Registry* (RER).

No **contexto brasileiro**, o módulo de cadastro do [RER](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) equivale ao [**Módulo de Cadastro Pré-Preenchido**](https://www.gov.br/car/pt-br/assuntos/sicar-federal-orientacoes-de-uso#modulo-de-cadastro-pre-preenchido) do [SICAR](https://www.car.gov.br/): é por ele que proprietários e responsáveis cadastram e atualizam imóveis rurais de forma facilitada, com dados pré-preenchidos e integração entre bases públicas.

![Módulo de cadastro RER — mapa na tela de registro de propriedade](assets/images/rer-register-property-map.png)

*Legenda: interface do módulo de cadastro do [RER](https://www.digitalpublicgoods.net/r/rural-environmental-registry-registration-module) (cadastro pré-preenchido), com mapa para localizar e registrar o imóvel rural.*

## Arquitetura do software

```mermaid
flowchart LR
  browser["BROWSER<br/>Consulta pública no mapa."]
  gw["GATEWAY<br/>nginx · entrada HTTP única.<br/>/dsp/ · /dsp-backend/ · GeoServers."]

  srcDb[("SEU DATABASE<br/>Banco da sua organização que você quer migrar os dados.<br/>Fonte a migrar para o DSP.")]
  jobMig["JOB-DATA-MIGRATION<br/>ETL Spring Batch.<br/>origem → dsp-db + geoserver-db."]
  jobGeo["JOB-GEO-FILE-GENERATION<br/>Pré-gera os arquivos de download.<br/>"]
  core["CORE<br/>CONFIG · SETUP · START.<br/>Prepara bancos e orquestra os demais módulos."]

  dspDb[("DSP DB<br/>Operacional: negócio + bbox/centroid.")]
  gsDb[("GEOSERVER DB<br/>Geometria completa dsp.*<br/>Lido pelos dois GeoServers.")]
  objStor[("OBJECT STORAGE<br/>SeaweedFS S3.<br/>")]

  be["DSP BACKEND<br/>API REST e regras de negócio."]
  fe["DSP FRONTEND<br/>Interface web da plataforma.<br/>Consulta, mapas e compartilhamento."]

  gsEx["GEOSERVER-EXHIBITION<br/>Publica layers para visualização.<br/>Serviço WMS/WFS de mapa."]
  gsDl["GEOSERVER-DOWNLOAD<br/>WFS para exportação de downloads.<br/>Consumido pelo backend."]

  browser --> gw
  gw -->|/dsp/| fe
  gw -->|/dsp-backend/| be
  gw -->|/geoserver-exhibition/| gsEx

  jobMig -->|leitura| srcDb
  jobMig -->|"negócio + bbox/centroid"| dspDb
  jobMig -->|"geom completa"| gsDb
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
  jobGeo -->|"CSV e GPKG pré-gerados"| objStor
  be -->|WFS downloads| gsDl
  be -->|CSV e GPKG quando disponíveis| objStor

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

!!! tip "Por onde começar"
    O ponto de entrada operacional é o repositório `dsp-core`: use `./config.sh`, `./setup.sh` e `./start.sh` para subir a stack com Docker Compose (bancos PostgreSQL/PostGIS, gateway nginx, GeoServers Exhibition e Download, backend, frontend e job de migração).

    Na instalação com fonte JDBC real, o core também sobe object storage (SeaweedFS) e o job geo-file (CSV e GeoPackage de download pré-gerados), via profile Compose `object-storage`. No [Começando rápido](guides/quick-start.md) (demo com seed sintético) esses dois serviços não entram — os downloads usam o GeoServer Download.

## Por onde começar

| Objetivo | Página |
|----------|--------|
| Entender o que é o DSP e se ele serve para sua organização | [O que é o DSP](what-is-the-dsp.md) |
| Conhecer os 6 módulos e como se conectam | [Módulos do DSP](dsp-modules.md) |
| Testar o DSP: rodar uma demo local em poucos minutos (seed sintético, só para avaliação) | [Começando rápido](guides/quick-start.md) |
| Instalar tudo em infraestrutura própria | [Instalação completa](guides/full-installation.md) |
| Gerar uma origem grande do Brasil e testar ETL, mapa e jobs nesse tamanho | [Gerar bases grandes para teste](guides/large-test-databases.md) |

## Mapa da documentação

| Seção | Conteúdo |
|-------|----------|
| [O que é o DSP](what-is-the-dsp.md) | Propósito, problema resolvido, cenários de uso |
| [Módulos do DSP](dsp-modules.md) | Responsabilidade e tecnologia de cada módulo |
| [Começando rápido](guides/quick-start.md) | Demo local para testes — seed sintético, sem banco externo |
| [Guias de instalação](guides/full-installation.md) | Instalação completa com fonte JDBC real |
| [Arquitetura](architecture/overview.md) | Camadas, fluxo de dados, bancos |
| [Referência dos módulos](modules/core.md) | Detalhe técnico de cada repositório |
| [Gerar bases grandes para teste](guides/large-test-databases.md) | Origem JDBC fake do Brasil — gerar volume e testar a migração (opções 1–6 do menu) |

---

Esta documentação (`dsp-docs`) é a **única fonte de documentação técnica** do ecossistema DSP — os demais repositórios não mantêm pastas `docs/` próprias.
