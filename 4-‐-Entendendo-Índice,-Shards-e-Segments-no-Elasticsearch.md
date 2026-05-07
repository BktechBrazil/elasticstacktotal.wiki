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