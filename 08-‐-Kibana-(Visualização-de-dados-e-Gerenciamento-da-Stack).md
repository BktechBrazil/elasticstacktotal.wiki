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
| **Management** | Stack Management, Data Management, Fleet, Dev Tools, Monitoring |

Desde a 9.2, o menu **Data Management** fica ao lado do Stack Management e reúne Fleet, Integrations, Index Management e Ingest Pipelines. Os caminhos por **Stack Management** usados neste módulo continuam funcionando, e a busca global do Kibana encontra qualquer uma dessas telas pelo nome.
 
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
5. Clique em **Install data** em cada conjunto que quiser instalar
 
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
 
**Salvar e compartilhar**: buscas podem ser salvas com um nome e reutilizadas em dashboards ou compartilhadas com outros usuários. No Kibana 9.x, a busca salva se chama **Discover session**.

**Dois modos de consulta**: o Discover trabalha no modo clássico, com data view e KQL, ou no modo ES|QL, em que a consulta é escrita como um comando. Este módulo usa o modo clássico. Na 9.4, o Discover lembra o último modo usado ao ser reaberto.
 
### Lab — explorando dados com o Discover
 
> **Pré-requisito**: os sample data do Kibana precisam estar instalados antes deste lab. Veja as instruções na seção 8.1.1 acima.
 
1. Acesse **Menu → Discover**
2. Selecione a Data View **Kibana Sample Data Logs** (`kibana_sample_data_logs`). Se o Discover abrir com uma consulta ES|QL, clique em **Switch to classic** no menu do topo para voltar ao modo clássico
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
8. Adicione as colunas `clientip`, `response` e `url` à tabela: passe o mouse sobre cada campo no painel esquerdo e clique no botão **+** (Add field as column)
9. Clique no ícone de expandir no início de uma linha (**View details**): um painel lateral abre com todos os campos do documento
10. Clique em **Save** e salve a Discover session com o nome `erros-404-kibana`
 
---
 
## 8.3 - Dashboards
 
Os Dashboards permitem reunir múltiplas visualizações em uma única tela, criando uma visão consolidada dos dados. É a funcionalidade mais usada no dia a dia para monitoramento e apresentação de resultados.
 
### Criando um dashboard
 
Acesse **Menu → Dashboards → Create dashboard**.

Desde a 9.2, os painéis são adicionados pelo menu **Add** no topo do dashboard: **Create visualization** abre o Lens, **New panel** lista os outros tipos (Markdown, mapas, controles) e **From library** traz visualizações já salvas.
 
Um dashboard é composto por **painéis** — cada painel contém uma visualização, uma tabela, um controle ou qualquer outro elemento. Os painéis podem ser redimensionados e reorganizados livremente.
 
### Tipos de painéis disponíveis
 
- **Lens**: editor visual de gráficos — a forma recomendada de criar visualizações no Kibana 9.x. Suporta barras, linhas, área, pizza, treemap, métrica, gauge, e outros tipos.
- **Mapa**: visualização geoespacial integrada ao Maps.
- **Markdown**: painel de texto livre com formatação — útil para adicionar títulos, instruções ou links no dashboard.
- **Discover session**: exibe o resultado de uma busca salva do Discover (nas versões antigas, *saved search*).
- **Controles**: filtros interativos (dropdowns, sliders de intervalo) que afetam todos os painéis do dashboard ao mesmo tempo.
 
### Filtros e controles de tempo
 
O seletor de tempo e os filtros aplicados no dashboard afetam todos os painéis simultaneamente. Isso permite que o usuário navegue nos dados de forma interativa sem precisar configurar cada painel individualmente.
 
### Compartilhamento
 
Dashboards podem ser:
- **Compartilhados via URL**: gera um link direto para o dashboard com os filtros e período de tempo atuais
- **Exportados como PDF ou PNG**: via **Share → Export**. Os relatórios PDF e PNG exigem licença Platinum ou Enterprise (ou o trial ativado na seção 8.6); a exportação CSV de Discover sessions está disponível na licença Basic
- **Incorporados em páginas externas**: via iframe com o link de embed gerado pelo Kibana
 
### Lab — criando um dashboard com dados de voos
 
> Usa o sample data **Kibana Sample Data Flights** (`kibana_sample_data_flights`).
 
1. Acesse **Menu → Dashboards → Create dashboard**
2. Clique em **Add → Create visualization** para abrir o Lens
3. No Lens, selecione a Data View **Kibana Sample Data Flights**
4. Arraste o campo `timestamp` para o eixo X e `FlightDelayMin` (Average) para o eixo Y
5. No seletor **Visualization type**, escolha **Line** — você verá o atraso médio de voos ao longo do tempo
6. Clique em **Save and return**
7. Adicione um segundo painel: **Add → Create visualization**
   - Crie um gráfico de barras com `Carrier` no eixo X e contagem de documentos no eixo Y
   - Ordene pelo maior número de voos
8. Adicione um terceiro painel: **Add → Create visualization**
   - Selecione o tipo **Metric**
   - Arraste `AvgTicketPrice` com agregação **Average** — exibe o preço médio dos tickets
9. Adicione um painel de texto: **Add → New panel → Markdown Text**, escreva `## Dashboard de Voos` e clique em **Apply**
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
- **Dados ao vivo**: cada elemento busca os dados no Elasticsearch, então os números se atualizam sozinhos
 
### Acesso
 
**Menu → Analytics → Canvas → Create workpad**
 
---
 
## 8.5 - Maps
 
O Maps é a ferramenta de visualização geoespacial do Kibana. Permite criar mapas interativos com qualquer dado que tenha localização, como as coordenadas dos aeroportos ou dos visitantes de um site.
 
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
2. Selecione **Clusters**
3. Selecione a Data View **Kibana Sample Data Flights**
4. No campo **Geospatial field**, selecione `DestLocation`
5. Clique em **Add and continue**
6. Em **Layer settings**, defina o nome como `Destinos`
7. Em **Scaling**, mantenha o tipo **Clusters** — isso agrupará destinos próximos em um único marcador com a contagem de voos
8. Clique em **Keep changes**
 
**Passo 3 — Adicionar a camada de origens como pontos:**
 
1. Clique em **Add layer**
2. Selecione **Documents**
3. Selecione a Data View **Kibana Sample Data Flights**
4. No campo **Geospatial field**, selecione `OriginLocation`
5. Clique em **Add and continue**
6. Em **Layer settings**, defina o nome como `Origens`
7. Em **Tooltip fields**, adicione os campos `Origin`, `Carrier` e `FlightNum` — esses campos aparecerão ao clicar em um ponto
8. Clique em **Keep changes**
 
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
7. Ajuste a opacidade para **80%** para melhor visualização
8. Clique em **Keep changes**
 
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
 
Usa os dados que já existem para fazer previsões ou achar exceções:
 
- **Classificação**: prever a categoria de um documento (ex: spam ou não spam)
- **Regressão**: prever um valor numérico (ex: preço estimado de um imóvel)
- **Detecção de outliers**: identificar documentos que fogem significativamente dos demais
 
> O Machine Learning não está na licença gratuita (Basic) das VMs do curso. Por isso o lab começa ativando a licença de avaliação (trial).
 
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
 
O campo `type` deve mostrar `trial`. Confira também se os nodes podem rodar Machine Learning: a coluna `node.role` deve ter a letra `l`:
 
```http
GET /_cat/nodes?v&h=name,node.role,master
```
 
---
 
### Lab — criando um job de Anomaly Detection com os web logs
 
Neste lab vamos criar um job de detecção de anomalias que monitora o volume de requisições por hora nos logs web, identificando períodos com comportamento fora do padrão.
 
**Passo 1 — Acessar o Machine Learning:**
 
1. Acesse **Menu → Analytics → Machine Learning** ou pesquise **Anomaly Detection Jobs** na busca global
2. Abra a página **Anomaly Detection Jobs**. Desde a 9.1, a lista de jobs também fica em **Stack Management → Anomaly Detection Jobs**
3. Clique em **Create anomaly detection job**
 
**Passo 2 — Selecionar os dados:**
 
1. Na tela **Select data view or saved Discover session**, selecione a Data View **Kibana Sample Data Logs**
2. O Kibana pode sugerir a configuração pronta dos web logs. Neste lab vamos montar o job à mão, então siga para a lista de wizards
 
**Passo 3 — Escolher o tipo de job:**
 
O Kibana oferece três tipos de wizard:
 
- **Single metric**: monitora uma única métrica. Mais simples e mais fácil de interpretar.
- **Multi metric**: monitora várias métricas ao mesmo tempo, com particionamento por um campo.
- **Population**: detecta comportamento anômalo de entidades individuais comparando com o grupo.
 
Selecione **Single metric** para este lab. Na tela seguinte, clique em **Use full data** para cobrir todo o período dos sample data e depois em **Next**.
 
**Passo 4 — Configurar o job:**
 
1. Em **Aggregation**, selecione `Count` — vamos monitorar o volume de documentos por janela de tempo
2. Em **Bucket span**, defina `1h` — o job vai analisar o volume de requisições a cada 1 hora
3. O preview do gráfico mostra o volume histórico — observe se há padrões visíveis (picos diários, quedas nos fins de semana)
4. Clique em **Next**
 
**Passo 5 — Nomear e criar o job:**
 
1. Defina o **Job ID** como `web-logs-volume-anomaly`
2. Em **Job description**, escreva: `Detecção de anomalias no volume de requisições por hora`
3. Confira se **Enable model plot** está marcado (no wizard Single metric ele já vem ligado) — isso permite visualizar o intervalo esperado no gráfico além dos pontos de anomalia
4. Clique em **Next** até a tela de resumo, deixe **Start immediately** ligado e clique em **Create job**
 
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
- Clique no botão de executar (▶) ao lado da query
 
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
4. Na seção **Kibana**, clique em **Assign to space**, escolha o space `Default`, selecione **Customize** e marque `Read` em **Discover** e **Dashboard**; confirme com **Assign to space**
5. Clique em **Create role**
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
 
Para o Stack Monitoring funcionar, alguém precisa coletar essas informações. Vamos usar o **Elastic Agent instalado no capítulo 7**, que é a forma recomendada pela Elastic: basta adicionar duas integrações a ele, uma para o Elasticsearch e outra para o Kibana. No final do capítulo há uma alternativa com o Metricbeat, opcional.
 
> Em produção, os dados de monitoramento costumam ir para um cluster separado, para continuarem disponíveis se o cluster principal cair. No lab, ficam no próprio `cluster-lab`.
 
### Passo 1 — Verificar o Elastic Agent e os roles dos nodes
 
Como `root`, confirme que o Agent do capítulo 7 está rodando:
 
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
 
Na coluna `node.role`, todos os nodes devem ter as letras `r` e `i`, que o Stack Monitoring usa. Se algum node não tiver, restaure os roles padrão pelo procedimento do capítulo 4 (laboratório Hot-Warm-Cold).
 
### Passo 2 — Criar o usuário de coleta
 
O Agent vai coletar os dados com um usuário próprio, que só tem permissão para isso. No Console do Kibana, crie o usuário (defina uma senha e anote-a):
 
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
 
> No capítulo 7 usamos o `elastic`, que pode tudo. Aqui usamos um usuário com o mínimo necessário, como se faz em produção.
 
### Passo 3 — Adicionar a integração Elasticsearch
 
A integração Elasticsearch coleta as métricas e os logs dos três nodes:
 
1. Localize **Integrations** pela busca global do Kibana.
2. Procure e selecione **Elasticsearch**.
3. Clique em **Add Elasticsearch**.
4. Se aparecer a tela **Ready to add your first integration?**, clique em **Add integration only (skip agent installation)**: o Agent já está instalado.
5. Configure:
    - **Integration name**: `elasticsearch-monitoring`.
    - **Logs**: mantenha a coleta ativada e troque os caminhos pelos do curso, conforme a tabela abaixo. Cada node grava os logs na pasta `logs` da própria instalação.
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
 
Os arquivos começam com o nome do cluster (`cluster-lab`). Em cada campo de log da integração, digite o caminho **exatamente como está na tabela, com os asteriscos**:
 
| Log na integração | Caminho no curso |
|---|---|
| Server | `/opt/elastic/elastic-node*/logs/*_server.json` |
| Deprecation | `/opt/elastic/elastic-node*/logs/*_deprecation.json` |
| Slowlog | `/opt/elastic/elastic-node*/logs/*_index_search_slowlog.json` e `/opt/elastic/elastic-node*/logs/*_index_indexing_slowlog.json` |
| GC | `/opt/elastic/elastic-node*/logs/gc.log*` |
| Audit | Desative: o audit log não está habilitado no curso |
 
O `*` vale por qualquer texto: `elastic-node*` cobre os três nodes de uma vez. Por exemplo, o caminho do log Server fica assim:
 
```text
/opt/elastic/elastic-node*/logs/*_server.json
```
 
Se o `ls` mostrar nomes diferentes, use os nomes da sua VM.
 
> O **Scope** `node` significa que cada endereço da lista é um node. Como os três nodes estão na mesma VM, um único Agent alcança as três portas.
 
### Passo 4 — Adicionar a integração Kibana
 
A integração Kibana faz o mesmo para o Kibana:
 
1. Em **Integrations**, procure e selecione **Kibana** e clique em **Add Kibana**.
2. Configure:
    - **Integration name**: `kibana-monitoring`.
    - **Logs**: mantenha a coleta ativada e use o caminho `/opt/elastic/kibana/logs/kibana.log`. Desative o log de audit, que não está ligado no curso.
    - **Metrics (Stack Monitoring)**: em **Hosts**, informe `http://localhost:5601`. O Kibana do curso não usa TLS, por isso o endereço é HTTP.
    - Em **Advanced options**, informe o usuário `monitoring_collector` e a senha do Passo 2.
3. Em **Existing hosts**, selecione a mesma política do Passo 3 e clique em **Save and continue**.
 
### Passo 5 — Verificar a coleta
 
Como `root`, confira se o Agent aplicou a nova revisão da política:
 
```bash
elastic-agent status
```
 
Em **Fleet → Agents**, a coluna de revisão da política deve mostrar a revisão mais recente e o estado **Healthy**.
 
Confira no Console se os dados de monitoramento começaram a chegar. Cada comando deve listar alguns nomes:
 
```http
GET /_data_stream/metrics-elasticsearch.stack_monitoring.*?filter_path=data_streams.name
 
GET /_data_stream/metrics-kibana.stack_monitoring.*?filter_path=data_streams.name
```
 
E os logs:
 
```http
GET /_data_stream/logs-elasticsearch.*?filter_path=data_streams.name
 
GET /_data_stream/logs-kibana.*?filter_path=data_streams.name
```
 
No **Discover**, selecione o data view `logs-*` e pesquise `data_stream.dataset : "elasticsearch.server"` para ver os logs dos nodes.
 
### Passo 6 — Visualizar no Stack Monitoring
 
1. Abra **Stack Monitoring** pela busca global do Kibana.
2. Ajuste o filtro de tempo para **Last 1 hour**. Quando os dados chegam, a página atualiza e exibe o resumo do cluster.
3. Clique em **Overview**, **Nodes** e **Indices** do Elasticsearch e em **Instances** do Kibana para ver CPU, memória e quantas buscas e gravações o cluster está fazendo.
 
Se a página pedir para configurar a coleta, aguarde um ou dois minutos e atualize. Se ela oferecer a coleta interna (legacy), **não aceite**: é um método antigo e duplicaria os dados do Agent.
 
**Exercício:** repita algumas buscas no Console e veja o número de buscas subir no Stack Monitoring.
 
### Solução de problemas
 
| Sintoma | Verificação |
|---|---|
| Página do Stack Monitoring vazia | Comandos do Passo 5, filtro de tempo **Last 1 hour** e Agent **Healthy** no Fleet |
| Erro de certificado | Endereços com `https://` e caminho da CA no Passo 3 |
| Erro `401` ou `403` | Usuário e senha do Passo 2 digitados nas integrações |
| Métricas chegam, mas os logs não | Caminhos dos logs comparados com o resultado do `ls` |
| **Access Denied** ao abrir o Stack Monitoring | Letra `r` nos nodes (Passo 1) ou a correção abaixo |
 
**Access Denied:** a mensagem fala de permissões, mas aparece até com o usuário `elastic` quando os nodes não têm a letra `r`. A melhor correção é restaurar os roles padrão (Passo 1). Se não der, desligue no Kibana a opção que exige essa letra; ela só serve para monitorar vários clusters, e o lab tem um só.
 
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
 
Opcional, para quem quiser comparar com o Agent. Usa o Metricbeat já instalado no capítulo 7 (Laboratório 1).
 
> **Use apenas um método de coleta.** Se você fez os Passos 3 e 4, remova as integrações `elasticsearch-monitoring` e `kibana-monitoring` da política em **Fleet → Agent policies** antes de seguir esta alternativa. Os Passos 1, 2 e 6 continuam válidos.
 
**A1 — Preparar os módulos.** Como `root`, desligue o módulo `system` (o Agent já coleta essas métricas) e ligue os módulos de monitoramento:
 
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
 
São os três nodes, o usuário de coleta e a CA copiada no capítulo 7.
 
**A3 — Configurar o módulo do Kibana.** Primeiro, desligue a coleta que o próprio Kibana faz, para o Metricbeat assumir. Como `root`, faça um backup e edite o `kibana.yml`:
 
```bash
cp -n /opt/elastic/kibana/config/kibana.yml /opt/elastic/kibana/config/kibana.yml.aula08.bak
vi /opt/elastic/kibana/config/kibana.yml
```
 
Adicione ao final:
 
```yaml
monitoring.kibana.collection.enabled: false
```
 
Reinicie o Kibana com os comandos da seção **Solução de problemas** acima (`pkill`, `su - elastic`, `nohup ./bin/kibana > /dev/null 2>&1 &` e `exit`).
 
Depois, ligue a coleta de monitoramento no cluster. No Console:
 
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
 
**A4 — Conferir o output.** O `metricbeat.yml` do capítulo 7 já envia os dados ao `cluster-lab`. Não é preciso alterá-lo.
 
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
 
**A6 — Verificar.** Confira no Console se os dados do Metricbeat chegaram:
 
```http
GET /_data_stream/.monitoring-es-8-mb?filter_path=data_streams.name
 
GET /_data_stream/.monitoring-kibana-8-mb?filter_path=data_streams.name
```
 
Em seguida, veja os dados como no Passo 6.
 
**A7 — Limpeza ao final do lab.** Se não for manter a coleta, como `root`:
 
```bash
systemctl disable --now metricbeat
```
 
---
 
## 8.10 - Alertas e Regras
 
O Kibana possui um sistema nativo de alertas baseado em **Rules** — condições que são verificadas periodicamente e disparam **Actions** quando a condição é atendida.
 
**Caminho**: Menu → Stack Management → Alerts and Insights → Rules → Create rule
 
### Tipos de regras disponíveis
 
- **Index threshold**: alerta quando um valor ultrapassa um limite — ex: CPU média acima de 80% por 5 minutos
- **Anomaly detection**: alerta baseado em jobs de Machine Learning
- **Elasticsearch query**: alerta quando uma query retorna um número de documentos acima ou abaixo de um limite
- **Log threshold**: alerta sobre volume de logs que correspondem a um padrão
- **Synthetics monitor status**: alerta quando um serviço fica indisponível
 
### Actions
 
Quando uma rule dispara, ela pode executar actions:
 
- Enviar e-mail
- Enviar mensagem no Slack ou Teams
- Criar um webhook HTTP
- Abrir um case no Elastic Security
- Gravar um documento em um índice do Elasticsearch

Na licença Basic, estão disponíveis os conectores **Index** e **Server log**. E-mail, webhook, Slack, Teams e os demais conectores externos exigem licença Platinum ou Enterprise (ou o trial ativado na seção 8.6).
 
> Existe também o Watcher, um sistema de alertas mais antigo, configurado por JSON. Ele exige licença paga e não faz parte do curso.