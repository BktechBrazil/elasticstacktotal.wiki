## 7.1 - Fundamentos da ingestão de dados no Elasticsearch
 
Ingestão de dados é o processo de coletar informações de diversas fontes, transformá-las se necessário, e indexá-las no Elasticsearch. O Elastic Stack oferece quatro abordagens principais para isso, cada uma com características e casos de uso distintos.
 
### Ingest Pipelines
 
<img src="https://cdn.vidyard.com/thumbnails/owVvu8_KQD1sOy2Z-D2KLw/b3192101fc5b4e186425f3.jpg" alt="drawing" width="800"/>
 
O Ingest Pipeline é um recurso nativo do Elasticsearch que permite processar documentos **dentro do próprio cluster**, antes de indexá-los. É executado no momento da indexação, diretamente no node ingest, sem necessidade de ferramentas externas.
 
- **Quando usar**: transformações leves e pontuais — extrair campos, converter formatos de data, remover campos desnecessários, enriquecer com GeoIP.
- **Quando não usar**: processamento complexo, múltiplas fontes de dados, roteamento condicional para destinos diferentes.
 
### Beats
 
<img src="https://www.elastic.co/guide/en/beats/libbeat/current/images/beats-platform.png" alt="drawing" width="600"/>
 
Beats são agentes leves instalados diretamente nos servidores para coletar dados e enviá-los ao Elasticsearch ou ao Logstash. Cada Beat é especializado em um tipo de dado.
 
- **Quando usar**: coleta simples e direta de logs, métricas ou eventos — sem necessidade de transformações complexas.
- **Quando não usar**: quando o dado precisa de enriquecimento pesado ou roteamento para múltiplos destinos.
 
### Elastic Agent
 
<img src="https://miro.medium.com/v2/resize:fit:2000/1*jlpgBjXK8Yr3pu44J6u2eQ.png" alt="drawing" width="600"/>
 
O Elastic Agent é a evolução dos Beats — um único agente que substitui múltiplos Beats e é gerenciado centralmente pelo Fleet no Kibana. É a abordagem recomendada em novas implementações com Elasticsearch 9.x.
 
- **Quando usar**: novas implementações, ambientes onde gestão centralizada é importante, integrações com observabilidade e segurança.
- **Quando não usar**: ambientes muito restritos onde um agente leve e minimal é mandatório.
 
### Logstash
 
<img src="https://www.elastic.co/guide/en/logstash/current/static/images/basic_logstash_pipeline.png" alt="drawing" width="600"/>
 
Logstash é uma ferramenta de processamento de dados com três estágios — input, filter e output. É a opção mais poderosa para transformações complexas e integração com fontes de dados heterogêneas.
 
- **Quando usar**: parsing complexo de logs, ingestão de bancos de dados via JDBC, múltiplos destinos de output, lógica condicional avançada.
- **Quando não usar**: quando a simplicidade importa e o dado não precisa de transformação — use Beats ou Elastic Agent.
 
### Comparativo entre as ferramentas
 
| | Ingest Pipeline | Beats | Elastic Agent | Logstash |
|---|---|---|---|---|
| **Onde roda** | Dentro do ES | No servidor fonte | No servidor fonte | Servidor dedicado |
| **Peso** | Nenhum (usa o ES) | Muito leve | Leve | Pesado |
| **Transformação** | Básica | Mínima | Básica | Avançada |
| **Gestão centralizada** | Via Kibana | Manual | Fleet (Kibana) | Kibana (opcional) |
| **Recomendado para** | Enriquecimentos simples | Coleta legada | Novas implementações | Integrações complexas |
 
**Possíveis arquiteturas:**
 
<img src="https://www.elastic.co/guide/en/logstash/current/static/images/deploy1.png" alt="drawing" width="600"/>
 
<img src="https://www.golinuxcloud.com/wp-content/uploads/2020/01/ELK_Stack_component.jpg" alt="drawing" width="600"/>
 
---
 
## 7.2 - Beats: visão geral e evolução para o Elastic Agent
 
Os Beats são agentes leves instalados diretamente nos servidores para coletar dados e enviá-los ao Elasticsearch ou ao Logstash. Cada Beat é especializado em um tipo de dado:
 
| Beat | Para que serve |
|------|----------------|
| **Filebeat** | Coleta logs de arquivos e serviços |
| **Metricbeat** | Coleta métricas de sistema (CPU, memória, disco) e serviços como Nginx e MySQL |
| **Packetbeat** | Monitora o tráfego de rede |
| **Auditbeat** | Coleta eventos de auditoria do sistema operacional |
| **Winlogbeat** | Coleta logs de eventos do Windows (Event Log) |
| **Heartbeat** | Verifica se serviços estão disponíveis (monitoramento de uptime) |
 
Cada Beat tem seu próprio arquivo de configuração YAML, seus próprios módulos e precisa ser instalado, configurado e gerenciado individualmente em cada servidor.
 
### Por que o Elastic Agent substitui os Beats
 
O **Elastic Agent** foi criado para resolver os problemas operacionais dos Beats individuais:
 
- **Uma instalação, múltiplos propósitos**: em vez de instalar Filebeat, Metricbeat e Auditbeat separadamente em cada servidor, o Elastic Agent substitui todos com uma única instalação
- **Gestão centralizada via Fleet**: todas as configurações, políticas e atualizações são feitas no Kibana e propagadas automaticamente para todos os agents — sem precisar acessar cada servidor individualmente
- **Integrations**: o Elastic Agent usa o sistema de Integrations do Kibana, que oferece centenas de integrações prontas (Nginx, MySQL, Windows, AWS, Azure, etc.) com configuração via interface gráfica
- **Atualizações remotas**: é possível atualizar todos os agents de um ambiente inteiro diretamente pelo Kibana
 
> **Em novas implementações com Elasticsearch 9.x, use sempre o Elastic Agent.** Os Beats individuais continuam disponíveis e suportados, mas o foco de desenvolvimento e de novas funcionalidades da Elastic está no Elastic Agent. Na prática, o Filebeat e o Metricbeat que você veria sendo configurados manualmente no passado são hoje substituídos pelas integrações do Elastic Agent gerenciadas pelo Fleet.
 
O laboratório prático desta seção cobre a instalação e configuração do Elastic Agent com Fleet Server — a abordagem atual e recomendada.
 
---
 
## 7.3 - Laboratório 1: instalando e configurando o Elastic Agent e Fleet Server
 
Neste laboratório vamos configurar o Fleet Server e instalar o Elastic Agent para gerenciamento centralizado de coleta de dados via Kibana.
 
### Pré-requisito: configurando as encryption keys do Kibana
 
O Fleet Server exige que três chaves de criptografia estejam configuradas no `kibana.yml` antes de ser ativado. Sem elas, o Kibana não consegue criptografar os tokens e políticas do Fleet e bloqueia a configuração com um erro.
 
**Passo 1 — Gerar as chaves:**
 
```bash
cd /opt/elastic/kibana
./bin/kibana-encryption-keys generate
```
 
A saída será semelhante a:
 
```
xpack.security.encryptionKey: "a1b2c3d4e5f6..."
xpack.encryptedSavedObjects.encryptionKey: "z9y8x7w6v5..."
xpack.reporting.encryptionKey: "m1n2o3p4q5..."
```
 
**Passo 2 — Adicionar as chaves ao kibana.yml:**
 
```bash
vi /opt/elastic/kibana/config/kibana.yml
```
 
Cole as três linhas geradas no final do arquivo. O resultado deve ficar assim:
 
```yaml
server.host: "0.0.0.0"
 
logging.root.level: info
logging.appenders.default:
  type: file
  fileName: logs/kibana.log
  layout:
    type: json
 
xpack.security.encryptionKey: "cole-aqui-a-chave-gerada"
xpack.encryptedSavedObjects.encryptionKey: "cole-aqui-a-chave-gerada"
xpack.reporting.encryptionKey: "cole-aqui-a-chave-gerada"
```
 
> **Importante**: use os valores gerados pelo comando `kibana-encryption-keys generate` — nunca use as strings de exemplo acima em produção. Cada ambiente deve ter suas próprias chaves únicas.
 
**Passo 3 — Reiniciar o Kibana:**
 
```bash
pkill -f "node/bin/node.*kibana"
 
cd /opt/elastic/kibana
./bin/kibana &
```
 
Aguarde o Kibana subir completamente antes de prosseguir. Acompanhe o log:
 
```bash
tail -f /opt/elastic/kibana/logs/kibana.log
```
 
Quando aparecer a mensagem `Kibana is now available`, prossiga para a configuração do Fleet.
 
---
 
### Configurando o Fleet Server
 
1. No Kibana, acesse **Menu → Stack Management → Fleet**
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/1.png" alt="drawing" width="200"/>
 
2. Clique em **Add Fleet Server**
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/2.png" alt="drawing" width="600"/>
 
3. Preencha o endereço IP da máquina no campo de URL — use `https://` e um endereço acessível pelos agentes
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/3.png" alt="drawing" width="600"/>
 
4. O Fleet irá gerar automaticamente uma policy e um token de enrollment para o Fleet Server
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/4.png" alt="drawing" width="600"/>
 
### Instalando o Elastic Agent como Fleet Server
 
O Kibana apresenta o comando completo de instalação com o token já embutido. Execute como root:
 
```bash
su - root
```
 
Cole e execute o comando exibido pelo Kibana, que terá o formato:
 
```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.4.0-linux-x86_64.tar.gz
tar xzvf elastic-agent-9.4.0-linux-x86_64.tar.gz
cd elastic-agent-9.4.0-linux-x86_64
sudo ./elastic-agent install \
  --fleet-server-es=https://<IP>:9200 \
  --fleet-server-service-token=<TOKEN_GERADO_PELO_KIBANA> \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-es-ca-trusted-fingerprint=<FINGERPRINT> \
  --fleet-server-port=8220
```
 
Durante a instalação, confirme que o Elastic Agent deve ser instalado como serviço do sistema quando solicitado.
 
Após a instalação, o Kibana confirmará que o Fleet Server está ativo:
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/6.png" alt="drawing" width="600"/>
 
Em **Fleet → Agents**, o agente aparecerá com a policy `Fleet Server` aplicada:
 
<img src="https://github.com/tornis/elasticstacktotal/blob/images/7.png" alt="drawing" width="800"/>
 
> **Nota**: o comando exato com o token e o fingerprint corretos é gerado pelo Kibana no momento da configuração. Não use valores de exemplo em produção.
 
---
 
## 7.4 - Laboratório 2: Logstash — indexando banco de dados com JDBC
 
Neste laboratório vamos instalar o Logstash, configurar um pipeline que lê dados de um banco SQLite via JDBC e os indexa no Elasticsearch de forma incremental.
 
### Preparação do ambiente
 
**Instalar o SQLite:**
 
```bash
sudo apt-get update
sudo apt-get install sqlite3
```
 
**Criar a pasta de datasets:**
 
```bash
sudo -u elastic mkdir -p /opt/elastic/datasets
```
 
**Baixar o banco de dados de exemplo (Chinook):**
 
```bash
sudo -u elastic wget -P /opt/elastic/datasets \
  https://raw.githubusercontent.com/tornis/esstackenterprise/master/datasets/chinook.db
```
 
**Baixar o driver JDBC do SQLite:**
 
```bash
sudo -u elastic wget -P /opt/elastic/datasets \
  https://github.com/tornis/esstackenterprise/raw/master/datasets/sqlite-jdbc-3.7.2.jar
```
 
**Baixar e extrair o Logstash 9.4.0:**
 
```bash
sudo -u elastic wget -P /opt/elastic \
  https://artifacts.elastic.co/downloads/logstash/logstash-9.4.0-linux-x86_64.tar.gz
cd /opt/elastic
sudo -u elastic tar -xzf logstash-9.4.0-linux-x86_64.tar.gz
mv logstash-9.4.0 logstash
cd logstash
```
 
### Configurando o Keystore do Logstash
 
Assim como nos Beats, o Logstash tem seu próprio Keystore para armazenar senhas com segurança:
 
```bash
sudo -u elastic /opt/elastic/logstash/bin/logstash-keystore create
sudo -u elastic /opt/elastic/logstash/bin/logstash-keystore add ES_PASSWORD
```
 
No prompt, insira a senha do usuário `elastic`.
 
### Criando o pipeline de ingestão JDBC
 
```bash
sudo -u elastic vi /opt/elastic/logstash/config/database.conf
```
 
```conf
input {
  jdbc {
    jdbc_driver_library => "/opt/elastic/datasets/sqlite-jdbc-3.7.2.jar"
    jdbc_driver_class   => "org.sqlite.JDBC"
    jdbc_connection_string => "jdbc:sqlite:/opt/elastic/datasets/chinook.db"
    jdbc_user           => ""
    schedule            => "* * * * *"
    tracking_column     => "invoicedate"
    tracking_column_type => "timestamp"
    use_column_value    => true
    statement => "SELECT * FROM Customer c
                  JOIN Invoice i ON i.CustomerId = c.CustomerId
                  WHERE i.InvoiceDate > :sql_last_value
                  ORDER BY i.InvoiceDate ASC
                  LIMIT 5"
  }
}
 
filter {
  date {
    match => ["invoicedate", "yyyy-MM-dd HH:mm:ss"]
  }
}
 
output {
  elasticsearch {
    hosts             => ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
    ssl_enabled       => true
    ssl_verification_mode => "none"
    index             => "chinook-%{+YYYY.MM.dd}"
    user              => "elastic"
    password          => "${ES_PASSWORD}"
  }
}
```
 
**Explicação dos principais parâmetros:**
 
- `jdbc_driver_library`: caminho para o driver JDBC do banco de dados
- `jdbc_driver_class`: classe Java do driver
- `jdbc_connection_string`: string de conexão com o banco — para SQLite, aponta para o arquivo `.db`
- `jdbc_user`: usuário do banco (vazio para SQLite, que não usa autenticação)
- `schedule`: define a frequência de execução no formato cron — `* * * * *` executa a cada minuto
- `tracking_column` + `use_column_value`: controla a ingestão incremental — o Logstash guarda o último valor lido da coluna de rastreamento e na próxima execução busca apenas registros novos
- `${ES_PASSWORD}`: referência ao Keystore — a senha não fica exposta no arquivo de configuração
 
### Registrando o pipeline no pipelines.yml
 
```bash
sudo -u elastic vi /opt/elastic/logstash/config/pipelines.yml
```
 
```yaml
- pipeline.id: chinook_pipeline
  path.config: "/opt/elastic/logstash/config/database.conf"
```
 
### Iniciando o Logstash
 
```bash
sudo -u elastic /opt/elastic/logstash/bin/logstash
```
 
Acompanhe os logs e verifique se os dados estão chegando no Elasticsearch:
 
```json
GET /_cat/indices/chinook-*?v&s=index
```
 
---
 
## 7.5 - Laboratório 3: Logstash — indexando arquivo CSV com pipeline centralizado
 
Neste laboratório vamos usar o **Centralized Pipeline Management** do Logstash — um recurso que permite criar e gerenciar pipelines diretamente pelo Kibana, sem precisar reiniciar o Logstash para aplicar mudanças.
 
### Preparação do dataset
 
O dataset de qualidade do ar será gerado diretamente no servidor com um script Python. Isso garante que o arquivo tem exatamente a estrutura esperada pelo pipeline e pelo mapping do índice.
 
**Criando o script gerador:**
 
```bash
sudo -u elastic vi /opt/elastic/datasets/gerar_air_quality.py
```
 
Cole o seguinte conteúdo:
 
```python
import csv
import random
from datetime import datetime, timedelta
 
stations = [
    ("ST001", "PM10",  "Particulate Matter 10", "µg/m³", "CETESB"),
    ("ST001", "PM2.5", "Particulate Matter 2.5", "µg/m³", "CETESB"),
    ("ST002", "NO2",   "Nitrogen Dioxide",       "µg/m³", "CETESB"),
    ("ST002", "O3",    "Ozone",                  "µg/m³", "CETESB"),
    ("ST003", "CO",    "Carbon Monoxide",         "mg/m³", "INMET"),
    ("ST003", "SO2",   "Sulfur Dioxide",          "µg/m³", "INMET"),
    ("ST004", "PM10",  "Particulate Matter 10",   "µg/m³", "INMET"),
    ("ST004", "NO2",   "Nitrogen Dioxide",        "µg/m³", "INMET"),
]
 
start_date = datetime(2024, 1, 1, 0, 0, 0)
rows = []
 
for day in range(90):
    for hour in range(0, 24, 3):
        dt = start_date + timedelta(days=day, hours=hour)
        for station_id, code, name, dimension, source in stations:
            value = round(random.uniform(5.0, 150.0), 2)
            rows.append([
                station_id,
                code,
                name,
                dimension,
                value,
                dt.strftime("%Y-%m-%d %H:%M:%S"),
                source
            ])
 
output_path = "/opt/elastic/datasets/air_quality.csv"
with open(output_path, "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["id_station", "indicator_code", "indicator_name",
                     "indicator_dimension", "value", "datetime", "source"])
    writer.writerows(rows)
 
print(f"Arquivo gerado: {output_path}")
print(f"Total de registros: {len(rows)}")
```
 
**Executando o script:**
 
```bash
python3 /opt/elastic/datasets/gerar_air_quality.py
```
 
A saída confirmará a geração do arquivo:
 
```
Arquivo gerado: /opt/elastic/datasets/air_quality.csv
Total de registros: 5760
```
 
**Verificando as primeiras linhas do arquivo:**
 
```bash
head -5 /opt/elastic/datasets/air_quality.csv
```
 
### Criando o mapping do índice
 
No Kibana Dev Tools:
 
```json
PUT /air_quality
{
  "mappings": {
    "properties": {
      "id_station":          { "type": "keyword" },
      "indicator_code":      { "type": "keyword" },
      "indicator_name": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "indicator_dimension": { "type": "keyword" },
      "value":               { "type": "float" },
      "datetime":            { "type": "date" },
      "source":              { "type": "keyword" }
    }
  }
}
```
 
### Configurando o Centralized Pipeline Management
 
O Centralized Pipeline Management permite que o Kibana seja o orquestrador dos pipelines do Logstash. Com isso, é possível criar, editar e deletar pipelines sem reiniciar o serviço.
 
Edite o arquivo `config/logstash.yml`:
 
```bash
sudo -u elastic vi /opt/elastic/logstash/config/logstash.yml
```
 
Adicione as seguintes configurações:
 
```yaml
xpack.management.enabled: true
xpack.management.pipeline.id: ["*"]
xpack.management.elasticsearch.username: "elastic"
xpack.management.elasticsearch.password: "${ES_PASSWORD}"
xpack.management.elasticsearch.hosts:
  - "https://localhost:9200"
  - "https://localhost:9201"
  - "https://localhost:9202"
xpack.management.elasticsearch.ssl.verification_mode: "none"
```
 
> O `pipeline.id: ["*"]` instrui o Logstash a aceitar qualquer pipeline criado via Kibana — sem necessidade de listar os IDs antecipadamente.
 
### Iniciando o Logstash
 
```bash
sudo -u elastic /opt/elastic/logstash/bin/logstash
```
 
Com o Centralized Pipeline Management ativo e sem nenhum pipeline criado no Kibana ainda, o Logstash exibirá mensagens nos logs indicando que não encontrou pipelines configurados — isso é esperado:
 
![image](https://github.com/BktechBrazil/elasticstacktotal/assets/101340293/557d5044-02ab-4a21-9147-f163ed725fa0)
 
### Criando o pipeline no Kibana
 
Acesse **Menu → Stack Management → Logstash Pipelines** e clique em **Create pipeline**:
 
![image](https://github.com/BktechBrazil/elasticstacktotal/assets/101340293/dab53fee-49c8-445d-b4da-4bd53f0df63a)
 
- **Pipeline ID**: `air_quality_pipeline`
- **Pipeline**: cole o conteúdo abaixo
 
```conf
input {
  file {
    path           => "/opt/elastic/datasets/air_quality.csv"
    start_position => "beginning"
    sincedb_path   => "/dev/null"
  }
}
 
filter {
  csv {
    separator   => ","
    skip_header => "true"
    columns     => [
      "id_station", "indicator_code", "indicator_name", "indicator_dimension",
      "value", "datetime", "source"
    ]
  }
 
  mutate {
    convert      => { "value" => "float" }
    remove_field => ["log", "host", "event", "message", "@version"]
  }
 
  date {
    match  => ["datetime", "YYYY-MM-DD HH:mm:ss"]
    target => "datetime"
  }
}
 
output {
  elasticsearch {
    hosts                 => ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
    ssl_enabled           => true
    ssl_verification_mode => "none"
    index                 => "air_quality"
    user                  => "elastic"
    password              => "${ES_PASSWORD}"
  }
}
```
 
Clique em **Create and deploy**:
 
![image](https://github.com/BktechBrazil/elasticstacktotal/assets/101340293/07db17e0-6b3c-456d-ba3f-d3298c49e4cb)
 
O Logstash detectará o novo pipeline automaticamente e iniciará a ingestão do CSV.
 
**Explicação dos filtros:**
 
- `csv`: interpreta cada linha do arquivo como um registro CSV, mapeando as colunas para os campos definidos
- `mutate/convert`: converte o campo `value` para float, garantindo que seja indexado com o tipo correto
- `mutate/remove_field`: remove campos internos do Logstash que não têm utilidade no índice final
- `date`: converte o campo `datetime` do formato textual para o tipo date do Elasticsearch, definindo-o como o `@timestamp` do documento
 
Verifique a ingestão:
 
```json
GET /_cat/indices/air_quality?v
GET /air_quality/_count
```
 
---
 
## 7.6 - Ingest Pipelines
 
Os Ingest Pipelines são processadores de dados que rodam dentro do próprio Elasticsearch, executados no momento da indexação de cada documento. Diferentemente do Logstash e dos Beats, os pipelines não buscam dados ativamente — eles recebem os documentos no momento em que são enviados ao cluster e os transformam antes de indexá-los.
 
### Principais processors
 
| Processor | O que faz |
|-----------|-----------|
| `set` | Adiciona ou substitui o valor de um campo |
| `remove` | Remove um campo do documento |
| `rename` | Renomeia um campo |
| `dissect` | Extrai campos de uma string usando um padrão com delimitadores simples |
| `grok` | Extrai campos de uma string usando expressões regulares nomeadas |
| `date` | Converte um campo de texto para o formato de data do Elasticsearch |
| `convert` | Converte o tipo de um campo (ex: string para integer) |
| `lowercase` / `uppercase` | Converte o valor de um campo para minúsculas ou maiúsculas |
| `trim` | Remove espaços em branco do início e fim de um campo |
| `gsub` | Substitui caracteres em um campo usando expressão regular |
| `html_strip` | Remove tags HTML de um campo de texto |
| `geoip` | Enriquece um campo de IP com informações de geolocalização |
| `script` | Executa código Painless para transformações customizadas |
| `foreach` | Itera sobre elementos de um array e aplica um processor em cada um |
| `drop` | Descarta o documento completamente — ele não será indexado |
 
### Criando e gerenciando pipelines
 
**Via Kibana**: Menu → Stack Management → Ingest Pipelines → Create Pipeline
 
![image](https://github.com/tornis/elasticstacktotal/assets/92164533/fdf63d6a-febd-4d3f-9c7c-490f4556c2f1)
 
**Via API**:
 
```json
PUT /_ingest/pipeline/nome_do_pipeline
{
  "description": "Descrição do pipeline",
  "processors": [
    { "set":    { "field": "campo", "value": "valor" } },
    { "remove": { "field": "campo_desnecessario", "ignore_missing": true } }
  ]
}
```
 
Os processors são executados **sequencialmente**, na ordem em que são definidos.
 
### Testando um pipeline antes de usar
 
```json
POST /_ingest/pipeline/nome_do_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "campo": "valor de teste",
        "outro_campo": "outro valor",
        "campo_desnecessario": "este campo será removido"
      }
    }
  ]
}
```
 
---
 
## 7.7 - Laboratório 4: criando um Ingest Pipeline
 
Neste laboratório vamos criar um pipeline que combina três processors diferentes: `set` para definir um valor fixo, `dissect` para extrair campos de uma string e `html_strip` para limpar tags HTML.
 
### Criando o pipeline
 
```json
PUT /_ingest/pipeline/meu_pipeline
{
  "description": "Pipeline de demonstração com set, dissect e html_strip",
  "processors": [
    {
      "set": {
        "field": "idade",
        "value": "40"
      }
    },
    {
      "dissect": {
        "field": "classificacao",
        "pattern": "%{fornecedor_status} %{fornecedor_negativado} %{fornecedor_ativo_receita}"
      }
    },
    {
      "html_strip": {
        "field": "descricao_fornecedor"
      }
    }
  ]
}
```
 
**Explicação:**
 
- `set`: define o campo `idade` com o valor fixo `"40"` em todos os documentos processados
- `dissect`: divide o campo `classificacao` em três novos campos separados por espaço — `fornecedor_status`, `fornecedor_negativado` e `fornecedor_ativo_receita`
- `html_strip`: remove as tags HTML do campo `descricao_fornecedor`, deixando apenas o texto puro
 
### Testando o pipeline antes de usar
 
```json
POST /_ingest/pipeline/meu_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "codigo": 124,
        "nome_fornecedor": "GOL Linhas Aereas",
        "classificacao": "sim nao ativo",
        "descricao_fornecedor": "<br>teste de remocao html</br>"
      }
    }
  ]
}
```
 
### Usando o pipeline na indexação de um documento
 
```json
POST /fornecedor/_doc/3?pipeline=meu_pipeline
{
  "codigo": 124,
  "nome_fornecedor": "GOL Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Caxias",
  "uf": "RJ",
  "classificacao": "sim nao ativo",
  "descricao_fornecedor": "<br>teste de remocao html</br>"
}
```
 
### Definindo um pipeline padrão para o índice
 
Em vez de especificar o pipeline em cada requisição, é possível configurá-lo como padrão do índice — todos os documentos indexados nele passarão pelo pipeline automaticamente:
 
```json
PUT /fornecedor_teste
{
  "settings": {
    "default_pipeline": "meu_pipeline"
  }
}
```
 
```json
POST /fornecedor_teste/_doc/1
{
  "codigo": 124,
  "nome_fornecedor": "GOL Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Caxias",
  "uf": "RJ",
  "classificacao": "sim nao ativo",
  "descricao_fornecedor": "<br>teste de remocao html</br>"
}
```
 
---
 
## 7.8 - Laboratório 5: usando um Ingest Pipeline para atualizar documentos existentes
 
Neste laboratório vamos usar um pipeline combinado com `_update_by_query` para enriquecer documentos que já estão indexados — adicionando um novo campo calculado a partir de campos existentes.
 
### Criando o índice e indexando os documentos
 
```json
PUT /informacoes_pessoas
{
  "mappings": {
    "properties": {
      "nome":             { "type": "text" },
      "idade":            { "type": "integer" },
      "sexo":             { "type": "keyword" },
      "ddd":              { "type": "keyword" },
      "numero_telefone":  { "type": "keyword" },
      "uf":               { "type": "keyword" }
    }
  }
}
```
 
```json
POST /_bulk
{"index": {"_index": "informacoes_pessoas", "_id": 1}}
{"nome": "Ana Silva",       "idade": 28, "sexo": "F", "ddd": "11", "numero_telefone": "912345678", "uf": "SP"}
{"index": {"_index": "informacoes_pessoas", "_id": 2}}
{"nome": "Bruno Pereira",   "idade": 35, "sexo": "M", "ddd": "21", "numero_telefone": "923456789", "uf": "RJ"}
{"index": {"_index": "informacoes_pessoas", "_id": 3}}
{"nome": "Carlos Almeida",  "idade": 42, "sexo": "M", "ddd": "31", "numero_telefone": "934567890", "uf": "MG"}
{"index": {"_index": "informacoes_pessoas", "_id": 4}}
{"nome": "Daniela Costa",   "idade": 29, "sexo": "F", "ddd": "41", "numero_telefone": "945678901", "uf": "PR"}
{"index": {"_index": "informacoes_pessoas", "_id": 5}}
{"nome": "Eduardo Lima",    "idade": 33, "sexo": "M", "ddd": "51", "numero_telefone": "956789012", "uf": "RS"}
{"index": {"_index": "informacoes_pessoas", "_id": 6}}
{"nome": "Fernanda Souza",  "idade": 26, "sexo": "F", "ddd": "61", "numero_telefone": "967890123", "uf": "DF"}
{"index": {"_index": "informacoes_pessoas", "_id": 7}}
{"nome": "Gabriel Oliveira","idade": 39, "sexo": "M", "ddd": "71", "numero_telefone": "978901234", "uf": "BA"}
{"index": {"_index": "informacoes_pessoas", "_id": 8}}
{"nome": "Helena Martins",  "idade": 31, "sexo": "F", "ddd": "81", "numero_telefone": "989012345", "uf": "PE"}
{"index": {"_index": "informacoes_pessoas", "_id": 9}}
{"nome": "Igor Santos",     "idade": 37, "sexo": "M", "ddd": "91", "numero_telefone": "990123456", "uf": "PA"}
{"index": {"_index": "informacoes_pessoas", "_id": 10}}
{"nome": "Juliana Ramos",   "idade": 25, "sexo": "F", "ddd": "65", "numero_telefone": "901234567", "uf": "MT"}
```
 
```json
GET /informacoes_pessoas/_search
```
 
### Criando o pipeline
 
```json
PUT /_ingest/pipeline/numero_completo_pipeline
{
  "description": "Combina DDD e número de telefone em um único campo",
  "processors": [
    {
      "script": {
        "source": "ctx.numero_completo = ctx.ddd + ctx.numero_telefone"
      }
    }
  ]
}
```
 
O processor `script` usa a linguagem **Painless** — a linguagem de scripting nativa do Elasticsearch. `ctx` representa o documento atual sendo processado, e `ctx.campo` acessa ou define campos nele.
 
### Aplicando o pipeline nos documentos existentes
 
O `_update_by_query` com um pipeline permite reaplicar transformações em documentos já indexados — sem precisar reindexá-los do zero:
 
```json
POST /informacoes_pessoas/_update_by_query?pipeline=numero_completo_pipeline
```
 
### Verificando o resultado
 
```json
GET /informacoes_pessoas/_search
```
 
Confirme que todos os documentos agora possuem o campo `numero_completo` com o DDD e o número concatenados.