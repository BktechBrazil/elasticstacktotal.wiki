## 9.1 - O que é Observabilidade?
 
Observabilidade é a capacidade de entender o estado interno de um sistema a partir dos dados que ele produz. No contexto de TI, isso significa conseguir responder perguntas como: "por que a aplicação está lenta?", "qual componente causou o erro?", "o que mudou antes da falha?".
 
O Elastic Stack organiza a observabilidade em torno de três tipos de dados, que a comunidade chama de **os três pilares da observabilidade**:
 
| Pilar | O que é | Exemplos |
|-------|---------|---------|
| **Logs** | Registros textuais de eventos gerados por sistemas e aplicações | Erros de aplicação, eventos de sistema, logs de acesso web |
| **Métricas** | Valores numéricos que representam o estado de um sistema ao longo do tempo | CPU, memória, latência de requisições, número de erros por minuto |
| **Traces** | Rastreamento do caminho percorrido por uma requisição dentro de um sistema distribuído | Uma chamada HTTP que passa por API Gateway → serviço A → banco de dados → serviço B |
 
A correlação entre os três pilares é o que diferencia observabilidade de simples monitoramento. No Elastic Stack, é possível partir de um spike de erros nos logs, identificar a transação específica no APM e correlacionar com um pico de CPU nas métricas — tudo na mesma interface.
 
---
 
## 9.2 - Componentes de Observabilidade no Kibana
 
Cada componente responde a uma pergunta simples:
 
| Componente | Pergunta que responde |
|---|---|
| **Logs** | O que aconteceu, e quando? |
| **Infrastructure** | Qual servidor está sobrecarregado? |
| **APM** | Qual parte da aplicação está lenta ou com erro? |
| **Synthetics** | O site está no ar? |
| **User Experience** | O site está rápido para quem usa? |
| **Alertas e Cases** | Quem precisa ser avisado, e como acompanhar o problema? |
 
### 9.2.1 - Logs
 
A partir da versão 9.0, os logs são explorados no **Discover**, o mesmo da aula 8. Quando os dados são logs, o Discover destaca o nível (erro, aviso, informação) e facilita filtrar por servidor e por serviço.
 
**Funcionalidades principais:**
- Atualização automática do resultado (**Refresh every**), para acompanhar logs em tempo real
- Filtros rápidos por `host.name`, `service.name`, `log.level` e outros campos ECS (Elastic Common Schema)
- Destacar palavras-chave específicas para facilitar a leitura
- Navegar para o contexto de um log — ver os eventos antes e depois de um evento de interesse
- Integração direta com APM: a partir de uma linha de log, é possível navegar para a transação correspondente
 
**Caminho**: Menu → Observability → Discover
 
### 9.2.2 - Infrastructure
 
O módulo de Infrastructure oferece uma visão unificada da saúde da infraestrutura — hosts, containers, pods Kubernetes e serviços — em um único lugar.
 
**Funcionalidades principais:**
- **Inventory view**: lista todos os hosts e containers monitorados com seus indicadores de saúde (CPU, memória, tráfego de rede). Permite ordenar pelo recurso mais consumido e identificar gargalos rapidamente.
- **Hosts**: lista os hosts monitorados com CPU, memória, disco e rede, e abre os detalhes de cada um. O antigo **Metrics Explorer** está obsoleto (*deprecated*) na 9.x: para gráficos rápidos de qualquer métrica, use o Discover ou o Lens.
- **Host details**: ao clicar em um host específico, exibe um painel completo com todas as métricas daquele host, incluindo séries temporais das últimas horas.
- **Alertas de infraestrutura**: configura alertas quando uma métrica ultrapassa um threshold — como CPU acima de 90% por mais de 5 minutos.
 
**Caminho**: Menu → Observability → Infrastructure
 
### 9.2.3 - APM (Application Performance Monitoring)
 
O APM é o componente de observabilidade focado em aplicações. Ele coleta dados sobre o desempenho interno das aplicações — tempo de resposta, erros, dependências externas — e os exibe no Kibana de forma que seja fácil identificar onde está o gargalo.
 
**O que o APM coleta:**
 
- **Transactions**: cada requisição HTTP, job em background ou operação que o agente rastreia. Exibe o tempo total, o breakdown por componente (banco de dados, chamadas externas, renderização de templates) e a taxa de erros.
- **Traces**: o caminho completo de uma requisição em um sistema distribuído. Se a requisição passa por múltiplos serviços, o APM consolida o trace de todos eles em uma única visualização chamada de **waterfall**.
- **Errors**: exceções capturadas pela aplicação com stack trace completo, agrupadas por tipo e frequência.
- **Metrics**: métricas de runtime da aplicação — uso de heap da JVM, garbage collection, threads ativas.
 
**Arquitetura do APM:**
 
```
Aplicação + Agente APM
        ↓
    APM Server (porta 8200)
        ↓
   Elasticsearch
        ↓
     Kibana (APM UI)
```
 
O agente APM é uma biblioteca instalada dentro da aplicação. Ele coleta os dados automaticamente (sem necessidade de instrumentação manual na maioria dos casos) e os envia para o APM Server, que os processa e indexa no Elasticsearch.
 
**Linguagens suportadas**: Python, Java, Node.js, Go, Ruby, .NET, PHP, iOS, Android, JavaScript (RUM), e mais.
 
**Caminho**: Menu → Observability → Applications → Service inventory (os serviços do APM)
 
### 9.2.4 - Synthetics
 
O Synthetics monitora a disponibilidade e o desempenho de serviços e aplicações web de forma proativa — ou seja, sem esperar que um usuário real experiencie o problema. Ele substitui o antigo app **Uptime**, que está obsoleto desde a 8.15.
 
**Dois tipos de monitoramento:**
 
- **Lightweight monitors (ping)**: verificações simples de disponibilidade via HTTP, TCP ou ICMP. Configura-se uma URL e um intervalo, e o Kibana verifica periodicamente se o serviço está respondendo e com qual tempo de resposta.
- **Browser monitors**: scripts que simulam a navegação de um usuário real em um site — preenchendo formulários, clicando em botões, navegando entre páginas. Usa o Playwright por baixo. Captura screenshots e vídeos quando uma etapa falha.
 
> No Elastic Cloud, os testes rodam em servidores da própria Elastic. Numa instalação própria, como a do curso, é preciso um Elastic Agent para rodar os testes (a chamada **Private Location**). Não usamos o Synthetics nos laboratórios.
 
**Caminho**: Menu → Observability → Synthetics
 
### 9.2.5 - User Experience (RUM)
 
O Real User Monitoring (RUM) captura dados de performance diretamente do navegador dos usuários reais que acessam sua aplicação web. Diferentemente do Synthetics — que simula usuários —, o RUM registra o que usuários reais estão experienciando.
 
**Métricas coletadas:**
- **Page load time**: tempo total de carregamento da página
- **First Contentful Paint (FCP)**: quando o primeiro conteúdo visível aparece na tela
- **Largest Contentful Paint (LCP)**: quando o maior elemento visível termina de renderizar — um dos Core Web Vitals do Google
- **Transaction time**: tempo de execução de ações do usuário na página (cliques, navegação SPA)
- **JS errors**: exceções JavaScript capturadas no frontend, com stack trace
 
**Caminho**: Menu → Observability → User Experience
 
### 9.2.6 - Alertas
 
O sistema de alertas de observabilidade do Kibana permite configurar regras que monitoram métricas, logs e dados de APM, disparando notificações quando condições específicas são atendidas.
 
**Tipos de regras disponíveis em Observability:**
- **Custom threshold**: o tipo recomendado na 9.x. Alerta quando uma métrica ou uma contagem de documentos de qualquer data view ultrapassa um limite
- **Metric threshold**: alerta quando uma métrica (CPU, memória, tráfego) ultrapassa um limite por um período de tempo
- **Log threshold**: alerta quando o volume de logs que correspondem a um padrão ultrapassa ou fica abaixo de um limite
- **APM anomaly**: alerta quando o machine learning detecta comportamento anômalo em transações APM
- **Synthetics monitor status**: alerta quando um monitor de disponibilidade detecta falha
 
**Canais de notificação**: e-mail, Slack, Teams, PagerDuty, webhook HTTP, criação de caso no Elastic Security. Na licença gratuita (Basic), e-mail, Slack e os demais canais não estão disponíveis; com o trial ativado no 8.6, todos funcionam.
 
**Caminho**: Menu → Observability → Alerts → Manage Rules
 
### 9.2.7 - Cases
 
O módulo de Cases permite registrar e acompanhar incidentes e investigações diretamente no Kibana, sem precisar sair para uma ferramenta externa de ticketing.
 
**Funcionalidades:**
- Criar um caso com título, descrição, severidade e tags
- Adicionar comentários e evidências ao longo da investigação (logs, screenshots, links para dashboards)
- Associar alertas disparados a um caso específico — criando um histórico da investigação
- Integração com ferramentas externas: Jira, ServiceNow, Swimlane
 
**Caminho**: Menu → Observability → Cases
 
---
 
## 9.3 - Laboratório 1: instalando e configurando o APM Server
 
Neste laboratório vamos instalar o APM Server, configurá-lo para se conectar ao cluster Elasticsearch e verificar que ele está recebendo dados corretamente.
 
### Instalando o APM Server 9.4.0
 
```bash
su - elastic
cd /opt/elastic
 
wget https://artifacts.elastic.co/downloads/apm-server/apm-server-9.4.0-linux-x86_64.tar.gz
tar xzvf apm-server-9.4.0-linux-x86_64.tar.gz
mv apm-server-9.4.0-linux-x86_64 apm-server
cd apm-server
```
 
### Configurando o apm-server.yml
 
```bash
vi apm-server.yml
```
 
Substitua o conteúdo pelas configurações abaixo:
 
```yaml
apm-server:
  host: "0.0.0.0:8200"
 
output.elasticsearch:
  hosts:
    - "https://localhost:9200"
    - "https://localhost:9201"
    - "https://localhost:9202"
  username: "elastic"
  password: "SUA_SENHA_AQUI"
  ssl.verification_mode: "none"
```
 
> No laboratório, a senha fica escrita no arquivo e a verificação do certificado está desligada (`none`) para simplificar. Em produção, a senha vai para o keystore e o certificado é verificado.
 
> O APM Server só conversa com o Elasticsearch. Não é preciso configurar o Kibana.
 
### Iniciando o APM Server
 
```bash
cd /opt/elastic/apm-server
nohup ./apm-server -e > apm-server.log 2>&1 &
```
 
O `nohup` mantém o APM Server rodando mesmo depois de fechar o terminal, e o log vai para o arquivo `apm-server.log`. Confira o final do log:
 
```bash
tail apm-server.log
```
 
Procure uma linha com `8200`, a porta do APM Server. Se aparecer erro de conexão, confira a senha no `apm-server.yml`.
 
### Verificando que o APM Server está funcionando
 
```bash
curl http://localhost:8200/
```
 
Se a resposta trouxer `"publish_ready": true`, o APM Server está pronto para receber dados.
 
---
 
## 9.4 - Laboratório 2: instrumentando uma aplicação Django com o agente APM
 
Neste laboratório vamos instrumentar uma aplicação Django existente com o agente Python do Elastic APM e verificar os dados chegando no Kibana.
 
### Instalando a aplicação
 
```bash
cd /opt/elastic/
wget https://github.com/BktechBrazil/elasticstacktotal/raw/main/find_search.tar.gz
tar zxfv find_search.tar.gz
cd /opt/elastic/find_search/
```
 
### Criando o ambiente virtual Python
 
Instalar pacotes exige o usuário `root`. O `exit` volta para o `root`, o `apt` instala e o `su - elastic` retorna ao `elastic`:
 
```bash
exit
apt install python3-venv python3-pip -y
su - elastic
```
 
Como `elastic`, crie e ative o ambiente virtual:
 
```bash
cd /opt/elastic/
python3 -m venv venv
source venv/bin/activate
```
 
> Usamos `python3-venv`, compatível com o Python 3.10 do Ubuntu 22.04 e o 3.12 do Ubuntu 24.04.
 
### Instalando as dependências da aplicação
 
```bash
cd /opt/elastic/find_search/
pip install -r requirements.txt
```
 
### Instalando o agente APM
 
```bash
pip install elastic-apm
```
 
> O `elastic-apm` é o agente APM para Python. Ele já vem na lista da aplicação: o segundo comando só confirma.
 
### Configurando o agente no settings.py
 
```bash
vi /opt/elastic/find_search/core/settings.py
```
 
A aplicação já vem com o agente configurado, mas apontando para outro servidor. São três ajustes para apontá-la para o nosso APM Server.
 
**1. Conferir o agente em `INSTALLED_APPS`:**
 
O item `'elasticapm.contrib.django'` já está na lista. Só confira: **não adicione de novo**, senão a aplicação não inicia.
 
```python
INSTALLED_APPS = [
    # ... apps existentes ...
    'elasticapm.contrib.django',
]
```
 
**2. Substituir o bloco `ELASTIC_APM`:**
 
No final do arquivo, apague o bloco `ELASTIC_APM` que já existe e coloque este no lugar:
 
```python
ELASTIC_APM = {
    'SERVICE_NAME': 'find-search-app',
    'SERVER_URL': 'http://localhost:8200',
    'ENVIRONMENT': 'lab',
    'DEBUG': True,  # Necessário para enviar dados com Django em modo debug
}
```
 
**3. Mover o middleware de tracing:**
 
Na lista `MIDDLEWARE`, a linha do APM está no final. Mova-a para o **início**, para o agente medir a requisição inteira:
 
```python
MIDDLEWARE = [
    'elasticapm.contrib.django.middleware.TracingMiddleware',
    # ... middlewares existentes ...
]
```
 
> O middleware precisa ser o primeiro da lista para capturar o tempo total de cada requisição corretamente.
 
### Iniciando a aplicação
 
```bash
cd /opt/elastic/find_search/
python3 manage.py runserver 0.0.0.0:8000
```
 
Acesse a aplicação no navegador em `http://<IP_DA_MAQUINA>:8000` (a porta 8000 precisa estar liberada no firewall, como a 5601) e faça algumas buscas de produtos, como `Beer` ou `Bread`, para gerar transações. A aplicação fica em primeiro plano: deixe este terminal aberto e use outro para os próximos comandos.
 
### Gerando tráfego pelo terminal
 
Para ter mais dados, abra um segundo terminal, como `elastic`, e acesse a aplicação várias vezes:
 
```bash
for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8000/; done
curl -s -o /dev/null http://localhost:8000/pagina-inexistente
```
 
A primeira linha abre a página inicial 30 vezes. A segunda pede uma página que não existe, para aparecer um erro no APM.
 
### Verificando os dados no Kibana
 
1. Acesse **Menu → Observability → Applications → Service inventory**
2. O serviço `find-search-app` deve aparecer na lista de serviços
3. Clique no serviço para ver:
   - **Transactions**: lista das rotas da aplicação com tempo médio de resposta e taxa de erros
   - **Dependencies**: dependências externas detectadas automaticamente (banco de dados, chamadas HTTP)
   - **Errors**: exceções capturadas durante a execução
4. Clique em uma transação específica para ver o **trace waterfall** — o detalhamento do tempo gasto em cada operação dentro da requisição
5. Abra a transação da busca de produtos e veja no waterfall quanto tempo a consulta ao banco levou, comparado com o tempo total da página. É isso que o APM mostra: onde o tempo foi gasto
 
### O que o agente captura automaticamente no Django
 
Sem nenhuma instrumentação manual no código, o agente APM captura:
 
- Todas as requisições HTTP recebidas pela aplicação
- Queries de banco de dados (SQLite, PostgreSQL, MySQL) com o tempo de execução
- Chamadas HTTP externas feitas pela aplicação
- Renderização de templates Django
- Exceções não tratadas (status 500)
 