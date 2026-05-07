## 1.1 - História, evolução e futuro
 
O Elastic Stack, anteriormente conhecido como ELK Stack, é uma coleção de produtos da Elastic que, juntos, formam uma solução para busca, análise e visualização de dados em escala. Ao longo dos anos, a stack cresceu significativamente — tanto em produtos quanto em casos de uso — e segue em evolução contínua, com foco crescente em inteligência artificial, busca vetorial e semântica, e integração com modelos de linguagem.
 
### A história por trás do Elasticsearch: de um projeto pessoal à referência global em indexação
 
O Elasticsearch teve um início improvável. Sua história está diretamente ligada à trajetória de Shay Banon, desenvolvedor e fundador da Elastic.
 
**O início**
 
Por volta de 2004, Shay Banon estava em Londres acompanhando sua esposa, que estudava culinária. Para facilitar a busca nas receitas que ela colecionava, ele construiu um sistema usando o Apache Lucene. O resultado foi o **Compass**, um motor de busca baseado em Lucene que funcionava, mas tinha limitações sérias de escalabilidade e distribuição.
 
Anos depois, Banon reescreveu o projeto do zero. Em fevereiro de **2010**, lançou publicamente o **Elasticsearch** — distribuído, com API REST, formato JSON e pensado para escalar horizontalmente desde o início. Em duas semanas, o projeto estava sendo usado em mais de 100 países.
 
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
- **Inteligência Artificial**: armazenamento e busca de embeddings vetoriais para aplicações RAG (Retrieval-Augmented Generation)
 
**Linha do tempo de versões**
 
| Versão | Ano  | Principais mudanças |
|--------|------|---------------------|
| 1.x    | 2014 | Primeira versão estável com suporte a clustering e API consolidada |
| 2.x    | 2015 | Melhorias de desempenho, estabilidade e comportamento de shards |
| 5.x    | 2016 | Unificação de versões da stack (ES, Kibana, Logstash e Beats passam a ter o mesmo número de versão) |
| 6.x    | 2017 | Remoção de múltiplos tipos por índice, melhorias de performance e segurança |
| 7.x    | 2019 | Remoção dos mapping types, segurança básica gratuita, novo algoritmo de eleição de master (sem Zen Discovery) |
| 8.x    | 2022 | Segurança habilitada por padrão, autoconfiguration de TLS, busca vetorial nativa (k-NN) |
| 9.0    | 2025 | Migração para Lucene 10, ES\|QL GA, busca vetorial com BBQ (Better Binary Quantization), EDOT GA, Entitlements substituem Java SecurityManager |
| 9.4    | 2025 | Versão atual. Workflows GA, Agent Builder, suporte nativo a Prometheus/PromQL, ES\|QL Views |
 
> **Referência oficial**: [elastic.co/docs/release-notes](https://www.elastic.co/docs/release-notes)
 
**Notas importantes sobre o Elasticsearch 9.x**
 
O salto da versão 8.x para a 9.x traz algumas mudanças que impactam diretamente operações e integrações:
 
- **Lucene 10**: o ES 9.0 migrou para o Lucene 10, que traz melhorias de performance em indexação paralela e otimizações para hardware moderno. Alguns comportamentos de analyzers mudaram (ex: o stemmer `german2` foi depreciado e unificado com `german`).
- **Entitlements**: o Java SecurityManager, depreciado desde o Java 17, foi removido definitivamente. O Elasticsearch 9.x usa seu próprio mecanismo de controle chamado Entitlements.
- **ES|QL**: a linguagem de consulta pipelines do Elasticsearch, introduzida no 8.x como preview, chegou ao status GA no 9.0 com suporte a JOIN, Views e integração com KQL.
- **Behavioral Analytics**: depreciado no 9.0 e será removido em versão futura.
- **Ciphers TLS**: suporte a ciphers `TLS_RSA_*` foi removido para deploys rodando em JDK 24. Clientes que usavam esses ciphers precisam atualizar a configuração de TLS.
 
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
 
Elasticsearch é o núcleo da stack: um mecanismo de busca e análise distribuído, baseado no Apache Lucene 10 (a partir da versão 9.x). Armazena dados no formato JSON, indexa documentos automaticamente e oferece uma API REST para operações de busca, inserção, atualização e deleção. A partir da versão 9.x, o Elasticsearch também funciona como banco de dados vetorial nativo, suportando busca semântica e k-NN diretamente, sem necessidade de ferramentas externas.
 
### Kibana
 
Kibana é a interface gráfica do Elastic Stack. Permite explorar dados armazenados no Elasticsearch, criar visualizações, dashboards e relatórios, além de servir como ponto central de gerenciamento da stack — incluindo configuração de segurança, ILM, index templates, monitoramento do cluster e, na versão 9.x, execução de queries ES|QL interativas e acesso ao Agent Builder.
 
### Beats
 
Beats são agentes leves instalados diretamente nos servidores e endpoints para coleta de dados. Cada Beat é especializado em um tipo de dado: logs, métricas, tráfego de rede, eventos de auditoria, disponibilidade de serviços. Os dados coletados podem ser enviados diretamente ao Elasticsearch ou roteados pelo Logstash para processamento adicional.
 
Os principais tipos de Beat são:
 
| Beat        | Finalidade |
|-------------|------------|
| Filebeat    | Coleta de logs de arquivos e serviços |
| Metricbeat  | Métricas de sistema e serviços (CPU, memória, disco, Nginx, MySQL etc.) |
| Packetbeat  | Análise de tráfego de rede |
| Auditbeat   | Eventos de auditoria do sistema operacional |
| Winlogbeat  | Logs de eventos do Windows (Event Log) |
| Heartbeat   | Monitoramento de disponibilidade (uptime) de serviços |
 
> **Nota 9.x**: o Elastic Agent, introduzido como alternativa centralizada aos Beats individuais, é o caminho recomendado em novas implementações. Ele gerencia múltiplas integrações a partir de uma única instalação, controlado via Fleet Server no Kibana. Os Beats continuam suportados, mas o foco de desenvolvimento da Elastic está no Elastic Agent.
 
### Logstash
 
Logstash é um pipeline de processamento de dados com três estágios: **input** (coleta de dados de diversas fontes), **filter** (transformação, enriquecimento e parsing) e **output** (envio para o destino, tipicamente o Elasticsearch). É mais pesado que os Beats, mas oferece capacidade de transformação muito mais sofisticada — parsing com grok, enriquecimento com GeoIP, roteamento condicional, múltiplos pipelines simultâneos.
 
### Elastic Agent e Fleet
 
O **Elastic Agent** é o agente unificado da Elastic, introduzido como alternativa de nova geração aos Beats individuais. Uma única instalação do Elastic Agent pode coletar logs, métricas, dados de segurança e eventos de rede, com todas as integrações gerenciadas centralmente via **Fleet Server** no Kibana. Em novas implementações que usam o Elasticsearch 9.x, o Elastic Agent é a abordagem recomendada.
 
### Elastic Observability
 
Elastic Observability é a solução da Elastic para monitoramento de aplicações e infraestrutura. Unifica três fontes de dados em uma única plataforma: **logs**, **métricas** e **traces** (rastreamento de requisições via APM). Na versão 9.x, a Elastic passou a adotar o padrão **OpenTelemetry** nativamente através do **EDOT** (Elastic Distributions of OpenTelemetry), que chegou ao status GA no 9.0. Isso permite coletar dados de observabilidade usando o padrão aberto OTel sem depender de agentes proprietários.
 
### Elastic Security
 
Elastic Security é a plataforma SIEM e de proteção de endpoints da Elastic. Combina análise de logs, detecção de ameaças com machine learning, inteligência de ameaças (threat intelligence) e resposta a incidentes em uma interface integrada ao Kibana. Na versão 9.x, inclui o **Attack Discovery** (GA no 9.0) — um recurso baseado em IA que agrupa e prioriza alertas automaticamente, reduzindo o tempo de triagem para analistas de segurança.
 
### Elastic Cloud Enterprise (ECE)
 
Elastic Cloud Enterprise permite implantar e gerenciar o Elastic Stack em infraestrutura própria (on-premise ou cloud privada), com o mesmo nível de automação da Elastic Cloud gerenciada. Através de uma interface centralizada, é possível criar, configurar, escalar e monitorar múltiplos clusters de Elasticsearch e Kibana.
 
### Elastic Cloud on Kubernetes (ECK)
 
Elastic Cloud on Kubernetes é o operador oficial da Elastic para ambientes Kubernetes. Automatiza o ciclo de vida dos componentes do Elastic Stack — deploy, upgrade, scaling, configuração de TLS e gestão de usuários — usando os mecanismos nativos do Kubernetes (Custom Resource Definitions e controllers). O ECK suporta o Elasticsearch 9.x a partir da versão 2.16 do operador.
 
### AutoOps
 
Introduzido como produto separado e disponibilizado gratuitamente a partir de 2025, o **AutoOps** é uma ferramenta de diagnóstico e recomendação operacional para clusters Elasticsearch. Monitora o cluster em tempo real, identifica problemas de performance, configuração e custo, e oferece recomendações acionáveis diretamente no ambiente — sem necessidade de enviar dados para a Elastic Cloud.
 
---
 
## 1.3 - Licenças da Elastic e subscrições
 
Historicamente, o Elasticsearch e o Kibana foram distribuídos sob a licença **Apache 2.0**, que permite uso, modificação e redistribuição sem restrições relevantes para a maioria dos casos de uso.
 
### Mudança de licenciamento em 2021
 
Em janeiro de 2021, a Elastic migrou o Elasticsearch e o Kibana para duas novas licenças:
 
- **Elastic License v2 (ELv2)**: permite uso, modificação e distribuição, mas proíbe a oferta do software como serviço gerenciado para terceiros sem um acordo com a Elastic.
- **Server Side Public License (SSPL)**: similar em objetivo — quem oferece o software como serviço precisa disponibilizar publicamente o código-fonte de toda a infraestrutura envolvida.
 
A mudança foi motivada pelo comportamento da AWS, que desde 2015 oferecia o **Amazon Elasticsearch Service** — um serviço gerenciado baseado no Elasticsearch — sem contribuir para o desenvolvimento do projeto.
 
### Retorno parcial ao open source em 2024
 
Em agosto de 2024, a Elastic anunciou que o **Elasticsearch e o Kibana voltariam a ser distribuídos também sob a licença Apache 2.0**, mantendo a Elastic License v2 como opção paralela. Essa decisão foi motivada pela pressão da comunidade open source e pelo desejo de ampliar o ecossistema de contribuições. Na prática, os usuários agora têm a escolha entre as duas licenças ao usar o software.
 
### O OpenSearch
 
A resposta da AWS à mudança de 2021 foi criar o **OpenSearch**, um fork do Elasticsearch e Kibana na versão 7.10.2 (última sob Apache 2.0 antes da mudança), lançado em 2021 e mantido pela AWS e pela comunidade. O OpenSearch continua sob Apache 2.0 e é uma alternativa real especialmente para quem opera em ambiente AWS ou precisa de liberdade total de redistribuição.
 
Para engenheiros e implementadores: nenhuma dessas mudanças de licença impacta uso interno, desenvolvimento, análise de dados ou implementações para clientes. A restrição da ELv2 se aplica apenas a quem quer ofertar o Elasticsearch como serviço gerenciado para terceiros.
 
### Subscrições atuais
 
| Subscrição | Modelo | O que inclui |
|------------|--------|--------------|
| **Free & Open** | Self-managed, gratuito | Funcionalidades core do Elastic Stack, segurança completa (autenticação, TLS, RBAC), alertas, dashboards, ES\|QL |
| **Elastic Cloud** | Cloud gerenciada pela Elastic | Todos os recursos Enterprise + SLA, suporte, provisionamento e upgrades automáticos |
| **Enterprise** | Licença on-premise ou cloud privada | Machine Learning avançado, Elastic Security (SIEM completo), suporte dedicado, AutoOps |
 
> **Referência oficial**: [elastic.co/subscriptions](https://www.elastic.co/subscriptions)
 
---
 
## 1.4 - Conceitos fundamentais
 
Esta seção apresenta os conceitos centrais do Elasticsearch que serão aprofundados ao longo do curso. O objetivo aqui é construir o vocabulário básico antes de trabalhar com a API e os dados.
 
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
  "@timestamp": "2025-05-01T10:32:00Z"
}
```
 
Cada documento pertence a um índice e recebe um identificador único (`_id`), que pode ser gerado automaticamente pelo Elasticsearch ou definido no momento da indexação.
 
### Índice
 
Um índice é uma coleção de documentos com estrutura e propósito semelhantes. É identificado por um nome em letras minúsculas e funciona como o principal ponto de acesso para busca e análise.
 
> A analogia completa entre Elasticsearch e banco de dados relacional, bem como a estrutura interna de um índice, está detalhada na **Seção 2**.
 
### Busca
 
O Elasticsearch oferece dois modos principais de busca, que podem ser combinados:
 
- **Full-text search**: busca por relevância em campos de texto. Os documentos retornados recebem um **score** que indica o grau de correspondência com a query. Ideal para buscas em descrições, mensagens de log e conteúdo textual.
- **Busca exata (filter context)**: retorna documentos que satisfazem uma condição exata, sem calcular score. Mais eficiente e com resultados cacheados pelo Elasticsearch. Indicada para filtros por status, datas, IPs e identificadores.
- **Busca semântica (a partir do 8.x, GA no 9.x)**: busca por similaridade de significado usando embeddings vetoriais. Permite encontrar documentos semanticamente próximos mesmo sem correspondência exata de palavras-chave. Implementada via campos do tipo `dense_vector` e algoritmos k-NN.
 
Na prática, muitas implementações combinam os três modos — o que a Elastic chama de **hybrid search**.
 
### Agregações
 
Agregações permitem resumir e analisar conjuntos de dados diretamente no Elasticsearch, sem exportar os dados para outra ferramenta. O equivalente mais próximo no SQL seria uma combinação de `GROUP BY`, `COUNT`, `AVG` e funções de janela.
 
Existem dois tipos principais:
 
| Tipo        | O que faz | Exemplos |
|-------------|-----------|---------|
| **Bucket**  | Agrupa documentos em categorias | `terms`, `date_histogram`, `range`, `filters` |
| **Metric**  | Calcula um valor sobre um conjunto de documentos | `avg`, `sum`, `min`, `max`, `cardinality`, `percentiles` |
 
As agregações podem ser aninhadas — por exemplo, agrupar por dia (`date_histogram`) e calcular a média de tempo de resposta (`avg`) dentro de cada grupo.
 
### ES|QL — Elasticsearch Query Language
 
Introduzida no Elasticsearch 8.11 e chegando ao status GA no 9.0, o **ES|QL** é uma linguagem de consulta baseada em pipes, semelhante em conceito ao SPL do Splunk ou ao KQL do Kusto. Permite escrever queries como pipelines encadeados de transformações:
 
```esql
FROM logs-*
| WHERE status >= 400
| STATS count = COUNT(*), avg_time = AVG(response_time_ms) BY status
| SORT count DESC
```
 
O ES|QL é a linguagem recomendada para análise de dados no Elasticsearch 9.x, com suporte a JOIN, Views, integração com KQL e execução otimizada no motor do Elasticsearch.
 
> A Query DSL (JSON) continua suportada e é abordada na **Seção 3**. O ES|QL é tratado como complemento moderno, não substituto imediato.
 
### Escalabilidade e resiliência
 
O Elasticsearch foi projetado para ser distribuído desde o início — não é uma funcionalidade adicionada depois, é parte do design central. Os dois mecanismos principais são:
 
**Sharding**: um índice pode ser dividido em múltiplos fragmentos chamados shards. Cada shard é uma instância independente do Lucene e pode ser armazenada em nodes diferentes do cluster. Isso permite que as operações de indexação e busca sejam executadas em paralelo, distribuindo a carga.
 
**Replicação**: cada shard primário pode ter uma ou mais cópias chamadas réplicas. As réplicas ficam em nodes diferentes do shard primário, garantindo que, se um node falhar, os dados ainda estejam disponíveis. Réplicas também participam das operações de busca, aumentando o throughput de leitura.
 
**Escalabilidade horizontal**: para aumentar a capacidade do cluster, basta adicionar novos nodes. O Elasticsearch redistribui os shards automaticamente entre os nodes disponíveis — sem downtime e sem intervenção manual.
 
> Os conceitos de sharding, replicação, tipos de nodes e alocação de shards são aprofundados na **Seção 4**.