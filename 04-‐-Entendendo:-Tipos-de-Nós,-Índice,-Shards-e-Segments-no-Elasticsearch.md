## 4.0 - Arquitetura e Tipos de Nós 

Dentro de um cluster de Elastic, você tem o próprio Elastic. Existe uma relação de interação com as pilhas de software de código aberto que trabalham junto com o Elasticsearch, são eles: 

O próprio Elasticsearch, logstash, Beats e o Kibana 

Como funciona uma arquitetura tradicional de envio de log.

- Temos os Beats e o elastic agent que envia os dados para o elastic, podendo enviar inclusive para o Logstash, o logstash recebe as informações, podendo enriquecer as informações, ou tratá-las. Porém o Elasticsearch sempre será o orquestrador das informações de log.

- Cabe ressaltar que o logstash possui algumas capacidades além do elastic agent, permitindo por exemplo que sejam feitas leituras de outros Data sources, ficando Beats para objetivos bem específicos, como por exemplo leitura de arquivos, log. Temos o métricas para podermos trabalhar com métrica, Window para podermos buscar eventos do Windows e assim por diante. 

O Logstash consegue buscar gados de smtnp, banco de dados, rede sociais, sensor, tudo por API, incluindo o enriquecimento dos dados. 

Vamos dar uma olhada na arquitetura.

![image](https://github.com/user-attachments/assets/6fe5fcd8-68c1-46f0-977e-425237dde7ff)

## 4.1 Visão Geral

![image](https://github.com/user-attachments/assets/8db661d9-8df9-4b94-85af-9dfd60ca8744)

## 4.2 Beats

O Beats é um conjunto de agentes leves usados para coletar dados de diversas fontes e enviá-los para o Elasticsearch ou Logstash.

## 4.2.1 Principais funções:

Coleta de dados distribuída: Cada beat é um agente especializado em coletar dados de diferentes origens, como logs, métricas ou tráfego de rede.
Leve e eficiente: Projetados para serem instalados em dispositivos ou servidores com baixa sobrecarga.
Modularidade: Cada Beat tem uma função específica.

## 4.2.2 Principais tipos de Beats:

Filebeat:

Coleta e encaminha logs de arquivos, como logs de aplicativos, sistemas ou servidores.
Metricbeat:

Coleta métricas de sistema e de serviços como CPU, memória, e uso de disco.

Packetbeat:
Monitora tráfego de rede e coleta informações sobre pacotes e protocolos.

Winlogbeat:
Coleta logs de eventos do Windows.

Auditbeat:
Coleta informações de auditoria de segurança.

Heartbeat:
Monitora a disponibilidade de serviços usando verificações de ping ou HTTP.

## 4.3 Logstash

Logstash é uma ferramenta de processamento de dados que transforma e envia os dados para o Elasticsearch. Ele é mais robusto que o Beats para manipular dados complexos.

## 4.3.1 Principais funções:

Ingestão de dados:

Recebe dados de várias fontes, como logs, bancos de dados e Beats.

Transformação:
Aplica filtros, transforma e organiza dados antes de enviá-los ao Elasticsearch.
Exemplo: Remover campos irrelevantes, mascarar dados sensíveis ou adicionar campos adicionais.

Multiplexação:
Encaminha os dados para múltiplos destinos, como o Elasticsearch, sistemas de monitoramento ou outros bancos de dados.

Pipeline de Dados no Logstash:
Inputs: Origem dos dados (por exemplo, Beats, bancos de dados, APIs).
Filters: Transformações aplicadas aos dados.
Outputs: Destino dos dados (normalmente Elasticsearch ou outro sistema).

## 4.4 Elasticsearch
O Elasticsearch é o núcleo do Elastic Stack. Ele armazena, indexa e permite buscas rápidas em grandes volumes de dados.

- Principais funções:

Armazenamento Distribuído:
Os dados são distribuídos em shards, que podem ser replicados para garantir resiliência e escalabilidade.

- Indexação:
Os dados recebidos são armazenados como documentos JSON, permitindo consultas rápidas.

- Análise e Busca:
Utiliza uma poderosa engine de busca baseada em Apache Lucene para análises complexas.

- Agregações:
Permite calcular métricas, identificar tendências e criar visualizações.

- Uso com Logstash e Beats:
Recebe dados brutos ou processados do Logstash ou diretamente dos Beats.
É a principal ferramenta para armazenar e buscar informações.

## 4.4.1 Como Funciona a Arquitetura Juntos
- Beats:

Coleta dados na borda (hosts, dispositivos, servidores) e os envia para o Logstash ou diretamente para o Elasticsearch.
Exemplo: Filebeat coleta logs de um servidor de aplicação.

-  Logstash:

Recebe dados do Beats, transforma e enriquece as informações.
Exemplo: Logstash adiciona geolocalização com base em endereços IP nos dados recebidos do Filebeat.

-  Elasticsearch:

Armazena os dados processados pelo Logstash ou recebidos diretamente dos Beats.
Permite buscas e análises rápidas usando APIs ou ferramentas como Kibana.
Fluxo de Dados Simplificado
plaintext

Beats: Coleta dados.

Logstash: Transforma dados.

Elasticsearch: Armazena e permite busca nos dados.

Kibana: Visualiza e analisa os dados.

Quando Usar Logstash ou Beats?

- Beats:
Para coleta de dados simples e eficiente.
Exemplo: Enviar logs diretamente para o Elasticsearch.

- Logstash:
Para cenários onde há necessidade de transformar ou enriquecer dados.
Exemplo: Normalizar logs de sistemas diferentes antes de armazená-los.

## 4.4.2 Fluxo de indexação 

O Elasticsearch recebe dados em formato de documentos, um documento é uma estrutura conhecida e contém todos os elementos que o definem com tal, Exemplo nome, cabeçalho, conteúdo, informações de indexação para recuperação e outras informações. Esses documentos estão no formato JSON e são indexados em cada nó do cluster. O processo de pesquisa também é realizada em formado JSON e o Elasticsearch também responde no formato JASON 

![image](https://github.com/user-attachments/assets/0253a7e9-51d9-41ad-bbfe-3ca8342e511e)

- Vamos dar uma olhada na estrutura de um documento em formato JSON 

| **Elemento**      | **Descrição**                                                                                     | **Exemplo**                              |
|--------------------|-------------------------------------------------------------------------------------------------|------------------------------------------|
| **Objeto**         | Uma coleção de pares chave/valor, delimitada por `{}`. Chaves são strings; valores podem ser qualquer tipo suportado pelo JSON. | `{ "nome": "João", "idade": 30 }`       |
| **Array**          | Uma lista ordenada de valores, delimitada por `[]`. Os valores podem ser de qualquer tipo suportado pelo JSON. | `[1, 2, 3, "quatro", true]`             |
| **String**         | Sequência de caracteres entre aspas duplas (`"`). Deve ser UTF-8.                               | `"exemplo de string"`                    |
| **Número**         | Números inteiros ou decimais. Não há distinção entre inteiros e floats no JSON.                  | `42`, `3.14`                             |
| **Booleano**       | Representa valores lógicos `true` ou `false`.                                                   | `true`, `false`                          |
| **Nulo**           | Representa um valor nulo ou vazio.                                                              | `null`                                   |
| **Chave**          | Identificadores únicos para valores dentro de um objeto. Sempre strings entre aspas duplas.     | `"nome"`, `"idade"`                      |
| **Valor**          | Dados associados a uma chave. Pode ser de qualquer tipo permitido no JSON.                      | `"João"`, `30`, `true`, `[1, 2, 3]`     |

- Exemplo completo de JSON:

```json
{
  "nome": "Maria",
  "idade": 25,
  "hobbies": ["leitura", "música", "viagens"],
  "empregada": true,
  "endereco": {
    "rua": "Rua das Flores",
    "numero": 123,
    "cidade": "São Paulo"
  },
  "filhos": null
}
```
## 4.4.3 Formato detalhado de um arquivo JSON

É muito importante que já estejamos ambientado com os níveis de detalhamento que um documento JSON pode chegar. Como estamos lidando com o Elasticsearch estaremos trabalhando com os elementos específicos do Elastiscsearch para tratamento dos documentos  no formato JSON
Vejamos com um pouco mais de detalhes uma estrutura JSON  com as referências de indexação por exemplo: 

![image](https://github.com/user-attachments/assets/0e649554-9817-473a-bac2-fdd60560c64d)

Não engane-se! Conhecer a estrutura JSON, e o formato e os parâmetros de tratamento do arquivo do Elasticsearch é muito importante. 

## 4.4.4 Funcionamento do mecanismo de indexação e Busca 

O processo de busca no Elasticsearch usa o modo de seleção adaptativa de seleção, que consiste em consultar as réplicas que têm um melhor desempenho garantindo performance nas respostas. O nó que rece beru a requisição de consutla direcionna para os data nodes que processam a query e responde ao nó requisitante. Caso haja algum tipo de agregação ou ordenação, o nó requisitante fará o trabalho de consolidação de dados para então enviar ao requisitante. 

![image](https://github.com/user-attachments/assets/d70078ee-49f3-426e-87ab-7a201f726293)

A fim de facilitar o entendimenot vamos fazer uma analogia com o banco de dados em relação ao Elasticsearch
Especificamente um documento pode ser um valor único, uma linha de log, uma página de textos inteira ou um campo de um registro de uma tabela de banco de dados

![image](https://github.com/user-attachments/assets/5a3771d3-69d1-4bc2-8c1d-d59d67cbb846)

- Arquitetura e Tipos de Nós

| Tipo de Node      | Descrição        |
|----------------|----------------|
| Master | O nó mestre é responsável por ações leves em todo o cluster como criar ou excluir um índice, rastrear quais nós fazem parte do cluster e decidir quais shards alocar para quais nós |
| Data    | O nó armazena e indexa os dados e executa operações, como CRUD, pesquisas e agregações.    |
| Ingest| Os nós de ingestão podem aplicar um pipeline de ingestão a um documento para transformar e enriquecer o documento antes da indexação  |
| Coordinating    | Essencialmente, apenas nós coordenados se comportam como balanceadores de cargas ingeligentes. Eles se juntam ao cluster e recebem o estado do cluster, como qualquer outro nó, e usam o estado do cluster para rotear solicitações diretamente para o(s) local(is) apropriados(s)    |
| Content         | Os Nós da camanda de conteúdo geralmente são otimizados para desempenho de consulta. Eles priorizam o poder de processamento sobre a taxa de transferência de E/S para que possam processar pesquisas e agregações complexas e retornar resultados rapidamente.              |
| Transform       | Os nós de transformação executam transformações e tratam de solicitações de API de transformação              |
| Remote          | Um nó remoto atua como um cliente entre cluster e se conecta a clusters remotos. Uma vez conectado, você pode pesquisar cluster remotos usando a pesquisa entre clusters. Você também pode sincronizar dados entre cluster usando a replicação entre clusters             |
| Machine Learning| Os nós de machine learning executam trabalhos e tratam de solicitações de API de aprendizado de máquina              |

- Master eleito

É muito importante que tenhamos em mente de que todos os nós ( servidores ) possuem perfil de Master, porém no cluster apenas 1 (um ) efetivamente domina o trabalho  de orquestração do elasticsearch. Vamos supor que ocorra algum problema com o Master, os outros 2 (dois) nós entram em um consenso, a fim de que um passe a assumir a orquestração dos dados. Isso garante que o cluster fique com redundância de quem orquestre o cluster. 

![image](https://github.com/user-attachments/assets/4c000038-dac8-4eba-a518-eb7489bee20f)

No nosso exemplo você deve ter notado que o node.role contém uma sequência alfanumérica para os 3 (três) nodes: node1, node2, e node3. Segue explicação detalhada.

| Símbolo | Role                     | Descrição                                                                 |
|---------|--------------------------|---------------------------------------------------------------------------|
| c       | **Cold**                 | Armazena dados raramente acessados, otimizando para custo.                |
| d       | **Data**                 | Nodo principal para armazenar dados no cluster.                          |
| f       | **Frozen**               | Armazena dados congelados para economia máxima de armazenamento.         |
| h       | **Hot**                  | Armazena dados frequentemente acessados e de alto desempenho.            |
| i       | **Ingest**               | Processa pipelines de ingestão para transformar ou enriquecer dados.     |
| l       | **ML (Machine Learning)**| Nodo usado para tarefas de aprendizado de máquina.                       |
| m       | **Master**               | Gerencia o estado do cluster e operações administrativas.                |
| r       | **Remote-Cluster Client**| Realiza conexões com clusters remotos.                                   |
| s       | **Searchable Snapshot**  | Permite buscar dados armazenados em snapshots.                           |
| t       | **Transform**            | Executa transformações de dados.                                         |
| w       | **Warm**                 | Armazena dados antigos, mas ainda acessíveis ocasionalmente.             |


## 4.5 Arquitetura e Tipos de Nós

A fim de facilitar o entendimento vamos observar de forma macro o papel de cada nó no cluster Elasticsearch. Em linhas gerais um cluster pode conviver apenas com masters e datanodes. 

![image](https://github.com/user-attachments/assets/8dfec67a-e090-4dd5-b496-d95c563a8acf)

### 4.5.1 Fundamentos 
O Elasticsearch é um mecanismo de busca e análise distribuído que armazena dados em uma estrutura chamada "índice". Para entender como os dados são indexados e consultados no Elasticsearch, é crucial compreender os conceitos de índices, shards e segments.

## 4.5.2 Índice

Um índice no Elasticsearch é uma coleção de documentos que possuem características semelhantes. Por exemplo, você pode ter um índice para dados de clientes, outro para produtos, etc. Cada índice é identificado por um nome único e é onde os dados são armazenados e consultados.

![image](https://github.com/user-attachments/assets/5daf8ab6-9be9-44d3-8aa3-b83a05bd8049)

## 4.5.3 Shards

Para distribuir e escalar dados horizontalmente, o Elasticsearch divide cada índice em partes menores chamadas "shards". Cada shard é, na verdade, um índice Lucene completo e independente. A divisão em shards permite que o Elasticsearch distribua dados e cargas de trabalho em vários nós, possibilitando o processamento paralelo e melhorando o desempenho e a disponibilidade.

- **Primary Shards**: Quando um índice é criado, o número de primary shards é definido e não pode ser alterado após a criação do índice.
- **Replica Shards**: Cada primary shard pode ter zero ou mais cópias, chamadas replica shards. Elas servem para proporcionar alta disponibilidade e failover, além de permitir distribuir as cargas de leitura.

## 4.5.4 Segments

Dentro de cada shard, os dados são armazenados em estruturas chamadas "segments". Um segment é um índice invertido imutável, que é a estrutura de dados central usada pelo Lucene para armazenamento e recuperação de dados. Quando novos documentos são indexados, eles são inicialmente escritos em um buffer na memória e, eventualmente, são escritos em um novo segmento no disco.

Com o tempo, para otimizar a leitura e economizar espaço, o Elasticsearch mescla periodicamente esses segmentos em segmentos maiores através de um processo chamado "segment merging".

![image](https://github.com/user-attachments/assets/a107d8d7-afae-4265-a56a-5b7948906744)

Antes de continuar a explorar os conceitos de indexação vamos dar uma pequena olhada no índice invertido

## 4.6 Indexação - índice invertido ou lista invertida

Uma estrutura de dados que mapeia termos das suas ocorrências em um documento ou conjunto de documentos. É uma estratégia de indexação que permite a realização de busca precisas e rápidas. 

## 4.7 O que é um índice invertido?

- É como um catálogo de palavras, que mapeia termos (palavras ou tokens) para os documentos onde aparecem.
- Ele inverte a lógica tradicional: em vez de documentos apontando para o conteúdo, temos os termos apontando para os documentos.

##  4.7.1 Porque ele é importante

- Velocidade na busca
- Escabilidade
- Flexibilidade

## 4.7.2  Como funciona ?
Imagine que você tem 3 documentos:

Documento 1: The bright blue butterfly hangs on the breeze. \
Documento 2: It's best to forget the greate sky and to retire form every wind. \
Documento 3: Under blue sky, in bright sunlight one need not search around 

## 4.7.3 Como o elasticsearch utiliza o índice invertido ?
Tokenização:

Antes de criar o índice, ele divide o texto em tokens.

- Análise de texto:

Remove palavras irrelevantes (stop words), aplica stemmers (reduz palavras ao radical), etc.

Armazena o índice invertido:

Permite localizar documentos rapidamente com base nos termos pesquisados.

Aqui está a tabela do índice invertido gerado com base nos três documentos

| ID  | Termo         | Documentos                  | Documento 1                                     | Documento 2                                           | Documento 3                                 |
|-----|---------------|-----------------------------|------------------------------------------------|------------------------------------------------------|--------------------------------------------|
| 1   | ***<u>(The)</u>***           | [1, 2]                      | The bright blue butterfly hangs on the breeze. | It's best to forget the greate sky and to retire... | null                                       |
| 2   | bright        | [1, 3]                      | The bright blue butterfly hangs on the breeze. | null                                                 | Under blue sky, in bright sunlight one...  |
| 3   | blue          | [1, 3]                      | The bright blue butterfly hangs on the breeze. | null                                                 | Under blue sky, in bright sunlight one...  |
| 4   | butterfly     | [1]                         | The bright blue butterfly hangs on the breeze. | null                                                 | null                                       |
| 5   | hangs         | [1]                         | The bright blue butterfly hangs on the breeze. | null                                                 | null                                       |
| 6   | on            | [1]                         | The bright blue butterfly hangs on the breeze. | null                                                 | null                                       |
| 7   | breeze        | [1]                         | The bright blue butterfly hangs on the breeze. | null                                                 | null                                       |
| 8   | it's          | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 9   | best          | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 10  | to            | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 11  | forget        | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 12  | greate        | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 13  | sky           | [2, 3]                      | null                                           | It's best to forget the greate sky and to retire... | Under blue sky, in bright sunlight one...  |
| 14  | and           | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 15  | retire        | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 16  | form          | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 17  | every         | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 18  | wind          | [2]                         | null                                           | It's best to forget the greate sky and to retire... | null                                       |
| 19  | under         | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 20  | sunlight      | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 21  | one           | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 22  | need          | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 23  | not           | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 24  | search        | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |
| 25  | around        | [3]                         | null                                           | null                                                 | Under blue sky, in bright sunlight one...  |

## 4.8 A arquitetura de Indexação

![image](https://github.com/user-attachments/assets/aeb81839-37eb-4f70-9353-4eb25543ca1e)

Nota: Será detalhada durante a aula devido ao seu nível de conteúdo

## 4.9  Sobre o processo de busca

O Apache Lucene possui em sua implementação o algoritmo de relevância BM25. BM25 é uma função de classificação usada pelos mecanismos de pesquisa para estimar a relevância dos documentos para uma determinada consulta de pesquisa. Baseia-se na estrutura de recuperação probabilística desenvolvida nas décadas de 1970 e 1980 por Stephen E. Robertson, Karen Sparck Jones e outros. 

## 4.10  Como funciona a relevância no Elasticsearch

O que o BM25 resolve é: 

Se um documento contiver uma frequência alta do termo o score será equalizado em relação aos demais documentos que têm o mesmo termo. Vamos estudar o seguinte cenário. 

![image](https://github.com/user-attachments/assets/0fd581e4-1df8-4e25-8a19-4943ced8a4b1)

Preciso retornar o documento mais relevante com base na minha pergunta ? Do ponto de vista da análise isso faz toda a diferença.  

- Aspectos do cálculo de relevância: 

- Quantidade de vezes que o termo aparece;
- O número de documentos que o termo aparece;
- A posição que os termos aparecem no documento.

O que é o TF-IDF

O TF-IDF: Frequência do Termo com Inverso das frequências dos Termos que é uma medida estatística que indica a importância de uma palavra em um documento em relação a um conjunto de documentos. 

Vamos das uma olhada nas suas relações

![image](https://github.com/user-attachments/assets/c29bec1c-1fed-4505-9cd0-6a21a09d4a7e)

### Como o índice é estruturado na máquina física.

No Elasticsearch, um índice é uma estrutura lógica que armazena, organiza e gerencia documentos e suas respectivas informações. Fisicamente, ele é composto por shards, que são as unidades fundamentais de armazenamento e processamento. Aqui está uma explicação de como o índice é estruturado na máquina física:

``` bash
# Criando um índice chamado meu_indice
PUT meu_indice
```

``` bash
# Lista as informações sobre o índice chamado meu_indice
GET _cat/indices/meu_indice?v
```

``` bash
# Lista as informações sobre o índice chamado meu_indice
GET _cat/shards/meu_indice?v
```

![image](https://github.com/user-attachments/assets/5cebcb4c-d5eb-4fcb-aee7-1cf9d367a8cb)

![image](https://github.com/user-attachments/assets/a938d242-dc4f-447e-a931-b82182be18ca)

![image](https://github.com/user-attachments/assets/ed9d6900-78f1-4500-a08f-10b293f8ebbb)

![image](https://github.com/user-attachments/assets/dd8a5d6c-11e8-4962-88f0-9da5469e6318)


## 4.11 Índice Lógico:

Um índice no Elasticsearch é uma coleção lógica de documentos relacionados, representados em formato JSON. Cada documento é associado a um índice específico, que funciona como um banco de dados para essa coleção.
Divisão em Shards:

Quando um índice é criado, ele é dividido em partes menores chamadas shards. Essa divisão permite a distribuição de dados entre diferentes nós em um cluster, otimizando a escalabilidade e a performance.
Cada shard é um segmento de dados que armazena parte dos documentos do índice.

## 4.12 Shards Primários e Réplicas:

Cada índice tem shards primários que contêm os dados originais.
Shards réplicas são cópias dos shards primários, usadas para garantir alta disponibilidade e tolerância a falhas.
Por padrão, cada índice tem 1 shard primário e 1 réplica, mas essa configuração pode ser alterada.

![image](https://github.com/user-attachments/assets/641934ef-81c5-449c-8752-efd06b8e14ca)


## 4.13 Segmentos no Shard:

Internamente, cada shard é dividido em segmentos, que são arquivos imutáveis armazenados no disco.
Segmentos contêm dados comprimidos, índices invertidos para busca rápida e estruturas de dados como árvores BKD para pesquisa de campos numéricos e geoespaciais.
Estrutura de Arquivos no Disco:

Cada shard é um diretório no disco que armazena vários arquivos de diferentes tipos, como:
Dados dos documentos.

![image](https://github.com/user-attachments/assets/b0d60315-3c0d-4434-87f8-412159394996)


Índices invertidos para busca textual.

## 4.14 Metadados do shard.

Pontos de verificação para persistência e recuperação de falhas.
Gerenciamento de Metadados:

O Elasticsearch mantém metadados sobre o índice, incluindo mapeamentos (mappings), configurações e status do shard, armazenados no nó mestre do cluster.

![image](https://github.com/user-attachments/assets/bad4e64f-5ef8-4bca-8c6a-0e3acd582f76)

Persistência e Atualização:

Durante operações de escrita, os documentos são armazenados temporariamente na memória (buffer transacional) e depois gravados nos segmentos.
Operações de compactação periódica (merge) consolidam segmentos menores em maiores para otimizar o desempenho.
Essa estrutura combina organização lógica e armazenamento físico eficiente, permitindo ao Elasticsearch lidar com grandes volumes de dados de forma distribuída e rápida.

## 4.15  Operação de Indexação em Baixo Nível

## 4.15.1 **Escrita**: Quando um documento é indexado, ele é adicionado a um buffer de memória e, em seguida, escrito em um novo segmento no disco. Esse segmento é imutável, o que significa que, para atualizar ou deletar um documento, o Elasticsearch marca o documento antigo como deletado e adiciona uma versão atualizada em um novo segmento.

## 4.15.2  **Busca**: Durante uma operação de busca, o Elasticsearch consulta todos os segmentos relevantes (em todos os shards pertinentes) e, em seguida, consolida os resultados antes de retorná-los ao usuário.

## 4.15.3 **Merge**: Periodicamente, o Elasticsearch mescla segmentos pequenos em segmentos maiores para manter a eficiência na busca. Documentos marcados como deletados são removidos durante esse processo de merge.

![Elasticsearch Indexing Process](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/data_processing_flow.png)

*Fonte: Elasticsearch Blog*

![Elasticsearch Indexing Process](https://miro.medium.com/v2/resize:fit:1400/1*vqjpyFZnYbHSauBJ1fGaug.png)

*Fonte: Medium [Luis Sena]*

Esse diagrama ilustra o processo de indexação, mostrando como os documentos são adicionados aos buffers de memória, escritos em segmentos e eventualmente mesclados.

Entender esses conceitos é fundamental para otimizar o Elasticsearch para diferentes cargas de trabalho, garantindo que a arquitetura escolhida esteja alinhada com os requisitos de desempenho, escalabilidade e disponibilidade do sistema.

## 4.16 - Alocação e Roteamento de Shards no Elasticsearch

A alocação e o roteamento de shards são aspectos cruciais para a eficiência e escalabilidade do Elasticsearch. Eles determinam como os shards são distribuídos pelos nós do cluster e como os dados são acessados durante as operações de busca e indexação.

## 4.17  Níveis de Alocação

O Elasticsearch oferece vários níveis de alocação de shards, permitindo um controle refinado sobre onde e como os dados são armazenados:

## 4.17.1   **Alocação Baseada em filtro**: Você pode controlar a alocação em nível de nódulo, especificando em quais nós os shards podem ser alocados, usando atributos como `_name`, `_ip`, `_host` ou atributos personalizados definidos pelo usuário.

## 4.17.2 **Alocação Baseada em Atributos - Awareness**: Permite definir regras de alocação com base em atributos personalizados atribuídos aos nós, como tipo de hardware, localização geográfica ou qualquer outra característica relevante.

## 4.17.3 **Alocação Baseada em Disco**: O Elasticsearch monitora o espaço em disco disponível em cada nó e pode realocar shards para equilibrar o uso do disco em todo o cluster, bem como evitar alocação em nós com pouco espaço disponível.

## 4.17.4 Arquitetura Hot, Warm, Cold e Frozen

Esta arquitetura é uma estratégia de gerenciamento de dados que permite otimizar o custo e o desempenho no Elasticsearch, categorizando os dados e os nós em diferentes "temperaturas" com base na frequência de acesso e na necessidade de velocidade de recuperação:

- **Hot Nodes**: Nós "quentes" são configurados com hardware de alto desempenho (como SSDs) e são usados para indexação e armazenamento de dados que são acessados frequentemente ou que estão sendo ativamente atualizados.

- **Warm Nodes**: Nós "mornos" têm configurações de hardware menos potentes e são usados para dados que são acessados menos frequentemente, mas que ainda precisam estar prontamente disponíveis.

- **Cold Nodes**: Nós "frios" armazenam dados que são raramente acessados, podendo ter discos de menor custo e menos recursos. A recuperação desses dados pode ser mais lenta.

- **Frozen Nodes**: Introduzidos na versão 7.10 com o conceito de "searchable snapshots", os nós "congelados" permitem armazenar dados em sistemas de armazenamento de objetos baratos, como o Amazon S3. Os dados aqui são muito raramente acessados e as buscas são significativamente mais lentas.

![Hot-Warm-Cold Architecture](https://lh3.googleusercontent.com/pm7x4Seh65ogp117YbxthNnhpKuroCdFETcovv1ezilHVFdn6Gpl-AB_h7HiLsfYaRzm5FQ8Z6uWWIHX7LXMpiU2Aa-s_QdPD4TMxTa6sL9jacPfB0jXdksSI-FKTfBFA_ncuDAC)

*Fonte: Opster - ILM: Manage the index lifecycle*

#### Benefícios da Arquitetura

- **Otimização de Custos**: Ao mover dados antigos ou raramente acessados para hardware mais barato, você reduz os custos operacionais.
- **Desempenho Aprimorado**: Alocar dados ativos em hardware de alto desempenho melhora a velocidade de indexação e busca.
- **Escalabilidade**: Facilita o escalonamento do cluster, pois você pode adicionar nós específicos para cada tipo de carga de trabalho.
- **Gerenciamento de Dados**: Facilita a implementação de políticas de gerenciamento do ciclo de vida dos dados (ILM - Index Lifecycle Management).

Utilizar essa arquitetura permite que organizações grandes e pequenas gerenciem seus dados de maneira eficaz, equilibrando custo e acesso em um ambiente altamente escalável e performático.


## 4.18 - Laboratório 1: Configurações de Alocação de Shards no Elasticsearch

Este laboratório abordará como ajustar configurações de alocação de shards em vários níveis no Elasticsearch, incluindo a configuração de consciência de alocação de shards no arquivo `elasticsearch.yml`.

Estaremos aprendendo a fazer alocação com base em atributo, que estaremos chamando de tagueamento de máquina. Tem como objetivo principal demonstrar onde a instância está realmente alocada, e/ou hospedada. Por questão de segurança, uma forma de garantir que os shards não fiquem em apenas uma parte do Data Center, essa configuração permite que os Shards sejam distribuídos entre os Data Center's.  Dessa forma é garantida a redundância física da informação. 

Tagueamento de máquina refere-se ao processo de atribuir metadados (ou "tags") a informações geradas por sistemas computacionais ou equipamentos, facilitando sua identificação, organização, análise e automação. Esse termo é amplamente utilizado em contextos como:

## 4.19 Sistemas de Monitoramento e Controle:

Em engenharia e automação industrial, máquinas e dispositivos são monitorados por sensores que geram dados. Cada dado gerado é identificado por um "tag" único, que funciona como um rótulo. Por exemplo, em um sistema SCADA, um sensor de temperatura pode ser identificado como T101, indicando sua localização e função.

## 4.20 Elasticsearch e Indexação:

No contexto de big data e análise, como no Elasticsearch, "tagueamento" é usado para associar palavras-chave ou identificadores aos documentos indexados. Isso ajuda a categorizar e facilitar buscas e correlações entre dados armazenados.
Aprendizado de Máquina (Machine Learning):

Aqui, o "tagueamento" pode se referir à rotulagem de dados de entrada (ex.: imagens, texto ou áudio) para treinar modelos de aprendizado de máquina. Por exemplo, uma imagem pode ser "tagueada" como contendo um carro, para ajudar o modelo a identificar carros automaticamente.
Documentação Técnica:

Em projetos de engenharia, o tagueamento de máquina é usado para associar equipamentos e dispositivos a códigos únicos em diagramas, como os diagramas P&ID (Process and Instrumentation Diagrams), para garantir a rastreabilidade.
Benefícios do Tagueamento de Máquina:

- Facilita a organização e o acesso aos dados.
- Melhora a automação e integração de sistemas.
- Auxilia na manutenção preditiva e no diagnóstico de falhas.
- Permite análises e correlações mais precisas.

## 4.20.1 Configurações de Alocação de Shards em Nível de Cluster

**Desativar a alocação de shards:**

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "none"
  }
}
```

- Descrição

Este JSON desativa a realocação de shards no cluster Elasticsearch ao definir a configuração persistente cluster.routing.allocation.enable como "none". Essa alteração impede que shards sejam movidos automaticamente entre os nós do cluster, o que é especialmente útil durante operações de manutenção, como atualizações ou intervenções planejadas. A configuração é aplicada de forma persistente, permanecendo ativa mesmo após reinicializações do cluster, e deve ser usada com cautela, pois pode impactar a disponibilidade dos dados. Para reverter, é necessário redefinir o valor para "all" ou outra configuração apropriada.

Esse comando impede a alocação de novos shards, útil durante a manutenção.

** 4.20.2 Reativar a alocação de shards:**

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "all"
  }
}
```

- Descrição

Este JSON reativa a realocação de shards no cluster Elasticsearch ao definir a configuração persistente cluster.routing.allocation.enable como "all". Isso permite que o Elasticsearch mova shards automaticamente entre os nós do cluster, restaurando o comportamento padrão de balanceamento e alocação. É utilizado normalmente após concluir operações de manutenção, como atualizações ou intervenções planejadas, para garantir que o cluster volte a operar com eficiência e equilíbrio. Essa configuração será mantida mesmo após reinicializações do cluster.

## 4.20.3 Configurações de Alocação de Shards Baseadas em Disco

**Ajustar limites de espaço em disco para alocação de shards:**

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

- Descrição
Este JSON configura limites de uso de disco no cluster Elasticsearch para controlar a alocação de shards com base na capacidade disponível nos discos. Ele ajusta três níveis de marcos de água (watermarks) persistentes:

cluster.routing.allocation.disk.watermark.low: Define o limite de 85% de uso do disco. Quando esse nível é atingido, o Elasticsearch tenta evitar a alocação de novos shards no nó afetado.

cluster.routing.allocation.disk.watermark.high: Define o limite de 90% de uso do disco. Quando esse nível é atingido, o Elasticsearch tenta realocar shards do nó para outros com mais espaço disponível.

cluster.routing.allocation.disk.watermark.flood_stage: Define o limite crítico de 95% de uso do disco. Quando atingido, o Elasticsearch marca os índices como somente leitura para evitar novos dados, protegendo o sistema de problemas graves.
Essas configurações ajudam a gerenciar o uso de disco e evitar a degradação do cluster, garantindo que ele opere de forma estável mesmo sob alta carga de dados.

Essas configurações ajudam a evitar problemas de espaço em disco ao alocar shards:

`cluster.routing.allocation.disk.watermark.low`: O cluster interrompe a alocação de shards nos nós que atingirem essa marca de uso de disco.

`cluster.routing.allocation.disk.watermark.high`: O cluster realoca shards de nós que atingirem essa marca para nós que estejam com menos uso de disco.

`cluster.routing.allocation.disk.watermark.flood_stage`: O cluster interrompe a indexação de dados (limite de indexação e recepção de dados).

É comum alterar essas configurações quando essas porcentagens refletem em mudanças significativas no uso do disco.

## 4.20.3. Consciência de Alocação de Shards e Forçar Consciência

**Configurar a consciência de alocação no `elasticsearch.yml`:**

Para configurar a consciência de alocação, primeiro, você precisa adicionar atributos relevantes aos seus arquivos de configuração nos nós. Por exemplo, para usar o atributo `datacenter`, adicione o seguinte no `elasticsearch.yml` de cada nó:

```yaml
node.attr.datacenter: datacenter1
```

![image](https://github.com/user-attachments/assets/39e738af-0d6d-498d-999d-eb3d7873d1ec)

> **🚨 IMPORTANTE:** Ajuste o valor (datacenter1, datacenter2, etc.) conforme apropriado para cada nó.

**Verificar os atributos aplicados:**

```json
GET _cat/nodeattrs
```

Veja como fica o resultado da consulta que foi feita. 

![image](https://github.com/user-attachments/assets/7149d9e2-b959-4f1a-8c86-b8cc12f05934)


Espera-se observar os atributos de datacenter aplicados para os 3 nós.

**Aplicar configurações de consciência de alocação via API:**

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": "datacenter"
  }
}
```

- Descrição 

Este JSON configura a consciência de alocação (allocation awareness) no Elasticsearch para garantir que os shards sejam distribuídos com base no atributo "datacenter". Isso permite que o cluster aloque shards primários e réplicas em nós localizados em diferentes data centers, promovendo alta disponibilidade e resiliência. Essa configuração é especialmente útil em ambientes distribuídos, pois minimiza o impacto de falhas em um único data center, garantindo que os dados permaneçam acessíveis e protegidos em cenários de recuperação de desastres.

Isso instrui o Elasticsearch a considerar o atributo `datacenter` na alocação de shards. O Elasticsearch irá equilibrar até onde for possível a alocação de shards entre os dois datacenters. Quando não for mais possível garantir a redundância, ele aloca os shards restantes em um dos dois datacenters (mesmo sem redundância).

**Forçar a consciência de alocação:**

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.force.datacenter.values": "datacenter1,datacenter2"
  }
}
```

Este JSON configura a consciência de alocação forçada no Elasticsearch, limitando a distribuição de shards exclusivamente entre os data centers "datacenter1" e "datacenter2". Essa configuração garante que shards primários e réplicas sejam alocados apenas em nós pertencentes a esses locais, evitando a alocação fora dos data centers especificados. É uma abordagem essencial para clusters distribuídos em um número controlado de data centers, promovendo alta disponibilidade, recuperação de desastres e consistência na distribuição de dados.


Isso garante que os shards sejam equilibrados entre os datacenters especificados. Caso não seja possível equilibrar, o Elastic opta por deixar o shard réplica não alocado em nenhum nó (unassigned).

## 4.20.4 Filtragem de Alocação de Shards em Nível de Cluster

**Exemplo de filtragem de alocação:**

Obs: Desfazer as configurações de awareness antes de executar essa atividade

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.force.datacenter.values": null,
    "cluster.routing.allocation.awareness.attributes": null
  }
}
```

- Descrição: 

Este JSON remove as configurações de consciência de alocação (allocation awareness) no Elasticsearch, permitindo que os shards sejam alocados em qualquer nó do cluster, sem considerar atributos como data centers ou zonas de falha. A configuração cluster.routing.allocation.awareness.force.datacenter.values é redefinida para null, eliminando restrições de alocação baseadas em valores específicos, enquanto cluster.routing.allocation.awareness.attributes também é desativada, eliminando a lógica de awareness. Isso retorna o cluster ao comportamento padrão, onde a alocação de shards ocorre sem distinção de localização ou atributo, sendo útil em cenários de simplificação ou reconfiguração do ambiente.

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._host": "node3",
    "cluster.routing.allocation.exclude._name": "node3",
    "cluster.routing.allocation.exclude.datacenter": "datacenter2"
  }
}
```

- Descrição

Este JSON configura regras de exclusão de alocação no Elasticsearch para evitar que shards sejam alocados em nós ou locais específicos. Ele exclui o nó "node3" com base no nome do host e do nó no cluster, além de impedir a alocação de shards em qualquer nó localizado no data center "datacenter2". Essa configuração é útil durante operações de manutenção, migração de dados ou ao desativar nós ou data centers específicos, garantindo que shards sejam realocados para outros nós do cluster sem interromper o funcionamento ou a disponibilidade dos dados.

Essas configurações direcionam o cluster para evitar a alocação para o `node3`, como pode ser verificado através do comando abaixo:

```json
GET _cat/allocation?v
```

Obs.: Desfazer as configurações na sequência:

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._host": null,
    "cluster.routing.allocation.exclude._name": null,
    "cluster.routing.allocation.exclude.datacenter": null
  }
}
```

- Descrição 

Este JSON remove as regras de exclusão de alocação no Elasticsearch, permitindo que shards sejam alocados novamente em quaisquer nós ou data centers que estavam previamente restritos. As configurações para excluir hosts, nomes de nós e data centers são redefinidas para null, restaurando o comportamento padrão do cluster. Isso é útil após operações de manutenção ou migração, quando não há mais necessidade de restringir a alocação de shards em determinados locais, garantindo que todos os recursos do cluster estejam disponíveis para uso.

Ao configurar o arquivo `elasticsearch.yml` em cada nó e usar a API do Elasticsearch, você pode controlar de forma granular onde e como os shards são alocados, otimizando o desempenho e a resiliência do cluster.


## 4.20.5 - Laboratório 2: Configuração da Arquitetura Hot-Warm-Cold no Elasticsearch

Este laboratório detalha a configuração de um cluster Elasticsearch com três nós, denominados `elastic-instancia1`, `elastic-instancia2` e `elastic-instancia3`, respectivamente configurados para as camadas hot, warm e cold. Também são apresentadas as instruções para iniciar e parar cada instância usando comandos específicos.

## 4.21 Configuração dos Nós

## 4.21.1 **Configurando `elastic-instancia1` como Hot**:

   Edite o arquivo `elasticsearch.yml` na `elastic-instancia1`:

   ```yaml
   node.roles: [master, data_content, ingest, data_hot]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

## 4.21.2. **Configurando `elastic-instancia2` como Warm**:

   Atualize o `elasticsearch.yml` na `elastic-instancia2`:

   ```yaml
   node.roles: [master, data_content, ingest, data_warm]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

## 4.21.3. **Configurando `elastic-instancia3` como Cold**:

   Modifique o `elasticsearch.yml` na `elastic-instancia3`:

   ```yaml
   node.roles: [master, data_content, ingest, data_cold]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

Após configurar os arquivos `elasticsearch.yml`, reinicie cada instância do Elasticsearch para aplicar as mudanças.

#### Criação de Índices e Alocação Dinâmica

## 4.21.4 **Criação de um Índice no Nó Hot**:

   Para criar um índice e alocá-lo diretamente no nó hot, utilize:

   ```json
   PUT /hot_index
   {
     "settings": {
       "index.routing.allocation.include._tier_preference": "data_hot"
     }
   }
   ```

   O índice será criado e alocado no nó configurado para a camada hot.

## 4.21.5 **Transição de Índice para Warm**:

   Para simular a transição de um índice do hot para warm:

   ```json
   PUT /hot_index/_settings
   {
     "settings": {
       "index.routing.allocation.include._tier_preference": "data_warm"
     }
   }
   ```
  
   Para verificar onde estão os shards desse índice execute o comando: 
   
   ```json
   GET _cat/shards/hot_index
   ```


   Isso modificará a preferência de alocação do índice para a camada warm.

## 4.21.6 **Transição de Índice para Cold**:

   De forma semelhante, para mover um índice para a camada cold:

   ```json
   PUT /hot_index/_settings
   {
     "settings": {
       "index.routing.allocation.include._tier_preference": "data_cold"
     }
   }
   ```

   Para verificar onde estão os shards desse índice execute o comando: 
   
   ```json
   GET _cat/shards/hot_index
   ```

   Agora, o índice será realocado para o nó configurado como cold.

Ao final do laboratório, comentar o parâmetro `node.roles` no arquivo `elasticsearch.yml` das 3 instâncias do cluster, e reiniciá-las.

## 4.21.7  **Edite o arquivo `elasticsearch.yml` na `elastic-instancia1`:**
  
   ```bash
   cd /opt/elastic/elastic-instancia1
   vi config/elasticsearch.yml
   ```

   ```yaml
   #node.roles: [master, data_content, ingest, data_hot]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

## 4.21.8. **Edite o arquivo `elasticsearch.yml` na `elastic-instancia2`:**
  
   ```bash
   cd /opt/elastic/elastic-instancia2
   vi config/elasticsearch.yml
   ```

   ```yaml
   #node.roles: [master, data_content, ingest, data_warm]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

## 4.21.9. **Edite o arquivo `elasticsearch.yml` na `elastic-instancia3`:**
  
   ```bash
   cd /opt/elastic/elastic-instancia3
   vi config/elasticsearch.yml
   ```

   ```yaml
   #node.roles: [master, data_content, ingest, data_cold]
   ```

   **Parar a instância**:

   ```bash
   pkill -F pid
   ```

   **Iniciar a instância**:

   ```bash
   ./bin/elasticsearch -p pid -d
   ```

#### Considerações Finais

A utilização do parâmetro `node.role` facilita a configuração de cada nó para um papel específico dentro da arquitetura hot-warm-cold, permitindo uma gestão de dados mais eficaz e otimizada no cluster Elasticsearch.