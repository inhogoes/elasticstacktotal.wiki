## 8.1 - Introdução ao ILM

O **Index Lifecycle Management (ILM)** automatiza ações sobre índices: criar uma nova geração de escrita, ajustar características de armazenamento e excluir índices ao final da retenção. Neste capítulo, acompanharemos esse ciclo primeiro com um alias e depois com um data stream.

Os exercícios utilizam documentos fictícios e nomes exclusivos com prefixo `aula08-`. Não aplique estas políticas aos índices FIPE, conflitos, Beats ou Fleet dos capítulos anteriores. A fase de exclusão removerá os dados do laboratório automaticamente.

![Referência visual do Kibana — ILM 1](https://github.com/user-attachments/assets/bc473fd1-d355-46ea-bf35-d98922a6ec53)

### 8.1.1 Fases e ações

| Fase | Finalidade | Exemplos de ações |
|---|---|---|
| Hot | Receber gravações e atender consultas frequentes | Rollover e prioridade de recuperação |
| Warm | Manter dados com menor frequência de acesso | Read-only, shrink e force merge |
| Cold | Manter dados consultados com menor frequência | Migração para a camada cold e searchable snapshots, quando disponíveis |
| Frozen | Consultar dados por searchable snapshots parcialmente montados | Searchable snapshot, com infraestrutura e licença apropriadas |
| Delete | Encerrar a retenção | Excluir o índice e seus documentos |

Não é obrigatório usar todas as fases. Uma fase é uma etapa da política; um **data tier** é uma camada de nós com funções apropriadas. Declarar uma fase não cria nós, discos nem repositórios de snapshots.

No ambiente da turma, utilizaremos apenas **hot → delete**. Assim, a execução não depende de configurar tiers warm/cold/frozen. ILM não é um mecanismo de backup: snapshots e sua retenção são administrados separadamente. [Fases e ações do ILM](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management/index-lifecycle).

### 8.1.2 O que o rollover faz

O rollover cria um novo índice de escrita. Os documentos já gravados permanecem no índice anterior; não são copiados para a nova geração.

| Antes | Depois |
|---|---|
| `aula08-matriz-000001` recebe as escritas | `aula08-matriz-000002` recebe as novas escritas |
| Alias `aula08-matriz` referencia a primeira geração | O mesmo alias referencia as gerações mantidas, com apenas uma marcada para escrita |
| Consultas pelo alias retornam os dados existentes | Consultas pelo alias continuam abrangendo o histórico ainda retido |

No rollover por alias, o índice inicial precisa terminar em número, como `-000001`, ter `index.lifecycle.rollover_alias` configurado e estar associado ao alias com `is_write_index: true`. O sufixo de seis dígitos facilita acompanhar a sequência; não representa uma mudança no formato dos documentos.

O rollover não torna o índice anterior automaticamente imutável. A aplicação deve escrever pelo alias; uma escrita diretamente no índice antigo ainda pode ser possível se suas permissões e configurações permitirem.

### 8.1.3 Condições e tempo de execução

| Configuração | O que mede |
|---|---|
| `max_primary_shard_size` | Tamanho da maior shard primária; não inclui réplicas |
| `max_docs` | Documentos nas shards primárias, sem contar réplicas; depende do refresh |
| `max_age` | Tempo desde a criação do índice, não desde o timestamp dos documentos |
| `min_age` de uma fase | Idade mínima para entrar na fase, respeitando a conclusão das ações anteriores |

Com várias condições, basta atingir uma `max_*`, mas todas as condições `min_*` configuradas precisam estar satisfeitas. Por padrão, índices vazios não fazem rollover apenas por idade.

**ILM é periódico, não é um gatilho síncrono por documento.** O quinto documento pode tornar o índice elegível, mas não garante que o sexto já entre em outra geração. Por isso, faremos uma carga de cinco documentos, confirmaremos a troca do índice de escrita e só então enviaremos mais dois.

Após um rollover, o `min_age` das fases seguintes é calculado a partir do rollover. Uma exclusão com `min_age: 5m` torna o índice elegível após cinco minutos; não promete exclusão naquele segundo. O timestamp dos documentos não define esse prazo. [Condições de rollover](https://www.elastic.co/docs/reference/elasticsearch/index-lifecycle-actions/ilm-rollover).

## 8.2 - Preparando o laboratório e conhecendo o Kibana

Todos os blocos `http` são executados em **Dev Tools → Console**, com a conta administradora do laboratório. Execute cada etapa e confira a resposta antes de avançar.

### 8.2.1 Conferindo o ambiente

```http
GET /

GET /_cluster/health

GET /_ilm/status

GET /_cluster/settings?include_defaults=true&flat_settings=true
```

Confira a versão `9.5.3`, primárias disponíveis e `operation_mode: RUNNING`. Se ILM estiver parado no cluster da turma, inicie-o antes de continuar:

```http
POST /_ilm/start
```

O comando inicia o serviço ILM do cluster inteiro, incluindo outras políticas existentes. Não é necessário parar o serviço para criar ou editar uma política.

### 8.2.2 Intervalo de avaliação durante a aula

O padrão de `indices.lifecycle.poll_interval` é **10 minutos** e uma ação pode exigir mais de uma avaliação. Para acompanhar estes exercícios com menos espera, o instrutor pode ajustar temporariamente o intervalo no cluster do laboratório.

Na resposta de `_cluster/settings`, anote o valor anterior de `indices.lifecycle.poll_interval` em `persistent` e `transient`. Se existir um valor em `transient`, ele prevalece sobre `persistent`: mantenha a configuração existente e conduza a prática nesse intervalo, em vez de executar a alteração abaixo.

Se não houver override em `transient`, execute:

```http
PUT /_cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": "15s"
  }
}
```

Isso afeta **todas as políticas ILM do cluster**, não apenas este exercício. O valor é didático; restaure a configuração anterior na seção 8.5. Mesmo com 15 segundos, aguarde a resposta das APIs, não um cronômetro exato. [Configurações do ILM](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/index-lifecycle-management-settings).

### 8.2.3 Política, template e índice inicial

![Referência visual do Kibana — ILM 2](https://github.com/user-attachments/assets/39727fce-a7c2-4d7e-9d21-6586db6cfc54)

| Objeto | Responsabilidade | Ordem de criação |
|---|---|---|
| Policy | Define fases, condições e ações | 1 |
| Index template | Aplica mapping, settings e vínculo com a policy aos novos índices | 2 |
| Índice de bootstrap | Primeira geração, associada ao alias de escrita | 3 |
| Documentos | Alimentam o índice por meio do alias | 4 |

Um template não cria índices nem modifica retroativamente os que já existem. Criar a política também não inicia uma ingestão. Por isso, a ordem acima faz parte do exercício.

### 8.2.4 Localizando os recursos no Kibana

Use a busca global para abrir **Index Lifecycle Policies** e **Index Management**. Em Index Management, examine **Index Templates**. As APIs da seção 8.3 criarão os mesmos objetos para que a turma trabalhe com valores explícitos.

![Referência visual do Kibana — ILM 3](https://github.com/user-attachments/assets/eb81ab01-295e-4610-bbc0-a432cfbff1af)

![Referência visual do Kibana — ILM 4](https://github.com/user-attachments/assets/63923813-e54d-4b07-862b-7aa42fe1ea98)

No formulário do template, observe nome, index patterns e prioridade. Nosso padrão será `aula08-matriz-*`; a prioridade será `250`. Não serão necessários component templates.

![Referência visual do Kibana — ILM 5](https://github.com/user-attachments/assets/575b40fb-bceb-4c39-bbc2-13e61852cfb0)

Nos settings, usaremos uma primária e uma réplica, aproveitando os nós de dados do laboratório. Se a réplica não alocar, examine a saúde do cluster; não remova a réplica apenas para ocultar um problema de alocação.

![Referência visual do Kibana — ILM 6](https://github.com/user-attachments/assets/d65f89a6-8889-4c7a-8a9e-469d62610f94)

No mapping, `nome` e `endereco` serão `text`, e `codigo` será `keyword`. O alias de escrita será criado somente no bootstrap, sem repetir `is_write_index: true` no template.

![Referência visual do Kibana — ILM 7](https://github.com/user-attachments/assets/c5c0b9b0-542b-4e1b-9f7c-f80917490d9e)

![Referência visual do Kibana — ILM 8](https://github.com/user-attachments/assets/a33a38b5-7a02-435e-80fb-c45f19a289e6)

![Referência visual do Kibana — ILM 9](https://github.com/user-attachments/assets/fb2b0f3e-3d48-4bdc-b4a7-b4d3eb0c404f)

As capturas ilustram os formulários e podem mostrar os nomes antigos `matriz` e `matriz-alias`. Nos comandos e verificações deste capítulo, utilize os nomes `aula08-` definidos nas tabelas e exemplos. Não crie uma segunda versão dos objetos seguindo os valores das capturas.

## 8.3 - Laboratório: rollover com alias

### 8.3.1 Criando a política

Em **Index Lifecycle Policies**, localize a criação e edição de políticas:

![Referência visual do Kibana — ILM 10](https://github.com/user-attachments/assets/01a3de7b-0965-44dc-9320-379254a413ab)

![Referência visual do Kibana — ILM 11](https://github.com/user-attachments/assets/7beb4477-518c-4f66-a9ea-e56ba2e848c0)

![Referência visual do Kibana — ILM 12](https://github.com/user-attachments/assets/dddcd810-1240-4dd2-94df-2748e2d7db4b)

![Referência visual do Kibana — ILM 13](https://github.com/user-attachments/assets/00b9541d-1df6-42d8-b066-459d567959d8)

Crie a política abaixo pelo Console. Os limites são pequenos para observar o ciclo durante a aula: rollover com cinco documentos e exclusão cinco minutos após o rollover.

```http
PUT /_ilm/policy/aula08-matriz-ilm
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": { "max_docs": 5 }
        }
      },
      "delete": {
        "min_age": "5m",
        "actions": { "delete": {} }
      }
    }
  }
}

GET /_ilm/policy/aula08-matriz-ilm
```

Confira `acknowledged: true` e os valores salvos. Reabra a política no Kibana para relacionar o JSON aos campos Hot/Rollover e Delete. Não acrescente condições sugeridas pelo formulário ao exercício.

### 8.3.2 Associando a política ao template

![Referência visual do Kibana — ILM 14](https://github.com/user-attachments/assets/9fb2110d-286b-434f-8ab9-65d65ab0446f)

![Referência visual do Kibana — ILM 15](https://github.com/user-attachments/assets/6de7110e-4d70-413c-afb6-4baeae3ac97f)

```http
PUT /_index_template/aula08-matriz-template
{
  "index_patterns": ["aula08-matriz-*"],
  "priority": 250,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "aula08-matriz-ilm",
      "index.lifecycle.rollover_alias": "aula08-matriz"
    },
    "mappings": {
      "properties": {
        "nome": { "type": "text" },
        "codigo": { "type": "keyword" },
        "endereco": { "type": "text" }
      }
    }
  }
}

POST /_index_template/_simulate_index/aula08-matriz-000001
```

Na simulação, confira o mapping e os dois settings `index.lifecycle.*`. Se outro template prevalecer, resolva a sobreposição antes do bootstrap. Templates com padrões sobrepostos não têm todos os seus conteúdos somados: a prioridade determina o composable template selecionado.

![Referência visual do Kibana — ILM 18](https://github.com/user-attachments/assets/b7f5c572-1d44-4885-930c-223c67083de9)

### 8.3.3 Criando o bootstrap

```http
PUT /aula08-matriz-000001
{
  "aliases": {
    "aula08-matriz": { "is_write_index": true }
  }
}

GET /_alias/aula08-matriz

GET /aula08-matriz-000001/_settings?flat_settings=true

GET /aula08-matriz-000001/_ilm/explain
```

Espere o alias associado à primeira geração, `is_write_index: true`, `managed: true` e a política `aula08-matriz-ilm`. A ação e o passo podem mudar entre consultas.

![Referência visual do Kibana — ILM 16](https://github.com/user-attachments/assets/ea60ffc1-dab7-4ebc-9724-95c9b075a662)

![Referência visual do Kibana — ILM 17](https://github.com/user-attachments/assets/24e848fc-4dd6-4a24-9542-429a74a79118)

Se o índice já existir, não repita a carga sem conferir seu conteúdo e sua fase. Estes resultados esperados pressupõem uma execução nova, sem documentos anteriores nesses nomes.

### 8.3.4 Inserindo os cinco primeiros documentos

Execute o bloco Bulk completo, incluindo a última quebra de linha. `require_alias=true` impede que um erro no nome crie um índice comum no lugar do alias.

```http
POST /aula08-matriz/_bulk?refresh=true&require_alias=true
{"index":{"_id":"001"}}
{"nome":"João Silva","codigo":"001","endereco":"Rua A, 123"}
{"index":{"_id":"002"}}
{"nome":"Maria Souza","codigo":"002","endereco":"Rua B, 456"}
{"index":{"_id":"003"}}
{"nome":"Carlos Alberto","codigo":"003","endereco":"Rua C, 789"}
{"index":{"_id":"004"}}
{"nome":"Ana Paula","codigo":"004","endereco":"Rua D, 101"}
{"index":{"_id":"005"}}
{"nome":"José Pereira","codigo":"005","endereco":"Rua E, 202"}

```

Confira `errors: false` e `_index: aula08-matriz-000001` nos itens. O refresh permite que os cinco documentos entrem na contagem usada pela condição de rollover.

### 8.3.5 Acompanhando a troca do índice de escrita

```http
GET /_alias/aula08-matriz

GET /aula08-matriz-*/_ilm/explain

GET /_cat/indices/aula08-matriz-*?v&h=index,health,docs.count,pri,rep&s=index
```

Aguarde até aparecer `aula08-matriz-000002` com `is_write_index: true`. A primeira geração continua no alias, mas deixa de receber escritas por ele. Não envie a segunda carga antes dessa confirmação.

O estado `hot / rollover / check-rollover-ready` pode ser normal enquanto o ILM aguarda uma condição ou sua próxima avaliação. `_ilm/explain` mostra o estado atual, não uma previsão com horário exato de execução.

![Referência visual do Kibana — ILM 20](https://github.com/user-attachments/assets/fcbfb1c4-0c9f-4bfd-9328-00db1e59fb7a)

#### Alternativa didática: rollover pela API

Se o instrutor optar por demonstrar a API enquanto a primeira geração ainda é a de escrita, faça primeiro uma simulação:

```http
POST /aula08-matriz/_rollover?dry_run=true
{
  "conditions": { "max_docs": 5 }
}
```

`dry_run: true` não cria uma nova geração. Observe a condição e o `old_index`. Para executar uma avaliação imediata com a mesma condição:

```http
POST /aula08-matriz/_rollover
{
  "conditions": { "max_docs": 5 }
}
```

Uma resposta `rolled_over: true` informa que a API realizou a troca. Se o ILM já tiver rotacionado, a API avaliará o novo índice vazio e a condição não será atendida. Essa chamada manual não comprova uma execução automática pelo ILM; ele continuará administrando as fases posteriores.

![Referência visual do Kibana — ILM 19](https://github.com/user-attachments/assets/ef99463b-b988-4400-ba18-807494f719d8)

Uma chamada de rollover **sem condições** força a criação da próxima geração. Não a utilize neste roteiro, pois repetí-la criaria gerações adicionais e mudaria os resultados esperados.

### 8.3.6 Gravando na segunda geração

Assim que a segunda geração estiver marcada para escrita, execute:

```http
POST /aula08-matriz/_bulk?refresh=true&require_alias=true
{"index":{"_id":"006"}}
{"nome":"Pedro Santos","codigo":"006","endereco":"Rua F, 303"}
{"index":{"_id":"007"}}
{"nome":"Roberta Lima","codigo":"007","endereco":"Rua G, 404"}

GET /aula08-matriz/_search
{
  "size": 10,
  "sort": [{ "codigo": "asc" }],
  "aggs": { "por_indice": { "terms": { "field": "_index" } } }
}
```

Antes da exclusão da primeira geração, espere sete documentos: cinco em `000001` e dois em `000002`. O campo `_index` identifica onde cada documento está armazenado. IDs são únicos por índice; reenviar um ID pelo alias depois de um rollover pode criar outro documento em outra geração.

### 8.3.7 Observando a retenção

```http
GET /aula08-matriz-*/_ilm/explain

GET /_alias/aula08-matriz

GET /aula08-matriz/_count
```

Após cinco minutos desde o rollover, mais o tempo das avaliações necessárias, a primeira geração poderá ser excluída. Quando isso ocorrer, a consulta pelo alias retornará apenas os dois documentos da segunda geração.

Um `404` ao consultar diretamente `aula08-matriz-000001` depois de sua exclusão é esperado. A política exclui **o índice inteiro**, não documentos selecionados por data. Com apenas dois documentos, `000002` permanece aguardando atingir cinco; esta política não possui rollover por idade.

## 8.4 - Laboratório: ILM com data stream

### 8.4.1 Entendendo a diferença

Um data stream oferece um nome lógico para dados de eventos, com backing indices administrados pelo Elasticsearch. Cada documento exige **`@timestamp`**, mapeado como `date` ou `date_nanos`.

| Índices com alias | Data stream |
|---|---|
| Bootstrap e alias de escrita explícitos | Primeiro backing index criado ao criar o data stream |
| Requer `index.lifecycle.rollover_alias` | Não configure rollover alias |
| Template comum | Template com `data_stream: {}` |
| Aplicação escreve no alias | Aplicação escreve no nome do data stream |

Utilizaremos um data stream comum, sem configurar TSDS, e ILM para seus backing indices. **Data Stream Lifecycle** é outro mecanismo de ciclo de vida; não configure os dois mecanismos neste exercício. [ILM com data streams](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management/tutorial-time-series-with-data-streams).

### 8.4.2 Criando a política e o template

```http
PUT /_ilm/policy/aula08-eventos-ilm
{
  "policy": {
    "phases": {
      "hot": { "actions": { "rollover": { "max_docs": 5 } } },
      "delete": { "min_age": "5m", "actions": { "delete": {} } }
    }
  }
}

PUT /_index_template/aula08-eventos-template
{
  "index_patterns": ["aula08-eventos-*"],
  "priority": 250,
  "data_stream": {},
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "aula08-eventos-ilm"
    },
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "nome": { "type": "text" },
        "codigo": { "type": "keyword" },
        "endereco": { "type": "text" }
      }
    }
  }
}

POST /_index_template/_simulate_index/aula08-eventos-teste
```

O padrão não se sobrepõe a `aula08-matriz-*`. Confira o mapping de `@timestamp` e a política antes de criar o data stream.

### 8.4.3 Criando o data stream

```http
PUT /_data_stream/aula08-eventos-teste

GET /_data_stream/aula08-eventos-teste

GET /aula08-eventos-teste/_ilm/explain
```

Confira o primeiro backing index na lista `indices`, a geração inicial e `managed: true` no explain. Não monte manualmente seu nome `.ds-...`: copie-o da resposta quando precisar consultar um backing index específico.

### 8.4.4 Inserindo os eventos

Em um data stream, Bulk deve utilizar **`create`**, não `index`. As datas abaixo são fixas para tornar o exercício reproduzível; não são o relógio da retenção do ILM.

```http
POST /aula08-eventos-teste/_bulk?refresh=true
{"create":{}}
{"@timestamp":"2026-09-01T12:00:00Z","nome":"João Silva","codigo":"001","endereco":"Rua A, 123"}
{"create":{}}
{"@timestamp":"2026-09-01T12:01:00Z","nome":"Maria Souza","codigo":"002","endereco":"Rua B, 456"}
{"create":{}}
{"@timestamp":"2026-09-01T12:02:00Z","nome":"Carlos Alberto","codigo":"003","endereco":"Rua C, 789"}
{"create":{}}
{"@timestamp":"2026-09-01T12:03:00Z","nome":"Ana Paula","codigo":"004","endereco":"Rua D, 101"}
{"create":{}}
{"@timestamp":"2026-09-01T12:04:00Z","nome":"José Pereira","codigo":"005","endereco":"Rua E, 202"}

```

Confira `errors: false`. Execute essa carga uma vez: os IDs são gerados automaticamente, portanto repeti-la acrescenta documentos.

### 8.4.5 Confirmando o rollover e escrevendo novamente

```http
GET /_data_stream/aula08-eventos-teste

GET /aula08-eventos-teste/_ilm/explain
```

Aguarde a nova geração aparecer. O último item da lista de backing indices é o índice de escrita. Somente depois da troca, envie:

```http
POST /aula08-eventos-teste/_bulk?refresh=true
{"create":{}}
{"@timestamp":"2026-09-01T12:05:00Z","nome":"Pedro Santos","codigo":"006","endereco":"Rua F, 303"}
{"create":{}}
{"@timestamp":"2026-09-01T12:06:00Z","nome":"Roberta Lima","codigo":"007","endereco":"Rua G, 404"}

GET /aula08-eventos-teste/_search
{
  "size": 10,
  "sort": [{ "codigo": "asc" }],
  "aggs": { "por_indice": { "terms": { "field": "_index" } } }
}
```

Antes da exclusão, espere cinco documentos no primeiro backing index e dois no segundo. Após o prazo e a execução da fase delete, restarão os dois mais recentes. O data stream continua existindo; a exclusão do backing index antigo não equivale à exclusão do data stream.

### 8.4.6 Acompanhando pelo Kibana

Em **Index Management → Data Streams**, abra `aula08-eventos-teste` e examine seus backing indices. A página **Streams** também oferece a gestão de streams na versão utilizada; para esta prática, mantenha a política ILM já configurada pelas APIs.

Para consultar os documentos no Discover, crie um data view com index pattern `aula08-eventos-teste` e campo de tempo `@timestamp`. Use o intervalo absoluto de **2026-09-01 00:00:00 a 2026-09-02 00:00:00**, em UTC, e adicione `codigo`, `nome` e `_index` às colunas.

Se demorar até depois da exclusão, o Discover mostrará apenas os documentos ainda retidos. Um filtro temporal não recupera índices excluídos.

## 8.5 - Diagnóstico e encerramento

### 8.5.1 Interpretando o explain

```http
GET /aula08-matriz-*/_ilm/explain

GET /aula08-eventos-teste/_ilm/explain
```

| Campo | Leitura |
|---|---|
| `managed` | Indica se o índice é administrado pelo ILM |
| `policy` | Política associada ao índice |
| `phase`, `action`, `step` | Etapa atual da execução |
| `lifecycle_date_millis` e `age` | Referência temporal do ciclo de vida |
| `failed_step` e `step_info` | Detalhes úteis quando há erro |
| `phase_execution` | Definição de fase que o índice está executando |

O ILM pode manter uma definição de fase em cache. Editar a política não implica substituir imediatamente toda a fase que um índice já está executando. Confira a política salva e `phase_execution` antes de interpretar o resultado.

### 8.5.2 Problemas comuns

| Sintoma | Verificação e correção |
|---|---|
| `managed: false` | Confira o vínculo com a política nos settings e o template selecionado na criação |
| Alias não aponta para o índice | Confira `GET /_alias/aula08-matriz` e `index.lifecycle.rollover_alias` |
| Mais de um write index | Corrija o alias; apenas uma geração deve ter `is_write_index: true` |
| Rollover ainda não ocorreu | Confira contagem após refresh, condição, intervalo de avaliação e `_ilm/status` |
| Delete não ocorreu no instante esperado | Confira data do rollover, fase anterior e periodicidade; `5m` é idade mínima |
| Índice yellow ou alocação pendente | Examine a disponibilidade dos nós e shards antes de avançar |
| Data stream rejeita documento | Confira `@timestamp`, formato de data e ação Bulk `create` |
| Template incorreto | Simule o nome e resolva padrões/prioridades antes de criar o recurso |

Depois de corrigir a causa de um índice em estado `ERROR`, solicite nova tentativa **somente para esse índice**. Exemplo, se a primeira geração ainda existir e estiver em erro:

```http
POST /aula08-matriz-000001/_ilm/retry
```

`retry` não força uma condição de rollover ainda não atendida. Não use `_ilm/move` nem pare o ILM do cluster inteiro para acelerar a aula. [Diagnóstico de erros do ILM](https://www.elastic.co/docs/troubleshoot/elasticsearch/index-lifecycle-management-errors).

### 8.5.3 Restaurando o intervalo de avaliação

Se você alterou `indices.lifecycle.poll_interval` na seção 8.2, restaure o valor anterior. Se **não existia valor persistent antes do exercício**, remova somente o override criado:

```http
PUT /_cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": null
  }
}

GET /_cluster/settings?include_defaults=true&flat_settings=true
```

Se já havia valor personalizado em `persistent`, use esse valor no lugar de `null`. Não modifique os demais settings do cluster. Os índices do laboratório continuam seguindo suas políticas após essa restauração.

### 8.5.4 O que deve ficar claro

- Política, template e bootstrap têm responsabilidades diferentes.
- Rollover altera o destino das próximas escritas e preserva o histórico ainda retido.
- A execução é periódica; a divisão em cinco e dois documentos depende de confirmar a troca entre as cargas.
- A retenção do ILM atua sobre índices, não sobre o timestamp individual de cada documento.
- Data streams exigem `@timestamp` e dispensam o rollover alias manual.

Os limites de cinco documentos e cinco minutos servem apenas à demonstração. Em um ambiente real, tamanho de shard, volume, frequência de rollover e prazo de retenção devem ser dimensionados juntos; criar muitos índices pequenos aumenta o custo de gerenciamento.
