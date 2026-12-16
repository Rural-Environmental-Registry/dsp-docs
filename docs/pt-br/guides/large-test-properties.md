# Gerenciar imóveis (opção 2)

[Gerar bases grandes para teste](large-test-databases.md) · opção **[2] Manage properties (AOI)**

Aqui você **define o tamanho** da origem. As malhas da opção **1** já precisam existir.

```text
[2] Manage properties (AOI)
    Create, append, or update rows
```

O assistente lista JDBC, um retrato do que já está no banco, e as etapas **01–08**. Enter mantém o valor entre colchetes. No fim há um resumo, estimativa de tempo (exceto no modo Update) e **Confirm load**. Create/Replace avisa que os imóveis atuais serão apagados.

## Modos de operação (01)

| Escolha | Nome | O que faz | O que “quantidade” significa |
|---------|------|-----------|------------------------------|
| **1** | Create/Replace | Esvazia `geo.limite_imovel` e as feições CAR e gera a carga do zero | Total de imóveis na tabela |
| **2** | Append | Mantém as linhas; insere novas depois do maior `cd_imovel` | Quantas **novas** linhas |
| **3** | Update | Escolhe imóveis existentes (semente), expande a geometria em **15 m**, grava `dt_atualizacao = now()` | Quantas linhas **alterar** (não pode passar do total atual) |

Um modo por execução. Para teste de volume, use **Create/Replace**. Update **não** aumenta a tabela e **não** pergunta complexidade, vértices nem moldes.

## Quantidade (02)

Cada imóvel é uma área de interesse (AOI) em `geo.limite_imovel`. Esse número é o controle principal de disco, RAM e tempo. Comece com alguns milhares para validar; depois rode Create/Replace de novo com a quantidade do teste.

## Geometria (03–05)

Pontos sorteados de forma uniforme (semente) dentro do anel do Brasil usado no seed de demo. O círculo **não** é recortado na costa: um ponto no mar vira imóvel no oceano.

**Círculos (maioria):** buffer de **200–1 000 m** em torno do ponto.

**Contorno complexo (percentual da etapa 03):** diâmetro **500 m–5 km**, até 6 “espinhos”. O anel grosso tem 80 vértices; depois uma onda em cada aresta até a faixa de vértices (etapa **04**, padrão 5 000–15 000, o máximo inclui o vértice de fechamento). Se a onda se cruzar, tenta de novo com metade da amplitude, depois vértices na aresta reta. Só se o anel grosso falhar é que cai no círculo.

**Moldes (05):** quantidade de formas complexas pré-calculadas (padrão 100). Cada imóvel complexo **desloca uma cópia** para o seu centro. **0** desenha um contorno único por imóvel (muito mais lento). A estimativa de tempo soma cerca de **15 s** fixos para montar 100 moldes.

![Detalhe do contorno complexo de um imóvel gerado para teste de volume](../assets/images/large-test-complex-outline.png)

*Legenda: borda densa. **Geometry complexity** define a fração; **Vertices** define a densidade da onda.*

## Vínculo com município (06)

Por padrão o código do imóvel é duas letras aleatórias + sequência (`QK-000000012345`) e `cd_mun` é sequencial de 7 dígitos — **não** é código IBGE.

Com **Link municipality = Yes**, o centróide procura o polígono em `geo.municipio`: `cd_mun` vira o código IBGE e as duas letras viram a sigla da UF. Centróide fora de qualquer município **mantém** o código sintético.

Com **No**, o código sintético permanece. Na opção **5** do menu, **não** filtre por município, senão a migração volta **zero** linhas. Detalhe: [Gerar configuração do DSP](large-test-dsp-config.md).

## Feições complementares (07)

Com **Generate features = Yes**, cada imóvel com geometria válida gera três linhas:

| Tabela | Id | Como é desenhado |
|--------|----|------------------|
| `geo.area_consolidada` | `{cd_imovel}-AC` | Metade da caixa envolvente do imóvel, **menos** o corredor do rio |
| `geo.vegetacao_nativa` | `{cd_imovel}-VN` | A outra metade, **menos** o rio |
| `geo.rio` | `{cd_imovel}-RIO` | Corredor de **10 m** que atravessa o imóvel no azimute da semente, **recortado** no limite (não sai do imóvel) |

![Mapa aproximado com área consolidada, vegetação nativa e rio](../assets/images/large-test-map-car-layers.png)

*Legenda: as três feições no mapa (grupo **Informações ambientais**). Área consolidada e vegetação nativa ocupam metades da caixa; o rio cruza o imóvel e não sai do limite.*

As três tabelas usam `cd_feicao`, `cd_imovel`, `dt_criacao`, `geom` (MultiPolygon 4674). Create/Replace **esvazia** essas tabelas antes. Append só gera feições dos imóveis novos. Update recria as feições dos imóveis tocados.

**No** deixa a carga mais rápida e as tabelas vazias (ou só o que já existia, no Append).

## Semente (08)

A semente (**Seed**) existe para a carga **não ser um sorteio diferente a cada execução**. Posição, forma, nome, status, datas de criação e feições saem de um gerador determinístico: número da semente + número de ordem do imóvel. Sem ela, cada máquina (ou cada rerun) produziria um Brasil “parecido”, mas com imóveis distintos — e ninguém conseguiria repetir um bug, um teste de volume ou um print.

**Qualquer número serve.** Não há semente “certa”. O valor entre colchetes (em geral `112233`) é só o padrão; Enter aceita, ou você troca por outro inteiro (`1`, `42`, `20261209`…). Sementes diferentes geram bases **diferentes**. A mesma semente gera a **mesma** base.

Se duas pessoas (ou a mesma pessoa, duas vezes) responderem o assistente **igual** — modo Create/Replace, mesma quantidade, mesma complexidade, mesmos vértices e moldes, mesmo vínculo com município, mesmas feições e **a mesma semente** — o conjunto de imóveis é o mesmo: mesmos `cd_imovel`, nomes, polígonos, `status`, `dt_criacao` e feições CAR. Vale em computadores distintos, no CI e ao apagar o volume e gerar de novo.

O que precisa coincidir além da semente:

| Precisa ser igual | Por quê |
|-------------------|---------|
| Quantidade e modo Create/Replace | A semente alimenta o 1º, 2º, 3º imóvel…; outra quantidade é outro conjunto |
| Complexidade, vértices, moldes, vínculo, feições | Mudam geometria e colunas; a semente sozinha não anula isso |
| Malhas da opção **1** (mesmo ZIP IBGE) | O vínculo município usa os polígonos reais; o ZIP é o mesmo recorte, não vem da semente |

O que **não** fica igual: o relógio da máquina (tempo de carga), o manifesto de duração, e o modo **Update** (`dt_atualizacao = now()`). **Append** continua a sequência do que já existe: só é reproduzível se a tabela de partida for a mesma.

Para o time inteiro ver o mesmo mapa: combinem um número (por exemplo o padrão) e as demais respostas do assistente. Para um segundo cenário no mesmo notebook, mude só a semente.

## O que cada linha de imóvel contém

| Coluna | Origem |
|--------|--------|
| `cd_imovel` | Prefixo de duas letras + 12 dígitos; com vínculo, as letras viram a UF |
| `cd_mun` | Sequência ou código IBGE, conforme a etapa 06 |
| `nm_imovel` | Terra + ave + adjetivo + cor + dois dígitos (listas em `scripts/fake-source/data/`). Ex.: `Fazenda Sabiá Exuberante Azul 42`. Nomes repetidos são permitidos |
| `status` | Semente: **ATIVO** 70%, **PENDENTE** 15%, **SUSPENSO** 10%, **CANCELADO** 5% |
| `geom` | Círculo ou contorno complexo (ou fallback para círculo) |
| `dt_criacao` | Determinada pela semente, nos últimos 5 anos (relativos à carga) |
| `dt_atualizacao` | Cerca de 10% das linhas, depois de `dt_criacao` (no Update, todas as tocadas recebem `now()`) |

Índices depois da carga: GiST em `geom`, mais `cd_mun`, `status`, `dt_criacao`, `dt_atualizacao`.

O terminal imprime tempos por etapa (helpers, truncate, carga, vínculo, índices; dentro da carga: país, ponto, buffer, onda) e projeta 100 mil, 1 milhão e 10 milhões com as **mesmas** opções — isso cobre **só a geração da origem**. Tempos e disco do pipeline completo (migração, KPIs, CSV/GPKG) estão na [medição de referência (1 milhão)](large-test-measurement-1m.md). Contagens por tipo (círculo / complexo / fallback) ficam em `geo_sample.aoi_load_stats`. Um manifesto da última carga fica em `config/db/fake-source/cache/run-manifest.json`.

## Depois disto

[Status e infraestrutura](large-test-status.md) para ver totais. [Gerar configuração do DSP](large-test-dsp-config.md) para o YAML. [Injetar defeitos](large-test-defects.md) só se quiser sujar a origem **depois** de uma carga limpa.
