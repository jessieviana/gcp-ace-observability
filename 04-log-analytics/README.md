# Análise de registros no Google Cloud (GSP1088)

Neste laboratório subi um cluster GKE com a aplicação **Online Boutique**, filtrei logs dos contentores no Logs Explorer, atualizei o bucket `_Default` para Observability Analytics, criei o bucket `day2ops-log` com dataset vinculado no BigQuery e rodei a consulta analítica sobre os logs da aplicação.

## Cluster e aplicação no ar

Subi o cluster `day2-ops` em `us-east4`, validei os 12 deployments com status `OK` (`1/1`) na tela de **Workloads** e confirmei o retorno HTTP `200` no IP externo do `frontend-external`.

![Workloads OK no GKE e curl 200](imagens/01b-workloads-ok-e-curl.png)

## Upgrade do bucket `_Default`

Em **Logs Storage**, atualizei o bucket `_Default` para habilitar o **Observability Analytics** (`Upgraded`).

![Bucket _Default atualizado para Observability Analytics](imagens/02-default-bucket-upgraded.png)

## Logs filtrados no Logs Explorer

Filtrei os logs apenas para os contentores do cluster com a query LQL abaixo:

```text
resource.type="k8s_container" AND resource.labels.cluster_name="day2-ops"
