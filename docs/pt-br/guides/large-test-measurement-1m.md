# Medição de referência — 1 milhão de imóveis

## Para que serve

Este documento registra **tempos e uso de disco** de uma carga de teste com **cerca de 1 milhão de imóveis sintéticos** no **pipeline completo do DSP**: origem JDBC (`fake_brasil_source`, opcional), job de migração, KPIs e publicação de CSV/GPKG no bucket `dsp-geo-files`.

Use-o para **planejar capacidade** — janela de carga, espaço no Postgres de origem, no destino geo, no banco de negócio e no object storage — ao seguir o [guia de bases grandes para teste](large-test-databases.md) com o mesmo perfil do menu fake Brasil (10% de geometrias complexas, quatro temas ambientais, downloads por UF e município). Para **reproduzir o caminho**, siga o [fluxo recomendado](large-test-databases.md#fluxo-recomendado).

Os valores são de **uma execução documentada** (15–16 dez 2026), no [ambiente de referência](#ambiente-de-referencia) desta página. Hardware e Docker influenciam os tempos; trate os números como **ordem de grandeza**, não como SLA. Em cada etapa, o tempo medido cobre **somente o intervalo em que a etapa produziu dado**.

O assistente **[2] Manage properties** projeta **só a geração da origem**; os totais desta página incluem migração e arquivos. Veja também [Gerenciar imóveis](large-test-properties.md).

## O que você encontra nesta página

| Seção | Conteúdo |
|--------|----------|
| [Resumo](#resumo) | Diagrama do pipeline, totais de tempo e disco |
| [Ambiente de referência](#ambiente-de-referencia) | Hardware e limites da VM Docker usados na medição |
| [Cenário](#cenario) | Parâmetros da carga fake (quantidade, geometria, temas) |
| [Interface após o pipeline](#interface-apos-o-pipeline) | Capturas da consulta pública com a carga migrada |
| Etapas detalhadas | [Origem](#origem-fake_brasil_source-dsp-core), [Migração](#migracao-dsp-job-data-migration), [CSV e GPKG](#csv-e-gpkg-dsp-job-geo-file-generation) |

## Resumo {#resumo}

Para 1 milhão de imóveis, com **origem já pronta** (caso usual em produção ou em ambiente que reutiliza o JDBC): cerca de **12 h 25 min** e **211 GB** no pipeline DSP (migração + CSV/GPKG). Os **38 GB** do banco de origem já existem no servidor de origem e não entram nesse tempo.

Se for preciso **gerar** o `fake_brasil_source` do zero (menu do dsp-core), some mais **1 h 15 min** e **38 GB** na origem. O total fica em cerca de **13 h 40 min** e **249 GB** gravados em todos os ambientes.

Visão das etapas medidas (tempos e tamanhos gravados em cada uma):

```mermaid
flowchart LR
  O["Gerar origem fake · dsp-core<br/>1 h 15 min · 38 GB"]
  ext[("Origem JDBC já pronta<br/>38 GB · fora do tempo do pipeline")]
  M["Migração · dsp-job-data-migration<br/>3 h 39 min · 71 GB geo + 1,3 GB negócio"]
  F["CSV e GPKG · dsp-job-geo-file-generation<br/>8 h 43 min · 139 GB"]
  O -.->|opcional| M
  ext --> M
  M --> F
```

| Etapa | Tempo | Tamanho | Observação |
|---|---|---|---|
| Origem | 1 h 15 min | 38 GB | Opcional: só ao gerar o Brasil simulado no dsp-core |
| Migração | 3 h 39 min | 71 GB no destino geo e 1,3 GB no banco de negócio | — |
| CSV e GPKG | 8 h 43 min | 139 GB | Bucket `dsp-geo-files`; detalhes abaixo |
| **Total (origem já existe)** | **12 h 25 min** | **211 GB** | Migração + arquivos |
| **Total (com geração da origem)** | **13 h 40 min** | **249 GB** | Inclui a linha Origem |

### Bucket `dsp-geo-files` — contagem e tamanho (16 dez 2026)

**Tamanho real na VM:** **139 GB** (`du -sh /data` no container `dsp-object-storage`; leitura **138,9 GB**). **Tamanho lógico (S3):** soma do `size` de cada objeto (`aws s3 ls --recursive`) — **~232 GiB** no total; serve para estimar download, não o footprint no disco.

| Recorte | Objetos | Tamanho no disco | Tamanho lógico (S3) |
|---|---:|---:|---:|
| **Total** | **44.728** | **139 GB** | **~232 GiB** |
| CSV | 22.364 | ~97 GB | ~161 GiB |
| GPKG | 22.364 | ~42 GB | ~71 GiB |
| Nível UF (`level-2`) | 216 (108 CSV + 108 GPKG) | ~69 GB | ~116 GiB |
| Nível município (`level-3`) | 44.512 (22.256 + 22.256) | ~70 GB | ~116 GiB |

Por tema (cada tema = **5.591** pares CSV+GPKG: 27 na UF + 5.564 nos municípios). **Tamanho no disco:** reparte dos **139 GB** na proporção dos objetos (o Seaweed não discrimina uso por chave).

| Tema | Objetos (×2 formatos) | Tamanho no disco | Tamanho lógico (S3) |
|---|---:|---:|---:|
| Imóveis (`area_of_interest`) | 11.182 | ~69 GB | ~115 GiB |
| Área consolidada | 11.182 | ~34 GB | ~58 GiB |
| Vegetação nativa | 11.182 | ~35 GB | ~58 GiB |
| Rio | 11.182 | ~1 GB | ~2 GiB |

## Ambiente de referência {#ambiente-de-referencia}

Hardware do hospedeiro e limites da VM do Docker Desktop na execução de 15–16 dez 2026. Compare com o seu ambiente antes de extrapolar os tempos.

| Item | Valor |
|---|---|
| Sistema | Zorin OS 18.2 (kernel 7.0.0-44) |
| Processador | AMD Ryzen 5 5600X, 6 núcleos, 12 threads |
| Memória | 32 GB |
| Disco da carga | NVMe MiWhole CT100 1 TB (M.2, PCIe 3.0 x4) |
| Velocidade do NVMe (sequencial, fabricante) | até 3.572 MB/s leitura e 3.010 MB/s escrita |
| VM do Docker Desktop | 12 vCPU, 8 GB de RAM, disco da imagem em 345 GB |

## Cenário {#cenario}

| Parâmetro | Valor |
|---|---|
| Imóveis | 1.000.000 |
| Geometria complexa | 10% (cerca de 100.000) |
| Vértices das complexas | 5.000–15.000 |
| Moldes de geometria | 200 |
| Semente | 112233 |
| Vínculo com município | sim (na geração da origem) |
| Filtro JDBC na migração | só imóveis com `cd_mun` na malha `geo.municipio` ([opção 5 — Yes](large-test-dsp-config.md#02-municipalities-on-the-aoi)) |
| Imóveis na origem (`geo.limite_imovel`) | 1.000.000 |
| Imóveis no DSP após migração (KPIs / interface) | ~998.000 |
| Feições complementares | área consolidada, vegetação nativa e rio |
| Arquivos | CSV e GPKG, por estado e de novo por município |

Com **vínculo com município = sim**, a opção **2** tenta associar cada imóvel a um código IBGE pelo centróide; quem não encontra município na malha **mantém** `cd_mun` sintético (ver [Gerenciar imóveis](large-test-properties.md#vinculo-com-municipio-06)). Na medição, o YAML do adotante repetiu o perfil usual de teste: migrar **apenas** imóveis cujo `cd_mun` existe em `geo.municipio` — ou seja, com município vinculado e dentro da cobertura da malha municipal do Brasil. Os **cerca de 2 mil** restantes (sem IBGE ou fora dos limites territoriais usados pela malha) permanecem só na origem; por isso os KPIs e a consulta pública ficam em **~998 mil**, não em 1 milhão.

## Interface após o pipeline {#interface-apos-o-pipeline}

Consulta pública do DSP com a carga migrada (**~998 mil** imóveis nos KPIs — ver contagem no [Cenário](#cenario); quatro temas e downloads publicados):

![Tela do DSP após a medição — escala nacional, KPIs e camadas territoriais e ambientais](../assets/images/large-test-measurement-1m-ui-national.png)

*Legenda: KPIs agregados, grade territorial e feições ambientais ligadas — visão nacional.*

![Tela do DSP após a medição — zoom regional com imóveis e feições](../assets/images/large-test-measurement-1m-ui-detail.png)

*Legenda: recorte com imóveis e informações ambientais sobre imagem de satélite (escala regional).*

## Origem (`fake_brasil_source`, dsp-core) {#origem-fake_brasil_source-dsp-core}

**Opcional.** Vale quando o time monta ou repovoa o banco simulado pelo menu do dsp-core. Quem já aponta a migração para um Postgres de origem real (ou para um `fake_brasil` que já foi carregado antes) **não executa** esta etapa; os tempos e tamanhos abaixo não entram no planejamento.

Quando a origem é gerada do zero: cerca de **1 h 15 min** e **38 GB**.

| Etapa | Tempo | Tamanho |
|---|---|---|
| Imóveis | 18 min | 19 GB |
| Área consolidada, vegetação nativa e rios | 56 min | 9,2 GB + 9,3 GB + 0,4 GB |
| Malhas (país, estados, municípios) | poucos minutos na subida do ambiente | 0,3 GB |
| Índices | 1 min 24 s | já incluídos nos tamanhos acima |

A projeção impressa pelo assistente na opção **[2] Manage properties** estima **só esta etapa** (veja também a nota no início desta página).

## Migração (dsp-job-data-migration) {#migracao-dsp-job-data-migration}

**3 h 39 min.** Destino geo **71 GB**. Banco de negócio **1,3 GB**.

| Etapa | Tempo | Tamanho no destino geo |
|---|---|---|
| País, estados e municípios | 1,5 min | 0,6 GB |
| Imóveis e área consolidada | 2 h 29 min | 52 GB e 9,2 GB |
| Vegetação nativa | 40 min | 9,3 GB |
| Rios | 7 min | 0,4 GB |
| KPI | 22 min | 578 MB em `dsp.kpi_measure` |

O banco de negócio (1,3 GB) não é o destino geo. Quase tudo nele são duas tabelas: `dsp.area_of_interest` com 665 MB (cópia de negócio, sem a geometria completa) e `dsp.kpi_measure` com 578 MB.

## CSV e GPKG (dsp-job-geo-file-generation) {#csv-e-gpkg-dsp-job-geo-file-generation}

**8 h 43 min** de publicação efetiva e **139 GB** medidos no volume do SeaweedFS.

O tempo é a soma dos intervalos em que o job gravou arquivo no S3 (UF e município, quatro temas, CSV e GPKG). **43.864** publicados e **48** vazios naquela execução. No bucket, ao fechar a carga, havia **44.728** objetos (carga completa para **5.591** territórios). Contagem e tamanhos por formato, nível e tema estão no [resumo do bucket](#bucket-dsp-geo-files-contagem-e-tamanho-16-dez-2026), na seção [Resumo](#resumo).

### O que é gerado

| Código | Nome no download | Formatos |
|---|---|---|
| `area_of_interest` | Imóveis | CSV e GPKG |
| `area_consolidada` | Área consolidada | CSV e GPKG |
| `vegetacao_nativa` | Vegetação nativa | CSV e GPKG |
| `rio` | Rio | CSV e GPKG |

Para cada território com dados, são **8 arquivos** (4 temas × 2 formatos). O catálogo tem **27** UFs + **5.573** municípios (**5.600** territórios); nesta medição **5.591** tinham o conjunto completo no S3 (**9** municípios sem arquivos).