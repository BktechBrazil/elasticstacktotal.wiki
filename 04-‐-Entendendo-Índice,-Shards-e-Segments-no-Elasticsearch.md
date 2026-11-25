## 4.1 - Fundamentos: índices, shards e segments
 
### Índice
 
Um índice no Elasticsearch é uma coleção de documentos com características semelhantes. Cada índice é identificado por um nome único e é a unidade principal de armazenamento e consulta. Em um cluster, é possível ter quantos índices forem necessários — por exemplo, um para logs de aplicação, outro para dados de clientes, outro para eventos de segurança.
 
### Shards
 
Para distribuir os dados horizontalmente entre os nodes do cluster, o Elasticsearch divide cada índice em partes menores chamadas **shards**. Cada shard é, na prática, uma instância independente do Lucene — com sua própria estrutura de dados e capacidade de executar buscas de forma autônoma.
 
Essa divisão permite que o Elasticsearch processe operações em paralelo e distribua a carga entre múltiplos nodes, o que melhora tanto o desempenho quanto a disponibilidade.
 
Existem dois tipos de shard:
 
- **Primary shards**: o número de primary shards é definido no momento da criação do índice e **não pode ser alterado depois**. Escolher esse número com cuidado é importante — shards demais geram overhead de gerenciamento, shards de menos limitam a capacidade de escalar.
- **Replica shards**: cópias dos primary shards, armazenadas em nodes diferentes. Servem para alta disponibilidade (se um node falhar, as réplicas garantem que os dados continuem acessíveis) e para aumentar o throughput de leitura, já que as buscas podem ser distribuídas entre primários e réplicas.
 
### Segments
 
Dentro de cada shard, os dados são organizados em estruturas chamadas **segments**. Um segment é um índice invertido imutável — a estrutura central usada pelo Lucene para armazenar e recuperar documentos.
 
Quando novos documentos são indexados, eles passam por três etapas:
 
1. **Buffer de memória**: o documento é escrito primeiro em um buffer em memória (o translog garante durabilidade em caso de falha antes da escrita em disco).
2. **Novo segment**: periodicamente, o buffer é descarregado para um novo segment em disco. Esse segment é imutável — para atualizar ou deletar um documento, o Elasticsearch marca o documento antigo como deletado e escreve uma nova versão em um segment diferente.
3. **Merge**: com o tempo, o Elasticsearch mescla segments pequenos em segmentos maiores. Durante esse processo, documentos marcados como deletados são descartados definitivamente, liberando espaço em disco.
 
![Elasticsearch Indexing Process](https://miro.medium.com/v2/resize:fit:1400/1*vqjpyFZnYbHSauBJ1fGaug.png)
 
*Fonte: Medium — Luis Sena*
 
Entender esse ciclo é essencial para ajustar o comportamento de indexação, controlar o uso de memória e disco, e otimizar o desempenho de buscas em diferentes cargas de trabalho.
 
### Distribuição de documentos nos Shards
 
Quando um documento é indexado, o Elasticsearch precisa decidir em qual shard primário ele será armazenado. Essa decisão é feita por uma fórmula de roteamento baseada no `_id` do documento:
 
```
shard = hash(_id) % number_of_primary_shards
```
 
O Elasticsearch calcula o hash do `_id` e divide pelo número de primary shards — o resto da divisão determina o shard destino. Isso garante uma distribuição uniforme dos documentos entre os shards sem necessidade de coordenação central.
 
**Consequências práticas:**
 
- O número de primary shards não pode ser alterado depois da criação do índice, porque mudar esse número alteraria o resultado da fórmula — os documentos já indexados nunca seriam encontrados
- É possível definir um roteamento customizado usando um campo específico no lugar do `_id` — útil para garantir que documentos relacionados fiquem no mesmo shard e otimizar buscas que sempre filtram por aquele campo
 
### Tamanho e quantidade de Shards — orientações práticas
 
Escolher o número correto de shards é uma das decisões mais importantes ao criar um índice. Tanto poucos quanto muitos shards causam problemas:
 
**Problemas com poucos shards:**
- Shards muito grandes ficam lentos para buscar e demoram muito para se recuperar após uma falha de node
- Limita a capacidade de paralelizar operações de busca
 
**Problemas com muitos shards:**
- Cada shard consome memória do cluster (heap do master node e metadados)
- Um número excessivo de shards pequenos gera mais overhead de coordenação do que ganho de performance
 
**Referências práticas recomendadas pela Elastic:**
 
| Parâmetro | Referência |
|-----------|-----------|
| Tamanho ideal por shard | Entre **10 GB e 50 GB** para a maioria dos casos de uso |
| Tamanho máximo recomendado por shard | **50 GB** — acima disso, recovery e merge ficam lentos |
| Número máximo de documentos por shard | Aproximadamente **200 milhões de documentos** |
| Shards por GB de heap do node | No máximo **20 shards por GB de heap** |
 
> **Exemplo prático**: se você espera ter um índice de 100 GB, o ideal é criar entre 2 e 10 shards primários. Se o índice vai crescer ao longo do tempo via rollover (como em logs), mantenha cada índice gerado pelo rollover entre 10 GB e 50 GB ajustando as condições de rollover no ILM.
 
### Laboratório: observando segments

Este laboratório mostra o ciclo de vida dos segments em um índice pequeno. Execute no **Kibana Dev Tools**.

**Criar um índice com um shard e sem réplicas:**

```json
PUT /segmentos_lab
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}
```

**Inserir três documentos e forçar um refresh:**

```json
POST /_bulk
{ "index" : { "_index" : "segmentos_lab", "_id" : "1" } }
{ "produto": "teclado", "preco": 150 }
{ "index" : { "_index" : "segmentos_lab", "_id" : "2" } }
{ "produto": "mouse", "preco": 80 }
{ "index" : { "_index" : "segmentos_lab", "_id" : "3" } }
{ "produto": "monitor", "preco": 900 }
```

```json
POST /segmentos_lab/_refresh
```

> O refresh transforma o buffer de memória em um segment pesquisável. Por padrão, ele acontece a cada segundo; aqui ele é forçado para o resultado ser imediato.

**Ver os segments do índice:**

```json
GET /_cat/segments/segmentos_lab?v
```

> Um segment, com `docs.count` igual a 3.

**Inserir mais dois documentos, fazer refresh e ver de novo:**

```json
POST /_bulk
{ "index" : { "_index" : "segmentos_lab", "_id" : "4" } }
{ "produto": "headset", "preco": 300 }
{ "index" : { "_index" : "segmentos_lab", "_id" : "5" } }
{ "produto": "webcam", "preco": 250 }
```

```json
POST /segmentos_lab/_refresh
```

```json
GET /_cat/segments/segmentos_lab?v
```

> Dois segments: o primeiro continua com 3 documentos, porque segments são imutáveis, e o novo tem 2.

**Apagar um documento:**

```json
DELETE /segmentos_lab/_doc/1
```

```json
POST /segmentos_lab/_refresh
```

```json
GET /_cat/segments/segmentos_lab?v
```

> O documento não sai do segment: a coluna `docs.deleted` passa a 1 no primeiro segment.

**Forçar o merge em um único segment:**

```json
POST /segmentos_lab/_forcemerge?max_num_segments=1
```

```json
GET /_cat/segments/segmentos_lab?v
```

> Um único segment com 4 documentos e `docs.deleted` igual a 0: o merge descartou o documento apagado. Se `docs.deleted` ainda aparecer com 1, aguarde cerca de 30 segundos e repita o `_forcemerge`: logo após a exclusão, o Elasticsearch pode reter a operação por alguns instantes. Em produção, o `_forcemerge` é indicado apenas para índices que não recebem mais escrita.

**Confirmar que o número de primários não pode ser alterado:**

```json
PUT /segmentos_lab/_settings
{
  "index": {
    "number_of_shards": 2
  }
}
```

> O Elasticsearch recusa a alteração com um erro `illegal_argument_exception`, porque `number_of_shards` não é uma configuração dinâmica. É a consequência prática da fórmula de roteamento vista acima.

---
 
## 4.2 - Alocação e roteamento de shards
 
A alocação de shards define como o Elasticsearch distribui os shards entre os nodes do cluster. O Elasticsearch faz isso automaticamente, mas oferece controles granulares para situações específicas.
 
### Alocação em nível de cluster
 
Controla o comportamento geral de alocação de shards em todo o cluster. É útil durante janelas de manutenção para evitar movimentação desnecessária de shards.
 
### Alocação baseada em disco
 
O Elasticsearch monitora o uso de disco de cada node e toma decisões de alocação com base em três marcas d'água (watermarks):
 
- **Low watermark**: quando atingida, o node para de receber novos shards por alocação. Não afeta shards já existentes.
- **High watermark**: quando atingida, o Elasticsearch começa a mover shards existentes para outros nodes com mais espaço disponível.
- **Flood stage**: situação crítica — o Elasticsearch bloqueia a indexação nos índices alocados nesse node para evitar corrupção de dados.
 
### Alocação por atributos — Shard Allocation Awareness
 
Permite que o Elasticsearch considere atributos personalizados dos nodes na hora de distribuir shards. O caso de uso mais comum é **rack awareness** — garantir que primary e replica shards de um mesmo índice fiquem em racks físicos diferentes, de forma que uma falha de rack não derrube todos os dados ao mesmo tempo.
 
### Alocação baseada em filtros
 
Permite incluir ou excluir nodes específicos da alocação usando atributos como nome do node, endereço IP ou atributos personalizados. Útil para retirar um node de produção gradualmente ou direcionar índices específicos para hardware determinado.
 
### Arquitetura Hot-Warm-Cold-Frozen
 
Uma estratégia de gerenciamento de dados que categoriza nodes e índices em "temperaturas" com base na frequência de acesso:
 
| Tier | Hardware típico | Para que serve |
|------|----------------|----------------|
| **Hot** | SSDs de alto desempenho | Dados ativos: indexação constante e buscas frequentes |
| **Warm** | HDDs ou SSDs de médio desempenho | Dados recentes mas menos acessados, principalmente leitura |
| **Cold** | Storage mais barato | Dados raramente consultados, recuperação mais lenta aceitável |
| **Frozen** | Object storage (ex: S3, GCS) | Dados históricos via searchable snapshots, acesso muito esporádico |
 
Essa arquitetura é a base do **ILM (Index Lifecycle Management)**, abordado na Seção 5, que automatiza a transição dos dados entre os tiers ao longo do tempo.
 
![Hot-Warm-Cold Architecture](https://lh3.googleusercontent.com/pm7x4Seh65ogp117YbxthNnhpKuroCdFETcovv1ezilHVFdn6Gpl-AB_h7HiLsfYaRzm5FQ8Z6uWWIHX7LXMpiU2Aa-s_QdPD4TMxTa6sL9jacPfB0jXdksSI-FKTfBFA_ncuDAC)
 
*Fonte: Opster — ILM: Manage the index lifecycle*
 
### Capacity Planning — como estimar a capacidade do cluster
 
Antes de provisionar um cluster para produção, é necessário estimar o volume de dados que ele vai armazenar e processar. Um sizing incorreto resulta em cluster subdimensionado (com degradação de performance) ou superdimensionado (com custo desnecessário).
 
**Passo 1 — Estimar o volume de dados em disco:**
 
```
Volume total = tamanho_medio_por_doc × docs_por_dia × dias_de_retencao × fator_de_indice
```
 
- `tamanho_medio_por_doc`: tamanho médio de cada documento já indexado (use `_cat/indices` para medir em um ambiente de teste)
- `docs_por_dia`: número estimado de documentos ingeridos por dia
- `dias_de_retencao`: por quantos dias os dados precisam ficar disponíveis
- `fator_de_indice`: o Elasticsearch indexa os dados e mantém estruturas auxiliares — o tamanho em disco costuma ser **1,5x a 2x** o tamanho dos dados brutos
 
**Exemplo:** 10.000 documentos/dia × 1 KB por documento × 90 dias × 1,5 = **~1,35 GB**
 
**Passo 2 — Calcular o disco necessário com réplicas:**
 
```
Disco total = Volume total × (1 + número_de_réplicas)
```
 
Com 1 réplica: `1,35 GB × 2 = ~2,7 GB`
 
**Passo 3 — Estimar a memória (heap) necessária:**
 
A regra da Elastic é: no máximo **20 shards por GB de heap**. Um node com 4 GB de heap comporta até 80 shards (20 × 4). Se o cluster terá 100 shards, são necessários pelo menos 2 nodes com 4 GB de heap (100 ÷ 80 = 1,25, arredondado para cima) apenas para gerenciar os shards sem pressão de memória.
 
**Passo 4 — Definir o perfil de carga:**
 
O dimensionamento muda dependendo do perfil de uso:
 
| Perfil | Característica | Onde investir |
|--------|---------------|---------------|
| **Ingestão intensiva** | Alto volume de escrita, poucas buscas | Mais nodes hot, SSDs rápidos, heap generoso |
| **Consulta intensiva** | Muitas buscas simultâneas, pouca escrita | Mais réplicas, mais nodes data, memória RAM para cache do Lucene |
| **Misto** | Equilíbrio entre escrita e leitura | Arquitetura Hot-Warm com separação clara de tiers |
 
**Exercício completo de capacity planning:**

Uma aplicação gera **5 milhões de logs por dia**, com **800 bytes** em média por documento. Os logs ficam **30 dias** disponíveis, com **1 réplica**, e o fator de índice estimado é **1,5**. Cada node tem **4 GB de heap**.

| Passo | Cálculo | Resultado |
|-------|---------|-----------|
| Volume por dia | 5.000.000 × 800 bytes × 1,5 | ~6 GB por dia |
| Volume total | 6 GB × 30 dias | ~180 GB |
| Disco com réplica | 180 GB × (1 + 1) | ~360 GB |
| Disco com folga | 360 GB ÷ 0,85 (low watermark) | ~424 GB |
| Shards por índice diário | 6 GB por dia: abaixo de 10 GB | 1 primário + 1 réplica |
| Shards no cluster | 30 índices × 2 shards | 60 shards |
| Heap mínimo | 60 shards ÷ 20 shards por GB | 3 GB de heap no total |

> A folga de disco considera o low watermark: acima de 85% de uso, o node deixa de receber novos shards. Com índices diários de 6 GB, um primário por índice basta; se o volume diário passar de 50 GB, o índice diário precisa de mais primários ou de rollover por tamanho, tema do ILM.

> **Referência oficial**: [elastic.co/docs/deploy-manage/production-guidance/sizing-and-capacity-planning](https://www.elastic.co/docs/deploy-manage/production-guidance/sizing-and-capacity-planning)
 
---
 
## 4.3 - Laboratório 1: configurações de alocação de shards
 
Todos os comandos abaixo devem ser executados no **Kibana Dev Tools**.
 
### 1. Alocação de shards em nível de cluster
 
**Desativar a alocação de shards** (útil durante manutenção):
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "none"
  }
}
```
 
**Observar o efeito da alocação desativada:**

Com a alocação desativada (`none`), nem os shards de um índice novo são alocados. Antes de reativar, crie um índice de teste:

```json
PUT /teste_alocacao
```

> A resposta demora cerca de 30 segundos e retorna `"acknowledged" : true` com `"shards_acknowledged" : false`: o índice foi criado, mas nenhum shard pôde ser iniciado. É o comportamento esperado.

```json
GET /_cat/shards/teste_alocacao?v
```

> Os shards aparecem como `UNASSIGNED`, e o cluster fica red, porque nem o primário pôde ser alocado.

Para descobrir o motivo de um shard não estar alocado, use a API de explicação, indicando o shard primário:

```json
GET /_cluster/allocation/explain
{
  "index": "teste_alocacao",
  "shard": 0,
  "primary": true
}
```

> A resposta indica que a alocação está desativada pela configuração `cluster.routing.allocation.enable`. Depois de reativar a alocação com `all`, repita o `GET /_cat/shards/teste_alocacao?v`: os shards passam a `STARTED`.

**Reativar a alocação de shards:**
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "all"
  }
}
```
 
> Sempre use `persistent` em vez de `transient` ao alterar configurações de cluster. Settings transient são fortemente desaconselhados a partir do Elasticsearch 8.x — se o cluster se tornar instável, eles podem ser perdidos, deixando o cluster em um estado inesperado.
 
### 2. Alocação baseada em disco
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": "85%",
    "cluster.routing.allocation.disk.watermark.high": "90%",
    "cluster.routing.allocation.disk.watermark.flood_stage": "95%"
  }
}
```
 
Significado de cada watermark:
 
- **`low` (85%)**: o node para de receber novos shards por realocação automática quando o uso de disco atinge esse valor.
- **`high` (90%)**: o Elasticsearch começa a mover shards existentes para nodes com mais espaço.
- **`flood_stage` (95%)**: a indexação é bloqueada nos índices alocados nesse node. O índice fica em modo read-only automaticamente.
 
Para restaurar os valores padrão:
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": null,
    "cluster.routing.allocation.disk.watermark.high": null,
    "cluster.routing.allocation.disk.watermark.flood_stage": null
  }
}
```
 
### 3. Shard Allocation Awareness
 
**Passo 1 — Adicionar o atributo de datacenter no `elasticsearch.yml` de cada node:**
 
No `elastic-node1`:
```yaml
node.attr.datacenter: datacenter1
```
 
No `elastic-node2`:
```yaml
node.attr.datacenter: datacenter1
```
 
No `elastic-node3`:
```yaml
node.attr.datacenter: datacenter2
```
 
Reinicie cada node após a alteração.
 
**Passo 2 — Verificar os atributos aplicados:**
 
```json
GET /_cat/nodeattrs?v
```
 
A saída deve mostrar o atributo `datacenter` configurado para cada node.
 
**Passo 3 — Ativar a consciência de alocação via API:**
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": "datacenter"
  }
}
```
 
O Elasticsearch passa a considerar o atributo `datacenter` na distribuição de shards — tentando garantir que primary e replica de um mesmo índice fiquem em datacenters diferentes.
 
**Forçar a consciência de alocação** (quando não for possível equilibrar, o Elasticsearch prefere deixar a réplica unassigned a colocá-la no mesmo datacenter que o primário):
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.force.datacenter.values": "datacenter1,datacenter2"
  }
}
```
 
### 4. Filtragem de alocação em nível de cluster
 
> Antes de executar essa etapa, desfaça as configurações de awareness:
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": null,
    "cluster.routing.allocation.awareness.force.datacenter.values": null
  }
}
```
 
**Excluir um node específico da alocação** (por nome):
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": "node3"
  }
}
```
 
O Elasticsearch moverá os shards alocados no `node3` para os outros nodes e não alocará novos shards nele. Isso é útil para retirar um node de produção sem downtime.
 
**Verificar a distribuição atual de shards:**
 
```json
GET /_cat/allocation?v
```
 
**Remover a restrição após o exercício:**
 
```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": null
  }
}
```
 
---
 
## 4.4 - Laboratório 2: arquitetura Hot-Warm-Cold
 
Neste laboratório vamos configurar cada node do cluster com um tier diferente e verificar como o Elasticsearch direciona a alocação de shards com base nessa configuração.
 
> Os caminhos abaixo usam os nomes de diretório definidos na Seção 2 (`elastic-node1`, `elastic-node2`, `elastic-node3`). Ajuste conforme o ambiente do lab.
 
### Configurando os nodes
 
**Node 1 — Hot:**
 
```bash
cd /opt/elastic/elastic-node1
vi config/elasticsearch.yml
```
 
Adicione a linha:
 
```yaml
node.roles: [master, data_content, ingest, data_hot]
```
 
**Node 2 — Warm:**
 
```bash
cd /opt/elastic/elastic-node2
vi config/elasticsearch.yml
```
 
Adicione a linha:
 
```yaml
node.roles: [master, data_content, ingest, data_warm]
```
 
**Node 3 — Cold:**
 
```bash
cd /opt/elastic/elastic-node3
vi config/elasticsearch.yml
```
 
Adicione a linha:
 
```yaml
node.roles: [master, data_content, ingest, data_cold]
```
 
**Reiniciando os nodes** após as alterações:
 
```bash
# Parando
kill $(cat /opt/elastic/elastic-node1/pid)
kill $(cat /opt/elastic/elastic-node2/pid)
kill $(cat /opt/elastic/elastic-node3/pid)
 
# Iniciando
cd /opt/elastic/elastic-node1 && ./bin/elasticsearch -p pid -d
cd /opt/elastic/elastic-node2 && ./bin/elasticsearch -p pid -d
cd /opt/elastic/elastic-node3 && ./bin/elasticsearch -p pid -d
```
 
**Verificar os roles de cada node:**
 
```json
GET /_cat/nodes?v&h=name,node.role,ip
```
 
### Criação de índices e movimentação entre tiers
 
**Criar um índice alocado no tier hot:**
 
```json
PUT /hot_index
{
  "settings": {
    "index.routing.allocation.include._tier_preference": "data_hot"
  }
}
```
 
**Verificar onde os shards foram alocados:**
 
```json
GET /_cat/shards/hot_index?v
```
 
> O índice fica yellow: a réplica não pode ficar no mesmo node do primário, e só existe um node em cada tier. Para o laboratório, a réplica pode ser removida:

```json
PUT /hot_index/_settings
{
  "index.number_of_replicas": 0
}
```

```json
GET /_cat/indices/hot_index?v
```

> Com zero réplicas, o índice volta a green. Em produção, cada tier tem pelo menos dois nodes, justamente para abrigar as réplicas.

**Mover o índice para o tier warm:**
 
```json
PUT /hot_index/_settings
{
  "index.routing.allocation.include._tier_preference": "data_warm"
}
```
 
```json
GET /_cat/shards/hot_index?v
```
 
**Mover o índice para o tier cold:**
 
```json
PUT /hot_index/_settings
{
  "index.routing.allocation.include._tier_preference": "data_cold"
}
```
 
```json
GET /_cat/shards/hot_index?v
```
 
### Restaurando a configuração padrão dos nodes
 
Ao final do laboratório, remova o parâmetro `node.roles` do `elasticsearch.yml` de cada node para retornar à configuração padrão (todos os roles ativos).
 
> **Por que remover e não comentar?** Deixar o parâmetro comentado pode gerar confusão — se alguém descomentar acidentalmente, o node assume os roles configurados. Remover a linha é mais claro e garante que o Elasticsearch use seus defaults.
 
```bash
cd /opt/elastic/elastic-node1 && vi config/elasticsearch.yml
# Remova a linha: node.roles: [master, data_content, ingest, data_hot]
 
cd /opt/elastic/elastic-node2 && vi config/elasticsearch.yml
# Remova a linha: node.roles: [master, data_content, ingest, data_warm]
 
cd /opt/elastic/elastic-node3 && vi config/elasticsearch.yml
# Remova a linha: node.roles: [master, data_content, ingest, data_cold]
```
 
Reinicie os nodes após a alteração:
 
```bash
kill $(cat /opt/elastic/elastic-node1/pid)
kill $(cat /opt/elastic/elastic-node2/pid)
kill $(cat /opt/elastic/elastic-node3/pid)
 
cd /opt/elastic/elastic-node1 && ./bin/elasticsearch -p pid -d
cd /opt/elastic/elastic-node2 && ./bin/elasticsearch -p pid -d
cd /opt/elastic/elastic-node3 && ./bin/elasticsearch -p pid -d
```
 
**Verificar que o cluster voltou ao estado normal:**
 
```json
GET /_cat/nodes?v
GET /_cat/health?v
```