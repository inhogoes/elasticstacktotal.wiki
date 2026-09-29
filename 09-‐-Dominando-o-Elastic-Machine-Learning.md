**Versão do laboratório: Elasticsearch e Kibana 9.5.3, em instalação autogerenciada.**

## 9.1 - Introdução e preparação

Neste capítulo, utilizaremos Machine Learning para analisar o volume diário de eventos já importados e executar um modelo de embeddings dentro do Elasticsearch. Primeiro vamos distinguir as tarefas; depois acompanharemos os resultados no Kibana e nas APIs.

| Etapa | Dados e recursos | Resultado |
|---|---|---|
| Detecção de anomalias | Índice `brasil-conflito`, do capítulo 7 | Job que analisa a quantidade de registros por dia |
| NLP e embeddings | Modelo pré-treinado importado com Eland | Vetor gerado a partir de um texto |
| Busca semântica | Três documentos de exemplo | Recuperação por similaridade vetorial |

Os blocos `http` são executados em **Dev Tools → Console**. Os blocos `bash` são executados na VM, com o usuário indicado. Utilize a conta administradora do laboratório; o usuário de leitura criado no capítulo 7 não possui as permissões necessárias.

### 9.1.1 Licença, nós e memória

```http
GET /

GET /_license

GET /_nodes?filter_path=nodes.*.name,nodes.*.roles

GET /_ml/info
```

Confira a versão, uma licença que inclua os recursos de ML e pelo menos um nó com a role `ml`. Se o trial já foi ativado no capítulo 7, confira sua validade em **License Management**. Uma instalação com licença Basic não habilita automaticamente todos os laboratórios abaixo.

Machine Learning vem habilitado por padrão. Se `node.roles` foi definido explicitamente, ele precisa incluir `ml` em um nó apropriado, preservando as outras funções necessárias. Não substitua as roles existentes por `[ml]`: isso mudaria a função do nó e poderia afetar os dados do laboratório. Alterações de roles exigem reinício planejado.

Os processos nativos de ML usam memória além do heap Java. As três instâncias Elasticsearch desta VM compartilham a mesma RAM física; não representam três máquinas com memória independente. Execute os laboratórios em sequência, concluindo o job de anomalias antes de implantar o modelo NLP. A role `ml` sozinha não garante capacidade livre para a execução.

Em x86_64, a CPU precisa suportar SSE4.2. No terminal, confira os recursos:

```bash
lscpu | grep -i sse4_2
free -h
df -h /opt/elastic
```

Se uma tarefa permanecer aguardando alocação, examine a mensagem de atribuição e a memória disponível antes de aumentar limites. [Requisitos de Machine Learning](https://www.elastic.co/docs/explore-analyze/machine-learning/setting-up-machine-learning).

### 9.1.2 Conferindo os dados do capítulo 7

```http
GET /brasil-conflito/_count

GET /brasil-conflito/_field_caps?fields=DATA_EVENTO,EVENT_TYPE,LOCATION,FATALITIES

GET /brasil-conflito/_search
{
  "size": 0,
  "aggs": {
    "inicio": { "min": { "field": "DATA_EVENTO" } },
    "fim": { "max": { "field": "DATA_EVENTO" } }
  }
}
```

Espere **62.861 documentos**, `DATA_EVENTO` do tipo `date` e datas entre **2018-01-01** e **2023-01-20**. O data view `Brasil - Conflitos` deve apontar para `brasil-conflito` e usar `DATA_EVENTO` como campo temporal.

Se a carga estiver incompleta ou duplicada, corrija-a antes de treinar. A política de exclusão do capítulo 8 foi criada apenas para os índices `aula08-*`; ela não deve ser aplicada a esta base.

## 9.2 - Anomaly Detection e Data Frame Analytics

São recursos diferentes, com perguntas e resultados próprios:

| Recurso | Pergunta típica | Como trabalha | Resultado |
|---|---|---|---|
| Anomaly Detection | O comportamento mudou de forma incomum ao longo do tempo? | Modela métricas e ocorrências em intervalos temporais | Registros de anomalias e pontuações |
| Outlier Detection | Quais linhas diferem das demais em suas características? | Analisa exemplos tabulares sem alvo rotulado | Índice de destino com outlier scores |
| Regression | Qual valor numérico pode ser estimado? | Aprende com um campo numérico alvo conhecido | Previsões, avaliação e modelo treinado |
| Classification | A qual classe um exemplo pertence? | Aprende com categorias alvo conhecidas | Classe prevista, avaliação e modelo treinado |

Outlier detection, regression e classification são os tipos de **Data Frame Analytics**. Não existe uma opção genérica de clustering nesse conjunto de análises. Transformações e agregações de dados também não devem ser confundidas com treinamento de um modelo. [Data Frame Analytics](https://www.elastic.co/docs/explore-analyze/machine-learning/data-frame-analytics/ml-dfa-overview).

O assistente de Anomaly Detection não permite selecionar livremente redes LSTM, K-Means ou Isolation Forest. Nele configuramos funções detectoras, campos, divisões e parâmetros do job.

Para uma futura regressão com FIPE, seria necessário definir o preço como alvo, selecionar características úteis e separar treino/teste sem vazar observações do mesmo veículo entre meses. Uma divisão aleatória mal planejada pode produzir uma avaliação otimista. Neste capítulo, a prática principal será temporal, usando os eventos.

## 9.3 - NLP: tarefas e limites

Natural Language Processing trata do processamento de linguagem. No Elasticsearch, modelos compatíveis podem executar tarefas de inferência sobre textos.

| Tarefa | Exemplo | Saída |
|---|---|---|
| Text embedding | Representar uma pergunta ou um documento | Vetor numérico |
| Text classification | Classificar sentimento com modelo apropriado | Rótulo e pontuação |
| Named entity recognition | Identificar entidades em um texto | Entidades e categorias |
| Text similarity | Comparar textos com modelo apropriado | Pontuação de similaridade |

Importar um modelo de embeddings não habilita tradução, resumo ou geração de respostas. A tarefa, a arquitetura, o idioma e o formato do modelo precisam ser compatíveis com a integração. Nem todo modelo disponível no Hugging Face pode ser importado pelo Eland.

## 9.4 - Séries temporais e bucket span

Uma série temporal relaciona observações ao tempo. Eventos individuais podem chegar em intervalos irregulares; o job os organiza em buckets para analisar uma medida.

| Conceito | Aplicação no laboratório |
|---|---|
| Campo temporal | `DATA_EVENTO` |
| Medida | Quantidade de documentos |
| Bucket span | `1d`, um dia |
| Histórico | Janeiro de 2018 até janeiro de 2023 |
| Sazonalidade | Padrões que podem se repetir, como diferenças por dia da semana |
| Anomalia | Desvio estatístico em relação ao comportamento aprendido |

Os eventos desta base foram normalizados à meia-noite UTC porque a fonte informa somente o dia. Um bucket de minutos criaria muitos intervalos vazios e não representaria uma resolução temporal que a fonte realmente possui.

Buckets muito curtos podem produzir ruído; buckets muito longos podem esconder variações. `1d` é uma escolha didática coerente com esses dados. Não é uma configuração universal para logs ou métricas.

Detecção de anomalias e previsão são tarefas diferentes. Um job não faz forecast apenas por apresentar um gráfico temporal. Também não interpreta uma anomalia como prova de fraude, causalidade ou erro na fonte.

## 9.5 - Busca semântica

Busca lexical compara termos e seus tratamentos pelo analisador. Busca semântica usa representações aprendidas para recuperar textos relacionados, inclusive quando não compartilham exatamente as mesmas palavras.

| Abordagem | Ponto forte | Limitação a considerar |
|---|---|---|
| Lexical | Termos exatos, códigos, nomes e vocabulário do domínio | Pode não aproximar paráfrases |
| Semântica | Similaridade entre perguntas e textos relacionados | Pode aproximar documentos inadequados ao contexto |
| Híbrida | Combinação de sinais lexicais e semânticos | Exige avaliação da combinação e do ranking |

Nenhuma dessas opções garante relevância perfeita. Busca semântica também não personaliza resultados automaticamente: isso exige dados e lógica adicionais.

## 9.6 - Fluxo da busca semântica

1. Escolher um modelo compatível com a tarefa e o idioma.
2. Gerar embeddings dos documentos.
3. Armazenar os vetores em um campo compatível.
4. Gerar o embedding da consulta com o mesmo modelo.
5. Recuperar vizinhos próximos e avaliar os resultados.

Neste laboratório utilizaremos `dense_vector` e um pipeline de inferência para tornar cada etapa visível. O Elastic também oferece `semantic_text` e inference endpoints para outros fluxos; eles não são necessários para concluir esta prática.

## 9.7 - Embeddings e dimensões

Um embedding é uma representação numérica aprendida. A quantidade de dimensões depende do **modelo**, não é um valor fixo do Elasticsearch. O modelo da prática produzirá **384 dimensões**.

![Referência visual — Machine Learning 1](https://github.com/user-attachments/assets/4848e84a-62de-453c-96c4-8a3e5fc7beed)

| Componente da figura | O que acontece |
|---|---|
| Transform into embedding | O modelo transforma o documento em um vetor |
| Query transform into embedding | O mesmo modelo transforma a consulta |
| Vector representation | Vetores compatíveis são armazenados e comparados |
| Nearest neighbor | A busca seleciona vetores próximos pela métrica configurada |
| Result | Documentos são retornados com pontuações de relevância |

Ter o mesmo número de dimensões não torna embeddings de modelos diferentes compatíveis. Se trocar o modelo, planeje gerar novamente os vetores. Proximidade numérica é um sinal de relevância, não uma comprovação de que o texto está correto.

## 9.8 - Laboratório de Anomaly Detection

### 9.8.1 Conhecendo as opções de criação

Abra **Machine Learning → Anomaly Detection → Create job** e selecione `Brasil - Conflitos`.

![Referência visual — Machine Learning 2](https://github.com/user-attachments/assets/c32bc099-d294-4b44-ac98-401ae9982859)

| Opção | Uso no Elastic |
|---|---|
| Single metric | Uma função detectora para uma série |
| Multi-metric | Vários detectores e/ou divisões em séries; não significa cálculo automático de correlação |
| Population | Comparação de entidades com uma população de referência |
| Categorization | Categorias aprendidas de mensagens de texto, frequentemente logs |
| Rare | Análise de valores ou ocorrências raras |
| Geo | Análise de localização com campos e funções apropriados |
| Advanced | Configuração detalhada de detectores e parâmetros, não seleção livre de algoritmos |

Data Visualizer ajuda a explorar os dados; não é um tipo de detector.

### 9.8.2 Definindo o intervalo

Escolha **Single metric** e selecione o histórico completo: **2018-01-01 00:00:00 UTC a 2023-01-21 00:00:00 UTC**. A data final inclui todos os registros do dia 20.

![Referência visual — Machine Learning 3](https://github.com/user-attachments/assets/7341d000-8f5a-4597-8000-b9788033e48e)

Não utilize os últimos 15 minutos. Este é um processamento histórico com término definido, não uma coleta em tempo real.

### 9.8.3 Configurando a métrica e criando o job

![Referência visual — Machine Learning 4](https://github.com/user-attachments/assets/238020a4-11ed-4795-b7e3-5c5d065e7b63)

Configure:

| Campo | Valor |
|---|---|
| Job ID | `aula09-eventos-diarios` |
| Function | `count`, exibido como Count / Event rate |
| Campo numérico | Nenhum: contaremos documentos |
| Bucket span | `1d` |
| Divisão por entidade | Nenhuma neste primeiro job |
| Campo de tempo | `DATA_EVENTO`, proveniente do data view |
| Query do datafeed | Todos os documentos, sem filtros adicionais |

Na validação, confira o resumo e as estimativas de memória. Salve e inicie o processamento do período histórico. Não escolha soma de `FATALITIES`: isso responderia a uma pergunta diferente.

`count` pode identificar volumes anormalmente altos ou baixos. `high_count` restringiria a análise a volumes altos. [Funções de contagem](https://www.elastic.co/docs/reference/machine-learning/ml-count-functions).

### 9.8.4 Alternativa pelo Console

Use esta alternativa **somente se não criou o job pela interface**. Ela explicita a configuração e fixa o nome do datafeed. Não execute os dois caminhos para criar o mesmo job.

```http
PUT /_ml/anomaly_detectors/aula09-eventos-diarios
{
  "description": "Contagem diaria dos eventos do capitulo 7",
  "analysis_config": {
    "bucket_span": "1d",
    "detectors": [{ "function": "count", "detector_description": "Eventos por dia" }]
  },
  "data_description": { "time_field": "DATA_EVENTO" },
  "analysis_limits": { "model_memory_limit": "64mb" }
}

PUT /_ml/datafeeds/datafeed-aula09-eventos-diarios
{
  "job_id": "aula09-eventos-diarios",
  "indices": ["brasil-conflito"],
  "query": { "match_all": {} }
}

POST /_ml/anomaly_detectors/aula09-eventos-diarios/_open

POST /_ml/datafeeds/datafeed-aula09-eventos-diarios/_start
{
  "start": "2018-01-01T00:00:00Z",
  "end": "2023-01-21T00:00:00Z"
}
```

O job define a análise. O datafeed busca os documentos no Elasticsearch e os entrega ao job. O datafeed só pode iniciar depois que o job estiver aberto. Os 64 MB são o limite do modelo deste job simples, não a memória total consumida pelo processo de ML.

### 9.8.5 Conferindo o processamento

```http
GET /_ml/anomaly_detectors/aula09-eventos-diarios/_stats

GET /_ml/datafeeds/_all
```

No segundo resultado, encontre o datafeed cujo `job_id` é `aula09-eventos-diarios`. Se foi criado pelo Console acima, seu nome é `datafeed-aula09-eventos-diarios`; no caminho pela interface, utilize o ID efetivamente exibido nos detalhes do job.

Em `_stats`, confira `data_counts.processed_record_count`, `input_record_count`, contadores de datas inválidas e `model_size_stats.memory_status`. Com a base completa e sem filtros, espere **62.861 registros processados** e nenhuma data inválida.

Ao atingir o final do processamento histórico, o datafeed para e o job é fechado automaticamente. Isso não é falha: os resultados continuam disponíveis. Se houver falha de alocação ou processamento, confira as mensagens do job; não interprete apenas o estado `closed` como prova de sucesso. [Execução de jobs](https://www.elastic.co/docs/explore-analyze/machine-learning/anomaly-detection/ml-ad-run-jobs).

### 9.8.6 Interpretando os resultados no Kibana

Na lista de jobs, abra **Single Metric Viewer** e selecione todo o período analisado. Examine a contagem observada, o comportamento esperado e os intervalos destacados. Depois abra **Anomaly Explorer** para localizar períodos de maior pontuação e acessar seus detalhes.

| Informação | Como interpretar |
|---|---|
| Actual | Valor observado no bucket |
| Typical | Referência estimada pelo modelo |
| Anomaly score | Pontuação normalizada de anomalia, de 0 a 100 |
| Bucket span | Resolução temporal da análise |
| Interim | Resultado ainda provisório enquanto o bucket não está finalizado |

Um score de 90 não significa 90% de chance de crime ou erro. As pontuações podem ser renormalizadas conforme o modelo recebe dados. Não há uma quantidade fixa de anomalias que todos os alunos devam obter.

Para examinar os registros pelo Console:

```http
GET /_ml/anomaly_detectors/aula09-eventos-diarios/results/records
{
  "sort": "record_score",
  "desc": true,
  "exclude_interim": true,
  "page": { "from": 0, "size": 10 }
}
```

Selecione uma data destacada, volte ao Discover e filtre aquele dia em UTC. Examine `EVENT_TYPE`, `LOCATION` e os documentos para investigar o que sustenta o pico ou a queda. Mudanças de cobertura da fonte também podem mudar a contagem; o job não distingue sozinho uma mudança real de uma mudança na coleta.

### 9.8.7 Encerrando antes do próximo laboratório

Se o processamento histórico já terminou, confirme os contadores e o estado fechado. Se iniciou uma execução contínua por engano, use **Stop datafeed** e depois **Close job** no Kibana. Preserve o job e seus resultados para consulta. Não apague o índice de origem.

## 9.9 - Importando e executando um modelo de embeddings

Utilizaremos **`sentence-transformers/msmarco-MiniLM-L12-v3`**, modelo de recuperação de textos em inglês, com saída de 384 dimensões. O identificador no Elasticsearch será **`aula09-minilm`**. Os exemplos de inferência e busca serão em inglês para corresponder ao modelo. [Modelo e configuração](https://huggingface.co/sentence-transformers/msmarco-MiniLM-L12-v3).

Importar armazena o modelo no cluster. Implantar aloca recursos para executar inferência. São etapas distintas; primeiro verificaremos a importação e depois iniciaremos uma única alocação.

### 9.9.1 Preparando o Python

Na VM Ubuntu do laboratório, como `root`, instale apenas os pacotes necessários:

```bash
apt-get update
apt-get install -y python3 python3-venv
```

Passe para o usuário Linux `elastic`:

```bash
su - elastic
mkdir -p /opt/elastic/ml/aula09
cd /opt/elastic/ml/aula09
python3 --version
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
```

No Ubuntu 24.04, o Python padrão é 3.12. Para esta instalação, utilize Python entre 3.10 e 3.13, intervalo aceito pelo Eland selecionado.

### 9.9.2 Instalando o Eland e as dependências

O Eland possui versionamento próprio; não é necessário existir um pacote `eland==9.5.3`. Utilizaremos **Eland 9.2.0**, da série 9.x, com suas dependências PyTorch. Primeiro instale o PyTorch para CPU, evitando bibliotecas CUDA desnecessárias nesta VM:

```bash
python -m pip install "torch==2.7.1" --index-url https://download.pytorch.org/whl/cpu
python -m pip install "eland[pytorch]==9.2.0"
python -m pip check
eland_import_hub_model --help
python -m pip freeze > requirements-aula09.txt
```

A instalação e o download do modelo exigem acesso à internet e espaço em disco. Aguarde a conclusão sem erros antes de importar. O arquivo de requisitos registra as versões efetivamente instaladas. Não instale `transformers` separadamente ignorando as restrições do Eland. [Eland e importação de modelos](https://www.elastic.co/guide/en/elasticsearch/client/eland/current/machine-learning.html).

### 9.9.3 Importando com autenticação e validação TLS

Ainda no terminal, com o virtualenv ativo:

```bash
export ES_USERNAME=elastic
read -r -s -p 'Senha do Elasticsearch: ' ES_PASSWORD
printf '\n'
export ES_PASSWORD

eland_import_hub_model \
  --url https://localhost:9200 \
  --ca-certs /opt/elastic/elastic-instancia1/config/certs/http_ca.crt \
  --hub-model-id sentence-transformers/msmarco-MiniLM-L12-v3 \
  --es-model-id aula09-minilm \
  --task-type text_embedding

unset ES_PASSWORD ES_USERNAME
```

O Eland lê essas variáveis para autenticação, sem gravar a senha no comando da importação. A CA é a do Elasticsearch, não a do HTTPS do Kibana. Não utilize `--insecure`.

Espere a confirmação de importação. Caso o modelo já exista, confira seu estado antes de repetir; não use opções de limpeza para substituir um modelo sem necessidade.

### 9.9.4 Conferindo e implantando o modelo

No Console:

```http
GET /_ml/trained_models/aula09-minilm

POST /_ml/trained_models/aula09-minilm/deployment/_start?wait_for=started&timeout=2m
{
  "number_of_allocations": 1,
  "threads_per_allocation": 1
}

GET /_ml/trained_models/aula09-minilm/_stats
```

Confira o tipo de tarefa, o campo de entrada `text_field` e `deployment_stats.state: started`. A presença na lista de modelos não comprova que a implantação está pronta.

Se a chamada de início atingir timeout, consulte `_stats` antes de iniciar novamente: o deployment pode continuar em preparação. Examine `reason`, alocações e disponibilidade de memória. No Kibana, acompanhe o mesmo modelo em **Machine Learning → Trained Models**.

### 9.9.5 Testando a inferência

```http
POST /_ml/trained_models/aula09-minilm/_infer
{
  "docs": [
    { "text_field": "Elasticsearch is a distributed search engine." }
  ]
}
```

A resposta deve conter `inference_results` e um `predicted_value` com **384 números**, sem erro de inferência. Essa é uma representação do texto; não é uma resposta em linguagem natural.

## 9.10 - Da inferência à busca semântica

### 9.10.1 Criando o índice e o pipeline

Crie um índice exclusivo para os textos da prática:

```http
PUT /aula09-textos
{
  "settings": { "number_of_shards": 1, "number_of_replicas": 1 },
  "mappings": {
    "properties": {
      "texto": { "type": "text" },
      "ml": {
        "properties": {
          "predicted_value": {
            "type": "dense_vector",
            "dims": 384,
            "index": true,
            "similarity": "cosine"
          }
        }
      }
    }
  }
}

PUT /_ingest/pipeline/aula09-embeddings
{
  "processors": [
    {
      "inference": {
        "model_id": "aula09-minilm",
        "target_field": "ml",
        "field_map": { "texto": "text_field" },
        "inference_config": { "text_embedding": {} }
      }
    }
  ]
}

POST /_ingest/pipeline/aula09-embeddings/_simulate
{
  "docs": [
    { "_source": { "texto": "Backups help recover accidentally deleted files." } }
  ]
}
```

Na simulação, confira `ml.predicted_value`. Ela executa a inferência, mas não grava o documento. A dimensão do mapping precisa corresponder à saída do modelo. [Processor de inferência](https://www.elastic.co/docs/reference/ingest-processor/inference-processor).

### 9.10.2 Indexando os exemplos

```http
POST /aula09-textos/_bulk?pipeline=aula09-embeddings&refresh=true
{"index":{"_id":"1"}}
{"texto":"Snapshots provide backups that can restore data after accidental deletion."}
{"index":{"_id":"2"}}
{"texto":"Kibana dashboards display charts, maps and metrics for data analysis."}
{"index":{"_id":"3"}}
{"texto":"Index lifecycle management automates rollover and retention of indices."}

GET /aula09-textos/_count
```

Confira `errors: false` em todos os itens e uma contagem de **3**. Os IDs fixos permitem repetir esta carga substituindo os mesmos documentos. Não avance se algum item falhar, mesmo que o HTTP do Bulk retorne sucesso.

### 9.10.3 Consultando por similaridade

```http
POST /aula09-textos/_search
{
  "size": 3,
  "_source": ["texto"],
  "knn": {
    "field": "ml.predicted_value",
    "k": 3,
    "num_candidates": 10,
    "query_vector_builder": {
      "text_embedding": {
        "model_id": "aula09-minilm",
        "model_text": "How can I recover information that was removed by mistake?"
      }
    }
  }
}
```

Compare a ordem e os textos retornados. O documento sobre snapshots é o candidato semanticamente relacionado à pergunta; avalie o resultado observado, sem esperar um `_score` fixo ou interpretá-lo como probabilidade.

Repita com `Where can I visualize my data using charts?` e examine a mudança no ranking. Para comparar com busca lexical:

```http
POST /aula09-textos/_search
{
  "_source": ["texto"],
  "query": {
    "match": { "texto": "How can I recover information that was removed by mistake?" }
  }
}
```

A busca kNN pode retornar vizinhos mesmo quando nenhum documento responde bem à pergunta. Use uma pergunta fora do tema para observar esse limite. Três documentos demonstram o mecanismo; não medem a qualidade do modelo em um acervo real.

## 9.11 - Encerramento e diagnóstico

### 9.11.1 Liberando recursos

Após concluir a busca, pare somente o deployment deste laboratório. Como ele está referenciado pelo pipeline, `force=true` permite parar mesmo mantendo essa referência:

```http
POST /_ml/trained_models/aula09-minilm/deployment/_stop?force=true
```

O modelo e os documentos permanecem armazenados. Novas inferências, ingestões por esse pipeline e consultas com `query_vector_builder` dependerão de iniciar o deployment novamente pela seção 9.9.4. A consulta lexical permanece disponível.

No terminal:

```bash
deactivate
```

Desativar o virtualenv não para processos no Elasticsearch; é o comando de stop que libera os recursos do deployment.

### 9.11.2 Problemas comuns

| Sintoma | O que conferir |
|---|---|
| ML não aparece ou a operação é recusada | Licença, privilégios e visibilidade no Space |
| Job/deployment sem nó atribuído | Role `ml`, memória física disponível e mensagem de alocação |
| Job processa zero documentos | Índice, query, campo temporal e período histórico |
| Quantidade processada diferente da base | Filtros, datas inválidas, duplicação e conclusão do datafeed |
| Job histórico aparece fechado | Confira se alcançou o final e processou todos os registros |
| Eland falha no certificado | CA do Elasticsearch, hostname e cadeia de confiança |
| Importação falha ao baixar o modelo | Identificador, conectividade e dependências do virtualenv |
| Modelo existe, mas `_infer` falha | Deployment iniciado e entrada `text_field` correta |
| Erro de dimensão na indexação | Mesmo modelo para documentos/consultas e mapping de 384 dimensões |
| Busca semântica falha após o encerramento | Reinicie o deployment antes de gerar o vetor da consulta |

Ao concluir, você deve conseguir diferenciar anomalia temporal, outlier e previsão supervisionada; acompanhar um job histórico; e explicar a sequência entre importação, deployment, inferência e busca vetorial.
