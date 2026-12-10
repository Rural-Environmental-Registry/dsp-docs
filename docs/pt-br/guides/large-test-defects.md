# Injetar defeitos (opção 3)

[Gerar bases grandes para teste](large-test-databases.md) · opção **[3] Inject defects**

## Para que serve

Altera **linhas já existentes** na origem JDBC para simular dados inválidos ou inconsistentes. O job de migração **não** é modificado: você testa como o DSP reage à fonte suja.

Não gera volume. Use **depois** de uma carga limpa na opção **2**. Não use numa corrida de volume “feliz”.

```text
[3] Inject defects
    Apply test profiles to the data
```

## O que o assistente pergunta

1. **Profile** — um dos quatro pacotes abaixo (padrão **1**).
2. **Number of cases** — quantos casos aplicar, na **proporção** do perfil (padrão: 6 / 3 / 1 / 10 conforme o perfil).
3. **Seed** — **qualquer número serve** (o padrão entre colchetes está bom). A semente existe para a injeção ser **repetível**: o mesmo perfil + a mesma quantidade de casos + a **mesma semente**, sobre a **mesma** carga da opção **2**, marcam os mesmos `cd_imovel` em qualquer máquina e na segunda execução. Trocar a semente escolhe outros imóveis. Sem a semente, cada run sujaria linhas diferentes e o teste não daria para comparar.

O log da injeção vai para `geo_sample.defect_apply_log`. O manifesto da última injeção fica em `config/db/fake-source/cache/defect-run-manifest.json`.

## Perfis

| Menu | Perfil | O que aplica (proporção padrão) | Precisa de feições CAR |
|------|--------|---------------------------------|-------------------------|
| **1** | smoke-aoi | 2 geometrias NULL, 1 polígono vazio, 1 anel inválido (laço), 1 município `9999999`, 1 data invertida | Não |
| **2** | smoke-car | 1 feição órfã (sem imóvel pai), vegetação nativa removida de um imóvel, área consolidada deslocada para fora do limite | Sim (opção **2** com feições **Yes**) |
| **3** | smoke-territory | 1 município com geometria inválida; precisa de **pelo menos 3** imóveis vinculados a ele | Não, mas o vínculo com município ajuda |
| **4** | demo-misto | União dos três perfis | Sim |

Defeitos no catálogo que os perfis **não** usam sozinhos (existem no JSON, mas o menu só oferece os quatro perfis): `aoi-status-unknown`, `uf-sigla-mismatch`.

## Como desfazer

| O que foi corrompido | Como voltar ao limpo |
|----------------------|----------------------|
| Só imóveis / feições CAR | Opção **2**, modo **Create/Replace** |
| Município (`smoke-territory` ou **demo-misto**) | Opção **1** de novo (reimporta as malhas IBGE). Só recriar AOI **não** conserta o polígono do município |

O job de migração, hoje, **pula** geometria nula ou vazia no leitor de AOI. Falhas de infraestrutura (tabela ausente) seguem o critério de laboratório do projeto; não espere que o DSP “conserte” a origem.

## Depois disto

[Status e infraestrutura](large-test-status.md) mostra **Defects / Log rows**. Para volume limpo, volte a [Gerenciar imóveis](large-test-properties.md) em Create/Replace **antes** de [gerar o YAML](large-test-dsp-config.md).
