# Análise de dados de registros no Google Cloud

Neste lab eu subi a aplicação Online Boutique em um cluster GKE, filtrei os logs dos contêineres, guardei esses logs em um bucket próprio e consultei os dados no Observability Analytics.

## Cluster e aplicação no ar

Subi o cluster `day2-ops` em `us-east4`, conferi os 12 deployments com status `OK` (`1/1`) e confirmei o retorno HTTP `200` no IP externo do `frontend-external`.

![Workloads no GKE e curl com 200](imagens/01b-workloads-ok-e-curl.png)
![Online Boutique no ar](imagens/01-cluster-e-app.png)

## Atualizando o bucket `_Default`

Em **Logs Storage**, atualizei o bucket `_Default` para usar o Observability Analytics.

![Bucket _Default atualizado](imagens/02-default-bucket-upgraded.png)

## Filtrando os logs

No Logs Explorer, filtrei apenas os contêineres do cluster:

```text
resource.type="k8s_container" AND resource.labels.cluster_name="day2-ops"
```

![Logs filtrados](imagens/03-logs-filtrados.png)

## Guardando os logs em um bucket próprio

Criei o bucket `day2ops-log`, com o dataset `day2ops_log` vinculado no BigQuery, e um sink para mandar os logs de `k8s_container` para ele.

![Bucket day2ops-log](imagens/04-bucket-day2ops-log.png)

## Consultando os dados

No Observability Analytics, usei o Query Builder sobre `day2ops-log._AllLogs`, com as colunas `timestamp`, `severity` e `text_payload` e limite de 100 linhas.

![Resultado no Observability Analytics](imagens/05-observability-analytics.png)

## Uma coisa para ficar de olho

Alguns logs registram o `userId` de quem está usando o carrinho. Em um ambiente real, vale revisar o que a aplicação grava e quem tem acesso aos logs.

---

Feito a partir do lab "Análise de dados de registros no Google Cloud", do Google Skills.
