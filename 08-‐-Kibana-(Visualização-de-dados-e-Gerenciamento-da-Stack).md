## 8.1 - Introdução ao Kibana
 
O Kibana é a interface gráfica do Elastic Stack. É através dele que você explora os dados armazenados no Elasticsearch, cria visualizações, monta dashboards, gerencia a stack e acompanha o estado do cluster — tudo pelo navegador, sem precisar escrever código.
 
Na versão 9.x, o Kibana evoluiu além de uma ferramenta de visualização: ele se tornou o ponto central de operação de toda a stack, reunindo observabilidade, segurança, gestão de índices, criação de pipelines e automações com inteligência artificial em uma única interface.
 
### Estrutura do menu
 
O Kibana 9.x organiza as funcionalidades em grandes grupos acessíveis pelo menu lateral:
 
| Grupo | O que contém |
|-------|-------------|
| **Analytics** | Discover, Dashboards, Canvas, Maps, Machine Learning, Visualize Library |
| **Observability** | Logs, Métricas, APM, Uptime, Alertas |
| **Security** | SIEM, Detecção de ameaças, Cases, Timelines |
| **Search** | Busca semântica, Playground, Conectores |
| **Management** | Stack Management, Fleet, Dev Tools, Monitoring |
 
---
 
## 8.1.1 - Instalando os Sample Data do Kibana
 
O Kibana vem com três conjuntos de dados de exemplo prontos para uso, que incluem dados realistas, Data Views, dashboards pré-construídos e até workpads do Canvas. São a forma mais rápida de explorar as funcionalidades do Kibana sem precisar configurar ingestão de dados.
 
**Os três conjuntos disponíveis:**
 
| Dataset | Índice | O que contém |
|---------|--------|-------------|
| **Sample web logs** | `kibana_sample_data_logs` | Logs de acesso web com IP, URL, status HTTP, localização geográfica e tempo de resposta |
| **Sample flight data** | `kibana_sample_data_flights` | Dados de voos com origem, destino, companhia aérea, atraso, preço de ticket e coordenadas |
| **Sample eCommerce orders** | `kibana_sample_data_ecommerce` | Pedidos de e-commerce com produto, cliente, valor, categoria e data |
 
**Como instalar:**
 
1. No Kibana, acesse **Menu → Integrations** (ou use a busca global e pesquise por "Integrations")
2. No campo de busca de integrações, pesquise por **Sample Data**
3. Clique em **Sample Data** para abrir a página
4. Nas versões 9.0 a 9.3, expanda a seção **Other sample data sets** para ver os conjuntos disponíveis
5. Clique em **Add data** em cada conjunto que quiser instalar
 
Após a instalação, cada conjunto cria automaticamente:
- O índice com os dados
- A Data View correspondente
- Dashboards prontos para exploração
- Workpads do Canvas (no caso do eCommerce)
 
> Os dados dos sample sets têm timestamps relativos à data de instalação — incluindo dados no futuro. Isso é intencional para que os dashboards sempre exibam dados recentes independentemente de quando foram instalados.
 
---
 
## 8.2 - Discover
 
O Discover é o ponto de partida para exploração de dados no Kibana. Ele permite buscar, filtrar e inspecionar documentos armazenados nos índices do Elasticsearch em tempo real, sem precisar escrever queries manualmente.
 
### O que você pode fazer no Discover
 
**Criar e selecionar uma Data View**: uma Data View define de quais índices os dados serão lidos e qual campo será usado como referência de tempo. É o primeiro passo antes de explorar qualquer dado.
 
**Barra de busca com KQL ou Lucene**: o Kibana Query Language (KQL) é a forma mais simples de filtrar dados no Discover. Ele oferece autocomplete e é mais intuitivo do que a Query DSL. Exemplo:
 
```
status: 200 and url: "/api/*"
```
 
**Histograma temporal**: exibe a distribuição dos documentos ao longo do tempo. Permite identificar picos, quedas e padrões de volume rapidamente, além de selecionar intervalos clicando e arrastando diretamente no gráfico.
 
**Lista de documentos**: exibe os documentos que correspondem à busca atual. Cada documento pode ser expandido para visualizar todos os campos e seus valores. É possível adicionar ou remover colunas para personalizar a visualização.
 
**Seletor de tempo**: controla o intervalo de tempo dos dados exibidos — desde os últimos 15 minutos até períodos customizados.
 
**Salvar e compartilhar**: buscas podem ser salvas com um nome e reutilizadas em dashboards ou compartilhadas com outros usuários.
 
### Lab — explorando dados com o Discover
 
> **Pré-requisito**: os sample data do Kibana precisam estar instalados antes deste lab. Veja as instruções na seção 8.1.1 abaixo.
 
1. Acesse **Menu → Discover**
2. Selecione a Data View **Kibana Sample Data Logs** (`kibana_sample_data_logs`)
3. Ajuste o seletor de tempo para **Last 7 days**
4. Observe o histograma — identifique picos e quedas no volume de logs ao longo do período
5. Na barra de busca, filtre usando KQL:
   ```
   response: 404
   ```
6. Observe quantos documentos de erro 404 existem no período
7. Tente um filtro mais complexo:
   ```
   response : 404 AND request : *kibana*
   ```
8. Adicione as colunas `clientip`, `response` e `url` à tabela clicando no ícone ao lado de cada campo no painel esquerdo
9. Expanda um documento clicando na seta à esquerda para ver todos os campos disponíveis
10. Salve a busca com o nome `erros-404-china` clicando em **Save**
 
---
 
## 8.3 - Dashboards
 
Os Dashboards permitem reunir múltiplas visualizações em uma única tela, criando uma visão consolidada dos dados. É a funcionalidade mais usada no dia a dia para monitoramento e apresentação de resultados.
 
### Criando um dashboard
 
Acesse **Menu → Dashboards → Create dashboard**.
 
Um dashboard é composto por **painéis** — cada painel contém uma visualização, uma tabela, um controle ou qualquer outro elemento. Os painéis podem ser redimensionados e reorganizados livremente.
 
### Tipos de painéis disponíveis
 
- **Lens**: editor visual de gráficos — a forma recomendada de criar visualizações no Kibana 9.x. Suporta barras, linhas, área, pizza, treemap, métrica, gauge, e outros tipos.
- **Mapa**: visualização geoespacial integrada ao Maps.
- **Markdown**: painel de texto livre com formatação — útil para adicionar títulos, instruções ou links no dashboard.
- **Saved search**: exibe o resultado de uma busca salva do Discover.
- **Controles**: filtros interativos (dropdowns, sliders de intervalo) que afetam todos os painéis do dashboard ao mesmo tempo.
 
### Filtros e controles de tempo
 
O seletor de tempo e os filtros aplicados no dashboard afetam todos os painéis simultaneamente. Isso permite que o usuário navegue nos dados de forma interativa sem precisar configurar cada painel individualmente.
 
### Compartilhamento
 
Dashboards podem ser:
- **Compartilhados via URL**: gera um link direto para o dashboard com os filtros e período de tempo atuais
- **Exportados como PDF ou PNG**: via **Share → Export** (requer funcionalidade de Reporting habilitada)
- **Incorporados em páginas externas**: via iframe com o link de embed gerado pelo Kibana
 
### Lab — criando um dashboard com dados de voos
 
> Usa o sample data **Kibana Sample Data Flights** (`kibana_sample_data_flights`).
 
1. Acesse **Menu → Dashboards → Create dashboard**
2. Clique em **Add panel → Lens**
3. No Lens, selecione a Data View **Kibana Sample Data Flights**
4. Arraste o campo `timestamp` para o eixo X e `FlightDelayMin` (Average) para o eixo Y
5. Selecione o tipo de gráfico **Line** — você verá o atraso médio de voos ao longo do tempo
6. Clique em **Save and return**
7. Adicione um segundo painel: **Add panel → Lens**
   - Crie um gráfico de barras com `Carrier` no eixo X e contagem de documentos no eixo Y
   - Ordene pelo maior número de voos
8. Adicione um terceiro painel: **Add panel → Lens**
   - Selecione o tipo **Metric**
   - Arraste `AvgTicketPrice` com agregação **Average** — exibe o preço médio dos tickets
9. Adicione um painel **Markdown** com o título `## Dashboard de Voos`
10. Aplique um filtro global no dashboard clicando em **Add filter**: `Cancelled: false`
11. Observe como todos os painéis respondem ao filtro simultaneamente
12. Salve o dashboard com o nome `Análise de Voos`
 
---
 
## 8.4 - Canvas
 
O Canvas é uma ferramenta de criação de apresentações visuais dentro do Kibana. Diferentemente dos Dashboards — que têm um layout fixo em grade —, o Canvas oferece liberdade total de posicionamento, permitindo criar layouts personalizados que combinam dados, texto e elementos gráficos.
 
### Casos de uso
 
- Apresentações executivas com dados em tempo real
- Relatórios visuais customizados para clientes
- Painéis de TV/monitor com layout personalizado
- Infográficos dinâmicos conectados ao Elasticsearch
 
### Como funciona
 
Cada elemento no Canvas é um **workpad** — uma área de trabalho com dimensões configuráveis. Dentro do workpad, você adiciona **elementos**:
 
- **Métricas e números**: exibem valores calculados de agregações
- **Gráficos**: semelhantes ao Lens, mas com controle total de posicionamento
- **Imagens e formas**: elementos visuais estáticos para compor o layout
- **Texto**: blocos de texto livre com formatação
- **Expressões Canvas**: cada elemento é alimentado por uma expressão em linguagem própria do Canvas, que define de onde os dados vêm e como são transformados
 
### Acesso
 
**Menu → Analytics → Canvas → Create workpad**
 
---
 
## 8.5 - Maps
 
O Maps é a ferramenta de visualização geoespacial do Kibana. Permite criar mapas interativos usando dados do Elasticsearch que contenham campos do tipo `geo_point` ou `geo_shape`.
 
### O que você pode visualizar
 
- **Pontos**: cada documento com coordenadas é representado como um ponto no mapa
- **Heatmaps**: concentração de pontos em áreas — útil para identificar regiões de alta atividade
- **Clusters**: agrupa pontos próximos em um único marcador com contagem
- **Linhas e polígonos**: trajetórias, rotas, regiões geográficas
- **Camadas de tile**: mapas base de provedores externos (OpenStreetMap, Elastic Maps Service)
 
### Filtros geográficos
 
É possível desenhar um retângulo ou polígono diretamente no mapa para filtrar apenas os documentos dentro daquela área. O filtro é aplicado em tempo real e pode ser propagado para outros painéis de um dashboard.
 
### Acesso
 
**Menu → Analytics → Maps → Create map**
 
---
 
### Lab — criando um mapa de rotas de voos e heatmap de acessos web
 
Este lab usa os dois sample data com campos geoespaciais: **Flights** (rotas de voos) e **Web Logs** (localização dos visitantes).
 
#### Parte 1 — Mapa de rotas de voos com clusters de destino
 
**Passo 1 — Criar o mapa:**
 
1. Acesse **Menu → Analytics → Maps → Create map**
2. O mapa base (tile layer) já estará visível. Ajuste o seletor de tempo para **Last 7 days**
 
**Passo 2 — Adicionar a camada de destinos como clusters:**
 
1. Clique em **Add layer**
2. Selecione **Clusters and grids**
3. Selecione a Data View **Kibana Sample Data Flights**
4. No campo **Geospatial field**, selecione `DestLocation`
5. Clique em **Add and continue**
6. Em **Layer settings**, defina o nome como `Destinos`
7. Em **Scaling**, mantenha o tipo **Clusters** — isso agrupará destinos próximos em um único marcador com a contagem de voos
8. Clique em **Save & close**
 
**Passo 3 — Adicionar a camada de origens como pontos:**
 
1. Clique em **Add layer**
2. Selecione **Documents**
3. Selecione a Data View **Kibana Sample Data Flights**
4. No campo **Geospatial field**, selecione `OriginLocation`
5. Clique em **Add and continue**
6. Em **Layer settings**, defina o nome como `Origens`
7. Em **Tooltip fields**, adicione os campos `Origin`, `Carrier` e `FlightNum` — esses campos aparecerão ao clicar em um ponto
8. Clique em **Save & close**
 
**Passo 4 — Explorar o mapa:**
 
- Faça zoom em uma região com muitos pontos — os clusters se quebram em pontos individuais à medida que você aproxima
- Clique em um ponto de origem para ver as informações do voo no tooltip
- Clique em um cluster para ver quantos voos têm destino naquela área
 
**Passo 5 — Adicionar um filtro geográfico:**
 
1. Na barra de ferramentas do mapa, clique no ícone de retângulo (Draw to filter)
2. Desenhe um retângulo sobre a Europa
3. O mapa filtrou para mostrar apenas origens na área selecionada
4. Observe que o contador de documentos no canto inferior mudou
5. Remova o filtro clicando no X ao lado do filtro geográfico na barra superior
 
**Passo 6 — Salvar o mapa:**
 
1. Clique em **Save** no canto superior direito
2. Nomeie como `Mapa de Voos`
3. Marque **Add to dashboard** se quiser incluir no dashboard criado anteriormente
 
---
 
#### Parte 2 — Heatmap de visitantes nos logs web
 
**Passo 1 — Criar um novo mapa:**
 
1. **Menu → Analytics → Maps → Create map**
2. Ajuste o seletor de tempo para **Last 7 days**
 
**Passo 2 — Adicionar o heatmap:**
 
1. Clique em **Add layer**
2. Selecione **Heat map**
3. Selecione a Data View **Kibana Sample Data Logs**
4. No campo **Geospatial field**, selecione `geo.coordinates`
5. Clique em **Add and continue**
6. Em **Layer settings**, defina o nome como `Intensidade de acessos`
7. Ajuste a opacidade para **0.8** para melhor visualização
8. Clique em **Save & close**
 
**Passo 3 — Adicionar filtro por erros:**
 
1. Na barra de filtros, clique em **Add filter**
2. Defina: campo `response`, operador `is`, valor `404`
3. O heatmap agora mostra de onde vêm os acessos que resultaram em erro 404
 
**Passo 4 — Comparar com acessos normais:**
 
1. Desative o filtro de 404 clicando no toggle do filtro
2. O heatmap voltou a mostrar todos os acessos
3. Compare a distribuição geográfica — erros 404 têm padrão diferente dos acessos normais?
 
**Passo 5 — Salvar:**
 
Salve o mapa como `Heatmap de Acessos Web`.
 
---
 
## 8.6 - Machine Learning
 
O módulo de Machine Learning do Kibana permite criar e monitorar jobs de análise automática de dados — sem necessidade de conhecimento avançado em ciência de dados.
 
### Anomaly Detection
 
O caso de uso mais comum. Você define uma métrica a ser monitorada (como número de requisições por minuto, tempo de resposta médio, ou volume de logs de erro) e o Elasticsearch aprende o comportamento normal ao longo do tempo. Quando um valor desvia significativamente do padrão esperado, o job registra uma anomalia com um score de 0 a 100.
 
Exemplos de aplicação:
- Detectar queda inesperada no número de transações
- Identificar pico anormal de erros 500 em uma API
- Alertar sobre comportamento incomum de um usuário em logs de autenticação
 
### Data Frame Analytics
 
Permite aplicar algoritmos de machine learning supervisionados e não supervisionados diretamente nos dados do Elasticsearch:
 
- **Classificação**: prever a categoria de um documento (ex: spam ou não spam)
- **Regressão**: prever um valor numérico (ex: preço estimado de um imóvel)
- **Detecção de outliers**: identificar documentos que fogem significativamente dos demais
 
> O Machine Learning requer nós com o role `ml` no cluster e está disponível na subscrição Enterprise.
 
---
 
### Lab — criando um job de Anomaly Detection com os web logs
 
Neste lab vamos criar um job de detecção de anomalias que monitora o volume de requisições por hora nos logs web, identificando períodos com comportamento fora do padrão.
 
**Passo 1 — Acessar o Machine Learning:**
 
1. Acesse **Menu → Analytics → Machine Learning**
2. Clique na aba **Anomaly Detection**
3. Clique em **Create job**
 
**Passo 2 — Selecionar os dados:**
 
1. Selecione a Data View **Kibana Sample Data Logs**
2. O Kibana vai analisar os dados e mostrar um preview da distribuição temporal
3. Ajuste o seletor de tempo para cobrir o período completo dos sample data — use **Last 30 days** ou defina manualmente
4. Clique em **Next**
 
**Passo 3 — Escolher o tipo de job:**
 
O Kibana oferece três tipos de wizard:
 
- **Single metric**: monitora uma única métrica. Mais simples e mais fácil de interpretar.
- **Multi metric**: monitora várias métricas ao mesmo tempo, com particionamento por um campo.
- **Population**: detecta comportamento anômalo de entidades individuais comparando com o grupo.
 
Selecione **Single metric** para este lab.
 
**Passo 4 — Configurar o job:**
 
1. Em **Aggregation**, selecione `Count` — vamos monitorar o volume de documentos por janela de tempo
2. Em **Bucket span**, defina `1h` — o job vai analisar o volume de requisições a cada 1 hora
3. O preview do gráfico mostra o volume histórico — observe se há padrões visíveis (picos diários, quedas nos fins de semana)
4. Clique em **Next**
 
**Passo 5 — Nomear e criar o job:**
 
1. Defina o **Job ID** como `web-logs-volume-anomaly`
2. Em **Job description**, escreva: `Detecção de anomalias no volume de requisições por hora`
3. Marque **Enable model plot** — isso permite visualizar o intervalo esperado no gráfico além dos pontos de anomalia
4. Clique em **Next** → **Next** → **Create job and start datafeed**
 
**Passo 6 — Acompanhar o processamento:**
 
O job vai processar os dados históricos. Acompanhe o progresso na barra que aparece após a criação. Dependendo do volume de dados, pode levar de alguns segundos a alguns minutos.
 
**Passo 7 — Visualizar os resultados:**
 
1. Quando o processamento terminar, clique em **View results**
2. O **Single Metric Viewer** vai abrir mostrando:
   - A linha azul: o volume real de requisições por hora
   - A área sombreada: o intervalo esperado pelo modelo (banda de confiança)
   - Os pontos coloridos: anomalias detectadas (azul = baixa severidade, amarelo = média, vermelho = alta)
3. Clique em um ponto de anomalia para ver os detalhes: valor observado, valor esperado, score e hora exata
 
**Passo 8 — Explorar o Anomaly Explorer:**
 
1. Clique em **Anomaly Explorer** no menu lateral do Machine Learning
2. O swimlane mostra as anomalias ao longo do tempo em uma grade de cores
3. Clique em uma célula colorida para ver o detalhamento das anomalias naquele período
4. No painel inferior, os documentos mais influentes para cada anomalia são listados — você consegue investigar o que causou o pico ou queda
 
**Passo 9 — Visualizar o intervalo esperado vs. real:**
 
No Single Metric Viewer, a área sombreada representa o que o modelo aprendeu como "normal". Quando o volume sai dessa banda — para cima ou para baixo — o job registra uma anomalia. Isso é o que diferencia a detecção de anomalias de um simples threshold fixo: o modelo se adapta aos padrões sazonais dos dados (mais tráfego de manhã, menos à noite, variações de dia da semana).
 
> **Nota**: os sample data incluem jobs de ML pré-configurados que são instalados junto com os dados. Em **Anomaly Detection → Jobs**, você pode ver esses jobs e comparar com o que criamos manualmente. A configuração dos jobs pré-construídos é uma boa referência para entender as melhores práticas.
 
---
 
## 8.7 - Dev Tools
 
O Dev Tools é o console interativo do Kibana para executar requisições diretamente contra a API do Elasticsearch. É equivalente ao `curl`, mas com autocomplete, formatação automática de JSON e histórico de comandos.
 
### Console
 
A aba mais usada. Permite executar qualquer operação da API REST do Elasticsearch:
 
```json
GET /_cluster/health
 
GET /meu-indice/_search
{
  "query": {
    "match_all": {}
  }
}
 
PUT /novo-indice
{
  "settings": {
    "number_of_shards": 1
  }
}
```
 
**Atalhos úteis:**
- `Ctrl + Enter`: executa a query atual
- `Ctrl + /`: comenta/descomenta a linha
- Clique na seta verde ao lado da query para executar
 
### Acesso
 
**Menu → Dev Tools**
 
---
 
## 8.8 - Stack Management
 
O Stack Management é a seção administrativa do Kibana. Reúne todas as configurações e operações de gestão do Elastic Stack em uma única interface.
 
### Index Management
 
Exibe todos os índices do cluster com informações de tamanho, número de documentos, status de saúde e configurações. Permite:
 
- Criar e deletar índices
- Visualizar e editar mappings e settings
- Gerenciar index templates e component templates
- Executar operações como force merge, flush e refresh
 
**Caminho**: Menu → Stack Management → Index Management
 
### Data Views
 
As Data Views (anteriormente chamadas de Index Patterns) definem de quais índices o Kibana vai ler os dados e qual campo representa o tempo. Precisam ser criadas antes de usar o Discover ou criar dashboards.
 
**Caminho**: Menu → Stack Management → Data Views → Create data view
 
**Exemplo**: criar uma Data View para os índices `filebeat-*` com `@timestamp` como campo de tempo.
 
### Index Lifecycle Policies
 
Interface visual para criar e gerenciar ILM policies — abordada em detalhe na Seção 5. Permite configurar as fases hot, warm, cold e delete sem escrever JSON.
 
**Caminho**: Menu → Stack Management → Index Lifecycle Policies
 
### Ingest Pipelines
 
Interface para criar, testar e gerenciar Ingest Pipelines — abordada na Seção 7.
 
**Caminho**: Menu → Stack Management → Ingest Pipelines
 
### Logstash Pipelines
 
Interface para criar e gerenciar pipelines do Logstash via Centralized Pipeline Management — abordada na Seção 7.
 
**Caminho**: Menu → Stack Management → Logstash Pipelines
 
### Spaces
 
Spaces são ambientes isolados dentro do Kibana. Cada space tem seus próprios dashboards, Data Views, configurações e permissões. É útil para separar ambientes de equipes diferentes (ex: time de segurança, time de observabilidade) ou projetos distintos dentro da mesma instalação do Kibana.
 
- Cada usuário pode ter acesso a um ou mais spaces
- É possível copiar objetos entre spaces
- O logo e as cores do Kibana podem ser customizados por space
 
**Caminho**: Menu → Stack Management → Spaces
 
### Roles e Users
 
A gestão de controle de acesso do Elastic Stack é feita pelo Kibana via Roles e Users.
 
**Roles** definem o que um usuário pode fazer:
- Acesso a índices específicos (leitura, escrita, criação, deleção)
- Acesso a funcionalidades do Kibana (Discover, Dashboards, Stack Management etc.)
- Acesso restrito a um ou mais Spaces
 
**Users** são as contas de acesso ao Kibana e ao Elasticsearch. Cada usuário recebe uma ou mais roles que definem suas permissões.
 
> Autenticação via LDAP, SAML e OpenID Connect também é suportada, permitindo integração com provedores de identidade corporativos.
 
**Caminho**: Menu → Stack Management → Security → Roles / Users
 
### Lab — criando um usuário com acesso restrito
 
1. Acesse **Menu → Stack Management → Security → Roles → Create role**
2. Defina um nome para a role: `role_readonly_logs`
3. Em **Index privileges**, adicione o padrão `kibana_sample_data_logs` e marque apenas `read` e `view_index_metadata`
4. Em **Kibana privileges**, selecione o Space `Default` e marque `Read` para **Discover** e **Dashboard**
5. Salve a role
6. Acesse **Stack Management → Security → Users → Create user**
7. Preencha nome `usuario_restrito`, senha e associe a role `role_readonly_logs`
8. Em uma aba anônima, acesse o Kibana com o novo usuário e verifique:
   - Consegue acessar o Discover e ver os dados de logs
   - Não consegue acessar o Stack Management
   - Não consegue ver dados de outros índices como `kibana_sample_data_flights`
 
---
 
## 8.9 - Monitoring
 
O Kibana exibe o estado de saúde de toda a stack em tempo real através da seção de Monitoring.
 
**Caminho**: Menu → Stack Management → Stack Monitoring
 
O que você pode monitorar:
 
| Componente | Métricas disponíveis |
|------------|---------------------|
| **Elasticsearch** | Saúde do cluster, uso de CPU e memória por node, tamanho dos índices, throughput de indexação e busca, estado dos shards |
| **Kibana** | Tempo de resposta, requisições por segundo, uso de memória |
| **Logstash** | Eventos processados por pipeline, taxa de erros, uso de memória |
| **Beats** | Status de cada instância, eventos enviados |
 
> Na versão 9.x, o Elastic Agent é o método recomendado para coletar métricas de monitoramento da stack em produção. No lab, vamos usar o Metricbeat pois é o método que o próprio Kibana oferece no assistente de configuração do Stack Monitoring.
 
### Passo 1 — Corrigir o erro de Access Denied
 
Ao acessar o Stack Monitoring pela primeira vez, o Kibana pode exibir o erro **Access Denied** com a mensagem sobre `kibana_admin` e `monitoring_user`. Isso acontece porque o Kibana 9.x habilita o Cross Cluster Search por padrão. Resolva adicionando a linha abaixo ao `kibana.yml` e reiniciando:
 
```bash
vi /opt/elastic/kibana/config/kibana.yml
```
 
Adicione ao final:
 
```yaml
monitoring.ui.ccs.enabled: false
```
 
```bash
pkill -f "node/bin/node.*kibana"
cd /opt/elastic/kibana && ./bin/kibana &
```
 
### Passo 2 — Verificar os roles dos nodes
 
> **Atenção**: se você realizou o lab Hot-Warm-Cold da Seção 4, os nodes podem estar com roles específicos (`data_hot`, `data_warm`, `data_cold`). Isso não impede o Monitoring de funcionar, mas é importante verificar. Para restaurar os roles padrão, remova o parâmetro `node.roles` do `elasticsearch.yml` de cada node e reinicie o cluster conforme o procedimento da Seção 4.
 
### Passo 3 — Instalar o Metricbeat
 
```bash
cd /opt/elastic
 
curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-9.4.0-amd64.deb
sudo dpkg -i metricbeat-9.4.0-amd64.deb
```
 
### Passo 4 — Configurar o Keystore do Metricbeat
 
```bash
sudo metricbeat keystore create
sudo metricbeat keystore add ES_PASSWORD
```
 
Insira a senha do usuário `elastic` quando solicitado.
 
### Passo 5 — Habilitar o módulo elasticsearch-xpack
 
O módulo `elasticsearch-xpack` é o responsável por coletar as métricas internas do Elasticsearch para o Stack Monitoring:
 
```bash
sudo metricbeat modules enable elasticsearch-xpack
```
 
Verifique o arquivo de configuração do módulo:
 
```bash
sudo vi /etc/metricbeat/modules.d/elasticsearch-xpack.yml
```
 
O conteúdo padrão já aponta para `localhost:9200` — que é o node 1 do nosso cluster. Confirme que está assim:
 
```yaml
- module: elasticsearch
  xpack.enabled: true
  period: 10s
  hosts: ["https://localhost:9200"]
  username: "elastic"
  password: "${ES_PASSWORD}"
  ssl.verification_mode: "none"
```
 
### Passo 6 — Configurar o metricbeat.yml
 
```bash
sudo vi /etc/metricbeat/metricbeat.yml
```
 
Localize e atualize a seção `output.elasticsearch`:
 
```yaml
setup.kibana:
  host: "https://localhost:5601"
  ssl.verification_mode: "none"
 
output.elasticsearch:
  hosts: ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
  protocol: "https"
  username: "elastic"
  password: "${ES_PASSWORD}"
  ssl.verification_mode: "none"
```
 
### Passo 7 — Testar e iniciar o Metricbeat
 
```bash
sudo metricbeat test config
sudo metricbeat test output
sudo metricbeat setup
sudo systemctl start metricbeat
sudo systemctl enable metricbeat
```
 
### Passo 8 — Verificar os dados no Stack Monitoring
 
Aguarde cerca de 30 segundos após iniciar o Metricbeat e acesse novamente:
 
**Menu → Stack Management → Stack Monitoring**
 
O Kibana detectará automaticamente os nodes do cluster e exibirá os dados de monitoramento. Clique em um node para ver as métricas detalhadas de CPU, memória, heap JVM, throughput de indexação e busca.
 
**Verificar se os índices de monitoramento estão sendo criados:**
 
```json
GET /_cat/indices/.monitoring-es-*?v&s=index
```
 
### Passo 9 — Limpeza ao final do lab
 
```bash
sudo systemctl stop metricbeat
sudo systemctl disable metricbeat
```
 
---
 
## 8.10 - Alertas e Regras
 
O Kibana possui um sistema nativo de alertas baseado em **Rules** — condições que são verificadas periodicamente e disparam **Actions** quando a condição é atendida.
 
**Caminho**: Menu → Stack Management → Rules → Create rule
 
### Tipos de regras disponíveis
 
- **Threshold**: alerta quando um valor ultrapassa um limite — ex: CPU média acima de 80% por 5 minutos
- **Anomaly detection**: alerta baseado em jobs de Machine Learning
- **Elasticsearch query**: alerta quando uma query retorna um número de documentos acima ou abaixo de um limite
- **Log threshold**: alerta sobre volume de logs que correspondem a um padrão
- **Uptime / Synthetics**: alerta quando um serviço fica indisponível
 
### Actions
 
Quando uma rule dispara, ela pode executar actions:
 
- Enviar e-mail
- Enviar mensagem no Slack ou Teams
- Criar um webhook HTTP
- Abrir um case no Elastic Security
- Executar um índice no Elasticsearch
 
> O Watcher — sistema de alertas baseado em API JSON — também continua disponível no 9.x e é abordado na Seção 9 (Administração e Segurança).