# Monitoramento de vários projetos

Neste lab eu monitorei, a partir de um projeto central, dois servidores NGINX que estavam em projetos separados.

## Juntando os projetos

Liguei os dois projetos ao escopo de métricas do projeto de monitoramento.

![Escopo de métricas](imagens/01-escopo-metricas.png)

Depois agrupei as duas VMs pelo rótulo `component=frontend`.

![Grupo Frontend Servers](imagens/02-grupos.png)

## Verificando se estavam no ar

Criei uma verificação HTTP a cada 60 segundos, feita de várias regiões do mundo.

![Verificação passando](imagens/03-uptime-checks.png)

## Derrubando um servidor

Parei o `worker-1-server` de propósito. O alerta abriu no console e chegou no meu e-mail.

![Alerta disparado](imagens/04-alerta-disparado.png)
![E-mail do alerta](imagens/05-email-alerta.png)

## Painel e teste de carga

Liguei a VM de novo, montei um painel e gerei tráfego com o Apache Bench a partir do outro servidor. A CPU subiu em dois degraus, um para cada rodada do teste.

![Painel com disponibilidade e CPU](imagens/06-dashboard-customizado.png)

## Uma coisa para ficar de olho

Como o grupo é baseado em rótulos, uma VM desligada sai dele depois de uns 5 minutos. A verificação pode voltar a passar mesmo com o servidor ainda fora do ar.

---

Feito a partir do lab "Monitoramento e criação de painéis de vários projetos", do Google Skills.
