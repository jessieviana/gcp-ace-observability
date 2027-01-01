# Cloud Audit Logs no Google Cloud

Neste lab eu ativei os logs de Data Access no Cloud Storage, gerei atividades administrativas e de dados (bucket, upload, rede, VM e exclusão) e consultei os registros no Logs Explorer e via `gcloud`.

## Ativando os logs de Data Access

Configurei a política IAM do projeto para habilitar `ADMIN_READ`, `DATA_READ` e `DATA_WRITE` no serviço `storage.googleapis.com` e conferi o painel em **IAM & Admin > Audit Logs**.

![Data Access ativado no Cloud Storage](imagens/01-data-access-ativado.png)

## Gerando atividade de admin e de dados

Pelo Cloud Shell, criei o bucket com o ID do projeto, enviei o arquivo `sample.txt`, criei a rede `mynetwork` e a VM `default-us-vm`, e depois removi o bucket.

![Atividade gerada no Cloud Shell](imagens/02-atividade-gerada.png)

## Vendo Admin Activity e Data Access

No Logs Explorer, inspeccionei o evento de exclusão do bucket com `methodName` e `authenticationInfo` expandidos para identificar o autor da ação, e depois filtrei `data_access` para `storage.googleapis.com` (com operações como `storage.objects.list`, `storage.objects.delete` e `storage.buckets.getStorageLayout`).

![Log de Admin Activity](imagens/03-admin-activity.png)
![Logs de Data Access](imagens/04-data-access.png)

## Consultando pelo Cloud SDK

Rodei `gcloud logging read` no terminal para conferir os registros de `data_access` diretamente pela linha de comando.

![Resultado do gcloud logging read](imagens/05-gcloud-logging-read.png)

## Uma coisa para ficar de olho

Data Access logs não vêm todos ligados por padrão e geram volume alto em buckets movimentados. Em produção, vale ativar só nos serviços necessários e revisar quem tem acesso aos logs para evitar exposição de dados sensíveis.

---

Feito a partir do lab "Cloud Audit Logs", do Google Skills.
