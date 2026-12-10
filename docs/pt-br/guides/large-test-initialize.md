# Inicializar ambiente (opção 1)

[Gerar bases grandes para teste](large-test-databases.md) · opção **[1] Initialize environment**

## O que esta opção faz

Sobe (ou reusa) o Postgres da origem fake, baixa a malha municipal do IBGE se ainda não estiver em cache, importa o shapefile e **monta a hierarquia L1/L2/L3** no schema `geo`. Sem isso, a opção **2** não tem município para posicionar imóveis.

A origem oficial das malhas é a página do IBGE [Malhas territoriais](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html). O arquivo que o menu baixa é o recorte municipal 2025 `BR_Municipios_2025.zip`, [disponível no FTP do IBGE em 9 de dezembro de 2026](https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/Brasil/BR_Municipios_2025.zip). Se o IBGE publicar outra edição, use a página de malhas para achar o ZIP atual; o script continua apontando para esse arquivo de 2025 até ser atualizado.

Não gera imóveis. `geo.limite_imovel` pode existir vazia (esqueleto da tabela).

## O que você vê no menu

```text
[1] Initialize environment
    Docker, PostgreSQL, and IBGE territorial meshes
```

Não há subperguntas: a opção **1** dispara o processo. O terminal mostra um log (`LOG`) e, no fim, uma tabela **RESULT** com quantos países, UFs e municípios entraram.

## Como é feito

1. Garante a rede Docker **`dsp_network`** (externa, compartilhada com a stack do DSP). Se não existir, cria.
2. Faz **build** da imagem `dsp-source-fake-brasil:local` e sobe o serviço Compose (`config/db/fake-source/docker-compose.yml`).
3. Espera o Postgres aceitar conexões.
4. Se o ZIP ainda não estiver no cache, baixa o recorte municipal 2025 da página de [malhas territoriais do IBGE](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/estrutura-territorial/15774-malhas.html) (`BR_Municipios_2025.zip`, [FTP em 9 de dezembro de 2026](https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2025/Brasil/BR_Municipios_2025.zip)). Rodar de novo **não** baixa outra vez.
5. Extrai o shapefile e importa com GDAL (`ogr2ogr`) para uma tabela temporária `geo._staging_municipio`, em **EPSG:4674**, geometria promovida a multi.
6. Constrói as tabelas finais em SQL e **apaga o staging**.

Extensões no container: PostGIS e schema `geo`. Volume nomeado: `fake_brasil_source_data` (os dados sobrevivem se você só parar o container na opção **6**).

Se não houver `ogr2ogr` na máquina, o script usa a imagem `ghcr.io/osgeo/gdal` só para a importação.

## O que é gerado

| Tabela | Conteúdo | Chaves e índices |
|--------|----------|------------------|
| `geo.municipio` | Um polígono por município IBGE. `cd_mun` com 7 dígitos, `nm_mun`, `sigla_uf`, `geom`, `dt_criacao`, `dt_atualizacao` | PK `cd_mun`; GiST em `geom`; índice em `sigla_uf` |
| `geo.unidade_federativa` | União das geometrias dos municípios de cada UF. `cd_pais` = `BR` | PK `sigla_uf`; GiST em `geom` |
| `geo.pais` | Uma linha: `BR` / `Brasil`, união de todos os municípios | PK `cd_pais`; GiST em `geom` |

Municípios sem código, sem UF ou com geometria vazia são descartados na montagem. A tabela de staging **não** permanece.

Rodar a opção **1** de novo **recria** país, UF e município a partir do shapefile (`DROP` + `CREATE`). Imóveis já gerados na opção **2** **não** são apagados por este passo — mas as malhas novas podem ficar inconsistentes com `cd_mun` antigo se o IBGE mudar. Para base limpa: opção **6** apagando o volume, depois opção **1** de novo.

## Cache em disco

O ZIP e a extração ficam em `config/db/fake-source/cache/` (não vai para o Git). Apagar o volume Docker **não** apaga esse cache. A opção **6** também não apaga `cache/`.

## Depois disto

Siga para [Gerenciar imóveis](large-test-properties.md) (opção **2**). Para conferir JDBC e contagens: [Status e infraestrutura](large-test-status.md).
