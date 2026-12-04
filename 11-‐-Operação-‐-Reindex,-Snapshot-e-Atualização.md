## Antes de começar — liberando memória

A VM chega à última aula com muita coisa rodando desde as aulas 7 a 9: o Elastic Agent com o Fleet Server, o APM Server, a aplicação Django e, se ficou aberto, o Logstash. Hoje só precisamos dos três nodes, do Kibana e do Metricbeat do Stack Monitoring. Parar o resto libera memória e deixa os reinícios dos nodes mais tranquilos.

Como `root`, veja quanto de memória está em uso e quais processos usam mais:

```bash
free -h
ps aux --sort=-rss | head -8
```

Pare o que a aula de hoje não usa:

```bash
pkill -f apm-server
pkill -f "manage.py runserver"
pkill -f logstash
systemctl stop elastic-agent
```

Se algum desses programas já estiver parado, o comando correspondente não faz nada.

O job de Machine Learning da aula 8 também ocupa memória enquanto está aberto. No Console do Kibana, feche todos os jobs:

```http
POST /_ml/anomaly_detectors/_all/_close
```

Confira de novo:

```bash
free -h
```

Na coluna `available`, a memória disponível deve ter subido. Os três nodes continuam ocupando cerca de 4 GB de heap cada, como configurado no capítulo 2.

---

## 11.1 - Reindex: quando e como
 
O `_reindex` copia documentos de um índice para outro. Parece simples, mas é a ferramenta que resolve um dos problemas mais comuns no dia a dia: **algumas configurações de um índice não podem ser mudadas depois que ele foi criado**. Quando isso acontece, o caminho é criar um índice novo, do jeito certo, e copiar os dados para ele.
 
Este capítulo mostra quando o reindex é necessário, quando dá para evitá-lo, e como fazê-lo sem que as aplicações percebam.
 
### 11.1.1 - Precisa mesmo reindexar?
 
Antes de reindexar, confira se a mudança não pode ser feita no próprio índice:
 
| O que você quer mudar | Como fazer | Precisa reindexar? |
|---|---|---|
| Número de réplicas | `PUT /indice/_settings` | Não |
| Intervalo de refresh (`refresh_interval`) | `PUT /indice/_settings` | Não |
| Acrescentar um campo novo | `PUT /indice/_mapping` | Não |
| Tipo de um campo que já existe (texto para número, texto para data) | Índice novo + `_reindex` + alias | **Sim** |
| Analyzer de um campo que já existe | Índice novo + `_reindex` + alias | **Sim** |
| Renomear ou remover um campo | `_reindex` com script | **Sim** |
| Número de shards | `_split` ou `_shrink`, mais rápidos que o reindex | Atalho |
| Aplicar um ingest pipeline nos documentos que já existem | `_update_by_query` com o pipeline (capítulo 7.6) | Não |
| Usar um campo de outro jeito só na hora da busca | Runtime field | Não |
 
A regra prática: **o que muda como o dado foi gravado exige reindex**. O Elasticsearch grava cada campo de um jeito, de acordo com o tipo e o analyzer. Mudar isso depois exigiria regravar todos os documentos, e é exatamente isso que o reindex faz.
 
### 11.1.2 - Laboratório: um campo com o tipo errado
 
Vamos criar um índice de produtos com um erro comum: o preço e a data de cadastro foram mapeados como `keyword`, ou seja, como texto. Já criamos o índice com o alias `produtos`, que é o nome que a aplicação usa (capítulo 6.4). No Console do Kibana:
 
```http
PUT /aula10-produtos-v1
{
  "aliases": {
    "produtos": {}
  },
  "mappings": {
    "properties": {
      "nome": { "type": "text" },
      "categoria": { "type": "keyword" },
      "preco": { "type": "keyword" },
      "cadastro": { "type": "keyword" }
    }
  }
}
```
 
Insira alguns produtos:
 
```http
POST /aula10-produtos-v1/_bulk?refresh=true
{ "index": {} }
{ "nome": "Arroz 5kg", "categoria": "mercearia", "preco": "27.90", "cadastro": "2026-10-02" }
{ "index": {} }
{ "nome": "Feijão 1kg", "categoria": "mercearia", "preco": "8.49", "cadastro": "2026-10-05" }
{ "index": {} }
{ "nome": "Café 500g", "categoria": "mercearia", "preco": "18.90", "cadastro": "2026-10-11" }
{ "index": {} }
{ "nome": "Cerveja lata", "categoria": "bebidas", "preco": "4.29", "cadastro": "2026-10-14" }
{ "index": {} }
{ "nome": "Suco de uva", "categoria": "bebidas", "preco": "12.50", "cadastro": "2026-10-20" }
{ "index": {} }
{ "nome": "Água mineral", "categoria": "bebidas", "preco": "2.19", "cadastro": "2026-10-23" }
{ "index": {} }
{ "nome": "Pão de forma", "categoria": "padaria", "preco": "9.99", "cadastro": "2026-11-02" }
{ "index": {} }
{ "nome": "Bolo de cenoura", "categoria": "padaria", "preco": "15.00", "cadastro": "2026-11-06" }
```
 
Agora, o problema. Tente calcular o preço médio:
 
```http
GET /produtos/_search
{
  "size": 0,
  "aggs": {
    "preco_medio": { "avg": { "field": "preco" } }
  }
}
```
 
O Elasticsearch devolve um erro: um campo `keyword` não aceita a média. Para ele, `"27.90"` é um texto, não um número.
 
Tente corrigir o tipo no próprio índice:
 
```http
PUT /aula10-produtos-v1/_mapping
{
  "properties": {
    "preco": { "type": "double" }
  }
}
```
 
Também dá erro: `mapper [preco] cannot be changed from type [keyword] to [double]`. O tipo de um campo que já existe não pode ser mudado.
 
#### Uma saída rápida: runtime field
 
Se a necessidade for só uma consulta pontual, um **runtime field** converte o valor na hora da busca, sem regravar nada:
 
```http
GET /produtos/_search
{
  "size": 0,
  "runtime_mappings": {
    "preco_numero": {
      "type": "double",
      "script": "emit(Double.parseDouble(doc['preco'].value))"
    }
  },
  "aggs": {
    "preco_medio": { "avg": { "field": "preco_numero" } }
  }
}
```
 
Funciona, mas a conversão é refeita a cada busca. Num índice grande, isso fica lento. Para corrigir de vez, o caminho é o reindex.
 
### 11.1.3 - Laboratório: corrigindo o índice sem parar a aplicação
 
São quatro passos. A aplicação continua usando o alias `produtos` o tempo todo.
 
**Passo 1 — Criar o índice novo com o mapping certo:**
 
```http
PUT /aula10-produtos-v2
{
  "mappings": {
    "properties": {
      "nome": { "type": "text" },
      "categoria": { "type": "keyword" },
      "preco": { "type": "double" },
      "cadastro": { "type": "date" }
    }
  }
}
```
 
**Passo 2 — Copiar os documentos:**
 
```http
POST /_reindex
{
  "source": { "index": "aula10-produtos-v1" },
  "dest": { "index": "aula10-produtos-v2" }
}
```
 
A resposta mostra `total` e `created` iguais a 8. No caminho, o Elasticsearch converteu `"27.90"` em número e `"2026-10-02"` em data, porque é isso que o mapping novo pede.
 
**Passo 3 — Conferir a quantidade de documentos nos dois índices:**
 
```http
GET /_cat/count/aula10-produtos-v1?v
 
GET /_cat/count/aula10-produtos-v2?v
```
 
**Passo 4 — Trocar o alias, numa única operação:**
 
```http
POST /_aliases
{
  "actions": [
    { "remove": { "index": "aula10-produtos-v1", "alias": "produtos" } },
    { "add": { "index": "aula10-produtos-v2", "alias": "produtos" } }
  ]
}
```
 
As duas ações acontecem juntas: não existe um momento em que o alias fique sem índice. Rode de novo a busca do preço médio, a mesma do 11.1.2, sem mudar nada:
 
```http
GET /produtos/_search
{
  "size": 0,
  "aggs": {
    "preco_medio": { "avg": { "field": "preco" } }
  }
}
```
 
Agora a média aparece, em torno de 12,41. A aplicação não mudou uma linha: ela continua usando `produtos`. Confira para onde o alias aponta:
 
```http
GET /_alias/produtos
```
 
> Não apague o `aula10-produtos-v1` agora. Ele é usado nos exemplos do 11.1.4. Em produção, o índice antigo costuma ser mantido por alguns dias, até ter certeza de que o novo está correto.
 
### 11.1.4 - As possibilidades do reindex
 
O `_reindex` faz mais do que copiar. Os exemplos abaixo usam o `aula10-produtos-v1` como origem e criam índices de teste, apagados no final.
 
**Copiar só uma parte dos dados**, com uma query:
 
```http
POST /_reindex
{
  "source": {
    "index": "aula10-produtos-v1",
    "query": { "term": { "categoria": "bebidas" } }
  },
  "dest": { "index": "aula10-teste-bebidas" }
}
```
 
**Renomear um campo no caminho**, com um script. Aqui, `categoria` vira `departamento`:
 
```http
POST /_reindex
{
  "source": { "index": "aula10-produtos-v1" },
  "dest": { "index": "aula10-teste-script" },
  "script": {
    "source": "ctx._source.departamento = ctx._source.remove('categoria')"
  }
}
```
 
**Passar por um ingest pipeline**, como o `aula07-marca-versao` criado no capítulo 7.6:
 
```http
POST /_reindex
{
  "source": { "index": "aula10-produtos-v1" },
  "dest": {
    "index": "aula10-teste-pipeline",
    "pipeline": "aula07-marca-versao"
  }
}
```
 
Confira o resultado de cada um:
 
```http
GET /aula10-teste-bebidas,aula10-teste-script,aula10-teste-pipeline/_search
```
 
O primeiro tem só as três bebidas. No segundo, o campo se chama `departamento`. No terceiro, cada documento ganhou o campo `versao_processamento`.
 
Outras possibilidades, sem laboratório:
 
- **Juntar vários índices em um**: em `source.index`, informe uma lista, como `["vendas-2025", "vendas-2026"]`
- **Trazer dados de outro cluster**: em `source`, informe o endereço do cluster antigo em `remote`. O cluster de destino precisa liberar esse endereço na configuração `reindex.remote.whitelist` do `elasticsearch.yml`. É uma forma comum de migrar dados entre clusters
 
Apague os índices de teste:
 
```http
DELETE /aula10-teste-bebidas,aula10-teste-script,aula10-teste-pipeline
```
 
### 11.1.5 - Reindex de índices grandes
 
Com milhões de documentos, o reindex pode levar horas. Quatro cuidados:
 
| Cuidado | Como |
|---|---|
| Não esperar a resposta | `wait_for_completion=false`: o reindex roda em segundo plano e devolve um número de tarefa |
| Acompanhar, acelerar ou cancelar | API `_tasks` e `_rethrottle` |
| Não sobrecarregar o cluster | `requests_per_second` limita a velocidade |
| Ir mais rápido | `slices=auto` divide o trabalho em partes que rodam ao mesmo tempo |
 
Vamos ver isso com o índice de logs de exemplo da aula 8, que tem cerca de 14 mil documentos. Limitamos a velocidade a 500 documentos por segundo, para dar tempo de acompanhar:
 
```http
POST /_reindex?wait_for_completion=false&requests_per_second=500
{
  "source": { "index": "kibana_sample_data_logs" },
  "dest": { "index": "aula10-logs-copia" }
}
```
 
A resposta traz apenas o campo `task`, com o número da tarefa. Acompanhe o andamento:
 
```http
GET /_tasks?actions=*reindex&detailed=true
```
 
Em `status`, compare `created` com `total`. Execute de novo algumas vezes e veja o número subir. A cópia leva cerca de meio minuto; quando ela termina, a tarefa some da lista.

Quando terminar, confira e apague a cópia:
 
```http
GET /_cat/count/aula10-logs-copia?v
 
DELETE /aula10-logs-copia
```
 
> Dica para reindex grande: no índice de destino, deixe `number_of_replicas` em `0` e `refresh_interval` em `-1` durante a cópia. Ao terminar, volte os dois valores. As réplicas são criadas de uma vez, e a cópia fica bem mais rápida.
 
---
 
## 11.2 - Snapshot e restore
 
Um **snapshot** é uma cópia de segurança do cluster: dos índices e, se você quiser, das configurações. Ele fica guardado num **repositório**, que pode ser uma pasta compartilhada, um bucket S3, Azure ou Google Cloud.
 
Três pontos importantes:
 
- **Incremental**: o primeiro snapshot copia tudo. Os seguintes copiam só o que mudou. Por isso, snapshots diários ocupam pouco espaço
- **Sem parar o cluster**: o snapshot é feito com o cluster no ar, recebendo dados
- **Restore seletivo**: é possível restaurar o cluster inteiro ou só um índice
 
> Réplica não é backup. Se alguém apagar um índice, a réplica é apagada junto. O snapshot é a cópia que sobrevive a um erro humano.
 
### 11.2.1 - Laboratório: configurando o repositório
 
O repositório do tipo `fs` é uma pasta que todos os nodes enxergam. No curso, os três nodes estão na mesma VM, então uma pasta local basta. Como `elastic`:
 
```bash
mkdir -p /opt/elastic/snapshots
```
 
Cada node precisa autorizar essa pasta na configuração `path.repo`. O comando abaixo acrescenta a linha ao `elasticsearch.yml` dos três nodes, e só se ela ainda não estiver lá. Uma linha repetida impediria o node de subir:

```bash
for n in 1 2 3; do
  f=/opt/elastic/elastic-node$n/config/elasticsearch.yml
  grep -q '^path.repo' $f || echo 'path.repo: ["/opt/elastic/snapshots"]' >> $f
done
grep path.repo /opt/elastic/elastic-node*/config/elasticsearch.yml
```

A última linha deve mostrar uma linha `path.repo` para cada node.
 
A configuração só vale depois de reiniciar o node. Reinicie **um node de cada vez**, sempre esperando o cluster voltar ao verde antes do próximo. Assim o cluster continua no ar. Comece pelo node 3:
 
```bash
cd /opt/elastic/elastic-node3
kill $(cat pid)
sleep 15
./bin/elasticsearch -p pid -d
```
 
No Console, aguarde o status voltar a `green`:
 
```http
GET /_cat/health?v
```
 
Repita para o node 2 e, por último, para o node 1, trocando o número no `cd`. O Kibana se conecta ao cluster pelo node 1: enquanto ele reinicia, o Console fica alguns segundos sem responder. Aguarde e atualize a página.

Depois, confira se os três nodes leram a configuração:
 
```http
GET /_nodes/settings?filter_path=nodes.*.name,nodes.*.settings.path.repo
```
 
Registre o repositório:
 
```http
PUT /_snapshot/repo-lab
{
  "type": "fs",
  "settings": {
    "location": "/opt/elastic/snapshots"
  }
}
```
 
E confira se todos os nodes conseguem gravar nele:
 
```http
POST /_snapshot/repo-lab/_verify
```
 
A resposta lista os três nodes.
 
### 11.2.2 - Criando um snapshot
 
Sem informar índices, o snapshot leva todos os índices e o estado do cluster. Vamos usá-lo como a cópia de segurança antes da atualização do 11.3:
 
```http
PUT /_snapshot/repo-lab/antes-da-atualizacao?wait_for_completion=true
```
 
Na resposta, `state` deve ser `SUCCESS`, e `shards.failed` deve ser `0`. Liste os snapshots do repositório:
 
```http
GET /_cat/snapshots/repo-lab?v
```
 
O mesmo aparece no Kibana, em **Stack Management → Snapshot and Restore**.
 
### 11.2.3 - Laboratório: restaurando um índice apagado
 
Vamos simular um erro: apagar o índice de voos usado no dashboard da aula 8.
 
```http
DELETE /kibana_sample_data_flights
```
 
Abra o dashboard `Análise de Voos`: os painéis ficam sem dados. Agora, restaure só esse índice:
 
```http
POST /_snapshot/repo-lab/antes-da-atualizacao/_restore
{
  "indices": "kibana_sample_data_flights"
}
```
 
Confira o índice de volta:
 
```http
GET /_cat/indices/kibana_sample_data_flights?v
```
 
Atualize o dashboard: os painéis voltaram.
 
Também é possível restaurar com outro nome, sem mexer no índice atual. É útil para comparar dados antigos com os de hoje:
 
```http
POST /_snapshot/repo-lab/antes-da-atualizacao/_restore
{
  "indices": "kibana_sample_data_flights",
  "rename_pattern": "(.+)",
  "rename_replacement": "restaurado-$1",
  "include_aliases": false
}
```
 
O índice `restaurado-kibana_sample_data_flights` é criado ao lado do original. Apague-o depois de conferir:
 
```http
DELETE /restaurado-kibana_sample_data_flights
```
 
> Para restaurar um índice que ainda existe, com o mesmo nome, ele precisa ser apagado ou fechado antes.
 
### 11.2.4 - Snapshots automáticos com SLM
 
Ninguém deve depender de lembrar de fazer backup. O **SLM** (Snapshot Lifecycle Management) agenda os snapshots e apaga os antigos sozinho:
 
```http
PUT /_slm/policy/snapshot-diario
{
  "schedule": "0 30 1 * * ?",
  "name": "<diario-{now/d}>",
  "repository": "repo-lab",
  "config": {
    "indices": "*",
    "include_global_state": true
  },
  "retention": {
    "expire_after": "7d",
    "min_count": 3,
    "max_count": 10
  }
}
```
 
| Campo | Significado |
|---|---|
| `schedule` | Quando roda: todo dia à 1h30 |
| `name` | Nome de cada snapshot, com a data do dia |
| `retention` | Apaga snapshots com mais de 7 dias, mas sempre mantém pelo menos 3 e no máximo 10 |
 
Para não esperar até a madrugada, execute a política agora:
 
```http
POST /_slm/policy/snapshot-diario/_execute
```
 
Confira o resultado:
 
```http
GET /_slm/policy/snapshot-diario?human
```
 
Em `last_success`, aparece o snapshot que acabou de ser criado. No Kibana, a política aparece em **Stack Management → Snapshot and Restore → Policies**.
 
---
 
## 11.3 - Atualização do Elastic Stack
 
Neste capítulo vamos atualizar o cluster da versão **9.4.0** para a **9.4.10**, a correção mais recente da versão 9.4. O procedimento é o mesmo para qualquer atualização: um node de cada vez, com o cluster no ar. Esse método se chama **rolling upgrade**.
 
### 11.3.1 - Como funciona
 
**A ordem dos componentes:**
 
1. **Elasticsearch**, um node de cada vez
2. **Kibana**
3. Os demais: Elastic Agent, APM Server, Logstash e Beats
 
O Elasticsearch vem primeiro porque os outros componentes podem ser **mais antigos** que ele, mas nunca mais novos. Por isso, o Agent, o APM Server e o Logstash do curso podem continuar na 9.4.0 depois desta atualização.
 
**Por que um node de cada vez:** com três nodes e réplicas, cada dado existe em dois lugares. Enquanto um node é atualizado, os outros dois continuam atendendo. O cluster fica amarelo durante a troca e volta ao verde no fim.
 
### 11.3.2 - Antes de atualizar
 
Uma lista curta, que vale para qualquer atualização:
 
| Antes de atualizar | Por quê |
|---|---|
| Ler as notas da versão (release notes) | Saber o que mudou e o que deixou de funcionar |
| Ter um snapshot recente | É a forma de voltar atrás. Já fizemos o `antes-da-atualizacao` no 11.2.2 |
| Conferir o **Upgrade Assistant** | Aponta configurações e recursos que vão deixar de existir |
| Começar com o cluster verde | Se já estiver amarelo, uma réplica pode faltar durante a troca |
 
O Upgrade Assistant fica em **Stack Management → Upgrade Assistant**. A mesma informação vem pela API:
 
```http
GET /_migration/deprecations
```
 
Numa atualização dentro da mesma versão, como a de hoje, a lista costuma vir vazia ou só com avisos. Ela importa de verdade nas mudanças de versão maiores, como da 8 para a 9.
 
Confira a versão atual de cada node e quem é o master:
 
```http
GET /_cat/nodes?v&h=name,version,master
```
 
O node com `*` na coluna `master` deve ser **o último** a ser atualizado, para que a troca de master aconteça uma vez só. Nos passos abaixo, usamos a ordem node 3, node 2, node 1. Se o master da sua VM for outro, deixe-o para o fim.
 
> Não há volta para a versão anterior com os mesmos dados: depois que um node da versão nova grava os dados, a versão antiga não os lê mais. A volta é pelo snapshot.
 
### 11.3.3 - Laboratório: baixando a versão nova
 
Os dois pacotes somam cerca de 1,3 GB. Como `elastic`, baixe uma vez só o Elasticsearch e o Kibana:

```bash
cd /opt/elastic
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.4.10-linux-x86_64.tar.gz
wget https://artifacts.elastic.co/downloads/kibana/kibana-9.4.10-linux-x86_64.tar.gz
```
 
Crie a pasta onde as instalações antigas vão ficar guardadas:
 
```bash
mkdir -p /opt/elastic/backup-9.4.0
```
 
> A pasta de backup fica fora do padrão `elastic-node*`. Assim, comandos como o `grep` do 11.2.1 continuam vendo só os três nodes em uso.
 
### 11.3.4 - Laboratório: atualizando os nodes, um de cada vez
 
Cada node segue os mesmos cinco passos. Abaixo, o node 3.
 
**Passo 1 — Pausar a cópia de réplicas.** Quando um node sai, o cluster tentaria recriar as réplicas dele nos outros nodes, um trabalho inútil, já que o node volta em seguida. No Console:
 
```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "primaries"
  }
}
 
POST /_flush
```
 
O `_flush` grava em disco o que ainda estava só na memória. Assim, o node volta mais rápido.
 
**Passo 2 — Parar o node e guardar a instalação antiga.** Como `elastic`:
 
```bash
kill $(cat /opt/elastic/elastic-node3/pid)
sleep 15
ps aux | grep [e]lastic-node3
```

O `ps` não deve mostrar nada. Se ainda aparecer o processo, aguarde mais alguns segundos e repita o `ps`. Com o node parado, guarde a instalação:

```bash
mv /opt/elastic/elastic-node3 /opt/elastic/backup-9.4.0/
```
 
**Passo 3 — Instalar a versão nova, com a configuração e os dados da antiga:**
 
```bash
cd /opt/elastic
tar zxf elasticsearch-9.4.10-linux-x86_64.tar.gz
mv elasticsearch-9.4.10 elastic-node3
cp -a /opt/elastic/backup-9.4.0/elastic-node3/config/. /opt/elastic/elastic-node3/config/
mv /opt/elastic/backup-9.4.0/elastic-node3/data /opt/elastic/elastic-node3/
```
 
A pasta `config` traz o `elasticsearch.yml`, a heap, os certificados e o keystore. A pasta `data` traz os dados do node. Nada precisa ser configurado de novo.
 
**Passo 4 — Iniciar o node:**
 
```bash
cd /opt/elastic/elastic-node3
./bin/elasticsearch -p pid -d
```
 
No Console, confira se ele voltou com a versão nova:
 
```http
GET /_cat/nodes?v&h=name,version,master
```
 
**Passo 5 — Liberar as réplicas e esperar o verde:**
 
```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
 
GET /_cat/health?v
```
 
O `null` volta a configuração ao padrão. Repita o `_cat/health` até o status ficar `green`.
 
**Repita os cinco passos para o node 2 e depois para o node 1**, trocando `elastic-node3` por `elastic-node2` e `elastic-node1`. Só comece o próximo node com o cluster verde. Como no 11.2.1, o Console fica alguns segundos sem responder enquanto o node 1 está parado.
 
### 11.3.5 - Laboratório: atualizando o Kibana
 
O Kibana não tem várias instâncias no curso, então ele fica fora do ar por um ou dois minutos. Pare o Kibana pelo procedimento do capítulo 7.3.1. Como `root`:
 
```bash
pkill -f "kibana"
sleep 5
ps aux | grep -i [k]ibana
```
 
Guarde a instalação antiga, instale a nova e copie a configuração e os dados. Como `elastic`:
 
```bash
su - elastic
mv /opt/elastic/kibana /opt/elastic/backup-9.4.0/
cd /opt/elastic
tar zxf kibana-9.4.10-linux-x86_64.tar.gz
mv kibana-9.4.10 kibana
mkdir -p /opt/elastic/kibana/data /opt/elastic/kibana/logs
cp -a /opt/elastic/backup-9.4.0/kibana/config/. /opt/elastic/kibana/config/
cp -a /opt/elastic/backup-9.4.0/kibana/data/. /opt/elastic/kibana/data/
```
 
A pasta `config` traz o `kibana.yml`, com o endereço do cluster. A pasta `data` guarda o certificado do cluster, gravado quando o Kibana foi cadastrado no capítulo 2, e a identificação da instalação.
 
Inicie o Kibana e volte ao `root`:
 
```bash
cd /opt/elastic/kibana
nohup ./bin/kibana > /dev/null 2>&1 &
```
 
```bash
ps aux | grep -i [k]ibana
curl -I http://localhost:5601
exit
```
 
Na primeira inicialização depois da atualização, o Kibana atualiza os próprios dados no Elasticsearch, e pode levar um ou dois minutos a mais.
 
### 11.3.6 - Conferindo o resultado
 
1. No Console, os três nodes na versão nova:
 
```http
GET /_cat/nodes?v&h=name,version,master
```
 
2. No Kibana, abra o menu de ajuda (o ícone **?** no canto superior direito): a versão mostrada deve ser a **9.4.10**
3. Abra o dashboard `Análise de Voos` e o Discover: os dados continuam lá
4. Em **Stack Monitoring**, o Metricbeat do 8.9 continua enviando os dados, ainda na 9.4.0
 
Quando tudo estiver conferido, a pasta `/opt/elastic/backup-9.4.0` pode ser apagada para liberar espaço. Em produção, ela costuma ser mantida até a próxima janela de manutenção.
 
### Solução de problemas
 
| Sintoma | Verificação |
|---|---|
| O node não sobe depois da troca | O log em `/opt/elastic/elastic-node3/logs/cluster-lab.log`. Confira se as pastas `config` e `data` foram copiadas |
| O node não sobe depois do `path.repo` | Uma linha `path.repo` repetida no `elasticsearch.yml`: deixe só uma |
| O cluster fica amarelo e não volta ao verde | Confira se o Passo 5 foi feito: sem ele, as réplicas não são alocadas |
| O Kibana não abre | O `kibana.yml` foi copiado? Confira o log em `/opt/elastic/kibana/logs/kibana.log` |
| `Kibana server is not ready yet` | O Kibana está atualizando os próprios dados. Aguarde dois minutos e atualize |
