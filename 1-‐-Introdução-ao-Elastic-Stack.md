## 1.1 - História, evolução e futuro
 
O Elastic Stack, anteriormente conhecido como ELK Stack, é uma coleção de produtos da Elastic que, juntos, formam uma solução para busca, análise e visualização de dados em escala. Ao longo dos anos, a stack cresceu significativamente — tanto em produtos quanto em casos de uso — e segue em evolução contínua, com foco crescente em inteligência artificial, busca vetorial e integração com modelos de linguagem.
 
### A história por trás do Elasticsearch: de um projeto pessoal à referência global em indexação
 
O Elasticsearch teve um início improvável. Sua história está diretamente ligada à trajetória de Shay Banon, desenvolvedor e fundador da Elastic.
 
**O início**
 
Por volta de 2004, Shay Banon estava em Londres acompanhando sua esposa, que estudava culinária. Para facilitar a busca nas receitas que ela colecionava, ele decidiu construir um sistema de busca usando o Apache Lucene. O resultado foi o **Compass**, um motor de busca baseado em Lucene que funcionava, mas tinha limitações sérias de escalabilidade e distribuição.
 
Anos depois, Banon reescreveu o projeto do zero. Em fevereiro de **2010**, lançou publicamente o **Elasticsearch** — distribuído, com API REST, formato JSON e pensado para escalar horizontalmente desde o começo. Em duas semanas, o projeto estava sendo usado em mais de 100 países.
 
**O nascimento da empresa**
 
Em **2012**, o Elasticsearch já tinha uma comunidade ativa e uso em produção em diversas empresas. Em **2014**, Shay Banon, junto com Uri Boness, Steven Schuurman e Simon Willnauer, fundou oficialmente a **Elastic NV**. Nesse mesmo ano, o Logstash e o Kibana passaram a integrar o portfólio oficial da empresa, consolidando o que ficou conhecido como **ELK Stack**.
 
Em **2018**, a Elastic abriu capital na NYSE, levantando cerca de 252 milhões de dólares em seu IPO.
 
**Fatores de adoção**
 
Alguns fatores explicam a rápida adoção do Elasticsearch:
 
- **API REST + JSON**: eliminou a curva de aprendizado de SDKs proprietários. Qualquer linguagem consegue interagir com o cluster via HTTP.
- **Distribuição nativa**: sharding e replicação são parte do design central, não um recurso adicionado depois.
- **Schema flexível**: índices aceitam documentos JSON sem um esquema rígido pré-definido, o que acelera o desenvolvimento.
- **Comunidade ativa**: o modelo open source trouxe contribuições externas e gerou um ecossistema amplo de plugins, integrações e documentação.
 
**Principais aplicações**
 
O Elasticsearch é utilizado em cenários bastante distintos:
 
- **Tecnologia da Informação**: monitoramento de infraestrutura, centralização de logs, análise de segurança (SIEM)
- **Finanças**: detecção de fraudes, análise de risco, compliance
- **Varejo e e-commerce**: busca de produtos, personalização de experiências, análise de comportamento
- **Saúde**: análise de dados clínicos, pesquisa médica, monitoramento de pacientes
 
**Linha do tempo de versões**
 
| Versão | Ano  | Principais mudanças |
|--------|------|---------------------|
| 1.x    | 2014 | Primeira versão estável com suporte a clustering e API consolidada |
| 2.x    | 2015 | Melhorias de desempenho, estabilidade e comportamento de shards |
| 5.x    | 2016 | Unificação de versões da stack (ES, Kibana, Logstash e Beats passam a ter o mesmo número) |
| 6.x    | 2017 | Remoção de múltiplos tipos por índice, melhorias de performance e segurança |
| 7.x    | 2019 | Remoção dos tipos (mapping types), segurança básica gratuita, novo algoritmo de eleição de master |
| 8.x    | 2022 | Segurança habilitada por padrão, autoconfiguration de TLS, busca vetorial nativa (k-NN) |
| 8.14   | 2024 | Versão atual na data deste material |
 
> **Nota**: a partir do Elasticsearch 8.0, a segurança está habilitada por padrão — TLS no transport layer, autenticação e autorização ativas sem configuração adicional. Isso representa uma mudança importante em relação às versões 7.x e anteriores.
 
---
 
### Fundadores do Elasticsearch, Logstash e Kibana
 
#### Elasticsearch
 
Criado por **Shay Banon** em 2010. Antes do Elasticsearch, Banon havia desenvolvido o Compass — um motor de busca baseado em Lucene — mas as limitações de escalabilidade do projeto o levaram a construir algo novo do zero, distribuído e acessível via API REST.
 
#### Logstash
 
Criado por **Jordan Sissel** em 2009 como projeto pessoal para facilitar o gerenciamento de logs. O Logstash surgiu de forma independente do Elasticsearch, mas a combinação dos dois logo se mostrou poderosa — e a integração com o Kibana completou o que viria a ser chamado de ELK Stack.
 
#### Kibana
 
Criado por **Rashid Khan** em 2013. O objetivo inicial era simples: oferecer uma interface gráfica para visualizar os dados indexados pelo Elasticsearch. O projeto evoluiu rapidamente e se tornou uma plataforma completa de análise e gestão da stack.
 
---
 
### Fundadores da Elastic NV
 
A Elastic NV foi fundada oficialmente em 2014 por quatro pessoas:
 
- **Shay Banon** — criador do Elasticsearch, assumiu o papel de CTO da empresa.
- **Steven Schuurman** — primeiro CEO da Elastic, responsável pela estratégia de negócios e crescimento inicial.
- **Uri Boness** — contribuiu para o desenvolvimento técnico inicial e para a formação da empresa.
- **Simon Willnauer** — um dos principais contribuidores do Apache Lucene, trouxe expertise técnica profunda para o núcleo do Elasticsearch.
 
---
 
## 1.2 - Produtos que compõem o Elastic Stack
 
### Elasticsearch
 
Elasticsearch é o núcleo da stack: um mecanismo de busca e análise distribuído, baseado no Apache Lucene. Armazena dados no formato JSON, indexa documentos automaticamente e oferece uma API REST para operações de busca, inserção, atualização e deleção. É projetado para escalar horizontalmente — quanto mais nodes no cluster, maior a capacidade de armazenamento e throughput.
 
### Kibana
 
Kibana é a interface gráfica do Elastic Stack. Permite explorar dados armazenados no Elasticsearch, criar visualizações, dashboards e relatórios, além de servir como ponto central de gerenciamento da stack — incluindo configuração de segurança, ILM, index templates e monitoramento do cluster.
 
### Beats
 
Beats são agentes leves instalados diretamente nos servidores e endpoints para coleta de dados. Cada Beat é especializado em um tipo de dado: logs, métricas, tráfego de rede, eventos de auditoria, disponibilidade de serviços. Os dados coletados podem ser enviados diretamente ao Elasticsearch ou roteados pelo Logstash para processamento adicional.
 
Os principais tipos de Beat são:
 
| Beat | Finalidade |
|------|------------|
| Filebeat | Coleta de logs de arquivos e serviços |
| Metricbeat | Métricas de sistema e serviços (CPU, memória, disco, serviços como Nginx, MySQL etc.) |
| Packetbeat | Análise de tráfego de rede |
| Auditbeat | Eventos de auditoria do sistema operacional |
| Winlogbeat | Logs de eventos do Windows (Event Log) |
| Heartbeat | Monitoramento de disponibilidade (uptime) de serviços |
 
### Logstash
 
Logstash é um pipeline de processamento de dados com três estágios: **input** (coleta de dados de diversas fontes), **filter** (transformação, enriquecimento e parsing) e **output** (envio para o destino, tipicamente o Elasticsearch). É mais pesado que os Beats, mas oferece capacidade de transformação muito mais sofisticada — parsing com grok, enriquecimento com GeoIP, joins via translate, entre outros.
 
### Elastic Observability
 
Elastic Observability é a solução da Elastic para monitoramento de aplicações e infraestrutura. Unifica três fontes de dados em uma única plataforma: **logs**, **métricas** e **traces** (rastreamento de requisições via APM). Essa convergência permite correlacionar eventos de diferentes origens para diagnosticar problemas com mais contexto e velocidade.
 
### Elastic Security
 
Elastic Security é a plataforma SIEM e de proteção de endpoints da Elastic. Combina análise de logs, detecção de ameaças com machine learning, inteligência de ameaças (threat intelligence) e resposta a incidentes em uma interface integrada ao Kibana. Suporta a ingestão de eventos de diversas fontes — firewalls, EDRs, servidores, identidade — e oferece regras de detecção baseadas no framework MITRE ATT&CK.
 
### Elastic Cloud Enterprise (ECE)
 
Elastic Cloud Enterprise permite implantar e gerenciar o Elastic Stack em infraestrutura própria (on-premise ou cloud privada), com o mesmo nível de automação da Elastic Cloud gerenciada. Através de uma interface centralizada, é possível criar, configurar, escalar e monitorar múltiplos clusters de Elasticsearch e Kibana.
 
### Elastic Cloud on Kubernetes (ECK)
 
Elastic Cloud on Kubernetes é o operador oficial da Elastic para ambientes Kubernetes. Automatiza o ciclo de vida dos componentes do Elastic Stack — deploy, upgrade, scaling, configuração de TLS e gestão de usuários — usando os mecanismos nativos do Kubernetes (Custom Resource Definitions e controllers).
 
---
 
## 1.3 - Licenças da Elastic e subscrições
 
Historicamente, o Elasticsearch e o Kibana foram distribuídos sob a licença **Apache 2.0**, que permite uso, modificação e redistribuição sem restrições relevantes para a maioria dos casos de uso.
 
### Mudança de licenciamento em 2021
 
Em janeiro de 2021, a Elastic migrou o Elasticsearch e o Kibana para duas novas licenças:
 
- **Elastic License v2 (ELv2)**: permite uso, modificação e distribuição, mas proíbe a oferta do software como serviço gerenciado para terceiros sem um acordo com a Elastic.
- **Server Side Public License (SSPL)**: similar em objetivo — quem oferece o software como serviço precisa disponibilizar publicamente o código-fonte de toda a infraestrutura envolvida.
 
A mudança foi motivada pelo comportamento da AWS, que desde 2015 oferecia o **Amazon Elasticsearch Service** — um serviço gerenciado baseado no Elasticsearch — sem contribuir para o desenvolvimento do projeto.
 
### O OpenSearch
 
A resposta da AWS foi criar o **OpenSearch**, um fork do Elasticsearch e Kibana na versão 7.10.2 (última sob Apache 2.0), lançado em 2021 e mantido pela AWS e pela comunidade. O OpenSearch continua sob Apache 2.0 e é uma alternativa real para quem precisa de liberdade total de redistribuição ou opera em ambiente AWS.
 
Para engenheiros e implementadores: a mudança de licença não impacta uso interno, desenvolvimento, análise de dados ou implementações para clientes. A restrição se aplica apenas a quem quer oferecer o Elasticsearch como um serviço para terceiros.
 
### Subscrições atuais
 
A Elastic reorganizou seu modelo de subscrições em 2023, simplificando as tiers anteriores (Basic, Gold, Platinum):
 
| Subscrição | Modelo | O que inclui |
|------------|--------|--------------|
| **Free & Open** | Self-managed, gratuito | Funcionalidades core do Elastic Stack, segurança básica (autenticação, TLS), alertas, dashboards |
| **Elastic Cloud** | Cloud gerenciada pela Elastic | Todos os recursos Enterprise + SLA, suporte, provisionamento automático |
| **Enterprise** | Licença on-premise ou cloud | Machine Learning avançado, Elastic Security (SIEM), Workplace Search, suporte dedicado |
 
> **Referência oficial**: [elastic.co/subscriptions](https://www.elastic.co/subscriptions)
 
---
 
## 1.4 - Conceitos fundamentais
 
Esta seção apresenta os conceitos centrais do Elasticsearch que serão aprofundados ao longo do curso. O objetivo aqui é construir o vocabulário básico antes de começar a trabalhar com a API e os dados.
 
### Documento
 
Um documento é a unidade básica de informação no Elasticsearch. É representado em JSON e equivale, em termos conceituais, a uma linha em uma tabela de banco de dados relacional.
 
```json
{
  "_id": "1",
  "host": "web-server-01",
  "status": 200,
  "method": "GET",
  "url": "/api/produtos",
  "response_time_ms": 43,
  "@timestamp": "2024-05-01T10:32:00Z"
}
```
 
Cada documento pertence a um índice e recebe um identificador único (`_id`), que pode ser gerado automaticamente pelo Elasticsearch ou definido na indexação.
 
### Índice
 
Um índice é uma coleção de documentos com estrutura e propósito semelhantes. É identificado por um nome em letras minúsculas e funciona como o principal ponto de acesso para busca e análise. Em linhas gerais, equivale a um banco de dados (ou a uma tabela, dependendo do modelo adotado) em um RDBMS.
 
> A analogia completa entre Elasticsearch e banco de dados relacional está detalhada na **Seção 2**.
 
### Busca
 
O Elasticsearch oferece dois modos principais de busca, que podem ser combinados:
 
- **Full-text search**: busca por relevância em campos de texto. Os documentos retornados recebem um **score** que indica o grau de correspondência com a query. Ideal para buscas em descrições, mensagens de log, conteúdo de documentos.
- **Busca exata (filter context)**: retorna documentos que satisfazem uma condição exata, sem calcular score. Mais eficiente que o full-text search e com resultados cacheados. Indicada para filtros por status, datas, IPs, identificadores.
 
Na prática, a maioria das queries combina os dois: filtra primeiro (reduz o conjunto de documentos) e depois aplica full-text search (ranqueia os resultados).
 
### Agregações
 
Agregações permitem resumir e analisar conjuntos de dados diretamente no Elasticsearch, sem exportar os dados para outra ferramenta. O equivalente mais próximo no SQL seria uma combinação de `GROUP BY`, `COUNT`, `AVG` e funções de janela.
 
Existem dois tipos principais:
 
| Tipo | O que faz | Exemplos |
|------|-----------|---------|
| **Bucket** | Agrupa documentos em categorias | `terms`, `date_histogram`, `range`, `filters` |
| **Metric** | Calcula um valor sobre um conjunto de documentos | `avg`, `sum`, `min`, `max`, `cardinality`, `percentiles` |
 
As agregações podem ser aninhadas: é possível, por exemplo, agrupar por dia (`date_histogram`) e calcular a média de tempo de resposta (`avg`) dentro de cada grupo.
 
### Escalabilidade e resiliência
 
O Elasticsearch foi projetado para ser distribuído desde o início — não é uma funcionalidade adicionada depois, é parte do design central. Os dois mecanismos principais são:
 
**Sharding**: um índice pode ser dividido em múltiplos fragmentos chamados shards. Cada shard é uma instância independente do Lucene e pode ser armazenada em nodes diferentes do cluster. Isso permite que as operações de indexação e busca sejam executadas em paralelo, distribuindo a carga.
 
**Replicação**: cada shard primário pode ter uma ou mais cópias chamadas réplicas. As réplicas ficam em nodes diferentes do shard primário, o que garante que, se um node falhar, os dados ainda estejam disponíveis. Réplicas também participam das operações de busca, aumentando o throughput de leitura.
 
**Escalabilidade horizontal**: para aumentar a capacidade do cluster, basta adicionar novos nodes. O Elasticsearch redistribui os shards automaticamente entre os nodes disponíveis — sem downtime e sem intervenção manual.
 
> Os conceitos de sharding, replicação e alocação de shards são aprofundados na **Seção 4**.