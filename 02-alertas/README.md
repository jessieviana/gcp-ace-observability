# Alertas no Google Cloud

Neste lab eu publiquei uma aplicação no App Engine, criei uma política de alerta para latência alta e provoquei a lentidão para ver o alerta disparar.

## Colocando a aplicação no ar

Publiquei uma página simples, que responde "Hello GCP.".

![Aplicação no ar](imagens/01-app-no-ar.png)

## Criando o alerta

Criei a política `Hello too slow`, que avisa por e-mail quando a latência de resposta passa de 8 segundos.

![Política de alerta](imagens/02-politica-alerta.png)

## Olhando os registros

No Logs Explorer, filtrei pelo serviço `default` e pela versão `one`. Apareceram a inicialização do servidor e cada requisição, com código de resposta, tempo e navegador.

![Registros da versão one](imagens/03-logs.png)

## Publicando a versão lenta e gerando tráfego

Publiquei a versão `two` e fiz várias requisições seguidas pelo Cloud Shell.

![Deploy da versão two e tráfego](imagens/04-trafego.png)

## O alerta disparando

A latência chegou a cerca de 11,5 segundos, acima do limite de 8. O alerta abriu no console e chegou no meu e-mail. Depois criei uma segunda política, para o percentil 99, que também notificou.

![Alertas abertos no console](imagens/05-alerta-disparado.png)
![E-mails dos alertas](imagens/06-email-alerta.png)

## Uma coisa para ficar de olho

A métrica é separada por rótulos, então um mesmo problema abriu dois alertas (`loading=true` e `loading=false`) e mandou dois e-mails. Em um ambiente real, esse ruído pode atrapalhar quem está respondendo ao incidente.

---

Feito a partir do lab "Alertas no Google Cloud", do Google Skills.
