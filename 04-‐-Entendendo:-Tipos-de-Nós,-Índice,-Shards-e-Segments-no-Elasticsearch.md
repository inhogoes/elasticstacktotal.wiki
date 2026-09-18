
Use os três nós configurados na seção 2. As requisições HTTP são executadas no Console do Kibana; comandos Bash, no terminal como usuário Linux `elastic`.

## 4.0 - Arquitetura e Tipos de Nós 

O cluster reúne os nós do **Elasticsearch**. Kibana, Logstash, Beats e Elastic Agent são componentes que se conectam a ele, mas não são nós desse cluster.

Na coleta de logs, Beats ou Elastic Agent podem enviar eventos diretamente ao Elasticsearch ou passar pelo Logstash para processamento adicional. As fontes e transformações disponíveis dependem das integrações e dos plugins utilizados. O Elasticsearch indexa e consulta os eventos; não é o orquestrador de todos esses componentes.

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

| Beat | Função principal |
|---|---|
| Filebeat | Coleta logs de arquivos e outras fontes suportadas. |
| Metricbeat | Coleta métricas de sistemas e serviços. |
| Packetbeat | Analisa tráfego dos protocolos suportados. |
| Winlogbeat | Coleta eventos do Windows. |
| Auditbeat | Coleta dados de auditoria e integridade de arquivos. |
| Heartbeat | Verifica disponibilidade por HTTP, TCP e ICMP. |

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
Calcula métricas e agrupamentos que podem alimentar visualizações no Kibana.

- Uso com Logstash e Beats:
Recebe dados brutos ou processados do Logstash ou diretamente dos Beats.
É a principal ferramenta para armazenar e buscar informações.

## 4.4.1 Como Funciona a Arquitetura Juntos

| Etapa | Componente | Exemplo |
|---|---|---|
| Coleta | Beats ou Elastic Agent | Ler logs da aplicação. |
| Processamento opcional | Logstash | Transformar campos e enriquecer eventos. |
| Indexação e consulta | Elasticsearch | Armazenar documentos e executar buscas. |
| Exploração | Kibana | Consultar e visualizar os resultados. |

O Elasticsearch também oferece ingest pipelines. Usar Logstash depende das fontes e do processamento necessário, não de uma obrigação da arquitetura.

## 4.4.2 Fluxo de indexação 

O Elasticsearch recebe documentos JSON. Cada documento é roteado para um shard primário do índice e replicado para as cópias daquele shard; ele não é gravado automaticamente em todos os nós. As APIs de busca também recebem e retornam estruturas JSON. 

![image](https://github.com/user-attachments/assets/0253a7e9-51d9-41ad-bbfe-3ca8342e511e)

- Vamos dar uma olhada na estrutura de um documento em formato JSON 

| **Elemento**      | **Descrição**                                                                                     | **Exemplo**                              |
|--------------------|-------------------------------------------------------------------------------------------------|------------------------------------------|
| **Objeto**         | Uma coleção de pares chave/valor, delimitada por `{}`. Chaves são strings; valores podem ser qualquer tipo suportado pelo JSON. | `{ "nome": "João", "idade": 30 }`       |
| **Array**          | Uma lista ordenada de valores, delimitada por `[]`. Os valores podem ser de qualquer tipo suportado pelo JSON. | `[1, 2, 3, "quatro", true]`             |
| **String**         | Sequência de caracteres entre aspas duplas (`"`). Deve ser UTF-8.                               | `"exemplo de string"`                    |
| **Número**         | Números inteiros ou decimais. Não há distinção entre inteiros e floats no JSON.                  | `42`, `3.14`                             |
| **Booleano**       | Representa valores lógicos `true` ou `false`.                                                   | `true`, `false`                          |
| **Nulo**           | Representa ausência de valor; não equivale a uma string vazia.                                                              | `null`                                   |
| **Chave**          | Identificadores únicos para valores dentro de um objeto. Sempre strings entre aspas duplas.     | `"nome"`, `"idade"`                      |
| **Valor**          | Dados associados a uma chave. Pode ser de qualquer tipo permitido no JSON.                      | `"João"`, `30`, `true`, `[1, 2, 3]`     |

O JSON permite arrays com valores de tipos diferentes, mas um campo do Elasticsearch exige valores compatíveis com seu mapping.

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

O nó que recebe uma busca atua como coordenador: envia a consulta a uma cópia de cada shard relevante e consolida os resultados. A seleção adaptativa considera informações como tempo de resposta e fila de busca para escolher entre as cópias elegíveis, que podem ser primárias ou réplicas. Agregações e ordenação também exigem consolidação; não há garantia de desempenho apenas por usar esse mecanismo. 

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
| Coordinating    | Todo nó pode coordenar requisições. Com `node.roles: []`, o nó fica dedicado à coordenação, sem armazenar shards nem ser elegível a master    |
| Content         | Os Nós da camanda de conteúdo geralmente são otimizados para desempenho de consulta. Eles priorizam o poder de processamento sobre a taxa de transferência de E/S para que possam processar pesquisas e agregações complexas e retornar resultados rapidamente.              |
| Transform       | Os nós de transformação executam transformações e tratam de solicitações de API de transformação              |
| Remote          | Um nó remoto atua como um cliente entre cluster e se conecta a clusters remotos. Uma vez conectado, você pode pesquisar cluster remotos usando a pesquisa entre clusters. Você também pode sincronizar dados entre cluster usando a replicação entre clusters             |
| Machine Learning| Os nós de machine learning executam trabalhos e tratam de solicitações de API de aprendizado de máquina              |

- Master eleito

Neste laboratório, os três nós são elegíveis a master porque mantêm o papel `master`. Isso não é obrigatório para todos os nós de um cluster. Há um master eleito, responsável pelo estado do cluster; ele não precisa processar todas as buscas. A eleição e as atualizações do estado dependem de uma maioria da configuração de votação. Com estes três nós votantes, mantenha pelo menos dois disponíveis durante os reinícios. 

![image](https://github.com/user-attachments/assets/4c000038-dac8-4eba-a518-eb7489bee20f)

No nosso exemplo você deve ter notado que o node.role contém uma sequência alfanumérica para os 3 (três) nodes: node1, node2, e node3. Segue explicação detalhada.

| Símbolo | Role                     | Descrição                                                                 |
|---------|--------------------------|---------------------------------------------------------------------------|
| c       | **Cold**                 | Armazena dados raramente acessados, otimizando para custo.                |
| d       | **Data**                 | Papel genérico de dados; não significa shard primário.                          |
| f       | **Frozen**               | Armazena dados congelados para economia máxima de armazenamento.         |
| h       | **Hot**                  | Armazena dados frequentemente acessados e de alto desempenho.            |
| i       | **Ingest**               | Processa pipelines de ingestão para transformar ou enriquecer dados.     |
| l       | **ML (Machine Learning)**| Nodo usado para tarefas de aprendizado de máquina.                       |
| m       | **Master**               | Elegível a master; a coluna `master` indica qual foi eleito.                |
| r       | **Remote-Cluster Client**| Realiza conexões com clusters remotos.                                   |
| s       | **Content (`data_content`)** | Armazena dados de conteúdo, como catálogos.                           |
| t       | **Transform**            | Executa transformações de dados.                                         |
| w       | **Warm**                 | Armazena dados antigos, mas ainda acessíveis ocasionalmente.             |


O símbolo `v` identifica `voting_only`, quando configurado junto com `master`: participa da votação, mas não é eleito master. A coluna `node.role` é uma abreviação; a configuração usa `node.roles`. [Papéis dos nós](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/node-settings).

## 4.5 Arquitetura e Tipos de Nós

Um nó pode acumular papéis ou ser dedicado a uma função. O cluster precisa de nós elegíveis a master e de capacidade de dados (`data` ou os papéis de dados necessários). Recursos como pipelines, transforms e machine learning exigem os papéis correspondentes. 

![image](https://github.com/user-attachments/assets/8dfec67a-e090-4dd5-b496-d95c563a8acf)

## 4.5.1 Fundamentos 
O Elasticsearch é um mecanismo de busca e análise distribuído que armazena dados em uma estrutura chamada "índice". Para entender como os dados são indexados e consultados no Elasticsearch, é crucial compreender os conceitos de índices, shards e segments.

## 4.5.2 Índice

Um índice no Elasticsearch é uma coleção de documentos que possuem características semelhantes. Por exemplo, você pode ter um índice para dados de clientes, outro para produtos, etc. Cada índice é identificado por um nome único e é onde os dados são armazenados e consultados.

![image](https://github.com/user-attachments/assets/5daf8ab6-9be9-44d3-8aa3-b83a05bd8049)

## 4.5.3 Shards

Para distribuir e escalar dados horizontalmente, o Elasticsearch divide cada índice em partes menores chamadas "shards". Cada shard é, na verdade, um índice Lucene completo e independente. A divisão em shards permite que o Elasticsearch distribua dados e cargas de trabalho em vários nós, possibilitando o processamento paralelo e melhorando o desempenho e a disponibilidade.

- **Primary Shards**: Quando um índice é criado, o número de primary shards é definido e não pode ser alterado diretamente nesse índice. Para mudar a quantidade, use operações como split, shrink ou reindexação para outro índice, respeitando seus requisitos.
- **Replica Shards**: Cada primary shard pode ter zero ou mais cópias, chamadas replica shards. Elas servem para proporcionar alta disponibilidade e failover, além de permitir distribuir as cargas de leitura.

## 4.5.4 Segments

Dentro de cada shard, os dados são armazenados em estruturas chamadas "segments". Um segmento reúne estruturas imutáveis do Lucene, como índices invertidos, valores de campos e dados armazenados; não é apenas uma lista de termos. Quando novos documentos são indexados, eles são inicialmente escritos em um buffer na memória e, eventualmente, são escritos em um novo segmento no disco.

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
Documento 2: It's best to forget the great sky and to retire from every wind. \
Documento 3: Under blue sky, in bright sunlight one need not search around 

## 4.7.3 Como o elasticsearch utiliza o índice invertido ?
Tokenização:

Antes de criar o índice, ele divide o texto em tokens.

- Análise de texto:

Os filtros dependem do analyzer escolhido. O `standard` converte tokens para minúsculas, mas não remove stopwords nem aplica stemming por padrão. [Standard analyzer](https://www.elastic.co/docs/reference/text-analysis/analysis-standard-analyzer).

Armazena o índice invertido:

Permite localizar documentos rapidamente com base nos termos pesquisados.

Aqui está a tabela do índice invertido gerado com base nos três documentos

| ID | Termo | Documentos |
|---|---|---|
| 1 | the | [1, 2] |
| 2 | bright | [1, 3] |
| 3 | blue | [1, 3] |
| 4 | butterfly | [1] |
| 5 | hangs | [1] |
| 6 | on | [1] |
| 7 | breeze | [1] |
| 8 | it's | [2] |
| 9 | best | [2] |
| 10 | to | [2] |
| 11 | forget | [2] |
| 12 | great | [2] |
| 13 | sky | [2, 3] |
| 14 | and | [2] |
| 15 | retire | [2] |
| 16 | form | [2] |
| 17 | every | [2] |
| 18 | wind | [2] |
| 19 | under | [3] |
| 20 | sunlight | [3] |
| 21 | one | [3] |
| 22 | need | [3] |
| 23 | not | [3] |
| 24 | search | [3] |
| 25 | around | [3] |

## 4.8 A arquitetura de Indexação

![image](https://github.com/user-attachments/assets/aeb81839-37eb-4f70-9353-4eb25543ca1e)

Nota: Será detalhada durante a aula devido ao seu nível de conteúdo

## 4.9  Sobre o processo de busca

O Apache Lucene possui em sua implementação o algoritmo de relevância BM25. BM25 é uma função de classificação usada pelos mecanismos de pesquisa para estimar a relevância dos documentos para uma determinada consulta de pesquisa. Baseia-se na estrutura de recuperação probabilística desenvolvida nas décadas de 1970 e 1980 por Stephen E. Robertson, Karen Sparck Jones e outros. 

## 4.10  Como funciona a relevância no Elasticsearch

O que o BM25 resolve é: 

BM25 combina frequência do termo, raridade no conjunto pesquisado e normalização pelo tamanho do campo. Repetir um termo aumenta sua contribuição com saturação: dez repetições não tornam o documento dez vezes mais relevante. Vamos observar o cenário: 

![image](https://github.com/user-attachments/assets/0fd581e4-1df8-4e25-8a19-4943ced8a4b1)

Preciso retornar o documento mais relevante com base na minha pergunta ? Do ponto de vista da análise isso faz toda a diferença.  

- Aspectos do cálculo de relevância: 

- Quantidade de vezes que o termo aparece;
- O número de documentos que o termo aparece;
- O tamanho do campo em relação ao tamanho médio.

Posições são importantes em consultas de frase e proximidade; não são um fator direto da fórmula básica do BM25.

O que é o TF-IDF

O TF-IDF: Frequência do Termo com Inverso das frequências dos Termos que é uma medida estatística que indica a importância de uma palavra em um documento em relação a um conjunto de documentos. 

TF-IDF ajuda a compreender frequência e raridade. O padrão de similaridade para campos `text` é BM25, não o TF-IDF clássico. [Similaridade](https://www.elastic.co/docs/reference/elasticsearch/index-settings/similarity).

![image](https://github.com/user-attachments/assets/c29bec1c-1fed-4505-9cd0-6a21a09d4a7e)

- Como o índice é estruturado na máquina física.

No Elasticsearch, um índice é uma estrutura lógica que armazena, organiza e gerencia documentos e suas respectivas informações. Fisicamente, ele é composto por shards, que são as unidades fundamentais de armazenamento e processamento. Aqui está uma explicação de como o índice é estruturado na máquina física:

```http
# Criando um índice chamado aula04_indice
PUT aula04_indice
```

```http
# Lista as informações sobre o índice chamado aula04_indice
GET _cat/indices/aula04_indice?v
```

```http
# Lista as informações sobre o índice chamado aula04_indice
GET _cat/shards/aula04_indice?v
```

![image](https://github.com/user-attachments/assets/5cebcb4c-d5eb-4fcb-aee7-1cf9d367a8cb)

![image](https://github.com/user-attachments/assets/a938d242-dc4f-447e-a931-b82182be18ca)

![image](https://github.com/user-attachments/assets/ed9d6900-78f1-4500-a08f-10b293f8ebbb)

![image](https://github.com/user-attachments/assets/dd8a5d6c-11e8-4962-88f0-9da5469e6318)


## 4.11 Índice Lógico:

Um índice no Elasticsearch é uma coleção lógica de documentos relacionados, representados em formato JSON. Cada documento é associado a um índice específico, que funciona como um banco de dados para essa coleção.
Divisão em Shards:

Quando um índice é criado, ele é dividido em partes menores chamadas shards. Essa divisão permite a distribuição de dados entre diferentes nós em um cluster, otimizando a escalabilidade e a performance.
Cada shard armazena parte dos documentos do índice e contém vários segmentos Lucene. Shard e segmento são níveis diferentes.

## 4.12 Shards Primários e Réplicas:

Cada índice tem shards primários que contêm os dados originais.
Shards réplicas são cópias dos shards primários, usadas para garantir alta disponibilidade e tolerância a falhas.
Em um índice comum, sem templates que alterem os padrões, são criados um primário e uma réplica. A quantidade de réplicas é dinâmica; o número de primários não pode ser modificado diretamente.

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

O master eleito coordena a publicação do estado do cluster, que inclui mappings, configurações e alocação. Esses metadados não existem somente nele: outros nós mantêm o estado necessário e persistem metadados conforme seus papéis.

![image](https://github.com/user-attachments/assets/bad4e64f-5ef8-4bca-8c6a-0e3acd582f76)

Persistência e Atualização:

Durante a escrita, o Lucene usa buffers de indexação e o Elasticsearch registra operações no translog para recuperação. O buffer de indexação e o translog têm funções diferentes.
Operações de compactação periódica (merge) consolidam segmentos menores em maiores para otimizar o desempenho.
Essa estrutura combina organização lógica e armazenamento físico eficiente, permitindo ao Elasticsearch lidar com grandes volumes de dados de forma distribuída e rápida.

## 4.15  Operação de Indexação em Baixo Nível


## 4.15.1 **Escrita**

A operação passa pelo shard primário e pelas réplicas em sincronia. O Lucene indexa os campos e o translog registra a operação. Atualizar um documento cria uma nova versão e marca a antiga como removida; excluir marca a versão existente, sem criar um documento substituto.

| Processo | Função |
|---|---|
| Refresh | Torna alterações recentes visíveis às buscas. Não equivale a um commit durável. |
| Flush | Executa um commit Lucene e inicia uma nova geração do translog. |
| Merge | Combina segmentos e recupera espaço de documentos removidos quando possível. |

Com a durabilidade padrão `request`, a confirmação da escrita depende da persistência do translog no primário e nas réplicas alocadas. [Translog](https://www.elastic.co/docs/reference/elasticsearch/index-settings/translog) e [refresh](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search).

## 4.15.2  **Busca**

Durante uma operação de busca, o Elasticsearch consulta todos os segmentos relevantes (em todos os shards pertinentes) e, em seguida, consolida os resultados antes de retorná-los ao usuário.

## 4.15.3 **Merge**

Periodicamente, o Elasticsearch mescla segmentos pequenos em segmentos maiores para manter a eficiência na busca. Documentos marcados como deletados são removidos durante esse processo de merge.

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

## 4.17.1   **Alocação Baseada em filtro**

Você pode controlar a alocação em nível de nódulo, especificando em quais nós os shards podem ser alocados, usando atributos como `_name`, `_ip`, `_host` ou atributos personalizados definidos pelo usuário.

## 4.17.2 **Alocação Baseada em Atributos - Awareness**
Permite definir regras de alocação com base em atributos personalizados atribuídos aos nós, como tipo de hardware, localização geográfica ou qualquer outra característica relevante.

## 4.17.3 **Alocação Baseada em Disco**:

O Elasticsearch monitora o espaço em disco disponível em cada nó e pode realocar shards para equilibrar o uso do disco em todo o cluster, bem como evitar alocação em nós com pouco espaço disponível.

## 4.17.4 Arquitetura Hot, Warm, Cold e Frozen

Esta arquitetura é uma estratégia de gerenciamento de dados que permite otimizar o custo e o desempenho no Elasticsearch, categorizando os dados e os nós em diferentes "temperaturas" com base na frequência de acesso e na necessidade de velocidade de recuperação:

- **Hot Nodes**

Nós "quentes" são configurados com hardware de alto desempenho (como SSDs) e são usados para indexação e armazenamento de dados que são acessados frequentemente ou que estão sendo ativamente atualizados.

- **Warm Nodes**

Nós "mornos" têm configurações de hardware menos potentes e são usados para dados que são acessados menos frequentemente, mas que ainda precisam estar prontamente disponíveis.

- **Cold Nodes**

Nós "frios" armazenam dados que são raramente acessados, podendo ter discos de menor custo e menos recursos. A recuperação desses dados pode ser mais lenta.

- **Frozen Nodes**

A camada frozen utiliza searchable snapshots parcialmente montados e cache local, buscando dados no repositório de snapshots quando necessário. Exige repositório e licença compatíveis; atribuir `data_frozen` sozinho não cria essa estrutura. [Camadas de dados](https://www.elastic.co/docs/manage-data/lifecycle/data-tiers).

![Hot-Warm-Cold Architecture](https://lh3.googleusercontent.com/pm7x4Seh65ogp117YbxthNnhpKuroCdFETcovv1ezilHVFdn6Gpl-AB_h7HiLsfYaRzm5FQ8Z6uWWIHX7LXMpiU2Aa-s_QdPD4TMxTa6sL9jacPfB0jXdksSI-FKTfBFA_ncuDAC)

*Fonte: Opster - ILM: Manage the index lifecycle*

- Benefícios da Arquitetura

- **Otimização de Custos**: Ao mover dados antigos ou raramente acessados para hardware mais barato, você reduz os custos operacionais.
- **Desempenho Aprimorado**: Alocar dados ativos em hardware de alto desempenho melhora a velocidade de indexação e busca.
- **Escalabilidade**: Facilita o escalonamento do cluster, pois você pode adicionar nós específicos para cada tipo de carga de trabalho.
- **Gerenciamento de Dados**: Facilita a implementação de políticas de gerenciamento do ciclo de vida dos dados (ILM - Index Lifecycle Management).

Utilizar essa arquitetura permite que organizações grandes e pequenas gerenciem seus dados de maneira eficaz, equilibrando custo e acesso em um ambiente altamente escalável e performático.


## 4.18 - Laboratório 1: Configurações de Alocação de Shards no Elasticsearch

Este laboratório abordará como ajustar configurações de alocação de shards em vários níveis no Elasticsearch, incluindo a configuração de consciência de alocação de shards no arquivo `elasticsearch.yml`.

Estaremos aprendendo a fazer alocação com base em atributo, que estaremos chamando de tagueamento de máquina. Tem como objetivo principal demonstrar onde a instância está realmente alocada, e/ou hospedada. Por questão de segurança, uma forma de garantir que os shards não fiquem em apenas uma parte do Data Center, essa configuração permite que os Shards sejam distribuídos entre os Data Center's.  Os atributos devem representar a localização real. Neste laboratório, os três processos compartilham uma VM: os datacenters serão simulados e não oferecem redundância física. 

Tagueamento de máquina refere-se ao processo de atribuir metadados (ou "tags") a informações geradas por sistemas computacionais ou equipamentos, facilitando sua identificação, organização, análise e automação. Esse termo é amplamente utilizado em contextos como:

## 4.19 Sistemas de Monitoramento e Controle:

Em sistemas de monitoramento, tags identificam equipamentos e localização. No exercício, aplicaremos essa ideia aos nós com `node.attr.datacenter`, para que o alocador reconheça grupos de nós.

## 4.20 Elasticsearch e Indexação:

Um atributo do nó descreve sua localização ou característica operacional; ele não é um campo dos documentos. O exercício usará dois valores: `datacenter1` para node1 e node2, e `datacenter2` para node3.

## 4.20.1 Configurações de Alocação de Shards em Nível de Cluster

**Desativar a alocação de shards:**

Execute somente no cluster de laboratório. Consulte primeiro `GET _cluster/settings`, registre os valores existentes e reative a alocação imediatamente na próxima etapa. Não reinicie nós nem crie índices enquanto estiver em `none`.

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "none"
  }
}
```

- Descrição

A opção `none` impede novas alocações; não remove shards existentes nem é um controle geral de rebalanceamento. Há exceção para recuperação local de primários após reinício. O valor é persistente e precisa ser revertido.

## 4.20.2 Reativar a alocação de shards:

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "all"
  }
}
```

- Descrição

`all` volta a permitir alocações, respeitando os demais critérios. Se antes havia outro valor, restaure-o ao concluir; `null` remove a sobrescrita persistente.

## 4.20.3 Configurações de Alocação de Shards Baseadas em Disco

**Ajustar limites de espaço em disco para alocação de shards:**

```http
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

| Limite | Efeito |
|---|---|
| `low: 85%` | Restringe novas alocações; primários de índices recém-criados têm uma exceção. |
| `high: 90%` | Tenta realocar shards para nós com espaço. |
| `flood_stage: 95%` | Aplica `read_only_allow_delete` aos índices afetados; permite excluir o índice inteiro. |

Percentuais representam **espaço utilizado**. O bloqueio de flood stage é removido automaticamente quando o uso cai abaixo do high watermark. Configurar percentuais explicitamente também altera a aplicação dos padrões de `max_headroom`; não copie esses valores para produção sem considerar o tamanho dos discos. [Alocação e disco](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings).

Na VM compartilhada, mover shards entre processos não cria espaço livre em outro disco. Após observar a configuração, remova as três sobrescritas do exercício (ou restaure os valores registrados):

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": null,
    "cluster.routing.allocation.disk.watermark.high": null,
    "cluster.routing.allocation.disk.watermark.flood_stage": null
  }
}
```

## 4.20.3.1 Consciência de Alocação de Shards

**Configurar a consciência de alocação no `elasticsearch.yml`:**

Para configurar a consciência de alocação, primeiro, você precisa adicionar atributos relevantes aos seus arquivos de configuração nos nós. Por exemplo, para usar o atributo `datacenter`, adicione o seguinte no `elasticsearch.yml` de cada nó:

```yaml
node.attr.datacenter: datacenter1
```

![image](https://github.com/user-attachments/assets/39e738af-0d6d-498d-999d-eb3d7873d1ec)

| Nó | Valor de `node.attr.datacenter` |
|---|---|
| node1 | `datacenter1` |
| node2 | `datacenter1` |
| node3 | `datacenter2` |

Edite `config/elasticsearch.yml` no diretório de cada instância. Reinicie **um nó por vez**, conforme a seção 2, e aguarde seu retorno ao cluster antes de reiniciar o próximo. Só ative awareness depois de confirmar os atributos nos três nós.

**Verificar os atributos aplicados:**

```http
GET _cat/nodeattrs?v
```

Veja como fica o resultado da consulta que foi feita. 

![image](https://github.com/user-attachments/assets/7149d9e2-b959-4f1a-8c86-b8cc12f05934)


Espera-se observar os atributos de datacenter aplicados para os 3 nós.

**Aplicar configurações de consciência de alocação via API:**

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": "datacenter"
  }
}
```

- Descrição 

O alocador passa a considerar os valores de `datacenter`. Com um primário e uma réplica, busca separar as cópias entre os dois grupos. Se um grupo inteiro desaparecer, awareness comum pode alocar as cópias no grupo restante, desde que haja nós e recursos elegíveis.

**Forçar a consciência de alocação:**

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.force.datacenter.values": "datacenter1,datacenter2"
  }
}
```

Forced awareness considera também os grupos esperados que estejam ausentes. Com dois grupos configurados e uma réplica, a perda de um grupo pode deixar a réplica sem alocação, evitando concentrar as duas cópias no grupo restante. Isso não é uma lista de controle de acesso a datacenters. [Allocation awareness](https://www.elastic.co/docs/deploy-manage/distributed-architecture/shard-allocation-relocation-recovery/shard-allocation-awareness).

## 4.20.4 Filtragem de Alocação de Shards em Nível de Cluster

**Exemplo de filtragem de alocação:**

Obs: Desfazer as configurações de awareness antes de executar essa atividade

```http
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

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": "node3"
  }
}
```

- Descrição

O filtro usa `node.name`, não o hostname do Linux. Neste ambiente, todos os nós estão no mesmo servidor, portanto `_host` não identifica cada instância. A realocação depende de espaço e de destinos elegíveis.

Essas configurações direcionam o cluster para evitar a alocação para o `node3`, como pode ser verificado através do comando abaixo:

```http
GET _cat/allocation?v
```

Obs.: Desfazer as configurações na sequência:

```http
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": null
  }
}
```

- Descrição 

O valor `null` remove o filtro persistente aplicado neste exercício. Verifique `GET _cat/shards?v` e `GET _cluster/health` antes de continuar.

## 4.20.5 - Laboratório 2

Configuração da Arquitetura Hot-Warm-Cold no Elasticsearch

Este laboratório detalha a configuração de um cluster Elasticsearch com três nós, denominados `elastic-instancia1`, `elastic-instancia2` e `elastic-instancia3`, respectivamente configurados para as camadas hot, warm e cold. Também são apresentadas as instruções para iniciar e parar cada instância usando comandos específicos.

Nesta simulação há apenas **um nó por camada**. O índice `hot_index` terá zero réplicas para permitir a alocação completa; isso não oferece redundância e não é um modelo de produção. Os três nós continuam com `master` e `data_content` para manter o cluster e os índices de conteúdo.

```mermaid
flowchart LR
    H["node1 · hot"] -->|"mudar preferência"| W["node2 · warm"]
    W -->|"mudar preferência"| C["node3 · cold"]
```

## 4.21 Configuração dos Nós

Mantenha as demais configurações, certificados e diretórios de dados. Edite e reinicie um nó por vez, aguardando os três nós retornarem antes de prosseguir. Não volte a definir `cluster.initial_master_nodes`.

## 4.21.1 **Configurando `elastic-instancia1` como Hot**:

   Edite o arquivo `elasticsearch.yml` na `elastic-instancia1`:

```bash
cd /opt/elastic/elastic-instancia1
vi config/elasticsearch.yml
```

```yaml
node.roles: [master, data_content, ingest, data_hot]
```

   **Parar a instância**:

```bash
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

```bash
./bin/elasticsearch -p pid -d
```

## 4.21.2. **Configurando `elastic-instancia2` como Warm**:

   Atualize o `elasticsearch.yml` na `elastic-instancia2`:

```bash
cd /opt/elastic/elastic-instancia2
vi config/elasticsearch.yml
```

```yaml
node.roles: [master, data_content, ingest, data_warm]
```

   **Parar a instância**:

```bash
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

```bash
./bin/elasticsearch -p pid -d
```

## 4.21.3. **Configurando `elastic-instancia3` como Cold**:

   Modifique o `elasticsearch.yml` na `elastic-instancia3`:

```bash
cd /opt/elastic/elastic-instancia3
vi config/elasticsearch.yml
```

```yaml
node.roles: [master, data_content, ingest, data_cold]
```

   **Parar a instância**:

```bash
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

```bash
./bin/elasticsearch -p pid -d
```

Depois dos reinícios individuais, confirme os três nós com `GET _cat/nodes?v&h=name,node.role,master` antes de criar o índice de teste.

- Criação de Índices e Alocação Dinâmica

## 4.21.4 **Criação de um Índice no Nó Hot**:

   Para criar um índice e alocá-lo diretamente no nó hot, utilize:

```http
PUT /hot_index
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0,
    "index.routing.allocation.include._tier_preference": "data_hot"
  }
}
```

   O primário deve ficar em node1. Confira `GET _cat/shards/hot_index?v` e espere o estado `STARTED` antes de mudar a preferência.

## 4.21.5 **Transição de Índice para Warm**:

   Para simular a transição de um índice do hot para warm:

```http
PUT /hot_index/_settings
{
  "settings": {
    "index.routing.allocation.include._tier_preference": "data_warm"
  }
}
```
  
   Para verificar onde estão os shards desse índice execute o comando: 
   
```http
GET _cat/shards/hot_index?v
```

   Isso modificará a preferência de alocação do índice para a camada warm.

## 4.21.6 **Transição de Índice para Cold**:

   De forma semelhante, para mover um índice para a camada cold:

```http
PUT /hot_index/_settings
{
  "settings": {
    "index.routing.allocation.include._tier_preference": "data_cold"
  }
}
```

   Para verificar onde estão os shards desse índice execute o comando: 
   
```http
GET _cat/shards/hot_index?v
```

   O alocador tentará mover o primário para node3. Aguarde `STARTED` nesse nó; a realocação não é instantânea. Este exercício é uma mudança manual de preferência, não uma política ILM.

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
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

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
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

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
pkill -TERM -F pid
```

   **Iniciar a instância** (aguarde o processo anterior encerrar; confira com `ps -p "$(cat pid)"` enquanto o arquivo existir):

```bash
./bin/elasticsearch -p pid -d
```

## 4.22 Considerações Finais

`node.roles` define as funções de cada nó; `_tier_preference` orienta onde os shards do índice podem ficar. Réplicas também precisam de nós elegíveis na camada selecionada.

Após restaurar os papéis padrão e confirmar os três nós, devolva uma réplica ao índice do exercício:

```http
PUT /hot_index/_settings
{
  "index.number_of_replicas": 1,
  "index.routing.allocation.include._tier_preference": "data_content"
}

GET _cat/nodes?v
GET _cat/shards/hot_index?v
GET _cluster/health
```

Confira primário e réplica em nós distintos, sem realocações pendentes, antes da próxima aula.
