## 6.1 - Fundamentos da ingestão de dados no Elasticsearch

Ingestão é o processo de coletar dados, prepará-los e enviá-los para indexação. A escolha da ferramenta depende da origem, das transformações necessárias e da forma de administrar a coleta.

### 6.1.1 Ingest Pipelines

<img src="https://cdn.vidyard.com/thumbnails/owVvu8_KQD1sOy2Z-D2KLw/b3192101fc5b4e186425f3.jpg" alt="Visão geral de Ingest Pipelines" width="800"/>

Um Ingest Pipeline executa uma sequência de **processors** dentro do Elasticsearch, antes da indexação. Podemos extrair campos, converter valores, interpretar datas, remover HTML e enriquecer documentos.

O cluster precisa ter pelo menos um nó com o papel `ingest`. O pipeline consome recursos desses nós e recebe documentos enviados por clientes: ele não consulta bancos nem acompanha arquivos por conta própria.

### 6.1.2 Beats

<img src="https://www.elastic.co/guide/en/beats/libbeat/current/images/beats-platform.png" alt="Beats e suas fontes de dados" width="600"/>

Beats são coletores especializados. Cada um possui configuração e ciclo de execução próprios.

| Beat | Exemplos de coleta |
|---|---|
| Filebeat | Logs de arquivos e serviços |
| Metricbeat | CPU, memória, disco e métricas de aplicações |
| Packetbeat | Informações sobre protocolos de rede suportados |
| Auditbeat | Eventos de auditoria e integridade de arquivos |
| Winlogbeat | Eventos do Windows |
| Heartbeat | Verificações de disponibilidade |

Filebeat e Metricbeat podem enviar dados diretamente ao Elasticsearch ou utilizar Logstash como etapa intermediária. Módulos fornecem configurações e recursos prontos para fontes conhecidas.

### 6.1.3 Elastic Agent

<img src="https://miro.medium.com/v2/resize:fit:2000/1*jlpgBjXK8Yr3pu44J6u2eQ.png" alt="Arquitetura de coleta com Elastic Agent" width="600"/>

O Elastic Agent reúne diferentes funções de coleta em uma instalação. Com **Fleet**, administramos políticas, integrações e agentes pelo Kibana. Também existe o modo standalone, com configuração local.

Uma **integration** define a coleta de uma fonte e pode incluir pipelines, templates e dashboards. Uma **agent policy** agrupa as configurações atribuídas a um ou mais agentes.

Ao planejar uma implantação, confira se as integrações atendem à fonte e às funções necessárias. Beats continuam sendo uma opção válida; a escolha não depende apenas da versão do Elasticsearch. [Comparação entre Beats e Elastic Agent](https://www.elastic.co/docs/reference/fleet/beats-agent-comparison).

### 6.1.4 Logstash

<img src="https://www.elastic.co/guide/en/logstash/current/static/images/basic_logstash_pipeline.png" alt="Estágios input, filter e output do Logstash" width="600"/>

Logstash executa pipelines com três estágios: **input**, **filter** e **output**.

É útil para consultas periódicas a bancos, transformações e fluxos que precisam combinar plugins de entrada, processamento e saída. O consumo depende dos plugins, do volume, do tamanho dos eventos e da configuração do pipeline.

### 6.1.5 Relacionamento entre as ferramentas

| Necessidade | Opção a considerar | Onde configurar |
|---|---|---|
| Coletar arquivos de log | Filebeat ou uma integração do Elastic Agent | YAML do Beat ou política no Fleet |
| Coletar métricas do sistema | Metricbeat ou integração System | YAML do Beat ou política no Fleet |
| Consultar um banco por JDBC | Logstash | Pipeline do Logstash |
| Transformar documentos antes de indexar | Ingest Pipeline | API do Elasticsearch ou Kibana |
| Centralizar políticas de coleta | Elastic Agent com Fleet | Kibana/Fleet |

As ferramentas podem trabalhar juntas:

<img src="https://www.elastic.co/guide/en/logstash/current/static/images/deploy1.png" alt="Arquitetura de ingestão com Logstash" width="600"/>

<img src="https://www.golinuxcloud.com/wp-content/uploads/2020/01/ELK_Stack_component.jpg" alt="Componentes de uma arquitetura Elastic Stack" width="600"/>

**Pipeline do Logstash e Ingest Pipeline são recursos diferentes.** O primeiro roda no processo Logstash; o segundo, nos nós ingest do Elasticsearch. Um mesmo fluxo pode utilizar ambos.

## 6.2 - Laboratório 1: Filebeat e Metricbeat

Vamos coletar logs do Linux, um arquivo de exemplo do Tomcat e métricas da VM. Instalaremos apenas os coletores.

### 6.2.1 Conferindo o ambiente existente

| Componente | Endereço usado neste capítulo |
|---|---|
| Elasticsearch — instância 1 | `https://localhost:9200` |
| Elasticsearch — instância 2 | `https://localhost:9201` |
| Elasticsearch — instância 3 | `https://localhost:9202` |
| Kibana | `http://localhost:5601` |

No Console do Kibana:

```http
GET /_cluster/health

GET /_cat/nodes?v&h=name,version,node.role,master
```

Confirme os três nós na versão `9.4.0`, sem primárias indisponíveis, e pelo menos um nó com o papel `ingest`, representado por `i`. Conclua a restauração dos papéis e da alocação do capítulo 4 antes de prosseguir.

> **Convenção de usuários nos laboratórios:** comandos de sistema (pacotes, serviços, `/etc`, Elastic Agent) rodam como `root`; os componentes instalados por `.tar.gz` em `/opt/elastic` (Elasticsearch, Kibana, Logstash) rodam como `elastic`. Sempre que for preciso trocar de usuário, o bloco começa com o comando de troca.
>
> Como no capítulo 2, entramos como `root` com `sudo -i` e, a partir do `root`, passamos ao `elastic` com `su - elastic`. Para voltar ao `root`, use `exit`. Evite `su - root` (exige a senha do `root`, normalmente não definida no Ubuntu) e `su - elastic` a partir do seu usuário comum (exige uma senha que o usuário `elastic` não tem).

Abra um terminal na VM, entre como `root` e depois como `elastic` para testar as conexões locais. O `curl` solicita a senha do usuário `elastic` **do Elasticsearch**:

```bash
sudo -i
su - elastic

curl --cacert /opt/elastic/elastic-node1/config/certs/http_ca.crt \
  -u elastic https://localhost:9200

curl -I http://localhost:5601
```

No segundo teste, `302` com redirecionamento para `/login` é uma resposta normal. Neste ambiente, somente o Elasticsearch usa HTTPS, com a CA gerada automaticamente no capítulo 2 (`config/certs/http_ca.crt`). O Kibana foi instalado sem TLS e responde em HTTP.

### 6.2.2 Instalando os Beats

Para instalar pacotes e administrar serviços, volte ao `root`. Mantenha esse usuário até concluir a seção 6.3 (exceto no reinício do Kibana, que indica a troca):

```bash
exit
```

O `exit` encerra a sessão do `elastic` aberta com `su - elastic` e retorna à sessão `root` aberta com `sudo -i`.

Baixe e confira os pacotes:

```bash
mkdir -p /tmp/aula06-beats
cd /tmp/aula06-beats

for beat in filebeat metricbeat; do
  pacote="${beat}-9.4.0-amd64.deb"
  base="https://artifacts.elastic.co/downloads/beats/${beat}"
  curl -fSLO "${base}/${pacote}" &&
  curl -fSLO "${base}/${pacote}.sha512" &&
  sha512sum -c "${pacote}.sha512" || exit 1
done

dpkg -i filebeat-9.4.0-amd64.deb metricbeat-9.4.0-amd64.deb
systemctl stop filebeat metricbeat
```

Os pacotes DEB criam os serviços dos Beats. Elasticsearch e Kibana continuam executando a partir das instalações `.tar.gz` dos capítulos anteriores.

### 6.2.3 Preparando certificados e credenciais

Copie **somente o certificado público da CA do Elasticsearch** para os diretórios dos coletores. O Kibana não usa TLS neste ambiente, então não há CA do Kibana para copiar:

```bash
for beat in filebeat metricbeat; do
  install -d -m 0755 "/etc/${beat}/certs"
  install -m 0644 /opt/elastic/elastic-node1/config/certs/http_ca.crt \
    "/etc/${beat}/certs/elasticsearch-ca.crt"
done
```

Crie os keystores e adicione a senha do usuário `elastic` do Elasticsearch em cada um:

```bash
filebeat keystore create
filebeat keystore add ES_PASSWORD

metricbeat keystore create
metricbeat keystore add ES_PASSWORD
```

Se o keystore já existir, preserve-o e use apenas `keystore add ES_PASSWORD` para incluir ou atualizar a entrada. Execute esses comandos como `root`, o mesmo usuário dos serviços instalados pelos pacotes.

Usaremos `${ES_PASSWORD}` nos arquivos YAML. Esse nome é uma referência ao segredo armazenado, não um texto a substituir pela senha.

> O usuário `elastic` será usado para simplificar o laboratório. Em produção, separe as permissões de preparação dos recursos das permissões de publicação e utilize credenciais restritas.

### 6.2.4 Configurando o Filebeat

Habilite o módulo de sistema:

```bash
filebeat modules enable system
```

Faça um backup e edite `/etc/filebeat/modules.d/system.yml`:

```bash
cp -n /etc/filebeat/modules.d/system.yml /etc/filebeat/modules.d/system.yml.aula06.bak
vi /etc/filebeat/modules.d/system.yml
```

Substitua todo o conteúdo do arquivo por:

```yaml
- module: system
  syslog:
    enabled: true
    var.use_journald: true
  auth:
    enabled: true
    var.use_journald: true
```

Neste Ubuntu, utilizaremos o journal do systemd. Verifique sua leitura:

```bash
journalctl -n 10 --no-pager
```

Usar o journal evita depender da existência de `/var/log/syslog` e `/var/log/auth.log`. [Módulo System do Filebeat](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-module-system).

Prepare o arquivo de exemplo do Tomcat:

```bash
install -d -o elastic -g elastic -m 0755 /opt/elastic/datasets
curl -fSL \
  https://raw.githubusercontent.com/tornis/esstackenterprise/master/cap04-ingestao/tomcat.log \
  -o /opt/elastic/datasets/tomcat.log
chmod 0644 /opt/elastic/datasets/tomcat.log
head -n 8 /opt/elastic/datasets/tomcat.log
```

Não é necessário instalar Tomcat: vamos ler um arquivo de log já existente.

Faça um backup e edite a configuração principal:

```bash
cp -n /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.aula06.bak
vi /etc/filebeat/filebeat.yml
```

Utilize o conteúdo abaixo. Substitua a configuração principal, evitando dois blocos `output.elasticsearch` no mesmo arquivo:

```yaml
filebeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false

filebeat.inputs:
  - type: filestream
    id: aula06-tomcat
    enabled: true
    paths:
      - /opt/elastic/datasets/tomcat.log
    tags: ["aula06", "tomcat"]
    parsers:
      - multiline:
          type: pattern
          pattern: '^[A-Z][a-z]{2} [0-9]{1,2}, [0-9]{4} '
          negate: true
          match: after

processors:
  - add_host_metadata: ~

setup.kibana:
  host: "http://localhost:5601"
  username: "elastic"
  password: "${ES_PASSWORD}"

output.elasticsearch:
  hosts: ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
  username: "elastic"
  password: "${ES_PASSWORD}"
  ssl.certificate_authorities: ["/etc/filebeat/certs/elasticsearch-ca.crt"]
```

O parser `multiline` reconhece o início de cada registro pela data e agrega as linhas seguintes, incluindo stack traces. Essa expressão foi escolhida para o formato do arquivo do laboratório; outros logs exigem outro padrão.

O `id` identifica a entrada. Preserve-o durante o exercício, assim como o estado do Filebeat em `/var/lib/filebeat`, para evitar releituras involuntárias. O arquivo de exemplo tem mais de 1 KB, atendendo também ao tamanho padrão de fingerprint do `filestream`. [Entrada filestream](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-filestream).

### 6.2.5 Configurando o Metricbeat

```bash
metricbeat modules enable system
cp -n /etc/metricbeat/metricbeat.yml /etc/metricbeat/metricbeat.yml.aula06.bak
vi /etc/metricbeat/metricbeat.yml
```

Utilize:

```yaml
metricbeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false

processors:
  - add_host_metadata: ~

setup.kibana:
  host: "http://localhost:5601"
  username: "elastic"
  password: "${ES_PASSWORD}"

output.elasticsearch:
  hosts: ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
  username: "elastic"
  password: "${ES_PASSWORD}"
  ssl.certificate_authorities: ["/etc/metricbeat/certs/elasticsearch-ca.crt"]
```

Faça um backup e edite `/etc/metricbeat/modules.d/system.yml`:

```bash
cp -n /etc/metricbeat/modules.d/system.yml /etc/metricbeat/modules.d/system.yml.aula06.bak
vi /etc/metricbeat/modules.d/system.yml
```

Substitua todo o conteúdo do arquivo por:

```yaml
- module: system
  period: 10s
  metricsets:
    - cpu
    - load
    - memory
    - network
    - process_summary
    - filesystem
    - fsstat
    - uptime
```

Cada `metricset` seleciona uma família de métricas. O intervalo de 10 segundos permite acompanhar alterações durante a aula.

### 6.2.6 Validando e iniciando a coleta

Teste sintaxe e conexão antes de iniciar os serviços:

```bash
filebeat test config -e
filebeat test output -e
metricbeat test config -e
metricbeat test output -e
metricbeat test modules system
```

Prossiga quando os testes passarem. Prepare os templates, dashboards e pipelines:

```bash
filebeat setup -e
filebeat setup --pipelines --modules system --force-enable-module-filesets -e
metricbeat setup -e

systemctl enable --now filebeat metricbeat
systemctl status filebeat metricbeat --no-pager
logger -t aula06 "Teste de ingestao do treinamento Elastic Stack"
```

O `setup` prepara recursos; a coleta contínua ocorre quando os serviços estão em execução. A carga explícita dos pipelines do módulo permite verificar essa etapa separadamente. [Carga de pipelines do Filebeat](https://www.elastic.co/docs/reference/beats/filebeat/load-ingest-pipelines).

Para acompanhar falhas:

```bash
journalctl -u filebeat -u metricbeat -n 80 --no-pager
```

### 6.2.7 Conferindo no Kibana

Abra **Discover** e selecione os data views `filebeat-*` e `metricbeat-*`. Normalmente eles são criados pelo `setup` dos Beats. Se não aparecerem, crie-os pela API do Kibana (o comando solicita a senha do usuário `elastic` uma vez):

```bash
read -r -s -p "Senha do usuario elastic: " ES_PASS; printf '\n'

for dv in 'filebeat-*' 'metricbeat-*'; do
  curl -s -u "elastic:${ES_PASS}" -X POST http://localhost:5601/api/data_views/data_view \
    -H 'kbn-xsrf: true' -H 'Content-Type: application/json' \
    -d "{\"data_view\":{\"title\":\"${dv}\",\"name\":\"${dv}\",\"timeFieldName\":\"@timestamp\"}}"
  printf '\n'
done

unset ES_PASS
```

Se o data view já existir, a API responde com erro de duplicidade; nesse caso, basta selecioná-lo no Discover. O mesmo resultado pode ser obtido pela interface em **Stack Management → Data Views**, usando `@timestamp` como campo de tempo.

| Verificação | Como conferir |
|---|---|
| Log de teste do Linux | Pesquise `message : "Teste de ingestao"` em `filebeat-*` |
| Registros do Tomcat | Pesquise `tags : "tomcat"` e expanda `message` |
| Métricas do sistema | Pesquise `event.module : "system"` em `metricbeat-*` |
| Dados estruturados | Compare os campos do módulo System com o `message` bruto do Tomcat |
| Visualização pronta | Abra um dashboard de sistema carregado pelo Metricbeat |

Comece com **Last 15 minutes** e atualize a busca. No input do Tomcat, ainda não interpretamos a data dentro de `message`: `@timestamp` representa o momento da coleta. Juntar linhas com `multiline` não equivale a extrair campos nem a interpretar a data do log.

**Exercício:** localize um stack trace do Tomcat e confirme que ele está dentro de um único documento. Depois, identifique uma métrica de memória e seu valor.

## 6.3 - Laboratório 2: Elastic Agent e Fleet Server

Vamos administrar a coleta pela interface do Kibana. Nesta prática, instalaremos **um Elastic Agent na mesma VM**, com Fleet Server e a integração System na mesma política.

Fleet Server gerencia os agentes; os eventos coletados seguem para o output configurado. Neste laboratório, o output é o Elasticsearch.

### 6.3.1 Preparando a transição

Pare os Beats antes de habilitar a integração System no Agent, para não coletar os mesmos dados duas vezes:

```bash
systemctl disable --now filebeat metricbeat
```

Os dados já indexados continuam disponíveis. A parada afeta apenas a coleta por esses serviços.

Confira também:

| Pré-requisito | Aplicação no laboratório |
|---|---|
| Elasticsearch e Kibana funcionando | Mesma versão `9.4.0` |
| Saída HTTPS para a internet | Kibana acessa `epr.elastic.co`; o host acessa `artifacts.elastic.co` |
| Porta 8220 disponível | Será utilizada pelo Fleet Server |
| Memória livre | A VM já executa três nós Elasticsearch e Kibana |
| Uma instalação do Agent por host | O próprio Agent hospedará Fleet Server e coletará System |

No `kibana.yml`, verifique se existem chaves persistentes de criptografia. Como `root`:

```bash
grep -n "encryptionKey" /opt/elastic/kibana/config/kibana.yml
```

Se o comando listar as três chaves (`xpack.encryptedSavedObjects.encryptionKey`, `xpack.security.encryptionKey` e `xpack.reporting.encryptionKey`), pule para a seção 6.3.2. Se não retornar nada, gere os valores:

```bash
sudo -u elastic /opt/elastic/kibana/bin/kibana-encryption-keys generate
```

O final da saída apresenta um bloco com as três linhas prontas para o `kibana.yml`. Faça um backup e edite o arquivo:

```bash
cp -n /opt/elastic/kibana/config/kibana.yml /opt/elastic/kibana/config/kibana.yml.aula06.bak
vi /opt/elastic/kibana/config/kibana.yml
```

Cole no **final** do arquivo as três linhas geradas, no formato abaixo (os valores são exemplos; use os do seu comando):

```yaml
xpack.encryptedSavedObjects.encryptionKey: <valor gerado>
xpack.reporting.encryptionKey: <valor gerado>
xpack.security.encryptionKey: <valor gerado>
```

Preserve os valores já existentes e não duplique as entradas. Confira:

```bash
grep -n "encryptionKey" /opt/elastic/kibana/config/kibana.yml
```

A chave de encrypted saved objects é necessária para os recursos que armazenam segredos criptografados; as demais mantêm estáveis a criptografia das sessões e dos relatórios.

#### Reiniciando o Kibana

Se alterou o `kibana.yml`, reinicie o Kibana e aguarde seu retorno antes de abrir Fleet. Como `root`, pare o processo:

```bash
pkill -f "kibana"
sleep 5
ps aux | grep -i [k]ibana
```

O `ps` não deve listar nenhum processo do Kibana. Os colchetes em `[k]ibana` evitam que o próprio `grep` apareça no resultado. Se ainda houver processo listado, aguarde alguns segundos e repita o `ps`.

Inicie o Kibana em background com o usuário `elastic`, como no capítulo 2. O Kibana não deve ser executado como `root`:

```bash
su - elastic
cd /opt/elastic/kibana
./bin/kibana &
```

Ainda como `elastic`, confira o processo:

```bash
ps aux | grep -i [k]ibana
```

Aguarde cerca de um minuto e teste a resposta do Kibana. `302` com redirecionamento para `/login` indica que ele voltou; `503` indica que ainda está iniciando:

```bash
curl -I http://localhost:5601
```

Em caso de demora ou erro, acompanhe o log configurado no capítulo 2:

```bash
tail -n 50 /opt/elastic/kibana/logs/kibana.log
```

Volte para o usuário `root` para continuar o laboratório:

```bash
exit
```

### 6.3.2 Conferindo a conexão com o Elasticsearch

Neste laboratório usaremos a opção **Quick Start** do Kibana. Nela, o Kibana gera automaticamente a política do Fleet Server e o service token, e o Elastic Agent gera um certificado autoassinado para o Fleet Server na porta 8220. A documentação oficial indica o Quick Start para testes e desenvolvimento; para um cenário mais próximo de produção, com certificados próprios, veja a alternativa na seção 6.3.6. [Fleet Server self-managed](https://www.elastic.co/docs/reference/fleet/add-fleet-server-on-prem).

O Elasticsearch continua usando HTTPS com a CA gerada automaticamente no capítulo 2. O Fleet Server confiará nessa CA pelo seu fingerprint SHA-256. Como `root`, confira a conexão:

```bash
curl --cacert /opt/elastic/elastic-node1/config/certs/http_ca.crt \
  -u elastic https://localhost:9200/_cluster/health?pretty
```

Calcule o fingerprint da CA, com o comando da documentação oficial. Ele aparecerá no comando de instalação gerado pelo Kibana e será usado no output do Fleet, caso seja necessário editá-lo (seção 6.3.3):

```bash
openssl x509 -fingerprint -sha256 -noout \
  -in /opt/elastic/elastic-node1/config/certs/http_ca.crt | \
  awk -F"=" '{print $2}' | sed 's/://g'
```

[Using certificate fingerprints](https://www.elastic.co/docs/reference/fleet/certificate-fingerprints).

Anote o IP da VM; ele será usado na URL do Fleet Server:

```bash
hostname -I | awk '{print $1}'
```

### 6.3.3 Configurando o Fleet no Kibana

As capturas ilustram o fluxo no Kibana. A posição dos menus e os rótulos podem variar conforme a versão; utilize os endereços e comandos definidos neste laboratório.

1. Localize **Fleet** pela busca global do Kibana.

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/1.png" alt="Localização do Fleet no menu do Kibana" width="240"/>

2. Em **Settings → Outputs**, confira o output Elasticsearch padrão (`default`). Como o Kibana foi configurado por enrollment token no capítulo 2, normalmente esse output já vem definido no `kibana.yml` (`xpack.fleet.outputs`), com host `https://<IP-da-VM>:9200` e o **CA trusted fingerprint** da CA do Elasticsearch. Nesse caso, ele aparece bloqueado para edição na interface e **não é preciso alterá-lo**.
3. Somente se o output aparecer como `http://localhost:9200` ou sem fingerprint, edite-o: configure os hosts `https://localhost:9200`, `https://localhost:9201` e `https://localhost:9202` e cole no campo **Elasticsearch CA trusted fingerprint** o valor calculado na seção 6.3.2. [Configure SSL/TLS for self-managed Fleet Servers](https://www.elastic.co/docs/reference/fleet/secure-connections).

4. Em **Add Fleet Server**, mantenha a aba **Quick Start**.

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/2.png" alt="Botão Add Fleet Server" width="800"/>

5. Informe um nome para o Fleet Server e a URL `https://<IP-da-VM>:8220`, usando o IP anotado na seção 6.3.2. Clique em **Generate Fleet Server policy**.

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/3.png" alt="Configuração do endereço do Fleet Server" width="800"/>

6. O Kibana cria a política `fleet-server-policy` e o **service token**. Copie o token apresentado no comando de instalação.

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/4.png" alt="Preparação da política do Fleet Server" width="800"/>

O service token autoriza Fleet Server a se conectar ao Elasticsearch. Ele é diferente do enrollment token usado para cadastrar outros Elastic Agents.

### 6.3.4 Instalando o Agent com Fleet Server

O assistente apresenta as instruções de instalação na aba **Linux Tar**. As capturas são de uma versão anterior: use os comandos abaixo para a versão `9.4.0` e os valores gerados no seu ambiente, em vez de copiar versões ou tokens da captura.

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/5.png" alt="Assistente com instruções de instalação do Elastic Agent" width="800"/>

Como `root`, baixe e confira o pacote:

```bash
mkdir -p /tmp/aula06-agent
cd /tmp/aula06-agent
curl -fSLO https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.4.0-linux-x86_64.tar.gz
curl -fSLO https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.4.0-linux-x86_64.tar.gz.sha512
sha512sum -c elastic-agent-9.4.0-linux-x86_64.tar.gz.sha512
```

Após o checksum indicar `OK`, extraia o pacote e execute o comando de instalação gerado pelo Kibana. Ele tem o formato abaixo; substitua os valores entre `< >`:

```bash
tar -xzf elastic-agent-9.4.0-linux-x86_64.tar.gz
cd elastic-agent-9.4.0-linux-x86_64

./elastic-agent install --install-servers \
  --fleet-server-es=https://<IP-da-VM>:9200 \
  --fleet-server-service-token=<service-token> \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-es-ca-trusted-fingerprint=<fingerprint-da-CA> \
  --fleet-server-port=8220
```

Confirme a instalação como serviço quando solicitado.

| Parâmetro | Função |
|---|---|
| `--install-servers` | Instala a distribuição do Elastic Agent 9.x que inclui o componente Fleet Server |
| `--fleet-server-es` | URL do Elasticsearch usada pelo Fleet Server |
| `--fleet-server-service-token` | Token que autoriza o Fleet Server no Elasticsearch |
| `--fleet-server-policy` | Política do Fleet Server criada pelo Quick Start |
| `--fleet-server-es-ca-trusted-fingerprint` | Fingerprint da CA do Elasticsearch (seção 6.3.2) |
| `--fleet-server-port` | Porta em que o Fleet Server atende os agentes |

Como não informamos certificados para o Fleet Server, ele gera um certificado autoassinado. [Comando elastic-agent install](https://www.elastic.co/docs/reference/fleet/agent-command-reference) e [Opções de instalação do Elastic Agent](https://www.elastic.co/docs/reference/fleet/install-elastic-agents).

Confira:

```bash
elastic-agent status
systemctl status elastic-agent --no-pager
curl -k https://localhost:8220/api/status
```

O `-k` é necessário porque o certificado do Fleet Server é autoassinado: a conexão é criptografada, mas a cadeia de certificados não pode ser validada.

Após a conexão, o assistente confirma a configuração do Fleet Server:

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/6.png" alt="Confirmação da configuração do Fleet Server" width="800"/>

Em **Fleet → Agents**, aguarde o estado **Healthy**:

<img src="https://raw.githubusercontent.com/tornis/elasticstacktotal/images/7.png" alt="Lista de agentes e política Fleet Server" width="800"/>

Se houver falha, consulte:

```bash
journalctl -u elastic-agent -n 80 --no-pager
```

### 6.3.5 Adicionando a integração System

1. Abra **Integrations**, procure **System** e selecione **Add System**.
2. Habilite as métricas do sistema e a coleta de logs desejada. No Ubuntu do laboratório, selecione a leitura via journald para syslog e autenticação, conforme as opções da integração.
3. Use o namespace `aula06` e adicione a integração à **mesma política** do Agent que executa Fleet Server.
4. Salve e aguarde o Agent aplicar a revisão da política.
5. Confira se o Agent aplicou a nova revisão e gere um evento de teste. Como `root`:

```bash
elastic-agent status
logger -t aula06 "Teste de coleta pelo Elastic Agent"
```

6. Confira os data streams criados. No Console do Kibana:

```http
GET /_data_stream/*-aula06?filter_path=data_streams.name
```

7. Abra Discover e confira os dados de logs e métricas nos data views `logs-*` e `metrics-*`. Se não existirem, crie-os pela API do Kibana:

```bash
read -r -s -p "Senha do usuario elastic: " ES_PASS; printf '\n'

for dv in 'logs-*' 'metrics-*'; do
  curl -s -u "elastic:${ES_PASS}" -X POST http://localhost:5601/api/data_views/data_view \
    -H 'kbn-xsrf: true' -H 'Content-Type: application/json' \
    -d "{\"data_view\":{\"title\":\"${dv}\",\"name\":\"${dv}\",\"timeFieldName\":\"@timestamp\"}}"
  printf '\n'
done

unset ES_PASS
```

Uma consulta KQL útil é:

```text
data_stream.namespace : "aula06"
```

Os nomes seguem a estrutura `<tipo>-<dataset>-<namespace>`, como `logs-system.syslog-aula06` e `metrics-system.cpu-aula06`. O namespace diferencia este conjunto de dados; ele não é um controle de acesso por si só.

**Exercício:** altere o intervalo de coleta de métricas na integração. Acompanhe a nova revisão da política em Fleet e observe o intervalo entre documentos no Discover.

### 6.3.6 Alternativa: Fleet Server com certificados próprios

O Quick Start gera um certificado autoassinado para o Fleet Server. Agentes em outros hosts precisam usar `--insecure` para se cadastrar, pois a cadeia de certificados não pode ser validada. Para um cenário mais próximo de produção, a documentação oficial orienta emitir um certificado próprio para o Fleet Server e instalá-lo pela aba **Advanced**. Os comandos desta seção seguem a página [Configure SSL/TLS for self-managed Fleet Servers](https://www.elastic.co/docs/reference/fleet/secure-connections).

Use esta alternativa **no lugar** das seções 6.3.3 e 6.3.4. Se o Fleet Server já foi instalado pelo Quick Start, remova o Agent antes, como `root`, fora do diretório de instalação: [Uninstall Elastic Agent](https://www.elastic.co/docs/reference/fleet/uninstall-elastic-agent).

```bash
cd /tmp
/opt/Elastic/Agent/elastic-agent uninstall
```

Em **Fleet → Agents**, remova também o agente antigo, que ficará como **Offline**.

#### Gerando a CA e o certificado do Fleet Server

A documentação utiliza o `elasticsearch-certutil`. Como `root`, crie o diretório dos certificados:

```bash
install -d -m 0700 /opt/elastic/fleet/certs
cd /opt/elastic/fleet/certs
```

Gere a CA que assinará o certificado do Fleet Server:

```bash
/opt/elastic/elastic-node1/bin/elasticsearch-certutil ca --pem \
  --out /opt/elastic/fleet/certs/fleet-ca.zip

unzip /opt/elastic/fleet/certs/fleet-ca.zip -d /opt/elastic/fleet/certs
```

O arquivo contém `ca/ca.crt` (certificado da CA) e `ca/ca.key` (chave privada da CA). Guarde a chave da CA em local seguro: ela não deve ser distribuída aos agentes.

Gere o certificado do Fleet Server. Em `--dns` e `--ip`, informe o nome e o IP pelos quais os agentes acessarão o Fleet Server:

```bash
/opt/elastic/elastic-node1/bin/elasticsearch-certutil cert \
  --name fleet-server \
  --ca-cert /opt/elastic/fleet/certs/ca/ca.crt \
  --ca-key /opt/elastic/fleet/certs/ca/ca.key \
  --dns $(hostname) \
  --ip $(hostname -I | awk '{print $1}') \
  --pem \
  --out /opt/elastic/fleet/certs/fleet-server.zip

unzip /opt/elastic/fleet/certs/fleet-server.zip -d /opt/elastic/fleet/certs
```

O arquivo contém `fleet-server/fleet-server.crt` e `fleet-server/fleet-server.key`.

Copie também a CA do Elasticsearch, que o Fleet Server usará para validar a conexão com o cluster. A `http_ca.crt` gerada no capítulo 2 já está no formato PEM exigido:

```bash
cp /opt/elastic/elastic-node1/config/certs/http_ca.crt \
  /opt/elastic/fleet/certs/elasticsearch-ca.crt
ls -lR /opt/elastic/fleet/certs
```

Os arquivos usados na instalação são:

| Arquivo | Função |
|---|---|
| `ca/ca.crt` | CA que os agentes usam para validar o Fleet Server |
| `fleet-server/fleet-server.crt` | Certificado apresentado pelo Fleet Server |
| `fleet-server/fleet-server.key` | Chave privada do certificado do Fleet Server |
| `elasticsearch-ca.crt` | CA que o Fleet Server usa para validar o Elasticsearch |

#### Configurando o Fleet e instalando o Fleet Server

1. Em **Fleet → Settings**, em **Fleet Server hosts**, cadastre `https://<IP-da-VM>:8220`. A URL precisa corresponder ao nome ou IP informado no certificado.
2. Confira o output padrão do Elasticsearch, como na seção 6.3.3.
3. Em **Add Fleet Server**, selecione a aba **Advanced**, crie a política do Fleet Server e gere o **service token**. Anote o token e o ID da política.

A documentação avisa que as instruções exibidas pelo Kibana não incluem os parâmetros de certificado. Use o comando abaixo, baseado no exemplo da documentação oficial, com os caminhos deste laboratório. Como `root`:

```bash
cd /tmp/aula06-agent/elastic-agent-9.4.0-linux-x86_64

./elastic-agent install --install-servers \
  --url=https://<IP-da-VM>:8220 \
  --fleet-server-es=https://<IP-da-VM>:9200 \
  --fleet-server-service-token=<service-token> \
  --fleet-server-policy=<ID-da-politica> \
  --fleet-server-es-ca=/opt/elastic/fleet/certs/elasticsearch-ca.crt \
  --certificate-authorities=/opt/elastic/fleet/certs/ca/ca.crt \
  --fleet-server-cert=/opt/elastic/fleet/certs/fleet-server/fleet-server.crt \
  --fleet-server-cert-key=/opt/elastic/fleet/certs/fleet-server/fleet-server.key \
  --fleet-server-port=8220
```

| Parâmetro | Função |
|---|---|
| `--url` | URL do Fleet Server |
| `--fleet-server-es` | URL do Elasticsearch |
| `--fleet-server-service-token` | Service token para comunicação com o Elasticsearch |
| `--fleet-server-policy` | Política que o Fleet Server utilizará |
| `--fleet-server-es-ca` | CA que o Fleet Server usa para se conectar ao Elasticsearch |
| `--certificate-authorities` | CAs confiáveis para os agentes se conectarem a este Fleet Server |
| `--fleet-server-cert` | Certificado PEM exposto no endpoint HTTPS do Fleet Server |
| `--fleet-server-cert-key` | Chave privada do certificado do Fleet Server |

O exemplo da documentação também traz parâmetros de TLS mútuo (`--elastic-agent-cert`, `--fleet-server-es-cert`, `--fleet-server-client-auth` e outros). Eles não são necessários aqui, pois usamos TLS em um sentido: os agentes validam o Fleet Server. [Mutual TLS](https://www.elastic.co/docs/reference/fleet/mutual-tls).

Confira, agora validando a cadeia com a CA, sem `-k`:

```bash
elastic-agent status
curl --cacert /opt/elastic/fleet/certs/ca/ca.crt \
  https://$(hostname -I | awk '{print $1}'):8220/api/status
```

#### Cadastrando agentes em outros hosts

Com o certificado próprio, os agentes não precisam de `--insecure`. Copie para o host apenas o `ca.crt` e use o enrollment token gerado em **Fleet → Add agent**. Comando da documentação oficial:

```bash
sudo elastic-agent install --url=https://<IP-da-VM>:8220 \
  --enrollment-token=<enrollment-token> \
  --certificate-authorities=/path/to/ca.crt
```

A CA do Elasticsearch não precisa ser informada nesse comando: ela já está no output configurado no Fleet e é entregue aos agentes pela política.

Com o Fleet Server instalado por esta alternativa, adicione a integração System seguindo a seção 6.3.5.

## 6.4 - Laboratório 3: Logstash — indexando um banco com JDBC

Vamos consultar o banco SQLite **Chinook**, relacionar clientes e faturas e enviar cada fatura como um documento. A conexão JDBC será executada pelo Logstash; o SQLite não precisa de um serviço de banco em execução.

### 6.4.1 Preparando Logstash e o dataset

Continue como `root`, na sessão do Lab 2. Se abriu um novo terminal, entre como `root` com `sudo -i`:

```bash
apt-get update
apt-get install -y sqlite3
install -d -o elastic -g elastic -m 0755 /opt/elastic/datasets
```

Se a VM estiver com pouca memória livre, pause o Agent durante a prática de JDBC. Ainda como `root`:

```bash
systemctl stop elastic-agent
```

Passe para o usuário Linux `elastic` e mantenha-o até o fim do laboratório. Todos os arquivos do Logstash e do dataset devem pertencer a esse usuário:

```bash
su - elastic
cd /opt/elastic

curl -fSLO https://artifacts.elastic.co/downloads/logstash/logstash-9.4.0-linux-x86_64.tar.gz
curl -fSLO https://artifacts.elastic.co/downloads/logstash/logstash-9.4.0-linux-x86_64.tar.gz.sha512
sha512sum -c logstash-9.4.0-linux-x86_64.tar.gz.sha512
```

Após o checksum indicar `OK`:

```bash
tar -xzf logstash-9.4.0-linux-x86_64.tar.gz
cd /opt/elastic/datasets

curl -fSL https://raw.githubusercontent.com/tornis/esstackenterprise/master/datasets/chinook.db \
  -o chinook.db

curl -fSL https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.50.3.0/sqlite-jdbc-3.50.3.0.jar \
  -o sqlite-jdbc-3.50.3.0.jar

sqlite3 chinook.db '.tables'
sqlite3 chinook.db 'SELECT COUNT(*), MIN(InvoiceDate), MAX(InvoiceDate) FROM Invoice;'
```

O dataset original contém **412 faturas**, entre **2009 e 2013**. O driver JDBC possui versionamento próprio: não precisa ter a mesma versão do Elastic Stack. Utilizaremos o [SQLite JDBC 3.50.3.0](https://github.com/xerial/sqlite-jdbc/releases/tag/3.50.3.0).

O pacote do Logstash inclui um JDK. Não é necessário instalar outro Java para esta prática.

### 6.4.2 Preparando mapping, CA e keystore

No Console do Kibana, crie uma vez o índice do laboratório:

```http
PUT /aula06-chinook
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "invoice_id": { "type": "long" },
      "customer_id": { "type": "long" },
      "customer_name": { "type": "text" },
      "billing_country": { "type": "keyword" },
      "total": { "type": "scaled_float", "scaling_factor": 100 }
    }
  }
}
```

No terminal, ainda como `elastic` (sessão aberta na seção 6.4.1):

```bash
cd /opt/elastic/logstash-9.4.0
mkdir -p config/certs data/jdbc
cp /opt/elastic/elastic-node1/config/certs/http_ca.crt config/certs/elasticsearch-ca.crt

./bin/logstash-keystore --path.settings /opt/elastic/logstash-9.4.0/config create
./bin/logstash-keystore --path.settings /opt/elastic/logstash-9.4.0/config add ES_PASSWORD
```

Informe a senha do usuário `elastic` do Elasticsearch. Se o keystore já existir, preserve-o e adicione apenas a entrada necessária.

Confira a presença do plugin JDBC:

```bash
./bin/logstash-plugin list --verbose logstash-integration-jdbc
```

### 6.4.3 Criando o pipeline JDBC

Ainda como `elastic`, crie o arquivo do pipeline:

```bash
vi /opt/elastic/logstash-9.4.0/config/database.conf
```

Insira o conteúdo abaixo:

```conf
input {
  jdbc {
    jdbc_driver_library => "/opt/elastic/datasets/sqlite-jdbc-3.50.3.0.jar"
    jdbc_driver_class => "org.sqlite.JDBC"
    jdbc_connection_string => "jdbc:sqlite:/opt/elastic/datasets/chinook.db"
    jdbc_user => ""
    schedule => "* * * * *"
    use_column_value => true
    tracking_column => "invoice_id"
    tracking_column_type => "numeric"
    last_run_metadata_path => "/opt/elastic/logstash-9.4.0/data/jdbc/chinook.yml"
    clean_run => false
    statement => "SELECT i.InvoiceId AS invoice_id,
                         i.CustomerId AS customer_id,
                         c.FirstName || ' ' || c.LastName AS customer_name,
                         CAST(i.InvoiceDate AS TEXT) AS invoice_date,
                         i.BillingCountry AS billing_country,
                         i.Total AS total
                  FROM Invoice i
                  JOIN Customer c ON c.CustomerId = i.CustomerId
                  WHERE i.InvoiceId > :sql_last_value
                  ORDER BY i.InvoiceId ASC"
  }
}

filter {
  date {
    match => ["invoice_date", "yyyy-MM-dd HH:mm:ss"]
    timezone => "UTC"
    target => "@timestamp"
    remove_field => ["invoice_date"]
  }
  mutate {
    convert => { "total" => "float" }
  }
}

output {
  elasticsearch {
    hosts => ["https://localhost:9200", "https://localhost:9201", "https://localhost:9202"]
    user => "elastic"
    password => "${ES_PASSWORD}"
    ssl_enabled => true
    ssl_certificate_authorities => ["/opt/elastic/logstash-9.4.0/config/certs/elasticsearch-ca.crt"]
    ssl_verification_mode => "full"
    index => "aula06-chinook"
    document_id => "%{invoice_id}"
    data_stream => false
    ilm_enabled => false
    manage_template => false
  }
}
```

| Configuração | Papel no laboratório |
|---|---|
| `schedule` | Consulta o banco a cada minuto |
| `sql_last_value` | Valor persistido da consulta anterior; começa em zero para este cursor numérico sem estado prévio |
| `tracking_column` | Usa `invoice_id` como posição de leitura |
| `last_run_metadata_path` | Mantém o cursor entre reinicializações |
| `document_id` | Usa o identificador da fatura como `_id`, evitando criar outro documento para o mesmo ID em uma releitura |
| `date` | Interpreta a data da fatura; neste exercício, assumimos UTC para o dado sem fuso |
| `manage_template: false` | Preserva a preparação explícita do mapping feita no Console |
| `ilm_enabled: false` e `data_stream: false` | Direcionam esta prática para um índice comum, com nome fixo |

Usamos aliases explícitos no SQL para evitar campos ambíguos no `JOIN`. O cursor por ID distingue faturas emitidas na mesma data. Cada input JDBC deve ter seu próprio arquivo de estado. [Plugin JDBC](https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-jdbc).

**Limite do modelo incremental:** a consulta encontra novas faturas com ID maior que o último lido. Ela não captura alterações ou exclusões em registros antigos. Para isso, é necessário desenhar outra estratégia, como uma coluna de atualização ou CDC.

A saída valida o certificado e o nome do servidor. As opções TLS utilizadas são as do plugin atual. [Output Elasticsearch do Logstash](https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch).

### 6.4.4 Registrando e iniciando o pipeline

Faça um backup e edite o `pipelines.yml`:

```bash
cp -n /opt/elastic/logstash-9.4.0/config/pipelines.yml \
  /opt/elastic/logstash-9.4.0/config/pipelines.yml.aula06.bak
vi /opt/elastic/logstash-9.4.0/config/pipelines.yml
```

Substitua todo o conteúdo do arquivo por:

```yaml
- pipeline.id: chinook_pipeline
  path.config: "/opt/elastic/logstash-9.4.0/config/database.conf"
  pipeline.workers: 1
```

Valide a configuração:

```bash
cd /opt/elastic/logstash-9.4.0
./bin/logstash --path.settings /opt/elastic/logstash-9.4.0/config --config.test_and_exit
```

O teste verifica a configuração; a conexão JDBC e a publicação precisam ser confirmadas durante a execução. Se a validação passar, inicie em primeiro plano:

```bash
LS_JAVA_OPTS="-Xms1g -Xmx1g" ./bin/logstash \
  --path.settings /opt/elastic/logstash-9.4.0/config
```

O Logstash lerá o `pipelines.yml`. Aguarde a próxima execução agendada. Mantenha esse terminal aberto e use o Kibana ou outro terminal para as verificações.

### 6.4.5 Validando a ingestão e o cursor

No Console:

```http
GET /aula06-chinook/_count

GET /aula06-chinook/_doc/1

GET /aula06-chinook/_search
{
  "size": 5,
  "sort": [{ "invoice_id": "asc" }]
}
```

Na primeira ingestão completa do dataset original, espere **412 documentos**. Confira `invoice_id`, `customer_name`, `total` e `@timestamp`.

Abra um **segundo terminal** na VM. Entre como `root` e, a partir dele, como `elastic`:

```bash
sudo -i
su - elastic
```

Crie o data view `aula06-chinook` com `@timestamp`:

```bash
read -r -s -p "Senha do usuario elastic: " ES_PASS; printf '\n'

curl -s -u "elastic:${ES_PASS}" -X POST http://localhost:5601/api/data_views/data_view \
  -H 'kbn-xsrf: true' -H 'Content-Type: application/json' \
  -d '{"data_view":{"title":"aula06-chinook","name":"aula06-chinook","timeFieldName":"@timestamp"}}'
printf '\n'

unset ES_PASS
```

No Discover, selecione o data view `aula06-chinook` e um intervalo absoluto que cubra **2009-01-01 a 2014-01-01**. Com o filtro padrão dos últimos 15 minutos, essas faturas não aparecerão.

No mesmo segundo terminal, leia o estado do cursor:

```bash
cat /opt/elastic/logstash-9.4.0/data/jdbc/chinook.yml
```

Após a leitura completa, o cursor deve corresponder ao maior `InvoiceId`, que é `412` no dataset original. Aguarde outro ciclo e confira se a contagem permanece estável.

**Exercício:** no primeiro terminal, pare o Logstash com `Ctrl+C` e inicie-o novamente:

```bash
cd /opt/elastic/logstash-9.4.0
LS_JAVA_OPTS="-Xms1g -Xmx1g" ./bin/logstash \
  --path.settings /opt/elastic/logstash-9.4.0/config
```

Após o próximo ciclo, confira no segundo terminal o cursor e, no Console, a contagem:

```bash
cat /opt/elastic/logstash-9.4.0/data/jdbc/chinook.yml
```

```http
GET /aula06-chinook/_count
```

Explique por que preservar o cursor e usar um `_id` estável resolvem problemas diferentes.

Se houver falha de publicação, confira os erros antes de interpretar o cursor como confirmação de entrega: o estado da leitura JDBC não é uma transação com o Elasticsearch. Uma releitura controlada pode exigir restaurar o estado; não apague o arquivo durante a execução.

Ao encerrar a prática, pare o Logstash com `Ctrl+C` e confirme que não ficou processo em execução:

```bash
ps aux | grep -i [l]ogstash
```

Se tiver pausado o Agent na seção 6.4.1, volte ao usuário `root` e inicie-o novamente:

```bash
exit
systemctl start elastic-agent
elastic-agent status
```

## 6.5 - Utilizando Ingest Pipelines

Um pipeline recebe um documento e executa os processors na ordem declarada. Cada processor vê o resultado dos anteriores.

| Processor | Uso típico |
|---|---|
| `set` | Definir um campo fixo ou baseado em outro valor |
| `rename` / `remove` | Padronizar nomes ou retirar campos |
| `convert` | Converter valores para outro tipo |
| `date` | Interpretar datas e preencher um campo de destino |
| `dissect` | Extrair partes de um texto com delimitadores previsíveis |
| `grok` | Extrair partes usando padrões de expressão regular |
| `html_strip` | Remover tags HTML de um texto |
| `script` | Executar uma transformação com Painless |

No Kibana, localize **Ingest Pipelines** pela busca global. A interface permite criar processors, editar o pipeline e testar documentos. Usaremos o Console para acompanhar a definição completa.

<img src="https://github.com/tornis/elasticstacktotal/assets/92164533/fdf63d6a-febd-4d3f-9c7c-490f4556c2f1" alt="Interface do Kibana para criar e testar Ingest Pipelines" width="800"/>

O `_simulate` mostra o processamento sem gravar documentos e sem comprovar que o resultado será aceito pelo mapping do índice. Após a simulação, valide também uma indexação real. [Ingest Pipelines](https://www.elastic.co/docs/manage-data/ingest/transform-enrich/ingest-pipelines).

## 6.6 - Laboratório 4: transformando documentos com Ingest Pipeline

Vamos trabalhar com fornecedores em um índice próprio deste capítulo, preservando os dados dos exercícios de mapping.

### 6.6.1 Criando o pipeline

```http
PUT /_ingest/pipeline/aula06-fornecedor
{
  "description": "Prepara classificacao e descricao de fornecedores",
  "processors": [
    {
      "set": {
        "field": "origem",
        "value": "cadastro_fornecedores",
        "override": false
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
    },
    {
      "trim": {
        "field": "descricao_fornecedor"
      }
    }
  ]
}
```

O `set` preenche uma origem padrão sem sobrescrever uma origem existente. O `dissect` espera três valores separados por espaço. O `html_strip` retira as tags e o `trim` remove espaços e quebras de linha nas extremidades.

### 6.6.2 Simulando antes de indexar

```http
POST /_ingest/pipeline/aula06-fornecedor/_simulate
{
  "docs": [
    {
      "_source": {
        "codigo": 124,
        "nome_fornecedor": "GOL Linhas Aereas",
        "classificacao": "sim nao ativo",
        "descricao_fornecedor": "<p>Fornecedor de transporte aereo</p>"
      }
    }
  ]
}
```

Confira o `_source` da resposta:

| Campo | Resultado esperado |
|---|---|
| `origem` | `cadastro_fornecedores` |
| `fornecedor_status` | `sim` |
| `fornecedor_negativado` | `nao` |
| `fornecedor_ativo_receita` | `ativo` |
| `descricao_fornecedor` | `Fornecedor de transporte aereo` |

O campo original `classificacao` permanece no documento. Os valores extraídos são strings; se o modelo exigir booleanos, será necessário definir a conversão de `sim` e `nao` explicitamente.

Para inspecionar o resultado após cada processor, execute a mesma simulação acrescentando `?verbose=true` à URL.

### 6.6.3 Usando o pipeline em uma requisição

Crie o índice uma vez:

```http
PUT /aula06-fornecedores
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "codigo": { "type": "long" },
      "nome_fornecedor": { "type": "text" },
      "cnpj": { "type": "keyword" },
      "uf": { "type": "keyword" },
      "classificacao": { "type": "keyword" },
      "fornecedor_status": { "type": "keyword" },
      "fornecedor_negativado": { "type": "keyword" },
      "fornecedor_ativo_receita": { "type": "keyword" },
      "descricao_fornecedor": { "type": "text" },
      "origem": { "type": "keyword" }
    }
  }
}

PUT /aula06-fornecedores/_doc/1?pipeline=aula06-fornecedor
{
  "codigo": 124,
  "nome_fornecedor": "GOL Linhas Aereas",
  "cnpj": "12222334000102",
  "uf": "RJ",
  "classificacao": "sim nao ativo",
  "descricao_fornecedor": "<p>Fornecedor de transporte aereo</p>"
}

GET /aula06-fornecedores/_doc/1
```

Confirme que os campos calculados foram persistidos e que o `_source` já contém a descrição transformada. O Ingest Pipeline modifica o documento antes de armazená-lo; isso é diferente do analyzer estudado no capítulo 5, que produz termos para a busca sem substituir o texto original no `_source`.

### 6.6.4 Definindo o pipeline padrão do índice

Configure o mesmo índice para utilizar o pipeline quando a requisição não especificar outro:

```http
PUT /aula06-fornecedores/_settings
{
  "index.default_pipeline": "aula06-fornecedor"
}

PUT /aula06-fornecedores/_doc/2
{
  "codigo": 125,
  "nome_fornecedor": "Fornecedor Exemplo",
  "cnpj": "00111222000133",
  "uf": "SP",
  "origem": "portal",
  "classificacao": "sim nao ativo",
  "descricao_fornecedor": "<p>Cadastro recebido pelo portal</p>"
}

GET /aula06-fornecedores/_doc/2
```

Observe que os campos foram extraídos mesmo sem `?pipeline=` na requisição. A origem continua sendo `portal`, pois configuramos `override: false`.

| Forma de aplicação | Comportamento |
|---|---|
| Parâmetro `pipeline` na requisição | Seleciona explicitamente um pipeline |
| `index.default_pipeline` | É usado quando a requisição não escolhe outro pipeline; `pipeline=_none` pode ignorá-lo |
| `index.final_pipeline` | Quando configurado, executa depois do pipeline da requisição ou do padrão e não é desativado por `pipeline=_none` |

Definir um pipeline padrão não transforma retroativamente os documentos existentes.

### 6.6.5 Observando uma falha de processamento

Simule uma classificação fora do formato esperado:

```http
POST /_ingest/pipeline/aula06-fornecedor/_simulate
{
  "docs": [
    {
      "_source": {
        "classificacao": "incompleto",
        "descricao_fornecedor": "<p>Documento de teste</p>"
      }
    }
  ]
}
```

A resposta deve apresentar falha no `dissect`. O processor precisa dos delimitadores definidos no padrão. Sem tratamento de falhas, uma indexação desse documento com o pipeline será rejeitada.

Podemos usar `on_failure` para registrar o motivo e encaminhar documentos para um fluxo de tratamento. Simplesmente ignorar erros pode ocultar problemas de qualidade dos dados: primeiro identifique qual formato a aplicação realmente envia.

**Desafio:** repita a simulação com a classificação válida e com a descrição ausente. Identifique o processor que falha e discuta se a descrição deveria ser obrigatória ou se esse processor deveria usar `ignore_missing: true`.

### 6.6.6 Aplicando uma transformação a documentos existentes

Vamos acrescentar uma versão de processamento aos documentos já indexados. Crie um pipeline separado, para não repetir desnecessariamente os processors de classificação e HTML:

```http
PUT /_ingest/pipeline/aula06-marca-versao
{
  "processors": [
    {
      "set": {
        "field": "versao_processamento",
        "value": 1
      }
    }
  ]
}

PUT /aula06-fornecedores/_mapping
{
  "properties": {
    "versao_processamento": { "type": "integer" }
  }
}

POST /aula06-fornecedores/_update_by_query?pipeline=aula06-marca-versao&refresh=true
{
  "query": {
    "bool": {
      "must_not": [
        { "exists": { "field": "versao_processamento" } }
      ]
    }
  }
}

GET /aula06-fornecedores/_search
{
  "_source": ["codigo", "nome_fornecedor", "versao_processamento"],
  "query": { "match_all": {} }
}
```

Na primeira execução, espere dois documentos atualizados, sem falhas. Ao repetir, a consulta não deve encontrar documentos sem o campo. O pipeline explícito da requisição substitui o pipeline padrão nessa operação.

O `_update_by_query` reindexa internamente os documentos selecionados no mesmo índice. Confira `updated`, `version_conflicts` e `failures`: a operação não é uma transação com rollback de tudo que já foi atualizado. [API Update by query](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-update-by-query).

## 6.7 - Verificação dos laboratórios

| Sintoma | Primeiro ponto a verificar |
|---|---|
| `certificate signed by unknown authority` | CA correta para o serviço e caminho acessível ao processo |
| Erro de nome/IP no certificado | Endereço da conexão incluído no SAN do certificado |
| `wrong version number` | Uso de HTTPS contra uma porta que está respondendo HTTP |
| Resposta `401` | Credencial ou token utilizado |
| Resposta `403` | Permissões da credencial para a ação |
| Beat inicia, mas não coleta | Módulo/fileset habilitado, origem existente e logs do serviço |
| Agent não fica Healthy | Estado dos componentes, política, output e conectividade com Fleet Server |
| Logstash não relê as faturas | Cursor JDBC persistido e condição `InvoiceId > :sql_last_value` |
| Documentos existem, mas Discover está vazio | Data view, campo de tempo e intervalo selecionado |
| Ingest Pipeline rejeita o documento | Resultado do `_simulate` e formato exigido pelo processor |

Ao concluir, você deve conseguir localizar um log, uma métrica e uma fatura, explicar por qual caminho cada um chegou ao Elasticsearch e demonstrar uma transformação de documento antes da indexação.
