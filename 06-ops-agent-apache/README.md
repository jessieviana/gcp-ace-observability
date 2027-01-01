# Ops Agent com Apache

Neste lab eu criei uma VM no Compute Engine, instalei o Apache e configurei o Ops Agent para coletar métricas e logs do servidor web.

## O que fiz

### 1. Criação da VM

Criei a `quickstart-vm` (e2-small, Debian 12), com tráfego HTTP e HTTPS liberado e o Ops Agent instalado.

![VM quickstart-vm em execução](imagens/01-vm-criada.png)

### 2. Instalação do Apache

```bash
sudo apt-get update
sudo apt-get install -y apache2 php
```

O roteiro pede `php7.0`, que não está nos repositórios padrão do Debian 12. Por isso usei o pacote `php`.

![Página padrão do Apache no IP externo da VM](imagens/02-apache-funcionando.png)

### 3. Configuração do Ops Agent

Configurei o agente para coletar as métricas do Apache e os logs `apache_access` e `apache_error`.

![Configuração do Ops Agent para o Apache](imagens/03-config-ops-agent.png)

![Serviços do Ops Agent ativos](imagens/04-status-ops-agent.png)

### 4. Tráfego e métricas

Gerei requisições com `curl` e acompanhei o resultado no painel Apache Overview.

![Painel de visão geral do Apache](imagens/05-painel-apache.png)

### 5. Análise dos logs

Como exercício extra, simulei acessos a caminhos que costumam ser procurados em varreduras e filtrei os erros 404 no Logs Explorer.

```bash
for p in admin wp-login.php .env; do curl -s -o /dev/null localhost/$p; done
```

```
logName:"apache_access"
resource.type="gce_instance"
httpRequest.status=404
```

![Requisições com status 404 no Logs Explorer](imagens/06-logs-404.png)

## O que aprendi sobre segurança

Os logs de acesso centralizados permitem identificar tentativas de encontrar páginas administrativas e arquivos sensíveis, como o `.env`. Em um ambiente real, muitos 404 desse tipo vindos da mesma origem merecem investigação e podem virar um alerta.
