# gcp-ace-observability

Aqui eu guardo os labs de observabilidade do Google Cloud que faço enquanto estudo para a certificação Associate Cloud Engineer.

| Lab | O que pratiquei |
|---|---|
| [Monitoramento de vários projetos](01-monitoramento-multiprojeto/) | Escopo de métricas, grupos, verificação de disponibilidade, alerta e painel |
| [Alertas](https://github.com/jessieviana/gcp-ace-observability/blob/main/02-alertas) | Deploy no App Engine, política de alerta de latência, notificação por e-mail e análise de registros |
| [Service Monitoring](03-service-monitoring/) | Deploy no App Engine, SLO de disponibilidade (99,5%), alerta de burn rate e teste de erro |
| [Análise de dados de registros](04-analise-de-registros/) | GKE + Online Boutique, log bucket, sink (`k8s_container`) e consultas SQL no Observability Analytics |
| [Cloud Audit Logs](05-cloud-audit-logs/) | Data Access logs no Cloud Storage, atividade de admin/dados, inspeção no Logs Explorer e `gcloud logging read` |
| [Ops Agent com Apache](./06-ops-agent-apache/) | VM no Compute Engine, Apache, Ops Agent para métricas e logs, painel do Apache e análise de erros 404 |
| [VPC Flow Logs](./07-vpc-flow-logs/) | Rede com registros de fluxo, servidor Apache, exportação para o BigQuery, análise de tráfego com SQL e ajuste de agregação e amostragem |


> **Nota sobre os prints:** o ID do projeto, a conta e os IPs das VMs exibidos nas capturas são temporários do ambiente de laboratório (Google Skills), descartados após o término da prática. O meu IP pessoal foi ocultado. Em um ambiente real, esses identificadores não seriam expostos publicamente.
