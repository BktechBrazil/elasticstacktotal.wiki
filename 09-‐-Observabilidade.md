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
 
Cada componente responde a uma pergunta diferente. Use a tabela como mapa antes de entrar no detalhe:
 
| Componente | A pergunta que responde | Dado usado |
|---|---|---|
| **Logs (Discover)** | O que aconteceu, e quando? | Logs |
| **Infrastructure** | Qual host ou container está sobrecarregado? | Métricas |
| **APM** | Qual parte da aplicação está lenta ou com erro? | Traces, erros e métricas da aplicação |
| **Synthetics** | O serviço está no ar, visto de fora? | Testes sintéticos |
| **User Experience** | Como o usuário real percebe o site? | Dados do navegador (RUM) |
| **Alertas e Cases** | Quem precisa saber, e como acompanhar? | Regras sobre todos os dados acima |
 
### 9.2.1 - Logs
 
Na versão 9.0, a Elastic removeu as telas Logs Stream e Logs Explorer. A exploração de logs passou a ser feita no **Discover**, que reconhece dados de logs e ajusta a interface para eles: destaca o nível de log, mostra a mensagem em primeiro plano e oferece filtros pelos campos comuns (host, serviço, nível de log) e a correlação com outros dados de observabilidade.
 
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
- **Metrics Explorer**: cria gráficos ad-hoc de qualquer métrica disponível — sem precisar criar uma visualização no Kibana. Útil para investigações pontuais.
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
 
**Caminho**: Menu → Observability → APM
 
### 9.2.4 - Synthetics (Uptime)
 
O Synthetics monitora a disponibilidade e o desempenho de serviços e aplicações web de forma proativa — ou seja, sem esperar que um usuário real experiencie o problema.
 
**Dois tipos de monitoramento:**
 
- **Lightweight monitors (ping)**: verificações simples de disponibilidade via HTTP, TCP ou ICMP. Configura-se uma URL e um intervalo, e o Kibana verifica periodicamente se o serviço está respondendo e com qual tempo de resposta.
- **Browser monitors**: scripts que simulam a navegação de um usuário real em um site — preenchendo formulários, clicando em botões, navegando entre páginas. Usa o Playwright por baixo. Captura screenshots e vídeos quando uma etapa falha.
 
> As localizações gerenciadas pela Elastic, de onde os monitores são executados, só existem no Elastic Cloud. Numa instalação própria, como a do curso, os monitores rodam numa **Private Location**: um Elastic Agent gerenciado pelo Fleet.
 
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
- **Metric threshold**: alerta quando uma métrica (CPU, memória, tráfego) ultrapassa um limite por um período de tempo
- **Log threshold**: alerta quando o volume de logs que correspondem a um padrão ultrapassa ou fica abaixo de um limite
- **APM anomaly**: alerta quando o machine learning detecta comportamento anômalo em transações APM
- **Uptime/Synthetics**: alerta quando um monitor de disponibilidade detecta falha
 
**Canais de notificação**: e-mail, Slack, Teams, PagerDuty, webhook HTTP, criação de caso no Elastic Security. Como visto no 8.10, na licença Basic só estão disponíveis os conectores Index e Server log; os demais exigem Platinum ou Enterprise, ou o trial ativado no 8.6.
 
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
 
> Em produção, substitua a senha por uma referência ao keystore — o mesmo padrão usado nos Beats — e troque o `ssl.verification_mode: "none"` pela CA do cluster. No lab, usamos a senha diretamente para simplificar.
 
> O APM Server não precisa de conexão com o Kibana: desde a versão 8.7, ele lê as configurações dos agentes direto do Elasticsearch, e os templates dos data streams de APM já vêm instalados no Elasticsearch.
 
### Iniciando o APM Server
 
```bash
cd /opt/elastic/apm-server
nohup ./apm-server -e > apm-server.log 2>&1 &
```
 
O flag `-e` envia o log para a saída padrão, que o `nohup` grava em `apm-server.log`. Com o `nohup`, o processo continua rodando depois que o terminal é fechado. Confira o final do log:
 
```bash
tail apm-server.log
```
 
O log é em JSON. Procure a mensagem de que o servidor está ouvindo em `0.0.0.0:8200` e verifique se não há erros de conexão com o Elasticsearch.
 
### Verificando que o APM Server está funcionando
 
```bash
curl http://localhost:8200/
```
 
A resposta deve ser um JSON com a versão do servidor e o campo `"publish_ready": true`, que indica que o APM Server está pronto para receber dados.
 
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
 
A instalação dos pacotes exige o `root`. Volte ao `root` com `exit`, instale os pacotes e retorne ao `elastic`:
 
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
 
> O `elastic-apm` já faz parte do `requirements.txt` da aplicação. O comando apenas confirma que o pacote está instalado.
 
### Configurando o agente no settings.py
 
```bash
vi /opt/elastic/find_search/core/settings.py
```
 
O `settings.py` da aplicação já traz uma configuração do agente, apontada para um APM Server no Elastic Cloud. Vamos ajustá-la para o APM Server do laboratório.
 
**1. Conferir o agente em `INSTALLED_APPS`:**
 
O item `'elasticapm.contrib.django'` já está na lista. Confira e **não o adicione de novo**: com o item duplicado, o Django não inicia e mostra o erro `Application labels aren't unique, duplicates: elasticapm`.
 
```python
INSTALLED_APPS = [
    # ... apps existentes ...
    'elasticapm.contrib.django',
]
```
 
**2. Substituir o bloco `ELASTIC_APM`:**
 
No final do arquivo, apague o bloco `ELASTIC_APM` existente, que tem `API_KEY`, `SECRET_TOKEN` e o endereço do Elastic Cloud, e coloque no lugar:
 
```python
ELASTIC_APM = {
    'SERVICE_NAME': 'find-search-app',
    'SERVER_URL': 'http://localhost:8200',
    'ENVIRONMENT': 'lab',
    'DEBUG': True,  # Necessário para enviar dados com Django em modo debug
}
```
 
**3. Mover o middleware de tracing:**
 
Na variável `MIDDLEWARE`, o middleware do APM está no final da lista. Mova-o para o **primeiro item**:
 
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
 
Além das buscas pelo navegador, gere requisições em sequência. Num segundo terminal, como `elastic`:
 
```bash
for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8000/; done
curl -s -o /dev/null http://localhost:8000/pagina-inexistente
```
 
O laço gera 30 transações da página inicial. A última requisição devolve 404 e aparece no APM com o resultado `HTTP 4xx`.
 
### Onde os dados do APM ficam no cluster
 
O APM Server grava em data streams, como os vistos no capítulo 5. No Console do Kibana:
 
```http
GET _data_stream/traces-apm*,metrics-apm*,logs-apm*?filter_path=data_streams.name
```
 
| Data stream | Conteúdo |
|---|---|
| `traces-apm-default` | transações e spans, como cada requisição e cada query SQL |
| `metrics-apm.*` | métricas da aplicação e do agente |
| `logs-apm.error-default` | erros e exceções capturados |
 
O sufixo `default` é o namespace, o mesmo conceito do `aula07` usado com o Elastic Agent.
 
### Verificando os dados no Kibana
 
1. Acesse **Menu → Observability → APM**
2. O serviço `find-search-app` deve aparecer na lista de serviços
3. Clique no serviço para ver:
   - **Transactions**: lista das rotas da aplicação com tempo médio de resposta e taxa de erros
   - **Dependencies**: dependências externas detectadas automaticamente (banco de dados, chamadas HTTP)
   - **Errors**: exceções capturadas durante a execução
4. Clique em uma transação específica para ver o **trace waterfall** — o detalhamento do tempo gasto em cada operação dentro da requisição
5. Abra a transação da busca (requisição `POST` para `/search/`) e localize no waterfall o span da query SQL na tabela `product`. Compare o tempo da query com o tempo total da requisição: essa é a pergunta que o APM responde, onde o tempo foi gasto
 
### O que o agente captura automaticamente no Django
 
Sem nenhuma instrumentação manual no código, o agente APM captura:
 
- Todas as requisições HTTP recebidas pela aplicação
- Queries de banco de dados (SQLite, PostgreSQL, MySQL) com o tempo de execução
- Chamadas HTTP externas feitas pela aplicação
- Renderização de templates Django
- Exceções não tratadas (status 500)
 