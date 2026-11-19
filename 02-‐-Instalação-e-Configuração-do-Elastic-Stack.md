## 2.1 - Introdução ao Elasticsearch
 
O Elasticsearch é um mecanismo de busca e análise distribuído, construído sobre o Apache Lucene 10 (a partir da versão 9.x). É o componente central do Elastic Stack e serve como base para armazenamento, pesquisa e análise de dados em escala.
 
Três características definem o Elasticsearch:
 
- **Busca e análise em tempo real**: permite realizar buscas complexas e agregar resultados sobre grandes volumes de dados, com respostas em milissegundos.
- **Distribuído por natureza**: projetado desde o início para funcionar em múltiplos servidores ao mesmo tempo, distribuindo dados e consultas automaticamente entre os nodes do cluster.
- **Schema dinâmico**: armazena dados no formato JSON sem exigir uma estrutura rígida pré-definida. O Elasticsearch detecta os tipos de campo automaticamente ao indexar o primeiro documento.
 
---
 
## 2.2 - Arquitetura do Elasticsearch
 
A arquitetura do Elasticsearch é construída em torno de alguns conceitos fundamentais. Entendê-los é essencial antes de instalar e operar qualquer cluster.
 
![Cluster Elasticsearch e seus componentes](https://www.baeldung.com/wp-content/uploads/2023/04/elasticsearch_shards_setup1.png)
 
### 2.2.1 - Cluster
 
Um cluster é um conjunto de um ou mais nodes (servidores) que trabalham juntos para armazenar dados e processar operações de busca e indexação. Todo cluster tem um nome único, definido pelo parâmetro `cluster.name` no arquivo `elasticsearch.yml`. Nodes só se juntam a um cluster se compartilharem o mesmo nome — e, além disso, precisam alcançar o cluster pela configuração de discovery e, com a segurança ativa, ingressar por meio de um enrollment token.
 
### 2.2.2 - Node e tipos de node
 
Um node é um único servidor que faz parte do cluster. Cada node pode desempenhar um ou mais papéis (roles), definidos pelo parâmetro `node.roles` no `elasticsearch.yml`. Os principais roles no Elasticsearch 9.x são:
 
| Role | O que faz |
|------|-----------|
| `master` | Gerencia o estado do cluster: criação e exclusão de índices, adição e remoção de nodes, alocação de shards |
| `data` | Armazena dados e executa operações de busca e agregação |
| `data_hot` / `data_warm` / `data_cold` / `data_frozen` | Roles especializados para data tiers (ILM) |
| `ingest` | Executa pipelines de ingestão para transformar documentos antes de indexá-los |
| `ml` | Executa jobs de Machine Learning |
| `remote_cluster_client` | Permite participar de operações de busca entre clusters |
| `coordinating` (implícito) | Recebe requisições, distribui entre os nodes e consolida os resultados. Todo node atua como coordenador por padrão |
 
> Em ambientes de laboratório e desenvolvimento, é comum usar nodes com todos os roles ativos (configuração padrão). Em produção, recomenda-se separar os roles para isolar a carga de trabalho.
 
### 2.2.3 - Índice
 
Um índice é uma coleção de documentos com características semelhantes. É identificado por um nome em letras minúsculas e é a unidade principal de armazenamento e pesquisa no Elasticsearch. Um cluster pode ter quantos índices forem necessários.
 
### 2.2.4 - Shards e réplicas
 
**Shard**: cada índice é dividido em um ou mais fragmentos chamados shards. Cada shard é uma instância independente do Lucene e pode ser armazenado em nodes diferentes do cluster. Isso permite distribuir tanto o volume de dados quanto o processamento das consultas entre múltiplos nodes.
 
**Réplica**: cada shard primário pode ter uma ou mais cópias em outros nodes, chamadas réplicas. As réplicas cumprem duas funções: garantem que os dados continuem acessíveis se um node falhar, e participam das operações de busca, aumentando o throughput de leitura.
 
### 2.2.5 - Balanceamento e resiliência
 
O Elasticsearch distribui shards e réplicas automaticamente entre os nodes disponíveis, equilibrando o uso de disco e memória. Quando um node falha, o cluster promove automaticamente as réplicas dos shards afetados a primários e redistribui os dados para restaurar o nível de replicação configurado — sem intervenção manual.
 
### 2.2.6 - Escalabilidade
 
Para aumentar a capacidade do cluster, basta adicionar novos nodes. O Elasticsearch redistribui os shards automaticamente, sem necessidade de parar o serviço ou reindexar os dados. O número de shards primários, porém, é definido na criação do índice: o que se redistribui são os shards já existentes.
 
---
 
### Analogia entre Elasticsearch e banco de dados relacional
 
Para quem vem de bancos de dados relacionais, esta tabela ajuda a criar uma referência inicial. As analogias não são perfeitas — o Elasticsearch tem um modelo de dados bem diferente — mas servem como ponto de partida:
 
| Banco de dados relacional | Elasticsearch |
|:-------------------------:|:-------------:|
| Banco de dados | Cluster |
| Tabela | Índice |
| Linha | Documento |
| Coluna | Campo (field) |
 
**Sobre o conceito de "tipo"**: nas versões antigas do Elasticsearch (até a 6.x), um índice podia conter múltiplos "tipos", que funcionavam de forma parecida com tabelas. Esse conceito foi depreciado na versão 7.x e **removido completamente a partir da versão 8.0**. No Elasticsearch 9.x, cada índice comporta apenas um tipo de documento. Por isso, a analogia da tabela acima associa o índice à tabela e o cluster ao banco de dados; materiais antigos que associam a tabela ao "tipo" estão desatualizados.
 
A diferença mais importante do modelo relacional é que o Elasticsearch **não usa JOINs** entre índices. Em vez de normalizar os dados em múltiplas tabelas, a prática recomendada é desnormalizar — armazenar em um único documento todas as informações que serão consultadas juntas.
 
---
 
## 2.3 - Instalação e configuração do Elasticsearch 9.4.0
 
### Visão geral da instalação
 
A partir da versão 8.x, o Elasticsearch ativa a segurança automaticamente na primeira inicialização, sem nenhuma configuração adicional. Ao subir pela primeira vez, o processo realiza automaticamente:
 
- Geração de certificados TLS para as camadas de transport e HTTP
- Gravação das configurações de TLS no `elasticsearch.yml`
- Geração de uma senha aleatória para o usuário `elastic`
- Geração de um enrollment token para o Kibana (válido por 30 minutos)
 
Tudo isso aparece impresso no terminal na primeira inicialização. **Guarde a senha gerada** — ela é exibida apenas uma vez. Se perder, é possível redefinir com `elasticsearch-reset-password`.
 
### Sistema operacional utilizado no lab
 
- Linux Ubuntu 22.04 LTS ou 24.04 LTS
 
### Configuração da máquina do lab
 
- **RAM**: 24 GB — 4 GB de heap por node (12 GB no total para o ES, exatamente 50% da RAM) + 2 GB para o Logstash + margem para Beats, Kibana e sistema operacional. Swap desativado
- **Disco**: 300 GB disponíveis — espaço confortável para os dados do lab, logs de transação (translogs) e segmentos do Lucene gerados durante os exercícios de ingestão
- **Acesso à internet** para download dos pacotes
 
---
 
### Ajustando o sistema operacional
 
Antes de instalar o Elasticsearch, é necessário ajustar três parâmetros do Linux. Execute os comandos abaixo como root:
 
```bash
sudo -i
 
# Cria o usuário elastic com home em /opt/elastic
useradd -d /opt/elastic -m elastic
 
# Ajusta os limites de arquivos abertos para o usuário elastic
echo "elastic - nofile 65536" >> /etc/security/limits.conf
 
# Reduz ao mínimo o uso de swap (o ES tem desempenho muito ruim com swap ativo)
echo "vm.swappiness = 1" >> /etc/sysctl.conf
 
# Aumenta o limite de áreas de memória mapeada (exigido pelo Lucene)
echo "vm.max_map_count = 262144" >> /etc/sysctl.conf
 
# Aplica as configurações de sysctl sem reiniciar
sysctl -p
 
# Desativa o swap imediatamente (até o próximo reboot)
swapoff -a
```
 
> Para tornar o `swapoff` permanente após reboot, edite o `/etc/fstab` e comente a linha que referencia a partição ou arquivo de swap.
 
---
 
### Baixando e extraindo o Elasticsearch 9.4.0
 
```bash
su - elastic
cd /opt/elastic
 
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.4.0-linux-x86_64.tar.gz
tar zxfv elasticsearch-9.4.0-linux-x86_64.tar.gz
mv elasticsearch-9.4.0 elastic-node1
```
 
> O diretório `elastic-node1` será o `$ES_HOME` da primeira instância. Os certificados TLS serão gerados automaticamente dentro de `elastic-node1/config/certs/` na primeira inicialização — **não é necessário criar esse diretório manualmente**.
 
---
 
### Configurando o elasticsearch.yml da instância 1
 
```bash
vi /opt/elastic/elastic-node1/config/elasticsearch.yml
```
 
Adicione as seguintes linhas ao arquivo:
 
```yaml
cluster.name: cluster-lab
node.name: node1
 
# Permite conexões de qualquer endereço de rede
# Necessário para o Kibana e para o curl de outras máquinas alcançarem o cluster
network.host: 0.0.0.0
```
 
> Mantenha o restante do arquivo como está. As configurações de TLS, segurança e discovery serão adicionadas automaticamente pelo processo de autoconfiguration na primeira inicialização.
 
> **Nota sobre `bootstrap.memory_lock`**: em produção, recomenda-se adicionar `bootstrap.memory_lock: true` no `elasticsearch.yml` para impedir que o sistema operacional mova a heap do ES para o swap. No lab, com `vm.swappiness=1` e `swapoff -a` já aplicados, esse risco está praticamente eliminado — por isso deixamos essa configuração fora do lab para simplificar.
 
---
 
### Ajustando a heap do Elasticsearch
 
A heap é a memória alocada para a JVM do Elasticsearch. Duas regras devem sempre ser respeitadas:
 
- **Não ultrapassar cerca de 30 GB** — perto de 32 GB a JVM deixa de usar uma otimização interna chamada Compressed OOPs e o desempenho cai
- **Nunca alocar mais de 50% da RAM disponível** — a metade restante precisa ficar livre para o Lucene usar como cache de disco (file system cache), que é tão importante quanto a heap para o desempenho de buscas
 
```bash
vi /opt/elastic/elastic-node1/config/jvm.options.d/lab.options
```
 
Conteúdo do arquivo:
 
```
-Xms4g
-Xmx4g
```
 
> **Importante**: os valores de `-Xms` (heap inicial) e `-Xmx` (heap máxima) **devem ser sempre iguais**. Se forem diferentes, a JVM pode redimensionar a heap em runtime, causando pausas perceptíveis durante operações de busca e indexação.
 
---
 
### Iniciando a instância 1
 
```bash
cd /opt/elastic/elastic-node1
./bin/elasticsearch -p pid -d
```
 
- `-p pid`: salva o PID do processo no arquivo `pid`, facilitando o encerramento posterior
- `-d`: inicia em modo daemon (background)
 
Aguarde alguns segundos e verifique o log para confirmar que o cluster subiu:
 
```bash
tail -f /opt/elastic/elastic-node1/logs/cluster-lab.log
```
 
Na primeira inicialização, a saída do terminal exibirá algo semelhante ao bloco abaixo. Ao iniciar com `-d`, essas informações podem não aparecer; nesse caso, redefina a senha com `elasticsearch-reset-password` (veja a seção seguinte) e gere o token do Kibana quando for instalá-lo.
 
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅  Elasticsearch security features have been automatically configured!
✅  Authentication is enabled and cluster connections are encrypted.
 
ℹ️  Password for the elastic user (reset with `bin/elasticsearch-reset-password -u elastic`):
  oRPYoJONxxx...
 
ℹ️  HTTP CA certificate SHA-256 fingerprint:
  a8eca1b3...
 
ℹ️  Configure Kibana to use this cluster:
• Run Kibana and click the configuration link in the terminal when Kibana first starts.
• Copy the following enrollment token and paste it into Kibana in your browser:
 
  eyJ2ZXIiOiI5LjQuMC...
 
ℹ️  Configure other nodes to join this cluster:
• On this node: bin/elasticsearch-create-enrollment-token -s node
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
 
**Anote a senha do usuário `elastic` e o enrollment token do Kibana.** O token tem validade de 30 minutos.
 
---
 
### Redefinindo a senha do usuário elastic (opcional)
 
Se preferir definir uma senha própria em vez de usar a gerada automaticamente:
 
```bash
cd /opt/elastic/elastic-node1
./bin/elasticsearch-reset-password -i -u elastic
```
 
O flag `-i` habilita o modo interativo, onde você digita a nova senha.
 
---
 
### Verificando se o node 1 está respondendo
 
```bash
curl --cacert /opt/elastic/elastic-node1/config/certs/http_ca.crt \
     -u elastic \
     https://localhost:9200
```
 
O Elasticsearch solicitará a senha do usuário `elastic`. A resposta esperada é um JSON com informações do cluster, incluindo `"tagline": "You Know, for Search"`.
 
---
 
### Instalando o Kibana 9.4.0
 
```bash
su - elastic
cd /opt/elastic
 
wget https://artifacts.elastic.co/downloads/kibana/kibana-9.4.0-linux-x86_64.tar.gz
tar zxfv kibana-9.4.0-linux-x86_64.tar.gz
mv kibana-9.4.0 kibana
```
 
---
 
### Configurando o kibana.yml
 
```bash
vi /opt/elastic/kibana/config/kibana.yml
```
 
Adicione as seguintes linhas:
 
```yaml
# Permite conexões de qualquer endereço (necessário para acesso via navegador externo)
server.host: "0.0.0.0"
 
# Arquivo de PID, usado para parar o Kibana
pid.file: /opt/elastic/kibana/kibana.pid
 
# Log em arquivo, em JSON (usado nos módulos de ingestão e observabilidade)
logging:
  appenders:
    file:
      type: file
      fileName: /opt/elastic/kibana/logs/kibana.log
      layout:
        type: json
  root:
    level: info
    appenders: [default, file]
```
 
Crie o diretório de logs:
 
```bash
mkdir -p /opt/elastic/kibana/logs
```
 
> As configurações de conexão com o Elasticsearch (URL, certificados e credenciais) **não precisam ser adicionadas manualmente**. O processo de enrollment via token cuida de tudo automaticamente.
 
---
 
### Gerando o enrollment token para o Kibana
 
O token gerado na primeira inicialização do Elasticsearch tem validade de 30 minutos. Se já tiver expirado, gere um novo:
 
```bash
cd /opt/elastic/elastic-node1
./bin/elasticsearch-create-enrollment-token -s kibana
```
 
Salve o token gerado — ele será usado na próxima etapa.
 
---
 
### Iniciando o Kibana e concluindo a configuração
 
Inicie o Kibana em primeiro plano para acompanhar o processo:
 
```bash
cd /opt/elastic/kibana
./bin/kibana
```
 
O console exibirá uma mensagem com uma URL e um código de verificação de 6 dígitos, similar a:
 
```
i Kibana has not been configured.
 
Go to http://0.0.0.0:5601/?code=123456 to get started.
```
 
Abra a URL no navegador **trocando `0.0.0.0` pelo IP da sua VM** (por exemplo `http://IP-DA-VM:5601/?code=123456`). A porta 5601 precisa estar liberada no firewall. O Kibana pedirá o enrollment token gerado no passo anterior. Cole o token e clique em **Configure Elastic**. Se o código de verificação não vier preenchido pela URL, digite o código de 6 dígitos exibido no console.
 
Após concluir, faça login com o usuário `elastic` e a senha definida anteriormente.
 
---
 
### Iniciando o Kibana em background
 
Após a configuração inicial, encerre o Kibana em primeiro plano com `Ctrl+C` e inicie-o em background:
 
```bash
cd /opt/elastic/kibana
nohup ./bin/kibana > /dev/null 2>&1 &
```
 
> O `nohup` mantém o Kibana em execução depois que a sessão SSH é encerrada. O log continua disponível em `/opt/elastic/kibana/logs/kibana.log`.
 
Para parar o Kibana, use o arquivo de PID definido no `kibana.yml`:
 
```bash
kill $(cat /opt/elastic/kibana/kibana.pid)
```
 
---
 
### Adicionando o node 2 ao cluster
 
Com o cluster de um node funcionando, vamos adicionar mais dois nodes na mesma máquina. Como as instâncias compartilham o mesmo host, cada uma precisa usar portas HTTP e de transport diferentes.
 
**Passo 1 — Gerar o enrollment token para node:**
 
```bash
su - elastic
cd /opt/elastic/elastic-node1
./bin/elasticsearch-create-enrollment-token -s node
```
 
Salve o token gerado.
 
**Passo 2 — Extrair e renomear o diretório do node 2:**
 
```bash
cd /opt/elastic
tar zxfv elasticsearch-9.4.0-linux-x86_64.tar.gz
mv elasticsearch-9.4.0 elastic-node2
```
 
**Passo 3 — Configurar o elasticsearch.yml do node 2:**
 
```bash
vi /opt/elastic/elastic-node2/config/elasticsearch.yml
```
 
Adicione as seguintes linhas:
 
```yaml
cluster.name: cluster-lab
node.name: node2
http.port: 9201
transport.port: 9301
```
 
> As configurações de segurança, certificados e discovery serão preenchidas automaticamente pelo processo de enrollment.
 
**Passo 4 — Configurar a heap do node 2:**
 
```bash
vi /opt/elastic/elastic-node2/config/jvm.options.d/lab.options
```
 
```
-Xms4g
-Xmx4g
```
 
**Passo 5 — Iniciar o node 2 com o enrollment token:**
 
```bash
cd /opt/elastic/elastic-node2
./bin/elasticsearch -p pid -d --enrollment-token <cole o token aqui>
```
 
O enrollment token instrui o node 2 a buscar as configurações de segurança e certificados do node 1 automaticamente. O `elasticsearch.yml` do node 2 será atualizado com as informações de `discovery.seed_hosts` e `cluster.initial_master_nodes` sem intervenção manual.
 
---
 
### Adicionando o node 3 ao cluster
 
Repita o mesmo processo para o node 3. Gere um novo token para cada node: o token vale por 30 minutos.
 
**Passo 1 — Gerar novo enrollment token:**
 
```bash
cd /opt/elastic/elastic-node1
./bin/elasticsearch-create-enrollment-token -s node
```
 
**Passo 2 — Extrair e renomear:**
 
```bash
cd /opt/elastic
tar zxfv elasticsearch-9.4.0-linux-x86_64.tar.gz
mv elasticsearch-9.4.0 elastic-node3
```
 
**Passo 3 — Configurar o elasticsearch.yml do node 3:**
 
```bash
vi /opt/elastic/elastic-node3/config/elasticsearch.yml
```
 
```yaml
cluster.name: cluster-lab
node.name: node3
http.port: 9202
transport.port: 9302
```
 
**Passo 4 — Configurar a heap do node 3:**
 
```bash
vi /opt/elastic/elastic-node3/config/jvm.options.d/lab.options
```
 
```
-Xms4g
-Xmx4g
```
 
**Passo 5 — Iniciar o node 3:**
 
```bash
cd /opt/elastic/elastic-node3
./bin/elasticsearch -p pid -d --enrollment-token <cole o token aqui>
```
 
---
 
### Verificando o cluster com 3 nodes
 
Aguarde alguns segundos para os nodes se comunicarem e execute o comando abaixo em qualquer porta ativa:
 
```bash
curl --cacert /opt/elastic/elastic-node1/config/certs/http_ca.crt \
     -u elastic \
     "https://localhost:9200/_cat/nodes?v"
```
 
A saída deverá listar os três nodes:
 
```
ip        heap.percent ram.percent cpu load_1m load_5m load_15m node.role  master name
127.0.0.1           15          72   2    0.10    0.12     0.10 cdfhilmrst *      node1
127.0.0.1           12          72   1    0.10    0.12     0.10 cdfhilmrst -      node2
127.0.0.1           11          72   1    0.10    0.12     0.10 cdfhilmrst -      node3
```
 
O asterisco (`*`) na coluna `master` indica o node eleito como master do cluster. O endereço exibido pode variar: o node1, configurado com `network.host: 0.0.0.0`, aparece com o IP da VM, enquanto node2 e node3 aparecem em `127.0.0.1`. O endereço exibido pode variar: o node1, configurado com `network.host: 0.0.0.0`, aparece com o IP da VM, enquanto node2 e node3 aparecem em `127.0.0.1`.
 
---
 
## 2.4 - Parando e reiniciando os nodes
 
Para parar uma instância individualmente, use o PID salvo durante a inicialização:
 
```bash
# Parando o node 1
kill $(cat /opt/elastic/elastic-node1/pid)
 
# Parando o node 2
kill $(cat /opt/elastic/elastic-node2/pid)
 
# Parando o node 3
kill $(cat /opt/elastic/elastic-node3/pid)
```
 
Para reiniciar, basta executar o comando `./bin/elasticsearch -p pid -d` novamente dentro de cada diretório. Após o primeiro enrollment, os nodes reconhecem o cluster automaticamente — não é necessário usar o enrollment token novamente.
 
---
 
## 2.5 - Ferramentas de linha de comando do Elasticsearch
 
Todos os scripts estão no diretório `$ES_HOME/bin/`. Abaixo estão os principais:
 
| Ferramenta | O que faz |
|------------|-----------|
| `elasticsearch` | Inicia o servidor Elasticsearch |
| `elasticsearch-reset-password` | Redefine a senha de um usuário interno (ex: `elastic`, `kibana_system`) |
| `elasticsearch-create-enrollment-token` | Gera um enrollment token para Kibana (`-s kibana`) ou para novos nodes (`-s node`) |
| `elasticsearch-reconfigure-node` | Reconfigura um node existente para ingressar em um cluster usando um enrollment token |
| `elasticsearch-keystore` | Gerencia o keystore — arquivo seguro para armazenar configurações sensíveis como senhas e chaves de API |
| `elasticsearch-certutil` | Gera e gerencia certificados TLS para o cluster |
| `elasticsearch-node` | Operações de recuperação com o node parado, como `repurpose`, `detach-cluster` e `unsafe-bootstrap`. Uso restrito a situações de desastre |
| `elasticsearch-plugin` | Instala, remove e lista plugins do Elasticsearch |
| `elasticsearch-shard` | Auxilia na recuperação de shards corrompidos |
| `elasticsearch-sql-cli` | Interface de linha de comando para executar consultas SQL no Elasticsearch |
 
> **Nota sobre o `elasticsearch-setup-passwords`**: essa ferramenta era usada nas versões 7.x e foi **descontinuada a partir do Elasticsearch 8.0**. No Elasticsearch 9.x, a senha do usuário `elastic` é gerada automaticamente na instalação e pode ser redefinida com `elasticsearch-reset-password`.
 
---
 
## 2.6 - API _cat — monitoramento e saúde do cluster
 
A API `_cat` retorna informações sobre o cluster em um formato legível, pensado para ser lido no terminal — não em JSON. É muito usada no dia a dia para verificações rápidas de saúde e diagnóstico.
 
O parâmetro `?v` adiciona cabeçalhos às colunas. O parâmetro `?help` lista todas as colunas disponíveis para cada endpoint.
 
| Endpoint | O que retorna | Exemplo |
|----------|---------------|---------|
| `/_cat/health` | Saúde geral do cluster (green, yellow, red) | `GET /_cat/health?v` |
| `/_cat/nodes` | Lista de nodes com uso de CPU, memória e heap | `GET /_cat/nodes?v` |
| `/_cat/indices` | Lista de índices com tamanho, número de documentos e status | `GET /_cat/indices?v` |
| `/_cat/shards` | Distribuição de shards por node e índice | `GET /_cat/shards?v` |
| `/_cat/master` | Node eleito como master do cluster | `GET /_cat/master?v` |
| `/_cat/allocation` | Espaço em disco usado e disponível por node | `GET /_cat/allocation?v` |
| `/_cat/count` | Total de documentos em um ou mais índices | `GET /_cat/count/nome-do-indice?v` |
| `/_cat/recovery` | Status de recuperação de shards após falha ou realocação | `GET /_cat/recovery?v` |
| `/_cat/aliases` | Aliases configurados e para quais índices apontam | `GET /_cat/aliases?v` |
| `/_cat/thread_pool` | Estatísticas das thread pools de cada node | `GET /_cat/thread_pool?v` |
 
> **Nota sobre `/_cat/master`**: no Elasticsearch o endpoint continua sendo `/_cat/master`. O nome `cluster_manager` pertence ao OpenSearch e não existe no Elasticsearch.