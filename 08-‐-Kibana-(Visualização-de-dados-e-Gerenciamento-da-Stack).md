## 8.1 - Introdução ao Kibana
 
O Kibana é a interface gráfica do Elastic Stack. É através dele que você explora os dados armazenados no Elasticsearch, cria visualizações, monta dashboards, gerencia a stack e acompanha o estado do cluster — tudo pelo navegador, sem precisar escrever código.
 
Na versão 9.x, o Kibana evoluiu além de uma ferramenta de visualização: ele se tornou o ponto central de operação de toda a stack, reunindo observabilidade, segurança, gestão de índices, criação de pipelines e automações com inteligência artificial em uma única interface.
 
### Estrutura do menu
 
O Kibana 9.x organiza as funcionalidades em grandes grupos acessíveis pelo menu lateral:
 
| Grupo | O que contém |
|-------|-------------|
| **Analytics** | Discover, Dashboards, Canvas, Maps, Machine Learning, Visualize Library |
| **Observability** | Logs, Métricas, APM, Synthetics, Alertas |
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
status: 200 and url: /api/*
```
 
**Histograma temporal**: exibe a distribuição dos documentos ao longo do tempo. Permite identificar picos, quedas e padrões de volume rapidamente, além de selecionar intervalos clicando e arrastando diretamente no gráfico.
 
**Lista de documentos**: exibe os documentos que correspondem à busca atual. Cada documento pode ser expandido para visualizar todos os campos e seus valores. É possível adicionar ou remover colunas para personalizar a visualização.
 
**Seletor de tempo**: controla o intervalo de tempo dos dados exibidos — desde os últimos 15 minutos até períodos customizados.
 
**Salvar e compartilhar**: buscas podem ser salvas com um nome e reutilizadas em dashboards ou compartilhadas com outros usuários.
 
### Lab — explorando dados com o Discover
 
> **Pré-requisito**: os sample data do Kibana precisam estar instalados antes deste lab. Veja as instruções na seção 8.1.1 acima.
 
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
10. Salve a busca com o nome `erros-404-kibana` clicando em **Save**
 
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
- **Exportados como PDF ou PNG**: via **Share → Export**. Os relatórios PDF e PNG exigem licença Platinum ou Enterprise (ou o trial ativado na seção 8.6); a exportação CSV de buscas salvas está disponível na licença Basic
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
 
Cada apresentação no Canvas é um **workpad** — uma área de trabalho com dimensões configuráveis. Dentro do workpad, você adiciona **elementos**:
 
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
 
> O Machine Learning requer nodes com o role `ml` e licença Platinum ou Enterprise. A licença Basic, usada nas VMs do curso, não inclui o recurso: por isso o lab começa ativando a licença de avaliação.
 
### Ativando a licença de avaliação (trial)
 
A avaliação dura 30 dias e libera os recursos Platinum e Enterprise, incluindo o Machine Learning. Ela só pode ser ativada uma vez por cluster. Ao final do período, os recursos pagos deixam de funcionar; os dados não são afetados.
 
Pela interface: busca global do Kibana → **License Management** → **Start a 30-day trial**. Ou no Console:
 
```http
POST /_license/start_trial?acknowledge=true
```
 
Confira:
 
```http
GET /_license
```
 
O campo `type` deve mostrar `trial`. Confira também o role `ml` (letra `l` na coluna `node.role`), presente nos roles padrão dos nodes:
 
```http
GET /_cat/nodes?v&h=name,node.role,master
```
 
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
3. Ajuste o seletor de tempo para cobrir o período completo dos sample data — clique em **Use full data** ou defina manualmente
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
   - Os pontos coloridos: anomalias detectadas, por faixa de score (azul abaixo de 25, amarelo de 25 a 50, laranja de 50 a 75 e vermelho acima de 75)
3. Clique em um ponto de anomalia para ver os detalhes: valor observado, valor esperado, score e hora exata
 
**Passo 8 — Explorar o Anomaly Explorer:**
 
1. Clique em **Anomaly Explorer** no menu lateral do Machine Learning
2. O swimlane mostra as anomalias ao longo do tempo em uma grade de cores
3. Clique em uma célula colorida para ver o detalhamento das anomalias naquele período
4. No painel inferior, os documentos mais influentes para cada anomalia são listados — você consegue investigar o que causou o pico ou queda
 
**Passo 9 — Visualizar o intervalo esperado vs. real:**
 
No Single Metric Viewer, a área sombreada representa o que o modelo aprendeu como "normal". Quando o volume sai dessa banda — para cima ou para baixo — o job registra uma anomalia. Isso é o que diferencia a detecção de anomalias de um simples threshold fixo: o modelo se adapta aos padrões sazonais dos dados (mais tráfego de manhã, menos à noite, variações de dia da semana).
 
> **Nota**: os jobs de ML pré-configurados para os sample data não são instalados junto com os dados. Ao criar um job e selecionar a Data View **Kibana Sample Data Logs**, o assistente oferece os jobs prontos para esse conjunto. Depois de criados, eles aparecem em **Anomaly Detection → Jobs** e podem ser comparados com o job manual. A configuração deles é uma boa referência de boas práticas.
 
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
 
Interface para criar e gerenciar pipelines do Logstash via Centralized Pipeline Management. Exige licença Platinum ou Enterprise. No capítulo 7, o pipeline do Logstash foi configurado em arquivo (`pipelines.yml`).
 
**Caminho**: Menu → Stack Management → Logstash Pipelines
 
### Spaces
 
Spaces são ambientes isolados dentro do Kibana. Cada space tem seus próprios dashboards, Data Views, configurações e permissões. É útil para separar ambientes de equipes diferentes (ex: time de segurança, time de observabilidade) ou projetos distintos dentro da mesma instalação do Kibana.
 
- Cada usuário pode ter acesso a um ou mais spaces
- É possível copiar objetos entre spaces
- Cada space tem nome, cor e avatar próprios, e pode ocultar funcionalidades do menu. A personalização do logo do Kibana (custom branding) exige licença Enterprise
 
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
 
O Kibana exibe o estado de saúde de toda a stack em tempo real através da seção de Stack Monitoring.
 
**Caminho**: busca global do Kibana → **Stack Monitoring**
 
O que você pode monitorar:
 
| Componente | Métricas disponíveis |
|------------|---------------------|
| **Elasticsearch** | Saúde do cluster, uso de CPU e memória por node, tamanho dos índices, throughput de indexação e busca, estado dos shards |
| **Kibana** | Tempo de resposta, requisições por segundo, uso de memória |
| **Logstash** | Eventos processados por pipeline, taxa de erros, uso de memória |
| **Beats** | Status de cada instância, eventos enviados |
 
A documentação oficial apresenta dois métodos atuais de coleta para um cluster self-managed:
 
| Método | Situação na documentação | Neste lab |
|---|---|---|
| **Elastic Agent** com as integrações Elasticsearch e Kibana | Método recomendado | Caminho principal (Passos 1 a 6) |
| **Metricbeat** com os módulos `elasticsearch-xpack` e `kibana-xpack` | Método suportado | Alternativa (seção "Alternativa — coleta com Metricbeat") |
| Coleta interna (legacy) | Depreciada; não deve ser usada | Não utilizada |
 
Referência: [Enable stack monitoring for Elasticsearch on a self-managed cluster](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/elasticsearch-monitoring-self-managed).
 
> **Cluster de monitoramento separado:** em produção, a documentação recomenda enviar os dados de monitoramento para um cluster separado, para que o histórico continue disponível mesmo quando o cluster monitorado estiver indisponível. No lab, para economizar recursos da VM, os dados ficam no próprio `cluster-lab`.
 
Neste lab, reaproveitamos o **Elastic Agent instalado no capítulo 7** (Laboratório 2), que já está cadastrado no Fleet e envia dados ao Elasticsearch com a CA do cluster. Basta adicionar duas integrações à política dele.
 
### Passo 1 — Verificar o Elastic Agent e os roles dos nodes
 
Como `root`, confirme que o Agent do capítulo 7 está em execução e saudável:
 
```bash
sudo -i
elastic-agent status
```
 
Se ele tiver sido pausado no Laboratório 3 do capítulo 7, inicie-o:
 
```bash
systemctl start elastic-agent
elastic-agent status
```
 
Em **Fleet → Agents**, o agente deve aparecer como **Healthy**.
 
No Console do Kibana, confira os roles dos nodes:
 
```http
GET /_cat/nodes?v&h=name,node.role,master
```
 
Por padrão, a interface de Stack Monitoring consulta os dados com Cross Cluster Search (`monitoring.ui.ccs.enabled: true`), e para isso o role `remote_cluster_client` (letra `r` na coluna `node.role`) precisa existir nos nodes. Se você restaurou os roles padrão no fim do laboratório Hot-Warm-Cold do capítulo 4, a letra `r` aparece em todos os nodes. Se algum node ainda estiver com `node.role` personalizado, restaure os roles padrão pelo procedimento do capítulo 4 antes de continuar.
 
O Stack Monitoring também usa ingest pipelines, então o cluster precisa de pelo menos um node com o role `ingest` (letra `i`).
 
### Passo 2 — Criar o usuário de coleta
 
A documentação orienta usar um usuário com o role nativo `remote_monitoring_collector` para coletar as métricas. No Console do Kibana, crie o usuário (defina uma senha e anote-a):
 
```http
POST /_security/user/monitoring_collector
{
  "password": "<defina-uma-senha>",
  "roles": ["remote_monitoring_collector"],
  "full_name": "Coleta de Stack Monitoring"
}
```
 
O mesmo usuário pode ser criado pela interface em **Stack Management → Users → Create user**, selecionando o role `remote_monitoring_collector`.
 
Confira:
 
```http
GET /_security/user/monitoring_collector
```
 
> No capítulo 7 usamos o usuário `elastic` para simplificar. Aqui seguimos a documentação: o Agent coleta as métricas com um usuário que tem apenas as permissões necessárias para isso.
 
### Passo 3 — Adicionar a integração Elasticsearch
 
Siga os passos da documentação [Collecting monitoring data with Elastic Agent](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/collecting-monitoring-data-with-elastic-agent), com os valores do ambiente do curso:
 
1. Localize **Integrations** pela busca global do Kibana.
2. Procure e selecione **Elasticsearch**.
3. Clique em **Add Elasticsearch**.
4. Se aparecer a tela **Ready to add your first integration?**, clique em **Add integration only (skip agent installation)**: o Agent já está instalado.
5. Configure:
    - **Integration name**: `elasticsearch-monitoring`.
    - **Logs**: mantenha a coleta ativada e ajuste os caminhos ao ambiente do curso, como orienta a documentação. Os caminhos padrão da integração são de uma instalação por pacote; no curso, cada node grava seus logs no diretório `logs` da própria instalação (`/opt/elastic/elastic-node1/logs/`, `/opt/elastic/elastic-node2/logs/` e `/opt/elastic/elastic-node3/logs/`). Use as versões estruturadas (`.json`) dos logs, conforme a tabela abaixo.
    - **Metrics (Stack Monitoring)**: em **Hosts**, informe os três nodes, todos em HTTPS:
      - `https://localhost:9200`
      - `https://localhost:9201`
      - `https://localhost:9202`
    - Expanda **Advanced options** e informe:
      - **Username**: `monitoring_collector`
      - **Password**: a senha definida no Passo 2
      - **Scope**: `node` (padrão)
      - Na configuração SSL, a CA do Elasticsearch gerada no capítulo 2:
 
```yaml
certificate_authorities: ["/opt/elastic/elastic-node1/config/certs/http_ca.crt"]
```
 
6. Em **Where to add this integration?**, selecione **Existing hosts** e a política do Agent do capítulo 7 (`fleet-server-policy`, criada pelo Quick Start).
7. Clique em **Save and continue** e confirme a implantação da nova revisão da política.
 
Antes de preencher os caminhos, confira os nomes dos arquivos de log em um dos nodes. Como `root`:
 
```bash
ls -l /opt/elastic/elastic-node1/logs/
```
 
Os arquivos levam o nome do cluster (`cluster-lab`) como prefixo. Em cada campo de log da integração, digite o caminho **exatamente como está na tabela, com os asteriscos**:
 
| Log na integração | Caminho no curso |
|---|---|
| Server | `/opt/elastic/elastic-node*/logs/*_server.json` |
| Deprecation | `/opt/elastic/elastic-node*/logs/*_deprecation.json` |
| Slowlog | `/opt/elastic/elastic-node*/logs/*_index_search_slowlog.json` e `/opt/elastic/elastic-node*/logs/*_index_indexing_slowlog.json` |
| GC | `/opt/elastic/elastic-node*/logs/gc.log*` |
| Audit | Desative: o audit log não está habilitado no curso |
 
O `*` é um curinga: a integração expande o padrão para todos os arquivos que combinam com ele. Em `elastic-node*`, ele cobre `elastic-node1`, `elastic-node2` e `elastic-node3` com um único caminho; em `*_server.json`, cobre o prefixo com o nome do cluster. Por exemplo, o caminho do log Server deve ser digitado assim:
 
```text
/opt/elastic/elastic-node*/logs/*_server.json
```
 
Se preferir, liste os caminhos dos três nodes separadamente, trocando `elastic-node*` por `elastic-node1`, `elastic-node2` e `elastic-node3`. Se o `ls` mostrar nomes diferentes, use os nomes da sua VM. Quando existem versões estruturada (`.json`) e em texto do mesmo log, a documentação orienta usar a estruturada. [Collecting log data with Filebeat](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/collecting-log-data-with-filebeat).
 
Sobre o **scope**:
 
| Scope | Significado segundo a documentação |
|---|---|
| `node` (padrão) | Cada host da lista é um node. A documentação orienta um Agent por node; no lab, os três nodes estão na mesma VM, então um único Agent alcança as três portas |
| `cluster` | Cada host é um endpoint único do cluster, como um balanceador. Indicado quando há nodes master dedicados |
 
> **Adaptado ao curso:** a documentação pede HTTPS quando o Elasticsearch usa comunicação criptografada e pede para ajustar os caminhos dos logs ao ambiente, mas não detalha os campos da integração. O caminho da CA é o mesmo arquivo usado no capítulo 7, e os caminhos dos logs seguem o diretório `logs` de cada node. O nome e a posição dos campos de SSL e de logs podem variar entre versões da integração.
 
### Passo 4 — Adicionar a integração Kibana
 
Siga os passos de [Collect monitoring data with Elastic Agent (Kibana)](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/kibana-monitoring-elastic-agent):
 
1. Em **Integrations**, procure e selecione **Kibana** e clique em **Add Kibana**.
2. Configure:
    - **Integration name**: `kibana-monitoring`.
    - **Logs**: mantenha a coleta ativada e ajuste o caminho do log do Kibana para `/opt/elastic/kibana/logs/kibana.log`, configurado com layout JSON no capítulo 2. Desative o log de audit, que não está habilitado no curso.
    - **Metrics (Stack Monitoring)**: em **Hosts**, informe `http://localhost:5601`. O Kibana do curso não usa TLS, por isso o endereço é HTTP.
    - Em **Advanced options**, informe o usuário `monitoring_collector` e a senha do Passo 2.
3. Em **Existing hosts**, selecione a mesma política do Passo 3 e clique em **Save and continue**.
 
### Passo 5 — Verificar a coleta
 
Como `root`, confira se o Agent aplicou a nova revisão da política:
 
```bash
elastic-agent status
```
 
Em **Fleet → Agents**, a coluna de revisão da política deve mostrar a revisão mais recente e o estado **Healthy**.
 
Com o Agent, os dados ficam em data streams com o padrão `metrics-{produto}.stack_monitoring.{dataset}-{namespace}`. No Console:
 
```http
GET /_data_stream/metrics-elasticsearch.stack_monitoring.*?filter_path=data_streams.name
 
GET /_data_stream/metrics-kibana.stack_monitoring.*?filter_path=data_streams.name
```
 
Confira também os data streams dos logs coletados pelas integrações:
 
```http
GET /_data_stream/logs-elasticsearch.*?filter_path=data_streams.name
 
GET /_data_stream/logs-kibana.*?filter_path=data_streams.name
```
 
No **Discover**, selecione o data view `logs-*` e pesquise `data_stream.dataset : "elasticsearch.server"` para ver os logs dos nodes. O campo de nome do node permite separar as mensagens de cada um.
 
Os nomes esperados seguem o exemplo da documentação, como `metrics-elasticsearch.stack_monitoring.shard-default`. [Configuring stack monitoring data streams created by Elastic Agent](https://www.elastic.co/docs/deploy-manage/monitor/monitoring-data/config-monitoring-data-streams-elastic-agent).
 
### Passo 6 — Visualizar no Stack Monitoring
 
1. Abra **Stack Monitoring** pela busca global do Kibana.
2. Ajuste o filtro de tempo para **Last 1 hour**. Quando os dados chegam, a página atualiza e exibe o resumo do cluster.
3. Clique em **Overview**, **Nodes** e **Indices** do Elasticsearch e em **Instances** do Kibana para ver CPU, memória, heap da JVM e throughput de indexação e busca.
 
Se a página pedir para configurar a coleta, aguarde um ou dois minutos e atualize. **Não habilite a coleta interna (legacy)**: ela é depreciada e duplicaria a coleta feita pelo Agent. [Access monitoring data in Kibana](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/kibana-monitoring-data).
 
**Exercício:** gere carga de indexação ou de busca no Console, por exemplo repetindo consultas de agregação nos índices dos capítulos anteriores, e observe a variação de throughput no node correspondente.
 
### Solução de problemas
 
| Sintoma | Verificação |
|---|---|
| Página do Stack Monitoring vazia | Data streams do Passo 5, filtro de tempo **Last 1 hour** e estado do Agent em Fleet |
| Integração com erro de certificado | Hosts em `https://` e caminho da CA no Passo 3 |
| Integração com erro `401` ou `403` | Usuário e senha do Passo 2 nas integrações e role `remote_monitoring_collector` |
| Métricas chegam, mas os logs não | Caminhos dos logs nos Passos 3 e 4 comparados com o `ls` dos diretórios de log |
| **Access Denied** ao abrir o Stack Monitoring | Role `remote_cluster_client` nos nodes (Passo 1) |
 
**Access Denied:** a mensagem informa que é preciso ter os privilégios dos roles `kibana_admin` e `monitoring_user`, mas costuma aparecer mesmo com o usuário `elastic` quando os nodes não têm o role `remote_cluster_client`, exigido pela consulta via Cross Cluster Search. A correção recomendada é restaurar os roles padrão dos nodes (Passo 1). Se não for possível, desative o CCS da interface de monitoramento no Kibana, já que o lab usa um único cluster.
 
Como `root`, faça um backup e edite o `kibana.yml`:
 
```bash
cp -n /opt/elastic/kibana/config/kibana.yml /opt/elastic/kibana/config/kibana.yml.aula08.bak
vi /opt/elastic/kibana/config/kibana.yml
```
 
Adicione ao final:
 
```yaml
monitoring.ui.ccs.enabled: false
```
 
Reinicie o Kibana pelo procedimento do capítulo 7 (seção 7.3.1, "Reiniciando o Kibana"). Como `root`:
 
```bash
pkill -f "kibana"
sleep 5
ps aux | grep -i [k]ibana
```
 
Inicie o Kibana com o usuário `elastic` e volte ao `root`:
 
```bash
su - elastic
cd /opt/elastic/kibana
nohup ./bin/kibana > /dev/null 2>&1 &
```
 
```bash
ps aux | grep -i [k]ibana
curl -I http://localhost:5601
exit
```
 
### Alternativa — coleta com Metricbeat
 
Esta alternativa segue as páginas [Collecting monitoring data with Metricbeat](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/collecting-monitoring-data-with-metricbeat) (Elasticsearch) e [Collect monitoring data with Metricbeat](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/kibana-monitoring-metricbeat) (Kibana). Ela reaproveita o Metricbeat do capítulo 7 (Laboratório 1), que já está instalado, com keystore e output configurados com a CA do Elasticsearch.
 
> **Use apenas um método de coleta.** Se você fez os Passos 3 e 4, remova as integrações `elasticsearch-monitoring` e `kibana-monitoring` da política em **Fleet → Agent policies** antes de seguir esta alternativa. Os Passos 1, 2 e 6 continuam válidos.
 
**A1 — Preparar os módulos.** Como `root`, desative o módulo `system`, que no capítulo 7 coletava métricas da VM. A documentação indica essa etapa como opcional, porque essas métricas não aparecem no Stack Monitoring; aqui ela também evita duplicar as métricas de sistema já coletadas pelo Agent:
 
```bash
metricbeat modules disable system
metricbeat modules enable elasticsearch-xpack
metricbeat modules enable kibana-xpack
metricbeat modules list
```
 
Guarde a senha do usuário `monitoring_collector` (Passo 2) no keystore do Metricbeat:
 
```bash
metricbeat keystore add MONITORING_PASSWORD
```
 
**A2 — Configurar o módulo do Elasticsearch.** Faça um backup e edite o arquivo:
 
```bash
cp -n /etc/metricbeat/modules.d/elasticsearch-xpack.yml /etc/metricbeat/modules.d/elasticsearch-xpack.yml.aula08.bak
vi /etc/metricbeat/modules.d/elasticsearch-xpack.yml
```
 
Substitua todo o conteúdo do arquivo por:
 
```yaml
- module: elasticsearch
  xpack.enabled: true
  period: 10s
  hosts: ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
  scope: node
  username: "monitoring_collector"
  password: "${MONITORING_PASSWORD}"
  ssl.certificate_authorities: ["/etc/metricbeat/certs/elasticsearch-ca.crt"]
  ssl.verification_mode: "full"
```
 
Os campos são os do exemplo da documentação, descomentados e adaptados ao curso: os três nodes em HTTPS, o usuário de coleta e a CA copiada para `/etc/metricbeat/certs/` no capítulo 7.
 
**A3 — Configurar o módulo do Kibana.** Primeiro, a documentação pede para desativar a coleta padrão de métricas feita pelo próprio Kibana. Como `root`, faça um backup e edite o `kibana.yml`:
 
```bash
cp -n /opt/elastic/kibana/config/kibana.yml /opt/elastic/kibana/config/kibana.yml.aula08.bak
vi /opt/elastic/kibana/config/kibana.yml
```
 
Adicione ao final:
 
```yaml
monitoring.kibana.collection.enabled: false
```
 
Reinicie o Kibana com os comandos da seção **Solução de problemas** acima (`pkill`, `su - elastic`, `nohup ./bin/kibana > /dev/null 2>&1 &` e `exit`).
 
A mesma página da documentação orienta definir `xpack.monitoring.collection.enabled` como `true` no cluster. No Console:
 
```http
GET /_cluster/settings
 
PUT /_cluster/settings
{
  "persistent": {
    "xpack.monitoring.collection.enabled": true
  }
}
```
 
Depois, edite o módulo do Kibana no Metricbeat. Como `root`:
 
```bash
cp -n /etc/metricbeat/modules.d/kibana-xpack.yml /etc/metricbeat/modules.d/kibana-xpack.yml.aula08.bak
vi /etc/metricbeat/modules.d/kibana-xpack.yml
```
 
Substitua todo o conteúdo do arquivo por:
 
```yaml
- module: kibana
  metricsets:
    - stats
  period: 10s
  hosts: ["localhost:5601"]
  username: "monitoring_collector"
  password: "${MONITORING_PASSWORD}"
  xpack.enabled: true
```
 
**A4 — Conferir o output.** O `/etc/metricbeat/metricbeat.yml` do capítulo 7 já envia os dados ao `cluster-lab` em HTTPS, com a CA do Elasticsearch. Não é preciso alterá-lo. Em produção, a documentação orienta enviar para um cluster de monitoramento, com um usuário que tenha o role `remote_monitoring_agent`.
 
**A5 — Testar e iniciar.** Como `root`:
 
```bash
metricbeat test config -e
metricbeat test output -e
metricbeat test modules elasticsearch
metricbeat test modules kibana
 
systemctl enable --now metricbeat
systemctl status metricbeat --no-pager
```
 
Em caso de falha:
 
```bash
journalctl -u metricbeat -n 80 --no-pager
```
 
**A6 — Verificar.** Com o Metricbeat, os dados ficam em data streams `.monitoring-{produto}-8-mb`. O `8` é a versão do template de monitoramento, não a versão do Elastic Stack. No Console:
 
```http
GET /_data_stream/.monitoring-es-8-mb?filter_path=data_streams.name
 
GET /_data_stream/.monitoring-kibana-8-mb?filter_path=data_streams.name
```
 
Referência: [Configuring stack monitoring data streams created by Metricbeat](https://www.elastic.co/docs/deploy-manage/monitor/monitoring-data/config-monitoring-data-streams-metricbeat). Em seguida, visualize os dados conforme o Passo 6.
 
**A7 — Limpeza ao final do lab.** Se não for manter a coleta, como `root`:
 
```bash
systemctl disable --now metricbeat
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
- Gravar um documento em um índice do Elasticsearch

Na licença Basic, estão disponíveis os conectores **Index** e **Server log**. E-mail, webhook, Slack, Teams e os demais conectores externos exigem licença Platinum ou Enterprise (ou o trial ativado na seção 8.6).
 
> O Watcher — sistema de alertas baseado em API JSON — também continua disponível no 9.x e exige licença Platinum ou Enterprise. Ele não faz parte dos laboratórios deste curso.