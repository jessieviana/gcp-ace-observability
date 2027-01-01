# VPC Flow Logs

Neste lab eu registrei o tráfego de rede de um servidor Apache com os VPC Flow Logs, exportei os registros para o BigQuery e analisei as conexões com SQL.

## O que fiz

### 1. Rede e firewall

Criei a rede `vpc-net`, com a sub-rede `vpc-subnet` (`10.1.3.0/24`) e os registros de fluxo ativados.

![Sub-rede vpc-subnet com registros de fluxo configurados](imagens/01-subrede-flow-logs.png)

Criei a regra `allow-http-ssh`, liberando as portas 80 e 22.

![Regra de firewall allow-http-ssh](imagens/02-regra-firewall.png)

### 2. Servidor web

Criei a VM `web-server`, instalei o Apache e publiquei uma página de teste.

![Servidor Apache respondendo Hello World](imagens/03-hello-world.png)

### 3. Análise no Logs Explorer

Localizei nos registros a minha conexão na porta 80, com IPs, portas e protocolo. Cobri o meu IP no print.

![Conexão na porta 80 registrada nos VPC Flow Logs](imagens/04-vpc-flows-connection.png)

Também encontrei uma conexão externa bloqueada pelo firewall (`DROPPED`, `FIREWALL_DENY`).

![Conexão externa bloqueada pelo firewall](imagens/05-trafego-bloqueado.png)

### 4. Exportação para o BigQuery

Criei o coletor `bq_vpcflows` e gerei 50 requisições pelo Cloud Shell.

![Coletor bq_vpcflows exportando para o BigQuery](imagens/06-coletor-bigquery.png)

Consultei as principais origens de tráfego que chegaram ao servidor.

![Principais origens de tráfego no BigQuery](imagens/07-bigquery-top-ips.png)

### 5. Agregação e amostragem

Ajustei o intervalo de agregação para 30 segundos e a amostragem para 25%, reduzindo o volume de registros. A contrapartida é ter menos visibilidade sobre o tráfego.

```bash
gcloud compute networks subnets update vpc-subnet \
  --region=us-east4 \
  --logging-aggregation-interval=interval-30-sec \
  --logging-flow-sampling=0.25
```

![Configuração de agregação e amostragem](imagens/08-agregacao.png)

## O que aprendi sobre segurança

Na consulta ao BigQuery, o IP externo `159.65.168.103` aparece com 37.888 bytes enviados para a porta 22 (SSH). Os registros de fluxo mostram que houve tráfego, mas não se alguém conseguiu autenticar. Para isso seria preciso olhar os logs do SSH na VM.

O lab libera o SSH para `0.0.0.0/0`. Em um ambiente real, eu restringiria o acesso, por exemplo usando o IAP (`35.235.240.0/20`).
