# 13 — Laboratório integrado: investigando logs de uma aplicação de PDV

Nesta aula vamos transformar um arquivo de logs em uma fonte de investigação no Elasticsearch e no Kibana. O cenário é uma aplicação Java de ponto de venda (PDV), com mensagens operacionais, transações, chamadas de serviço e alguns payloads JSON dentro do texto.

Ao final, teremos um pipeline de ingestão, campos estruturados, consultas de investigação e um dashboard. A pergunta que orienta o laboratório é: **o que aconteceu na aplicação, quando aconteceu e quais eventos merecem atenção?**

O laboratório utiliza o Elasticsearch, o Kibana e o Logstash configurados nos capítulos anteriores. O arquivo de dados já está disponível nas máquinas dos alunos.

> Execute os comandos Linux como `elastic`, conforme o capítulo 6. As requisições Elasticsearch são executadas em **Dev Tools → Console**, no Kibana.

## 13.1 Dados utilizados no laboratório

Vamos trabalhar com os logs enviados pela equipe, usando o mesmo formato encontrado no dia a dia da aplicação. Para preservar o sigilo das informações, um script substituiu dados pessoais, identificadores e valores por informações fictícias, mantendo a estrutura necessária aos exercícios.

O arquivo tratado já está disponível em cada máquina:

```text
/opt/elastic/aula13/data/dados-pdv-ficticio.log
```

A investigação vai se concentrar nos erros da aplicação, na sequência de eventos de uma transação e na duração das chamadas de serviço. Durante a ingestão, agruparemos as mensagens com várias linhas e extrairemos os campos necessários às consultas e ao dashboard.

As datas foram deslocadas para **1º de janeiro de 2000**. Ao acessar os dados no Kibana, usaremos um intervalo absoluto que cubra esse período. Os identificadores e valores substituídos servem aos exercícios; os valores monetários não devem ser interpretados como faturamento real.

## 13.2 Preparando o arquivo e o índice

### 13.2.1 Conferindo o ambiente

O arquivo já foi distribuído e as permissões foram ajustadas. Se você está conectado como `root`, entre com o usuário utilizado para executar o Logstash:

```bash
su - elastic
```

Se já estiver como `elastic`, prossiga com a conferência:

```bash
whoami
test -x /opt/elastic/logstash-9.5.3/bin/logstash && echo "Logstash encontrado"
test -r /opt/elastic/logstash-9.5.3/config/certs/elasticsearch-ca.crt && echo "CA encontrada"
```

O resultado de `whoami` deve ser `elastic`. O caminho do Logstash segue o capítulo 6. Se o diretório foi alterado após uma atualização, ajuste esse caminho nos comandos e no pipeline. O certificado deve ser a CA utilizada para validar o HTTPS do Elasticsearch.

### 13.2.2 Conferindo o arquivo disponível

```bash
ls -lh /opt/elastic/aula13/data/dados-pdv-ficticio.log
wc -l /opt/elastic/aula13/data/dados-pdv-ficticio.log
```

O arquivo tem aproximadamente **7,8 MB e 32.982 linhas**. Há **31.832 cabeçalhos de eventos**; o restante inclui continuações, linhas vazias e um preâmbulo do arquivo.

A quantidade de documentos será menor que a quantidade de linhas, pois as continuações serão agrupadas com seus respectivos eventos.

### 13.2.3 Criando o mapping

No Console do Kibana, crie o índice que receberá os eventos. Como vimos no capítulo 5, definir o mapping antes da carga permite controlar os tipos dos campos.

```http
PUT aula13-pdv
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "dynamic": false,
    "properties": {
      "@timestamp": { "type": "date" },
      "message": { "type": "text" },
      "tags": { "type": "keyword" },
      "log": {
        "properties": {
          "level": { "type": "keyword" },
          "message_body": { "type": "text" },
          "file": {
            "properties": {
              "path": { "type": "keyword" }
            }
          }
        }
      },
      "event": {
        "properties": {
          "dataset": { "type": "keyword" }
        }
      },
      "pdv": {
        "properties": {
          "duration_ms": { "type": "long" }
        }
      },
      "pos": {
        "properties": {
          "transaction_id": { "type": "keyword" },
          "payload_transaction_id": { "type": "keyword" },
          "store_code": { "type": "keyword" },
          "terminal": { "type": "keyword" },
          "gross_amount": { "type": "scaled_float", "scaling_factor": 100 },
          "asset_type": { "type": "keyword" }
        }
      }
    }
  }
}
```

| Escolha | Motivo |
|---|---|
| IDs como `keyword` | Identificam registros; não são números para calcular médias |
| `message` como `text` | Permite pesquisar palavras no conteúdo |
| Nível como `keyword` | Permite filtros exatos e agregações |
| Duração como `long` | Permite médias, percentis e filtros numéricos |
| Valor como `scaled_float` | Representa valores monetários com duas casas decimais |
| `dynamic: false` | Campos não previstos ficam no `_source`, mas não ganham mapping automaticamente |
| Um shard primário | Suficiente para o pequeno volume deste laboratório |
| Uma réplica | Aproveita o cluster com mais de um nó de dados |

`dynamic: false` não é um mecanismo de anonimização. O evento completo permanece em `message`; a seleção de campos estruturados apenas evita criar mappings para cada detalhe do payload.

## 13.3 Ingestão com Logstash

### 13.3.1 Credenciais e execução isolada

O pipeline utiliza a entrada `ES_PASSWORD` e a CA configuradas no capítulo 6. Não é necessário criar novamente o keystore nem cadastrar a senha.

Este laboratório utiliza seu próprio diretório de estado e a porta de API `9601`, para poder coexistir com o pipeline JDBC anterior. Confirme que a porta está livre:

```bash
ss -ltn | grep ':9601' || true
```

Se aparecer uma linha de escuta, escolha outra porta livre nos comandos seguintes. A API do Logstash não precisa ser exposta na internet.

### 13.3.2 Entendendo as etapas do pipeline

| Etapa | Responsabilidade |
|---|---|
| `file` | Ler o arquivo existente do início, na primeira execução |
| `multiline` | Agrupar continuações até encontrar o próximo cabeçalho |
| `grok` | Extrair nível, transação e timestamp |
| `date` | Usar a data do evento, em vez da hora da ingestão |
| `json` | Interpretar o objeto nas linhas `Body:` |
| `mutate` | Renomear os campos extraídos e converter os tipos |
| `elasticsearch` | Publicar os documentos via HTTPS |

A expressão de início aceita espaços antes do nível. Usar apenas “linha começa com espaço” para detectar continuações quebraria este arquivo, porque os próprios cabeçalhos são indentados.

Os campos de cliente não são copiados para campos próprios do índice. O JSON temporário fica em `@metadata`, que não é enviado ao Elasticsearch. A mensagem completa continua preservada para investigação.

### 13.3.3 Criando o pipeline

Prepare os diretórios de trabalho, caso ainda não existam:

```bash
mkdir -p /opt/elastic/aula13/{config,state,logs}
```

Abra o arquivo:

```bash
nano /opt/elastic/aula13/config/pdv.conf
```

Cole a configuração completa:

```conf
input {
  file {
    id => "pdv_arquivo"
    path => ["/opt/elastic/aula13/data/dados-pdv-ficticio.log"]
    mode => "read"
    sincedb_path => "/opt/elastic/aula13/state/pdv.sincedb"
    file_completed_action => "log"
    file_completed_log_path => "/opt/elastic/aula13/state/arquivos-lidos.log"
    ecs_compatibility => "v8"
    codec => multiline {
      pattern => "^\s*(TRACE|DEBUG|INFO|WARN|ERROR|FATAL)\s+\[\s*[0-9]*\s*\]\s+[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2},[0-9]{3}"
      negate => true
      what => "previous"
      auto_flush_interval => 2
      max_lines => 1000
      max_bytes => "10 MiB"
    }
  }
}
filter {
  grok {
    match => {
      "message" => "\A\s*(?<level>TRACE|DEBUG|INFO|WARN|ERROR|FATAL)\s+\[\s*(?<transaction>[0-9]*)\s*\]\s+(?<logdate>[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2},[0-9]{3})[ \t]*(?<body>[^\r\n]*)"
    }
    tag_on_failure => ["_pdv_header_failure"]
  }
  if "_pdv_header_failure" not in [tags] {
    mutate {
      rename => {
        "level" => "[log][level]"
        "transaction" => "[pos][transaction_id]"
        "logdate" => "[@metadata][logdate]"
        "body" => "[log][message_body]"
      }
      add_field => { "[event][dataset]" => "pdv.application" }
    }
    if ![pos][transaction_id] or [pos][transaction_id] == "" {
      mutate { remove_field => ["[pos][transaction_id]"] }
    }
    date {
      match => ["[@metadata][logdate]", "yyyy-MM-dd HH:mm:ss,SSS"]
      timezone => "UTC"
      tag_on_failure => ["_pdv_date_failure"]
    }
    if [message] =~ /Body:/ {
      grok {
        match => { "message" => "(?m)(?:^|\n)\s*Body:\s*(?<pdv_json>\{[^\r\n]*\})" }
        tag_on_failure => ["_pdv_body_failure"]
      }
      if [pdv_json] {
        json {
          source => "pdv_json"
          target => "[@metadata][payload]"
          tag_on_failure => ["_pdv_json_failure"]
        }
        mutate { remove_field => ["pdv_json"] }
      }
      if [@metadata][payload] {
        mutate { add_tag => ["pdv_payload"] }
      }
      if [@metadata][payload][transaction-gross-amount] {
        mutate {
          rename => {
            "[@metadata][payload][store-code]" => "[pos][store_code]"
            "[@metadata][payload][store-terminal]" => "[pos][terminal]"
            "[@metadata][payload][transaction-gross-amount]" => "[pos][gross_amount]"
            "[@metadata][payload][asset-type]" => "[pos][asset_type]"
            "[@metadata][payload][transaction-id]" => "[pos][payload_transaction_id]"
          }
          add_tag => ["pdv_integracao"]
        }
        mutate {
          convert => {
            "[pos][gross_amount]" => "float"
            "[pos][store_code]" => "string"
            "[pos][terminal]" => "string"
            "[pos][payload_transaction_id]" => "string"
          }
        }

      }
    }
    if [message] =~ /Call completed in/ {
      grok {
        match => { "message" => "Call completed in\s+(?<duration_ms>[0-9]+)\s*ms" }
        tag_on_failure => ["_pdv_duration_failure"]
      }
      mutate { convert => { "duration_ms" => "integer" } }
      mutate { rename => { "duration_ms" => "[pdv][duration_ms]" } }
    }
  }
  mutate { remove_field => ["[event][original]"] }
}
output {
  if "_pdv_header_failure" in [tags] or "_pdv_date_failure" in [tags] {
    elasticsearch {
      hosts => ["https://localhost:9200", "https://localhost:9201", "https://localhost:9203"]
      user => "elastic"
      password => "${ES_PASSWORD}"
      ssl_enabled => true
      ssl_certificate_authorities => ["/opt/elastic/logstash-9.5.3/config/certs/elasticsearch-ca.crt"]
      index => "aula13-pdv-rejeitados"
      data_stream => false
      ilm_enabled => false
      manage_template => false
    }
  } else {
    elasticsearch {
      hosts => ["https://localhost:9200", "https://localhost:9201", "https://localhost:9203"]
      user => "elastic"
      password => "${ES_PASSWORD}"
      ssl_enabled => true
      ssl_certificate_authorities => ["/opt/elastic/logstash-9.5.3/config/certs/elasticsearch-ca.crt"]
      index => "aula13-pdv"
      data_stream => false
      ilm_enabled => false
      manage_template => false
    }
  }
}
```

### Como o pipeline processa cada evento

A configuração está organizada em três blocos: **`input` lê**, **`filter` transforma** e **`output` envia**. O campo `message` guarda o texto completo do evento ao longo dessas etapas.

#### Entrada: leitura do arquivo

Dentro de `input`, o plugin `file` aponta para o arquivo já disponível na máquina:

```conf
path => ["/opt/elastic/aula13/data/dados-pdv-ficticio.log"]
mode => "read"
sincedb_path => "/opt/elastic/aula13/state/pdv.sincedb"
```

- **`path`** informa qual arquivo será lido.
- **`mode => "read"`** trata o arquivo como uma carga fechada, com início e fim. É adequado para esta cópia de logs; uma coleta contínua teria outra configuração.
- **`sincedb_path`** guarda a posição de leitura. Na primeira execução, o arquivo é lido desde o início. Nas seguintes, o Logstash utiliza esse registro para não reler automaticamente o conteúdo já processado.
- **`file_completed_action => "log"`** registra o caminho do arquivo ao terminar a leitura, preservando o arquivo original. Esse registro não confirma, sozinho, que a saída para o Elasticsearch terminou.
- **`ecs_compatibility => "v8"`** organiza os metadados de origem conforme o ECS, como `log.file.path`. O nome `v8` identifica o modo de compatibilidade do esquema e também é utilizado no Logstash 9.

#### Multiline: agrupamento das continuações

O codec `multiline` atua antes dos filtros. Sua expressão `pattern` reconhece uma linha que começa com nível, colchetes de transação e timestamp.

```conf
negate => true
what => "previous"
auto_flush_interval => 2
```

A combinação significa: **se a linha não corresponder ao início de um novo evento, junte-a ao evento anterior**. Assim, uma stack trace ou uma linha `Body:` permanece junto da mensagem que a precedeu.

Por exemplo, um cabeçalho `ERROR` seguido de uma exceção e de cinco linhas `at` gera um documento com todas essas linhas em `message`, em vez de sete documentos separados.

`auto_flush_interval` libera o bloco acumulado após dois segundos sem novas linhas, evitando que o último evento fique aguardando outro cabeçalho. `max_lines` e `max_bytes` limitam o tamanho do bloco acumulado; ao alcançar um limite, o bloco pode ser dividido. Esses valores precisam comportar os eventos da fonte.

#### Grok: extração do cabeçalho

O primeiro `grok` procura o cabeçalho no início de `message` e separa quatro valores:

| Captura temporária | Conteúdo | Destino após o `mutate` |
|---|---|---|
| `level` | INFO, DEBUG, WARN ou ERROR | `log.level` |
| `transaction` | Número dentro dos primeiros colchetes | `pos.transaction_id` |
| `logdate` | Data e hora com milissegundos | `@metadata.logdate` |
| `body` | Texto da primeira linha após a data | `log.message_body` |

Na expressão, `\A` indica o início do evento e `(?<nome>...)` atribui um nome ao trecho capturado. A captura de `body` termina antes da quebra de linha; as continuações permanecem em `message`.

Se o cabeçalho não for reconhecido, `tag_on_failure` adiciona a tag `_pdv_header_failure`. O evento fica identificado para seguir pela saída de rejeitados.

#### Mutate: organização dos campos

O primeiro `mutate` renomeia as capturas para os campos definidos no mapping. A notação `[pos][transaction_id]` representa o campo `transaction_id` dentro do objeto `pos`; no Kibana, ele aparece como `pos.transaction_id`.

Também acrescentamos `event.dataset: pdv.application`, identificando a origem lógica desses eventos. Quando os colchetes da transação estão vazios, removemos o campo de ID. Isso permite diferenciar ausência de transação de uma transação efetivamente identificada.

O bloco `if "_pdv_header_failure" not in [tags]` permite que somente eventos com cabeçalho reconhecido avancem para a interpretação da data e dos campos operacionais.

#### Date: uso da hora registrada pela aplicação

```conf
date {
  match => ["[@metadata][logdate]", "yyyy-MM-dd HH:mm:ss,SSS"]
  timezone => "UTC"
  tag_on_failure => ["_pdv_date_failure"]
}
```

O filtro `date` interpreta o texto extraído do cabeçalho e atualiza `@timestamp`. Assim, os gráficos utilizam a hora do evento, em vez da hora em que o arquivo foi importado.

`SSS` representa os milissegundos, separados por vírgula neste formato. `timezone` informa como interpretar uma data que não traz fuso explícito. Neste conjunto fictício adotamos UTC; em uma fonte real, essa escolha deve acompanhar o fuso da aplicação.

Se a conversão falhar, o evento recebe `_pdv_date_failure` e vai para o índice de rejeitados, evitando misturar datas de ingestão com datas da aplicação no índice principal.

#### Body: extração do JSON de integração

O teste `if [message] =~ /Body:/` seleciona as mensagens que podem conter um payload. Nessas mensagens, outro `grok` captura o objeto JSON da linha `Body:` e o coloca temporariamente em `pdv_json`.

```conf
json {
  source => "pdv_json"
  target => "[@metadata][payload]"
  tag_on_failure => ["_pdv_json_failure"]
}
```

O plugin `json` transforma o texto em campos que podem ser acessados pelo pipeline. O destino `@metadata` funciona como uma área de trabalho: seus campos podem ser usados nos filtros, mas não são enviados ao Elasticsearch por esta saída.

Depois da conversão, removemos `pdv_json`, pois o evento completo já está preservado em `message`. Um JSON interpretado recebe a tag `pdv_payload`.

Quando o payload possui `transaction-gross-amount`, copiamos os campos operacionais para o objeto `pos` usando `rename`:

| Campo do JSON | Campo indexado |
|---|---|
| `store-code` | `pos.store_code` |
| `store-terminal` | `pos.terminal` |
| `transaction-gross-amount` | `pos.gross_amount` |
| `asset-type` | `pos.asset_type` |
| `transaction-id` | `pos.payload_transaction_id` |

Esse evento recebe também a tag `pdv_integracao`. O critério identifica os payloads utilizados neste exercício; não comprova o sucesso da integração.

Um segundo `mutate` converte o valor bruto para número e os identificadores para texto. Os blocos de renomeação e conversão estão separados para que a conversão utilize os nomes de destino já definidos.

Se houver falha na extração ou na interpretação do JSON, o evento recebe uma tag de falha, mas sua mensagem permanece no índice principal, desde que cabeçalho e data sejam válidos. Dados de cliente não são extraídos para campos próprios, embora o texto do arquivo tratado continue em `message`.

#### Duração: conversão de texto em medida numérica

Para mensagens com `Call completed in`, o `grok` captura o número antes de `ms`. Por exemplo, `Call completed in 250 ms` produz uma captura temporária de `250`.

Os dois filtros `mutate` convertem essa captura para inteiro e a renomeiam para `pdv.duration_ms`. A partir daí, conseguimos ordenar as chamadas, filtrar durações e calcular média e percentis.

Eventos sem essa informação ficam sem o campo de duração. Não atribuímos zero a eles, porque ausência de uma medida não significa uma chamada de zero milissegundos.

#### Remoção do texto duplicado

O codec em modo ECS pode acrescentar `event.original`. O último `mutate` remove esse campo para não armazenar uma segunda cópia do texto. O evento completo continua disponível em `message`.

#### Saída: publicação no Elasticsearch

O bloco `output` escolhe o índice de destino:

| Condição | Índice |
|---|---|
| Falha no cabeçalho ou na data | `aula13-pdv-rejeitados` |
| Cabeçalho e data válidos | `aula13-pdv` |

As duas saídas utilizam os mesmos nós, credenciais e certificado. `hosts` fornece os endereços HTTP do cluster para o cliente distribuir as requisições; não cria uma cópia do documento em cada endereço. As réplicas são responsabilidade do Elasticsearch.

`password => "${ES_PASSWORD}"` referencia a senha já armazenada no keystore. `ssl_enabled` e `ssl_certificate_authorities` configuram a conexão HTTPS com validação do certificado.

As opções finais mantêm o destino alinhado ao índice criado neste exercício:

- **`data_stream => false`** utiliza índices comuns.
- **`ilm_enabled => false`** não configura automaticamente um destino gerenciado por ILM nesta saída.
- **`manage_template => false`** não instala o template padrão do plugin, pois já definimos o mapping do laboratório.

**Para conferir o fluxo:** arquivo → agrupamento das linhas → extração do cabeçalho → interpretação da data → extração dos campos opcionais → escolha do índice de destino.

O pipeline considera as linhas `Body:` com objeto JSON completo em uma única linha, como ocorre neste conjunto. JSON distribuído em várias linhas ou vários payloads no mesmo evento exigiriam outra regra de extração.

O limite de 1.000 linhas comporta os eventos longos deste arquivo, cujo maior bloco observado tem 316 linhas. Esse limite deve ser reavaliado ao utilizar outra fonte.

A conversão UTC é uma convenção deste conjunto fictício. Em logs reais, confirme o fuso da aplicação antes de definir `timezone`. A duração extraída fica em `pdv.duration_ms`, mantendo a unidade utilizada na mensagem.

Os blocos sem cabeçalho reconhecido ou com data inválida vão para `aula13-pdv-rejeitados`. Falhas no JSON ficam sinalizadas no evento, sem descartar sua mensagem.

### 13.3.4 Validando antes de executar

```bash
cd /opt/elastic/logstash-9.5.3
LS_JAVA_OPTS="-Xms512m -Xmx512m" ./bin/logstash \
  --path.settings /opt/elastic/logstash-9.5.3/config \
  --path.data /opt/elastic/aula13/state/logstash \
  --path.logs /opt/elastic/aula13/logs \
  --api.http.host 127.0.0.1 \
  --api.http.port 9601 \
  --pipeline.id aula13_pdv \
  --pipeline.workers 1 \
  -f /opt/elastic/aula13/config/pdv.conf \
  --config.test_and_exit
```

Espere a confirmação de configuração válida. Essa validação verifica a configuração; ainda precisamos testar a leitura e a indexação.

O aviso de que `pipelines.yml` foi ignorado é esperado nesta execução, pois estamos selecionando explicitamente o arquivo com `-f`.

### 13.3.5 Executando a carga

```bash
LS_JAVA_OPTS="-Xms512m -Xmx512m" ./bin/logstash \
  --path.settings /opt/elastic/logstash-9.5.3/config \
  --path.data /opt/elastic/aula13/state/logstash \
  --path.logs /opt/elastic/aula13/logs \
  --api.http.host 127.0.0.1 \
  --api.http.port 9601 \
  --pipeline.id aula13_pdv \
  --pipeline.workers 1 \
  -f /opt/elastic/aula13/config/pdv.conf \
  2>&1 | tee /opt/elastic/aula13/logs/execucao.log
```

Deixe esse terminal aberto. Em outro terminal, acompanhe:

```bash
curl -s http://127.0.0.1:9601/_node/stats/pipelines/aula13_pdv?pretty
```

A conclusão da leitura também é registrada em:

```bash
cat /opt/elastic/aula13/state/arquivos-lidos.log
```

Esse registro indica que o arquivo foi lido. Confirme também que os eventos foram publicados consultando o índice e verificando se não há erros de saída no terminal. O processo pode continuar ativo depois da leitura; encerre com `Ctrl+C` somente depois de a carga estabilizar.

> O `sincedb` registra a posição de leitura. Ao reiniciar normalmente, o arquivo já lido não deve ser importado de novo. Este pipeline usa IDs automáticos: remover o estado e reler o arquivo para o mesmo índice pode gerar duplicatas. Para repetir o exercício, utilize outro índice e outro arquivo de `sincedb`, ajustando a configuração.

O arquivo de entrada é preservado. O pipeline usa `file_completed_action: log`, sem excluir o arquivo após a leitura.

## 13.4 Conferindo a qualidade da ingestão

No Console:

```http
POST aula13-pdv/_refresh

GET aula13-pdv/_count

GET aula13-pdv/_search
{
  "size": 3,
  "sort": [{ "@timestamp": "asc" }],
  "_source": ["@timestamp", "log.level", "pos.transaction_id", "log.message_body", "tags"]
}
```

Na primeira carga completa deste arquivo, esperamos **31.832 eventos no índice principal**, distribuídos assim:

| Nível | Eventos esperados |
|---|---:|
| INFO | 23.231 |
| DEBUG | 8.124 |
| WARN | 369 |
| ERROR | 108 |
| **Total** | **31.832** |

Esses números são referências para a cópia utilizada nesta aula. Um arquivo substituído, carga parcial ou importação repetida alterará o resultado.

Confira a distribuição:

```http
GET aula13-pdv/_search
{
  "size": 0,
  "aggs": {
    "niveis": {
      "terms": { "field": "log.level", "size": 10 }
    },
    "primeiro_evento": { "min": { "field": "@timestamp" } },
    "ultimo_evento": { "max": { "field": "@timestamp" } }
  }
}
```

Verifique as falhas de extração e os campos opcionais:

```http
GET aula13-pdv/_search
{
  "size": 0,
  "aggs": {
    "verificacoes": {
      "filters": {
        "filters": {
          "falhas_extracao": { "terms": { "tags": ["_pdv_body_failure", "_pdv_json_failure", "_pdv_duration_failure"] } },
          "payloads_json": { "term": { "tags": "pdv_payload" } },
          "integracoes_operacionais": { "term": { "tags": "pdv_integracao" } },
          "com_duracao": { "exists": { "field": "pdv.duration_ms" } }
        }
      }
    }
  }
}
```

A referência deste conjunto é **32 payloads JSON**, dos quais **26 têm valor bruto de transação**, e **110 eventos com duração de chamada**. A ausência desses campos nas demais mensagens é normal.

Para verificar o preâmbulo e eventuais falhas de cabeçalho:

```http
GET aula13-pdv-rejeitados/_count
```

Um bloco inicial sem cabeçalho pode aparecer nesse índice. Se ele não existir, o Elasticsearch retornará `404`; isso significa que nenhum documento foi publicado nessa saída. Investigue qualquer rejeição de evento que deveria ter um cabeçalho válido.

| Situação | O que conferir |
|---|---|
| Índice vazio | Caminho, permissão do arquivo, estado do `sincedb` e erros de saída |
| Contagem ainda aumentando | Aguarde a carga terminar |
| Contagem acima da referência | Possível reimportação com IDs automáticos |
| Data próxima da hora atual | Falha na extração/conversão da data ou consulta ao índice de rejeitados |
| Erro de autenticação | Entrada `ES_PASSWORD` e usuário do Elasticsearch |
| Erro de certificado | CA correta e hostname presente no certificado; mantenha validação TLS |
| Falhas de JSON | Formato da linha `Body:` e presença de JSON completo |

Não avance para os gráficos se as contagens ou a data do índice principal estiverem incoerentes.

## 13.5 Investigando com Query DSL

### 13.5.1 Quais são os primeiros erros?

```http
GET aula13-pdv/_search
{
  "size": 10,
  "query": { "term": { "log.level": "ERROR" } },
  "sort": [{ "@timestamp": "asc" }],
  "_source": ["@timestamp", "log.level", "pos.transaction_id", "message"]
}
```

Abra uma mensagem com várias linhas. Observe que a stack trace permanece junto do evento. Um nível `ERROR` é uma evidência da aplicação; por si só, não confirma que uma venda falhou.

**Atividade:** escolha um erro, descreva o problema registrado e anote se existe um ID de transação associado.

### 13.5.2 Reconstruindo uma transação

Primeiro obtenha um ID existente:

```http
GET aula13-pdv/_search
{
  "size": 1,
  "query": { "exists": { "field": "pos.transaction_id" } },
  "sort": [{ "@timestamp": "asc" }],
  "_source": ["@timestamp", "pos.transaction_id"]
}
```

Substitua `ID_OBTIDO_NA_CONSULTA` pelo valor retornado:

```http
GET aula13-pdv/_search
{
  "size": 100,
  "track_total_hits": true,
  "query": { "term": { "pos.transaction_id": "ID_OBTIDO_NA_CONSULTA" } },
  "sort": [{ "@timestamp": "asc" }],
  "_source": ["@timestamp", "log.level", "pos.transaction_id", "message"]
}
```

A consulta retorna até 100 documentos; confira `hits.total` para saber se há outros. Empates de timestamp não garantem a ordem original das linhas, pois não indexamos um número sequencial.

**Atividade:** identifique o início observado, uma etapa intermediária e o último evento disponível da transação. Não conclua sucesso apenas pela ausência de `ERROR`.

### 13.5.3 Eventos e transações são medidas diferentes

```http
GET aula13-pdv/_search
{
  "size": 0,
  "aggs": {
    "eventos_com_transacao": {
      "filter": { "exists": { "field": "pos.transaction_id" } },
      "aggs": {
        "ids_distintos": {
          "cardinality": { "field": "pos.transaction_id", "precision_threshold": 40000 }
        }
      }
    }
  }
}
```

`doc_count` conta mensagens com ID. A agregação `cardinality` estima quantos IDs distintos existem. Ela é aproximada, mesmo com um limite de precisão maior. Um identificador do PDV também pode precisar de loja, terminal e data para ser único em uma base de produção.

**Discussão:** por que “eventos com ID de transação” não deve ser o título de um indicador de “total de vendas”?

### 13.5.4 Conferindo a integração estruturada

```http
GET aula13-pdv/_search
{
  "size": 3,
  "query": { "term": { "tags": "pdv_integracao" } },
  "_source": ["@timestamp", "pos", "tags"]
}
```

Observe loja, terminal e valor da transação. Compare `pos.transaction_id`, extraído do cabeçalho, com `pos.payload_transaction_id`, extraído do JSON. A presença de um payload não comprova que a integração foi aceita pelo serviço.

**Atividade:** escolha um desses documentos e abra a mensagem completa no Discover. Identifique quais campos foram extraídos e quais permaneceram apenas no texto. Explique por que nome, CPF e e-mail não precisam ser campos de análise neste laboratório.

### 13.5.5 Erros ao longo do tempo

```http
GET aula13-pdv/_search
{
  "size": 0,
  "query": { "term": { "log.level": "ERROR" } },
  "aggs": {
    "erros_por_minuto": {
      "date_histogram": {
        "field": "@timestamp",
        "fixed_interval": "1m",
        "time_zone": "UTC"
      }
    }
  }
}
```

Escolha um minuto com erros e compare com os eventos dos níveis INFO e WARN no mesmo período. Proximidade no tempo ajuda a investigar, mas não comprova uma relação de causa.

### 13.5.6 Duração das chamadas

```http
GET aula13-pdv/_search
{
  "size": 0,
  "query": { "exists": { "field": "pdv.duration_ms" } },
  "aggs": {
    "resumo_ms": { "stats": { "field": "pdv.duration_ms" } },
    "percentis_ms": {
      "percentiles": { "field": "pdv.duration_ms", "percents": [50, 95, 99] }
    }
  }
}
```

| Medida | Interpretação |
|---|---|
| Média | Valor médio das chamadas que registraram duração |
| P50 | Aproximadamente metade das durações está abaixo desse valor |
| P95 | Aproximadamente 95% das durações estão abaixo desse valor |
| Máximo | Maior duração observada na amostra |

Os percentis são estimativas. Essas medidas representam as chamadas encontradas no log, não todas as operações executadas pela aplicação.

**Atividade:** compare média e P95. Depois procure os eventos mais lentos:

```http
GET aula13-pdv/_search
{
  "size": 5,
  "query": { "exists": { "field": "pdv.duration_ms" } },
  "sort": [{ "pdv.duration_ms": "desc" }],
  "_source": ["@timestamp", "log.level", "pos.transaction_id", "pdv.duration_ms", "message"]
}
```

## 13.6 Explorando no Kibana

### 13.6.1 Criando a Data View e ajustando o tempo

1. Abra **Stack Management → Data Views**. Também é possível localizar **Data Views** pela busca global do Kibana.
2. Crie uma Data View com nome **Laboratório PDV**.
3. Use o padrão exato **`aula13-pdv`**. Evite `aula13-pdv*`, pois incluiria os rejeitados.
4. Selecione **`@timestamp`** como campo de tempo.
5. Abra **Discover** e selecione a Data View criada.

No seletor de tempo, utilize um intervalo **absoluto** que cubra os eventos históricos. Para trabalhar com as horas deste roteiro, configure **Advanced Settings → `dateFormat:tz` → `UTC`** no espaço do laboratório e selecione:

| Limite | Valor em UTC |
|---|---|
| Início | `2000-01-01 11:50:00` |
| Fim | `2000-01-01 13:10:00` |

Essa preferência afeta a exibição das datas no espaço. Se o espaço é compartilhado, combine a mudança com a turma. Se mantiver o fuso do navegador, converta os limites para esse fuso; o instante armazenado não muda.

**Se não aparecerem documentos, confira primeiro a Data View e o período.** O filtro padrão dos últimos 15 minutos não inclui estes dados.

### 13.6.2 Investigação no Discover

Adicione as colunas:

- `@timestamp`;
- `log.level`;
- `pos.transaction_id`;
- `pdv.duration_ms`;
- `log.message_body`.

Campos opcionais ficarão vazios em parte dos eventos. Abra o detalhe de um documento para consultar `message` e suas linhas de continuação.

Experimente estas consultas **KQL**, uma de cada vez:

| Objetivo | KQL |
|---|---|
| Apenas erros | `log.level: "ERROR"` |
| Erros e avisos | `log.level: ("ERROR" or "WARN")` |
| Eventos associados a uma transação | `pos.transaction_id: *` |
| Uma transação específica | `pos.transaction_id: "ID_OBTIDO_NA_CONSULTA"` |
| Eventos com duração | `pdv.duration_ms: *` |
| Chamadas acima de 250 ms | `pdv.duration_ms > 250` |
| Payload operacional extraído | `tags: "pdv_integracao"` |
| Falha na extração de JSON | `tags: ("_pdv_body_failure" or "_pdv_json_failure")` |

O limite de 250 ms é apenas um exemplo de filtro; resultado vazio não indica falha de ingestão. Escolha um limite a partir das durações observadas.

**Atividade:** filtre uma transação, ordene por tempo e compare a sequência com a consulta feita no Console. Salve a sessão do Discover como **PDV — investigação de transações**, usando a opção de salvar disponível na interface.

### 13.6.3 Criando o dashboard

Abra **Dashboards**, crie um dashboard e adicione visualizações **Lens**, usando a Data View **Laboratório PDV**. Mantenha o intervalo histórico selecionado e limpe os filtros de investigação que não devem afetar todos os painéis.

Criaremos cinco painéis:

| Painel | Visualização | Configuração principal |
|---|---|---|
| Eventos registrados | Metric | Contagem de registros |
| Eventos por transação | Tabela | Principais valores de `pos.transaction_id`; contagem de registros |
| Eventos por nível | Barras | `log.level` como principais valores; contagem de registros |
| Eventos ao longo do tempo | Linha ou barras empilhadas | `@timestamp` no eixo horizontal; contagem; divisão por `log.level` |
| Duração das chamadas | Tabela | Média e máximo de `pdv.duration_ms` |

**Painel 1 — Eventos registrados**

1. Adicione uma visualização Lens do tipo **Metric**.
2. Selecione a operação **Count of records**.
3. Salve com o título **Eventos registrados**.

**Painel 2 — Eventos por transação**

1. Crie uma tabela Lens.
2. Use **Top values / Principais valores** de `pos.transaction_id` para as linhas, com até 10 valores.
3. Use **Count of records** como medida e ordene pela contagem decrescente.
4. Salve como **Eventos por transação**.

O painel mostra os IDs com mais mensagens no período selecionado. Não representa a quantidade de vendas. Escolha um ID da tabela para investigar no Discover.

**Painel 3 — Eventos por nível**

1. Crie uma visualização de barras.
2. Use **Top values / Principais valores** de `log.level` como dimensão categórica, com até 10 valores.
3. Use **Count of records** como medida.
4. Compare as barras com a agregação `terms` feita no Console.

**Painel 4 — Eventos ao longo do tempo**

1. Use `@timestamp` como histograma de datas no eixo horizontal.
2. Use contagem de registros no eixo vertical.
3. Divida as séries por principais valores de `log.level`.
4. Utilize intervalo de um minuto, se disponível na configuração da dimensão. O modo automático também funciona, mas pode produzir outra divisão dos períodos.
5. Localize um período com erros e selecione a faixa para aproximar a análise.

**Painel 5 — Duração das chamadas**

1. Crie uma tabela Lens, sem divisão por linhas.
2. Adicione duas métricas para `pdv.duration_ms`: **Average** e **Maximum**.
3. Renomeie as colunas para **Média (ms)** e **Máximo (ms)**.
4. As métricas numéricas consideram os documentos que possuem esse campo. Não preencha os eventos sem duração com zero, pois isso alteraria a média.
5. Compare os valores com a consulta de agregações.

Salve o dashboard como **PDV — análise operacional**. Se houver a opção de salvar o período com o dashboard, habilite-a para facilitar a reabertura dos dados históricos.

> Um filtro global do dashboard afeta os painéis. Experimente `log.level: "ERROR"` para observar os erros e depois remova o filtro para recuperar a visão geral. Antes de interpretar uma contagem, confira os filtros e o período selecionado.

### 13.6.4 Interpretando o dashboard

Em dupla, respondam:

1. Qual nível concentra mais mensagens?
2. Os erros estão concentrados em um período ou distribuídos pela amostra?
3. Como a média das chamadas se compara ao máximo e ao P95 consultado no Console?
4. O que acontece com os painéis ao aplicar o filtro de uma única transação?
5. Quais conclusões dependem de consultar a mensagem completa?

Retire os filtros temporários ao terminar, para deixar uma visão geral salva.

## 13.7 Desafio final: da visualização à evidência

Escolha **um evento ERROR ou uma chamada entre as cinco mais lentas**. A investigação deve apresentar:

| Evidência | O que registrar |
|---|---|
| Momento | Timestamp do evento |
| Classificação | Nível e duração, se houver |
| Contexto | Transação associada ou indicação de que não há ID |
| Mensagem | Explicação do que o evento registra |
| Consulta | KQL ou Query DSL utilizada |
| Limite da conclusão | O que ainda falta para confirmar a causa ou o impacto |

Se houver ID, busque os outros eventos da transação. Se não houver, investigue uma janela de aproximadamente um minuto antes e depois, sem presumir que todos os eventos próximos sejam da mesma operação.

Ao apresentar o resultado, diferencie **o que o log mostra**, **a hipótese levantada** e **o que seria necessário verificar na aplicação**.

### 13.7.1 Relacionando com os capítulos anteriores

| Conceito | Aplicação neste laboratório |
|---|---|
| Query DSL | Busca exata, existência de campo, ordenação e agregações |
| Shards e réplicas | Um shard para uma amostra pequena; réplica no cluster |
| Mapping | Tipos definidos antes de indexar |
| Logstash | Multiline, parsing, conversão e saída HTTPS |
| Kibana | Discover, KQL, Lens e dashboard |
| ILM | Discussão sobre retenção dos logs quando a ingestão se tornar contínua |
| Machine Learning | Avaliar se há histórico suficiente antes de propor detecção de anomalias |
| Capacity Plan | Considerar volume diário, retenção, réplicas e tamanho indexado |

Para observar o tamanho efetivamente indexado:

```http
GET _cat/indices/aula13-pdv?v&h=index,health,docs.count,pri.store.size,store.size

GET aula13-pdv/_settings?filter_path=*.settings.index.number_of_shards,*.settings.index.number_of_replicas,*.settings.index.lifecycle
```

`pri.store.size` mostra o armazenamento dos shards primários; `store.size` inclui as cópias disponíveis. Compare com o arquivo de entrada, mas não projete capacidade de produção a partir desta pequena amostra sem considerar a representatividade dos dados.

**Discussão final:** para receber esses logs diariamente, quais mudanças seriam necessárias? Considere envio contínuo, rotação, identificadores, permissões, retenção e tratamento de falhas. Não aplique a política ILM de exclusão rápida dos exercícios anteriores a este índice.

A amostra cobre pouco mais de uma hora. Ela serve para investigação e visualização; não oferece, por si só, uma base confiável para aprender sazonalidade diária com Machine Learning.

## 13.8 Salvando os resultados

- Confirme que o índice principal possui os campos e as contagens esperadas.
- Salve o dashboard e a investigação do Discover.
- Encerre somente o processo Logstash iniciado para este laboratório, com `Ctrl+C` no respectivo terminal.
- Preserve os arquivos de configuração e o estado de leitura.

Não é necessário parar o Elasticsearch nem o Kibana.

## Referências

- [File input: leitura de arquivos e sincedb](https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-file)
- [Multiline: agrupamento de linhas em eventos](https://www.elastic.co/docs/reference/logstash/plugins/plugins-codecs-multiline)
- [Date filter: formatos e fuso horário](https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-date)
- [Elasticsearch output: publicação e TLS](https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch)
- [Lens: criação de visualizações](https://www.elastic.co/docs/explore-analyze/visualize/lens)
