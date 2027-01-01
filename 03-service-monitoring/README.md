# Service Monitoring no Google Cloud

Neste lab eu publiquei uma aplicação Node.js no App Engine, criei um SLO de disponibilidade de 99,5% e configurei um alerta de burn rate para acompanhar a queima do orçamento de erro.

## Colocando a aplicação no ar

Fiz o deploy do `HelloLoggingNodeJS` no App Engine e conferi a resposta inicial no navegador.

![Aplicação no ar](imagens/01-app-no-ar.png)

## Gerando tráfego e vendo os erros

Abri um loop no Cloud Shell batendo em `/random-error` e acompanhei os erros no App Engine e no Error Reporting.

![Tráfego e erros iniciais](imagens/02-trafego-e-erros.png)

## Criando o SLO de disponibilidade

No Monitoring > SLOs, abri o serviço `default` e criei um SLO baseado em requisições, janela móvel de 7 dias e meta de 99,5%.

![SLO criado](imagens/03-slo-criado.png)

## Ligando o alerta ao SLO

Criei o alerta `Really short window test` (lookback de 10 minutos e burn rate 1.5) apontando para o meu canal de e-mail.

![Alerta do SLO](imagens/04-alerta-slo.png)

## Provocando a queda e disparando o alerta

Alterei o `Math.random` de `1000` para `20` no `index.js`, fiz novo deploy e mantive o loop rodando. A disponibilidade caiu para perto de 95%, o alerta disparou e chegou por e-mail.

![Queda no SLO e alerta](imagens/05-queda-e-alerta.png)
![E-mail do alerta de SLO](imagens/06-email-alerta.png)

## Uma coisa para ficar de olho

Como a janela do SLO é de 7 dias e o volume inicial de dados é pequeno, a queda do orçamento de erro no painel pode parecer desproporcional no começo.

---

Feito a partir do lab "Service Monitoring", do Google Skills.

