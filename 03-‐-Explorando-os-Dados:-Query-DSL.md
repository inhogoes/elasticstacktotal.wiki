Momento Linux !

![image](https://github.com/user-attachments/assets/8855c984-11e3-4494-8b79-bc59e6420bcd)

Uma boa prática que estaremos desenvolvendo, sempre que iniciarmos um laboratório, será verificar como está nosso ambiente. Não esqueça ! Devemos executar nossas atividades sempre  com o usuário < elastic >. 

Verificando se a instância 1 está no ar: 

``` bash
$ ss - lntp
```
Caso você não tenha derrubado as instância ao finalizar um laboratório, você poderá verificar o seguinte resultado. 

![image](https://github.com/user-attachments/assets/8324e23e-9db9-4247-82ae-c40d40724709)

Importante: Os valores dos pid's que são apresentados foram utilizados apenas como referência.

Vamos imaginar o seguinte cenário. 

Ao executar o comando abaixo identificamos que as instância não estão no ar. Como você irá perceber não conseguimos identificar os respectivos pid's das respectivas instâncias: 

``` bash
$ ss - lntp
```
![image](https://github.com/user-attachments/assets/e5341d7f-87ed-47df-a480-59231e562bd9)

Nesse contexto termos que levantar as instâncias, podendo ser uma a uma ou podemos levantar as três instâncias de uma vez. 

Levantando as instâncias de forma individual: 

## **3.1.1 Subindo a Instância 1:**

``` bash
$ `cd /opt/elastic/elastic-instancia1`
$ ./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: `cd /opt/elastic/elastic-instancia1`   | acesse o diretório da instancia1 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |

## **3.1.2 Subindo a Instância 2**

``` bash
$ `cd /opt/elastic/elastic-instancia2`
$ ./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: `cd /opt/elastic/elastic-instancia2`   | acesse o diretório da instancia1 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |

## **3.1.3 Subindo a Instância 3**

``` bash
$ `cd /opt/elastic/elastic-instancia3`
$ ./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: `cd /opt/elastic/elastic-instancia3`   | acesse o diretório da instancia1 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |


No último laboratório nosso objetivo foi levantar as três instâncias + o kibana. Ainda temos mais uma verificação a ser realizada. Verificar se o kibana está no ar. 

Vamos verificar se existe algum processo relacionado com o kibana. Da mesma forma que fizemos a verificação por instância

``` bash
$ ps aux | grep kibana

```
![image](https://github.com/user-attachments/assets/9119c187-c1ce-497d-9f71-1037b9452d9e)

## **3.1.4 Subindo as 3 instâncias ao mesmo tempo**

``` bash
$ cd elastic-instancia1/; ./bin/elasticsearch -p pid -d; 
cd ../elastic-instancia2/; ./bin/elasticsearch -p pid -d; cd ../elastic-instancia3/; ./bin/elasticsearch -p pid -d;
```

``` bash
$ ss -lntp

```
Resultado esperado: 

![image](https://github.com/user-attachments/assets/cf63c1ab-19cb-4e74-ae6c-434ef0e117b9)


No laboratório 2 aprendemos como verificar se os nodes estão no ar: 

``` bash
$  curl -X GET 'https://localhost:9200/_cat/nodes?v' -k -u elastic
```

![image](https://github.com/user-attachments/assets/2962942d-6506-414b-a94b-7426307a40f3)

Podemos inclusive acrescentar o kibana para que fosse inicializado junto com as 3 ( três) instâncias, por uma questão didática vamos levantar o kibana separadamente.

## **3.2 Subindo o Kibana**

Como já foi demonstrado em outro laboratório, existem duas maneiras de se levantar o kibana: 

- Mantendo o terminal em atividade na visualização do processo. O kibana deve ser inicializado dentro do diretório  

Execute o comando ./bin/kibana dentro do diretório: $ /opt/elastic/kibana

``` bash
$  ./bin/kibana 
```

![image](https://github.com/user-attachments/assets/8742eb79-5f82-421a-b39f-a7a9b6bd4a62)

- Liberado o terminal 

Execute o comando ./bin/kibana dentro do diretório: $ /opt/elastic/kibana & 

Olhem a diferença ! ao final do comando utilizamos o & comercial

``` bash
$  ./bin/kibana &
```

![image](https://github.com/user-attachments/assets/bad953bb-e2dc-4179-b84d-7801aad24658)

Uma dúvida recorrente em relação ao acesso ao kibana é como acessar a aplicação. No laboratório 2 (dois)  tratamos de forma detalhada a instalação e configuração do kibana, dessa forma, uma vez inicializado o kibana você poderá acessá-lo através do seu navegador da seguinte forma: 

- Abra o seu navegador e digite o endereço do servidor que você está acessando conforme exemplo abaixo: 

Digite o endereço IP da seguinte forma:

![image](https://github.com/user-attachments/assets/a0feea7e-be76-444d-bab4-55664314cabb)


Resultado esperado:

Não esqueça que o endereço IP é o respectivo endereço do seu servidor de acesso, o endereço que foi utilizado é um endereço apenas para demonstração. 

![image](https://github.com/user-attachments/assets/41a65790-81f9-4757-b47f-a14ffa9a61ac)

Se tudo der certo ! Estaremos dentro do ambiente de trabalho do kibana. 

Resultado esperado

![image](https://github.com/user-attachments/assets/c7618cc8-3cdb-4e61-8cd2-aa77525fc479)

Para o desenvolvimento das nossas atividades estaremos utilizando a API do elastic

Acesse a opção de menu da página principal do kibana, vá até management e selecione < Dev Tols > 


![image](https://github.com/user-attachments/assets/59d2c978-7040-4ca9-893d-77e7b02a1e8f)

Teremos acesso a tela de Console do kibana

![image](https://github.com/user-attachments/assets/c8d3763e-c270-4ea9-b5bb-018a447ca313)

O Dev Tools é nossa ferramenta de interação com o elastic. O Dev Tools possui duas seções a saber. 

![image](https://github.com/user-attachments/assets/f23b5381-baef-4c3e-9a82-6d92647a46dc)


- Estaremos lidando com o API Cat da elastic. Este tópico foi detalhado no laboratório 02.

 ✅ ## <span style="color:green;">API _CAT - Visualizando o Monitoramento e Saúde do Cluster: Query DSL</span>

Para mais informações sobre o monitoramento e saúde do cluster, consulte o tópico 

<a href="https://github.com/tornis/elasticstacktotal/wiki/02-%E2%80%90-Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Elastic-Stack#26---api-_cat---visualizando-o-monitoramento-e-sa%C3%BAde-do-cluster" target="_blank">26 - API _cat</a>.

É muito importante que o conceitos relacionados ao ambiente de edição e de escrita das Query DSL, a estrutura de chamada da API e a função utilizada, estejam consistentes, a fim de aproveitar o máximo do aprendizado. Sempre que tiver dúvida pode recorrer a visão geral do Console do Kibana

![image](https://github.com/user-attachments/assets/0186cb4a-e0c8-41d3-b693-47e1682b6d14)

Ao executar o comando da chamada da função existe a opção de que você utilize a < verbosidade > para que seja inserido no resultado as colunas, facilitando assim o entendimento das informações mapeadas. 

Exemplo de chamada com verbosidade: 

![image](https://github.com/user-attachments/assets/9512c12a-4a7f-41b0-b2f4-0bc558dd26bb)


![image](https://github.com/user-attachments/assets/a7a6bc5d-1a45-4ae8-83f0-730ecb009023)

Como você já está se ambientando, todos os comandos executados dará origem a um resultado do mapeamento. Abaixo segue uma visão detalhada do resultado do mapeamento: 

| **Coluna**               | **Descrição**                                                                                                                                       | **Resultado Mapeado**                       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| **epoch**                | Marca temporal (em segundos desde o início da era Unix, 1º de janeiro de 1970). Indica quando a verificação foi realizada.                           | `1732478476`                                |
| **timestamp**            | Data e hora legíveis para humanos. Representa o momento exato em que o estado do cluster foi registrado.                                             | `20:01:16`                                  |
| **cluster**              | Nome do cluster do Elasticsearch. Pode ser configurado no arquivo de configuração `elasticsearch.yml`.                                              | `cluster-sobrenome`                         |
| **status**               | Estado atual do cluster. Os possíveis valores são: `green` (tudo funcional), `yellow` (alguns shards não replicados) e `red` (falha grave no cluster). | `green`                                     |
| **node.total**           | Número total de nós no cluster. Um nó é uma instância do Elasticsearch em execução.                                                                  | `3`                                         |
| **node.data**            | Número total de nós que armazenam dados no cluster. Alguns nós podem ser apenas de coordenação ou dedicados a outras funções.                        | `3`                                         |
| **shards**               | Número total de shards no cluster, incluindo shards primários e réplicas.                                                                            | `59`                                        |
| **pri**                  | Número de shards primários no cluster. Cada índice possui shards primários, com réplicas opcionalmente configuradas.                                 | `29`                                        |
| **relo**                 | Número de shards atualmente sendo realocados entre nós no cluster.                                                                                  | `0`                                         |
| **init**                 | Número de shards que estão em estado de inicialização, geralmente quando um nó foi reiniciado ou um índice foi criado.                               | `0`                                         |
| **unassign**             | Número de shards que não estão atribuídos a nenhum nó. Isso pode ocorrer devido à falha de nós ou configurações inadequadas de alocação.             | `0`                                         |
| **pending_tasks**        | Número de tarefas pendentes na fila do cluster, como alterações de configuração ou redistribuição de shards.                                         | `0`                                         |
| **max_task_wait_time**   | Tempo máximo de espera para uma tarefa na fila do cluster. Um valor de `-` indica que não há tarefas aguardando.                                     | `-`                                         |
| **active_shards_percent**| Porcentagem de shards ativos no cluster em relação ao total de shards esperados (incluindo réplicas). Idealmente, deve ser `100.0%`.                  | `100.0%`                                   |

Nota: Os resultados mapeados neste exemplo foram gerados a partir do momento da execução do comando, ou seja, no seu servidor os resultados serão divergentes dos apresentados na tabela. 

 ✅ ## <span style="color:green;">API _CAT - Visualizando o Monitoramento e Saúde do Cluster: Query DSL</span>

Para mais informações sobre o monitoramento e saúde do cluster, consulte o tópico 
<a href="https://github.com/tornis/elasticstacktotal/wiki/02-%E2%80%90-Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Elastic-Stack#26---api-_cat---visualizando-o-monitoramento-e-sa%C3%BAde-do-cluster" target="_blank">26 - API _cat</a>.

Dica do Tornis!

O Kibana possui o recurso de auto completar, dessa forma, você pode digitar o comando completo ou pode utilizar esse recurso. Para isso você deve utilizar as teclas de atalho: 

 Ctrl  + SPACE 

![image](https://github.com/user-attachments/assets/3493bc23-fc28-4ba7-b47f-58c1fe594416)


## 3.3 Query DSL: Searches, Filters e Aggregations

A Query DSL (Domain-Specific Language) do Elasticsearch é uma poderosa linguagem de consulta baseada em JSON que permite aos usuários realizar pesquisas complexas, filtrar dados e executar agregações para extrair insights significativos de seus dados armazenados no Elasticsearch.

## 3.3.1 Searches

A Query DSL permite realizar buscas completas, combinando diversos tipos de consultas para atender às necessidades específicas de pesquisa. As buscas podem ser simples, como procurar por uma palavra específica em um campo de texto, ou complexas, combinando várias consultas e filtros.

- **Match Query**: Uma das consultas mais comuns, usada para buscar um texto específico em um campo. Ajusta a relevância da correspondência com base em quão bem o termo de busca corresponde.
  
  ```json
  {
    "match": {
      "campo": "texto de busca"
    }
  }
  ```

- **Bool Query**: Permite combinar várias consultas usando operadores booleanos (`must`, `should`, `must_not`, `filter`), proporcionando uma maneira flexível de construir consultas complexas.

  ```json
  {
    "bool": {
      "must": [{ "match": { "campo1": "valor1" } }],
      "filter": [{ "term": { "campo2": "valor2" } }],
      "must_not": [{ "range": { "campo3": { "lte": 10 } } }]
    }
  }
  ```

## 3.3.2 Filters

Os filtros são usados para refinar os resultados de uma busca, geralmente sem considerar a relevância. Eles são mais rápidos que as consultas, pois são cacheáveis, e são ideais para limitar os resultados a um conjunto específico de documentos.

- **Term Filter**: Utilizado para filtrar documentos que contêm um valor exato em um campo específico.
  
  ```json
  {
    "term": { "campo": "valor" }
  }
  ```

- **Range Filter**: Permite filtrar documentos com base em um intervalo de valores, como datas ou números.
  
  ```json
  {
    "range": {
      "campo": {
        "gte": "inicio",
        "lte": "fim"
      }
    }
  }
  ```

## 3.3.3 Aggregations

As agregações são uma poderosa funcionalidade do Elasticsearch que permite processar e sumarizar dados em tempo real. Elas oferecem a capacidade de extrair tendências, padrões e estatísticas dos seus dados.

- **Terms Aggregation**: Agrupa os dados por valores únicos de um campo e calcula o total de documentos em cada grupo.

  ```json
  {
    "aggs": {
      "nomes_agregacao": {
        "terms": { "field": "campo" }
      }
    }
  }
  ```

- **Histogram Aggregation**: Agrupa os dados em intervalos definidos, útil para distribuições de valores numéricos.

  ```json
  {
    "aggs": {
      "nomes_agregacao": {
        "histogram": {
          "field": "campo_numerico",
          "interval": 10
        }
      }
    }
  }
  ```

A Query DSL do Elasticsearch é um recurso extremamente versátil e poderoso, permitindo aos usuários realizar consultas detalhadas e análises profundas dos seus dados, ajustando-se às mais diversas necessidades de busca e análise de informações.

## 3.4 Laboratório: Inserindo Documentos de Cadastro de Clientes no Elasticsearch**

Neste laboratório, você aprenderá a inserir documentos em um índice do Elasticsearch representando um cadastro de clientes. Cada documento conterá informações como `nome_completo`, `sexo`, `codigo` e `endereço`.

## **3.4.1 Pré-requisitos:**

- Ter o Elasticsearch instalado e em execução na sua máquina.
- Acesso ao terminal ou a um cliente REST como Postman ou Kibana Dev Tools para enviar requisições ao Elasticsearch.

## **3.4.2 Passo 1: Definindo o Índice**

Antes de definirmos o índice, gostaria de trazer a memória a relação que existe entre a estrutura SQL e PUT NO Eleasticsearch

SQL (Structured Query Language):
SQL é uma linguagem padrão usada para gerenciar e manipular bancos de dados relacionais. Com SQL, é possível:

- Criar tabelas e definir esquemas de dados.
- Inserir, consultar, atualizar e excluir registros.
- Criar índices e relações entre tabelas.

Exemplo de SQL

![image](https://github.com/user-attachments/assets/933bc416-7453-45bd-99d1-7a49b721300a)

## **3.4.3 PUT no Elasticsearch:**

O método PUT no Elasticsearch é usado para criar ou atualizar índices, mappings ou documentos. Ele é parte da API REST do Elasticsearch e permite configurar índices para armazenar, pesquisar e analisar dados.

- Settings: Configurações do índice, como número de shards e réplicas.
- Mappings: Define o esquema dos documentos, especificando os tipos de dados para cada campo.
- Documentos: São dados inseridos no índice, como registros em SQL

## **3.4.4 Exemplo de PUT no Elasticsearch**

![image](https://github.com/user-attachments/assets/2cb7dee4-958f-48bb-b0bc-ebd93bb3fb40)

Comparação entre SQL e PUT do Elasticsearch:

| **Aspecto**         | **SQL**                                  | **Elasticsearch (PUT)**                          |
|----------------------|------------------------------------------|--------------------------------------------------|
| **Estrutura**        | Baseado em tabelas e colunas.            | Baseado em índices e documentos.                |
| **Schema**           | Define tabelas com colunas e tipos.      | Define mappings com campos e tipos.             |
| **Tipos de dados**   | Ex: `INT`, `TEXT`, `VARCHAR`.            | Ex: `integer`, `text`, `keyword`.               |
| **Inserção de dados**| `INSERT INTO` para adicionar registros.  | `POST /index/_doc` para adicionar documentos.   |
| **Consultas**        | Usando `SELECT`.                        | Usando `_search` com query DSL.                 |

Partil laboratório ! 

Para iniciarmos nossas atividades precisaremos do nosso ambiente no ar. Estaremos utilizado o kibana para execução de todas as atividades. Se tiver qualquer dúvida pode dar uma olhada no item referente a como inicializar o kibana

[Voltar para "Subindo o Kibana"](#subindo-o-kibana)

Primeiramente, defina um índice onde os documentos serão armazenados. Você pode fazer isso via Kibana Dev Tools ou um cliente REST. O nome do índice será `cadastro_clientes`.

```json
PUT /cadastro_clientes
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "nome_completo": { "type": "text" },
      "sexo": { "type": "keyword" },
      "codigo": { "type": "integer" },
      "endereço": { "type": "text" }
    }
  }
}
```
## **3.4.5 Resultado esperado**

Lembre-se ! Este comando foi executado no console do Kibana 

![image](https://github.com/user-attachments/assets/d4a5d8f6-c98b-4cab-b7cb-29057617a11b)

Detalhamento da definição do índice: Cadastro de Clientes

| **Chave**              | **Descrição**                                                                                   | **Valor/Detalhes**                                                                                      |
|-------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **PUT /cadastro_clientes** | Criação de um índice chamado `cadastro_clientes`.                                            | Endpoint usado para criar ou atualizar o índice.                                                       |
| **settings**            | Configurações do índice que definem como ele será estruturado e replicado.                     |                                                                                                         |
| `"number_of_shards"`    | Número de shards (partições) que dividem os dados do índice.                                    | `1` - Apenas um shard será criado para este índice.                                                    |
| `"number_of_replicas"`  | Número de réplicas de cada shard, garantindo tolerância a falhas.                               | `1` - Uma réplica para cada shard.                                                                     |
| **mappings**            | Define o esquema de dados (estrutura e tipos dos campos) que o índice suportará.               |                                                                                                         |
| `"properties"`          | Conjunto de propriedades (campos) definidas para os documentos no índice.                      |                                                                                                         |
| `"nome_completo"`       | Campo que armazena o nome completo do cliente.                                                 | **Tipo:** `text` - Utilizado para buscas textuais e análise (suporta tokenização e stemming).           |
| `"sexo"`                | Campo categórico que armazena o sexo do cliente.                                               | **Tipo:** `keyword` - Ideal para dados estruturados ou valores fixos (ex.: "Masculino", "Feminino").    |
| `"codigo"`              | Código identificador único do cliente.                                                         | **Tipo:** `integer` - Número inteiro usado para identificações.                                        |
| `"endereço"`            | Campo que armazena o endereço do cliente.                                                      | **Tipo:** `text` - Suporta buscas parciais ou completas com análise textual.                           |

## **3.4.6 Uma abordagem sobre o Efeito do aumento do número de Réplicas**

- Redundância Melhorada (Alta Disponibilidade)

Cada réplica é uma cópia exata dos dados do shard principal.
Com mais réplicas, o índice fica mais resiliente contra falhas. Por exemplo, se um nó que contém o shard principal cair, o cluster pode redirecionar automaticamente as operações para um nó que contém uma réplica.

- Melhoria na Capacidade de Leitura
Consultas podem ser distribuídas entre o shard principal e suas réplicas.
Com mais réplicas, aumenta a quantidade de consultas simultâneas que o cluster pode processar.

- Consumo Maior de Recursos
Cada réplica ocupa o mesmo espaço em disco que o shard principal.
Também consome memória e recursos de CPU, o que pode impactar o desempenho do cluster se os recursos forem limitados.

- Não Aumenta a Capacidade de Escrita
Réplicas não participam do processo de escrita (apenas o shard principal processa escrituras).
Portanto, aumentar o número de réplicas não melhora o desempenho de indexação.

- Limite de Réplicas
O número máximo de réplicas que você pode definir é igual ao número de nós no cluster menos 1 (porque o shard principal e suas réplicas precisam ser alocados em nós diferentes).
Se você configurar um número de réplicas maior do que o número de nós disponíveis, as réplicas ficarão no estado unassigned.

## **3.4.7 Passo 2: Inserindo Documentos**

Uma questão importante está relacionada com o formato JSON.  A API _bulk só aceita campos pré-definidos, como _index, _id, _type (para versões antigas), entre outros. Sua estrutura deve seguir os padrões conforme descrito abaixo.

Após definir o índice, insira os documentos representando cada cliente. Abaixo está o exemplo de como inserir um documento. Repita o processo para inserir um total de 10 documentos.

```json
POST /_bulk
{ "index": { "_index": "cadastro_clientes", "_id": "1" } }
{ "nome_completo": "João da Silva", "sexo": "masculino", "codigo": 1, "endereço": "Rua Exemplo, 123, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "2" } }
{ "nome_completo": "Maria Oliveira", "sexo": "feminino", "codigo": 2, "endereço": "Avenida Exemplo, 456, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "3" } }
{ "nome_completo": "Roberto Carlos", "sexo": "masculino", "codigo": 3, "endereço": "Travessa Exemplo, 789, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "4" } }
{ "nome_completo": "Ana Maria", "sexo": "feminino", "codigo": 4, "endereço": "Rua Segunda, 101, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "5" } }
{ "nome_completo": "Paulo Souza", "sexo": "masculino", "codigo": 5, "endereço": "Avenida Principal, 202, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "6" } }
{ "nome_completo": "Clara Costa", "sexo": "feminino", "codigo": 6, "endereço": "Rua Terceira, 303, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "7" } }
{ "nome_completo": "Pedro Marques", "sexo": "masculino", "codigo": 7, "endereço": "Sexta Avenida, 606, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "8" } }
{ "nome_completo": "Sandra Gomes", "sexo": "feminino", "codigo": 8, "endereço": "Rua Quinta, 505, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "9" } }
{ "nome_completo": "Ricardo Almeida", "sexo": "masculino", "codigo": 9, "endereço": "Avenida Sexta Feira, 606, Cidade, Estado" }
{ "index": { "_index": "cadastro_clientes", "_id": "10" } }
{ "nome_completo": "Tereza Costa", "sexo": "feminino", "codigo": 10, "endereço": "Rua Sétima, 707, Cidade, Estado" }

```
## **3.4.8 Processo de indexação e atributos**

Para que tenhamos uma visão detalhada do processo de indexação e os atributos, separamos em blocos os registros. 

| **ID** | **Bloco**                                                                                                          |
|--------|-------------------------------------------------------------------------------------------------------------------|
| 1      | { "index": { "_index": "cadastro_clientes", "_id": "1" } }<br>{ "nome_completo": "João da Silva", "sexo": "masculino", "codigo": 1, "endereço": "Rua Exemplo, 123, Cidade, Estado" } |
| 2      | { "index": { "_index": "cadastro_clientes", "_id": "2" } }<br>{ "nome_completo": "Maria Oliveira", "sexo": "feminino", "codigo": 2, "endereço": "Avenida Exemplo, 456, Cidade, Estado" } |
| 3      | { "index": { "_index": "cadastro_clientes", "_id": "3" } }<br>{ "nome_completo": "Roberto Carlos", "sexo": "masculino", "codigo": 3, "endereço": "Travessa Exemplo, 789, Cidade, Estado" } |
| 4      | { "index": { "_index": "cadastro_clientes", "_id": "4" } }<br>{ "nome_completo": "Ana Maria", "sexo": "feminino", "codigo": 4, "endereço": "Rua Segunda, 101, Cidade, Estado" } |
| 5      | { "index": { "_index": "cadastro_clientes", "_id": "5" } }<br>{ "nome_completo": "Paulo Souza", "sexo": "masculino", "codigo": 5, "endereço": "Avenida Principal, 202, Cidade, Estado" } |
| 6      | { "index": { "_index": "cadastro_clientes", "_id": "6" } }<br>{ "nome_completo": "Clara Costa", "sexo": "feminino", "codigo": 6, "endereço": "Rua Terceira, 303, Cidade, Estado" } |
| 7      | { "index": { "_index": "cadastro_clientes", "_id": "7" } }<br>{ "nome_completo": "Pedro Marques", "sexo": "masculino", "codigo": 7, "endereço": "Sexta Avenida, 606, Cidade, Estado" } |
| 8      | { "index": { "_index": "cadastro_clientes", "_id": "8" } }<br>{ "nome_completo": "Sandra Gomes", "sexo": "feminino", "codigo": 8, "endereço": "Rua Quinta, 505, Cidade, Estado" } |
| 9      | { "index": { "_index": "cadastro_clientes", "_id": "9" } }<br>{ "nome_completo": "Ricardo Almeida", "sexo": "masculino", "codigo": 9, "endereço": "Avenida Sexta Feira, 606, Cidade, Estado" } |
| 10     | { "index": { "_index": "cadastro_clientes", "_id": "10" } }<br>{ "nome_completo": "Tereza Costa", "sexo": "feminino", "codigo": 10, "endereço": "Rua Sétima, 707, Cidade, Estado" } |


Altere os valores de `nome_completo`, `sexo`, `codigo`, e `endereço` para refletir as informações de cada cliente. O número após `_doc/` representa o ID do documento, que deve ser único para cada cliente (neste caso, de 1 a 10).

## **3.4.9 Passo 3: Verificando a Inserção**

Para verificar se os documentos foram inseridos corretamente, você pode executar uma consulta de pesquisa simples.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "match_all": {}
  }
}
```

Esta consulta retorna todos os documentos no índice `cadastro_clientes`. Certifique-se de que todos os 10 documentos estão presentes e corretos.

## **3.5 Operações CRUD no Elasticsearch Usando APIs**

As operações CRUD (Create, Read, Update, Delete) são fundamentais para a interação com os dados armazenados no Elasticsearch. Vou demonstrar como realizar cada uma dessas operações usando o índice `cadastro_clientes` como exemplo.

| **Operação** | **Descrição**                                                             | **API Principal** | **Exemplo**                              |
|--------------|---------------------------------------------------------------------------|-------------------|------------------------------------------|
| **Create**   | Adiciona novos documentos ao índice.                                      | `POST`, `PUT`     | `POST /indice/_doc`                      |
| **Read**     | Recupera documentos específicos ou realiza buscas avançadas.             | `GET`             | `GET /indice/_doc/1`                     |
| **Update**   | Altera campos de documentos existentes, parcial ou completamente.        | `POST`, `PUT`     | `POST /indice/_update/1`                 |
| **Delete**   | Remove documentos ou índices inteiros.                                   | `DELETE`          | `DELETE /indice/_doc/1`                  |

## **3.5.1 Create (Criação)**

Para criar (ou indexar) um documento, você pode usar a API `PUT` ou `POST`. Se você especificar um ID, deve usar `PUT`; caso contrário, use `POST` e o Elasticsearch gerará um ID automaticamente.

- **Inserindo um documento com um ID específico:**

  ```json
  PUT /cadastro_clientes/_doc/11
  {
    "nome_completo": "Carlos Teixeira",
    "sexo": "masculino",
    "codigo": 11,
    "endereço": "Rua Oito, 808, Cidade, Estado"
  }
  ```

- **Inserindo um documento sem especificar um ID (o Elasticsearch gera um ID automaticamente):**

  ```json
  POST /cadastro_clientes/_doc
  {
    "nome_completo": "Lucia Andrade",
    "sexo": "feminino",
    "codigo": 12,
    "endereço": "Avenida Nove, 909, Cidade, Estado"
  }
  ```

- Descrição

O JSON realiza uma consulta no índice cadastro_clientes para buscar clientes que obrigatoriamente tenham o campo nome_completo com o valor "Costa" e o campo endereço como "Atualizado". Adicionalmente, favorece clientes cujo campo sexo seja "feminino", aumentando a relevância desses resultados, mas sem torná-los obrigatórios. Por fim, exclui documentos onde o campo codigo possui um valor menor que 5. A consulta combina critérios obrigatórios, desejáveis e de exclusão para retornar resultados filtrados e ranqueados.

## **3.5.2 Read (Leitura)**

Para ler ou buscar documentos, você pode usar a API `GET`. Para buscar um documento pelo ID, basta especificar o índice e o ID do documento.

- **Buscando um documento por ID:**

  ```json
  GET /cadastro_clientes/_doc/1
  ```

Para realizar buscas mais complexas, você pode usar a API `search` com a Query DSL.

- **Buscando documentos com uma query:**

  ```json
  GET /cadastro_clientes/_search
  {
    "query": {
      "match": {
        "sexo": "feminino"
      }
    }
  }
  ```

- Descrição: 

Este JSON realiza uma consulta no índice cadastro_clientes para buscar todos os documentos onde o campo sexo contenha o valor "feminino". A consulta utiliza o operador match, que permite buscar valores analisados no campo especificado, sendo adequada para pesquisas textuais que consideram análise de texto, como stemming ou divisão de tokens. Ela retorna todos os documentos que correspondem ao critério definido.

## **3.5.3 Update (Atualização)**

Para atualizar um documento, use a API `POST` com o endpoint `_update` e o ID do documento. Você pode usar a seção `doc` para especificar as alterações.

- **Atualizando um documento:**

  ```json
  POST /cadastro_clientes/_update/1
  {
    "doc": {
      "endereço": "Nova Rua, 123, Nova Cidade, Estado"
    }
  }
  ```

- Descrição: 

Este JSON realiza uma atualização parcial no documento de ID 1 no índice cadastro_clientes. A operação altera o campo endereço do documento, substituindo o valor atual pelo novo valor "Nova Rua, 123, Nova Cidade, Estado". Utiliza o método POST com o endpoint _update e a chave "doc", que permite modificar apenas os campos especificados, sem a necessidade de substituir todo o documento. Se o documento não existir, a operação falhará.

## **3.5.4. Delete (Deleção)**

Para deletar um documento, use a API `DELETE` com o índice e o ID do documento.

- **Deletando um documento:**

  ```json
  DELETE /cadastro_clientes/_doc/1
  ```

- Descrição:

Este JSON realiza a exclusão do documento com o ID 1 no índice cadastro_clientes. Utiliza o método DELETE no endpoint específico do documento (/_doc/1), removendo permanentemente o registro correspondente do índice. Após a execução, o documento não estará mais disponível para consultas ou atualizações. Caso o documento não exista, o Elasticsearch retornará um erro ou indicará que não há nada a excluir

## 3.5.5 Operações Avançadas de Atualização e Deleção no Elasticsearch

Além das operações básicas de CRUD, o Elasticsearch oferece métodos poderosos para atualizar e deletar documentos em massa, baseados em critérios específicos, utilizando `update_by_query` e `delete_by_query`.

## **3.5.6 Update by Query (Atualização por Consulta)**

A operação `update_by_query` permite atualizar múltiplos documentos com base em uma consulta. Essa abordagem é útil quando você precisa atualizar todos os documentos que correspondem a determinados critérios.

- **Exemplo de atualização por consulta:**

  Digamos que você queira atualizar o campo `endereço` para "Endereço Atualizado" para todos os clientes do sexo feminino.

  ```json
 
 POST /cadastro_clientes/_update_by_query
  {
    "script": {
      "source": "ctx._source['endereço'] = 'Endereço Atualizado'",
      "lang": "painless"
    },
    "query": {
      "match": {
        "sexo": "feminino"
      }
    }
  }
  ```

- Descrição:

Este JSON realiza uma atualização em massa nos documentos do índice cadastro_clientes cujo campo sexo contenha o valor "feminino". Utiliza o endpoint _update_by_query e aplica um script em Painless para alterar o campo endereço, definindo-o como "Endereço Atualizado". Todos os documentos que correspondem ao critério da consulta match serão modificados, sem a necessidade de especificar IDs individuais. Essa abordagem é útil para realizar alterações simultâneas em múltiplos documentos com base em critérios de filtragem

Neste exemplo, todos os documentos que têm o campo `sexo` com o valor "feminino" terão seu campo `endereço` atualizado para "Endereço Atualizado".

## **3.5.7 Delete by Query (Deleção por Consulta)**

A operação `delete_by_query` permite deletar documentos com base em uma consulta. É uma forma eficaz de remover múltiplos registros que atendem a certos critérios sem a necessidade de deletá-los individualmente.

- **Exemplo de deleção por consulta:**

  Suponha que você queira deletar todos os clientes com o código menor que 5.

  ```json
  POST /cadastro_clientes/_delete_by_query
  {
    "query": {
      "range": {
        "codigo": {
          "lt": 5
        }
      }
    }
  }
  ```

- Descrição: 

Este JSON realiza a exclusão em massa de documentos no índice cadastro_clientes cujo campo codigo tenha valores menores que 5. Utiliza o endpoint _delete_by_query, que combina uma consulta definida pelo usuário (neste caso, a consulta range) com a operação de exclusão. O critério especifica que apenas os documentos com o campo codigo inferior a 5 serão removidos. Essa operação é útil para limpar dados desatualizados ou indesejados com base em condições específicas. Se não houver documentos que atendam ao critério, nenhuma ação será executada.

Esse comando deletará todos os documentos no índice `cadastro_clientes` cujo campo `codigo` seja menor que 5.

Essas operações avançadas oferecem uma maneira poderosa e flexível de atualizar ou remover grandes conjuntos de documentos no Elasticsearch, tornando o gerenciamento de dados mais eficiente em cenários complexos.

## **3.6 Usando a Query DSL no Elasticsearch**

A Query DSL do Elasticsearch permite realizar buscas complexas e precisas através de uma variedade de consultas. Vamos explorar algumas dessas possibilidades:

## **3.6.1 Boolean Query**

Combina várias consultas usando operadores booleanos (must, should, must_not, filter).

Descrição geral:

| **Elemento**  | **Descrição**                                                                                  | **Comportamento**                                                                                                  | **Exemplo**                                                                                                             | **Lógica Booleana**       |
|---------------|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------|
| **must**      | Condição obrigatória. Os documentos **devem** satisfazer essa cláusula para serem retornados. | Contribui para a relevância. Todos os documentos retornados precisam atender aos critérios dentro do `must`.      | ```json { "must": { "match": { "cidade": "Recife" } } } ```                                                             | `AND`                     |
| **should**    | Condição opcional. Os documentos **podem** satisfazer essa cláusula.                         | Aumenta a pontuação de relevância dos documentos que atendem ao critério, mas não é obrigatório.                  | ```json { "should": [ { "match": { "estado": "PE" } }, { "match": { "cidade": "Olinda" } } ] } ```                      | `OR`                      |
| **must_not**  | Condição proibida. Os documentos **não devem** satisfazer essa cláusula.                     | Exclui documentos que correspondem aos critérios definidos em `must_not`. Não afeta a pontuação.                  | ```json { "must_not": { "match": { "estado": "RJ" } } } ```                                                             | `NOT`                     |
| **filter**    | Condição obrigatória, mas sem impacto na relevância (pontuação).                             | Aplica filtros rígidos e é ideal para melhorar o desempenho, pois não calcula relevância.                         | ```json { "filter": { "term": { "sexo": "feminino" } } } ```                                                            | `AND (sem relevância)`    |


## **3.6.2 Sobre uma Query DSL**

A Query DSL ( Domain Specific Language ) no Elasticsearch é uma linguagem específica usada para construir consultas. É baseada em JSON e permite criar buscas avançadas, combinar filtros, realizar agregações e estruturar queries complexas de forma flexível e eficiente. 

Os atributos da Query DSL no Elasticsearch variam dependendo do tipo de consulta que você está construindo. Aqui estão os principais elementos usados na construção de Queries: 

| **#** | **Elemento**   | **Descrição**                                                                 |
|-------|-----------------|-------------------------------------------------------------------------------|
| 1     | `query`        | Define a consulta principal a ser executada. Pode incluir vários tipos de busca. |
| 2     | `match`        | Realiza buscas baseadas na análise de texto.                                 |
| 3     | `term`         | Busca exata por valores (não analisados).                                    |
| 4     | `range`        | Busca documentos com valores dentro de um intervalo (números, datas, etc.).  |
| 5     | `bool`         | Combina múltiplas condições (`must`, `should`, `must_not`, `filter`).         |
| 6     | `must`         | Define condições obrigatórias dentro de uma consulta `bool`.                 |
| 7     | `should`       | Especifica condições desejáveis, mas não obrigatórias, dentro de `bool`.     |
| 8     | `must_not`     | Exclui documentos que atendem a certas condições.                            |
| 9     | `filter`       | Aplica condições sem afetar a pontuação dos resultados.                      |
| 10    | `match_all`    | Retorna todos os documentos do índice.                                        |
| 11    | `boost`        | Ajusta o peso de um campo ou condição na relevância do resultado.            |
| 12    | `aggs`         | Realiza agregações para cálculos e agrupamentos (contagens, médias, etc.).   |
| 13    | `size`         | Define o número de documentos retornados na consulta.                        |
| 14    | `from`         | Controla a posição inicial para paginação dos resultados.                    |
| 15    | `sort`         | Ordena os documentos com base em campos específicos.                         |
| 16    | `exists`       | Verifica se um campo específico existe em um documento.                      |
| 17    | `missing`      | Verifica se um campo está ausente em um documento.                           |
| 18    | `wildcard`     | Realiza buscas utilizando curingas (`*` ou `?`).                             |
| 19    | `fuzzy`        | Busca valores semelhantes, tolerando erros de digitação ou variações.        |


Vamos dar uma olhada das definições dos operadores booleanos novamente: 

| **Operador**  | **Descrição**                                                             | **Comportamento**                                                          | **Operador Lógico Equivalente** | **Explicação do Operador Lógico**                                 |
|---------------|---------------------------------------------------------------------------|----------------------------------------------------------------------------|---------------------------------|-------------------------------------------------------------------|
| `must`        | Define condições que **devem obrigatoriamente** ser atendidas pelos       | documentos para serem retornados.                                          | AND                             | Retorna documentos que atendem **todas as condições especificadas**. |
| `should`      | Especifica condições **desejáveis**, mas não obrigatórias.                | Aumenta a pontuação se atendido. Pelo menos uma condição pode ser suficiente. | OR                              | Retorna documentos que atendem **qualquer uma das condições** especificadas. |
| `must_not`    | Exclui documentos que atendem às condições especificadas.                 | Remove totalmente documentos correspondentes.                               | NOT                             | Retorna documentos que **não atendem as condições especificadas**. |
| `filter`      | Aplica condições que precisam ser verdadeiras, mas sem influenciar        | a pontuação dos resultados.                                                | AND (sem relevância)            | Retorna documentos que atendem todas as condições, mas sem relevância associada. |


- Além dos operadores lógicos, podem ser agregados ao operadores booleanos os valores condicionais conforme tabela abaixo: 

| **Operador Condicional** | **Descrição**                               | **Exemplo**                                  |
|---------------------------|---------------------------------------------|----------------------------------------------|
| `lt`                     | Verifica se o valor é **menor que**.        | `{ "range": { "idade": { "lt": 30 } } }`    |
| `lte`                    | Verifica se o valor é **menor ou igual a**. | `{ "range": { "idade": { "lte": 30 } } }`   |
| `gt`                     | Verifica se o valor é **maior que**.        | `{ "range": { "idade": { "gt": 18 } } }`    |
| `gte`                    | Verifica se o valor é **maior ou igual a**. | `{ "range": { "idade": { "gte": 18 } } }`   |
| `range`                  | Define um intervalo de valores.             | `{ "range": { "data": { "gte": "2024", "lte": "2025" } } }` |
| `exists`                 | Verifica se um campo **existe** no documento. | `{ "exists": { "field": "endereco" } }`     |
| `missing`                | Verifica se um campo **não existe** no documento. | `{ "bool": { "must_not": { "exists": { "field": "telefone" } } } }` |
| `wildcard`               | Realiza buscas com **caracteres curingas**. | `{ "wildcard": { "nome": "Jo*o" } }`        |
| `fuzzy`                  | Busca valores semelhantes com tolerância a erros. | `{ "fuzzy": { "nome": "Jonh" } }`          |


##  **3.6.3 Boolean Query  x  Estrutura lógica**

- Como objetivo de em demonstrar as correções entre a estrutura de construção dos elementos booleanos e modelos lógicos segue tabela da relação entre boolean Query e estrutura lógica de controle: 

![image](https://github.com/user-attachments/assets/63736b83-53fd-4b08-b273-ef10e0c582f7)

```json
GET /cadastro_clientes/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "nome_completo": "Costa" } },
        { "match": { "endereço": "Atualizado" } }
      ],
      "should": [
        { "term": { "sexo": "feminino" } }
      ],
      "must_not": [
        { "range": { "codigo": { "lt": 5 } } }
      ]
    }
  }
}
```

- Descrição 

Este JSON realiza uma consulta no índice cadastro_clientes para buscar documentos que atendam a critérios combinados. Na condição obrigatória (must), o campo nome_completo deve conter o valor "Costa" e o campo endereço deve ser "Atualizado". Na condição desejável (should), documentos com o campo sexo igual a "feminino" terão relevância aumentada. Por outro lado, a condição de exclusão (must_not) remove da consulta documentos onde o campo codigo tenha valores menores que 5. Essa combinação permite filtrar resultados com precisão, ordenando-os por relevância.

## **3.6.4. Boosting Query**

Diminui a relevância dos resultados que correspondem a uma condição indesejada.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "boosting": {
      "positive": {
        "match": {
          "sexo": "masculino"
        }
      },
      "negative": {
        "range": {
          "codigo": {
            "lte": 7
          }
        }
      },
      "negative_boost": 0.2
    }
  }
}
```

- Descrição
Este JSON realiza uma consulta no índice cadastro_clientes utilizando o mecanismo de boosting para ajustar a relevância dos resultados. Documentos que atendem à condição positiva (positive) — onde o campo sexo é igual a "masculino" — terão prioridade na relevância. Por outro lado, documentos que atendem à condição negativa (negative) — onde o campo codigo é menor ou igual a 7 (lte: 7) — terão sua relevância reduzida, conforme o fator definido pelo parâmetro "negative_boost" (neste caso, 0.2). Isso significa que documentos com codigo menor ou igual a 7 ainda podem aparecer nos resultados, mas serão penalizados em termos de relevância. Essa consulta é útil para balancear resultados positivos e negativos de acordo com a prioridade desejada.

## **3.6.5 Intervals Query**

Permite refinar consultas de texto com regras específicas sobre os intervalos em que os termos ocorrem.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "intervals": {
      "endereço": {
        "all_of": {
          "intervals": [
            {
              "match": {
                "query": "Avenida Cidade",
                "max_gaps": 2,
                "ordered": true
              }
            }
          ]
        }
      }
    }
  }
}
```

- Descrição 

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a funcionalidade de intervals, que permite buscar padrões em campos textuais com base em intervalos de termos. A consulta filtra documentos no campo endereço que contenham os termos "Avenida" e "Cidade" aparecendo juntos, com no máximo 2 palavras intermediárias ("max_gaps": 2) e na mesma ordem em que foram especificados ("ordered": true). Essa abordagem é útil para realizar buscas detalhadas em texto, garantindo maior controle sobre a proximidade e sequência dos termos no campo analisado.

## **3.6.5. Match Query**

Busca por documentos que correspondam ao texto fornecido, com análise de texto.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "match": {
      "nome_completo": "Sandra Gomes"
    }
  }
}
```
- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes para buscar documentos cujo campo nome_completo contenha o valor "Sandra Gomes". Utiliza a query match, que faz uma busca textual analisada, considerando possíveis variações ou tokens no campo. Por exemplo, a consulta pode encontrar documentos com "Sandra Gomes" exato ou variações que incluam os termos "Sandra" e "Gomes" separados. Essa consulta é ideal para buscas textuais flexíveis, que permitem resultados aproximados em vez de exigirem uma correspondência exata.

## **3.6.6 Match Phrase Query**

Busca por documentos que contenham uma sequência específica de palavras.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "match_phrase": {
      "endereço": "Avenida Sexta"
    }
  }
}
```

## **3.6.7. Query String**

Permite consultas complexas, incluindo operadores lógicos e curingas, em uma sintaxe de string.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "query_string": {
      "query": "(Avenida AND Sexta) OR (Carlos AND Rua)"
    }
  }
}
```
- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a funcionalidade query_string, que permite construir buscas complexas combinando operadores lógicos como AND e OR. A consulta retorna documentos onde:

Os termos "Avenida" e "Sexta" aparecem juntos (AND) no mesmo campo, ou Os termos "Carlos" e "Rua" aparecem juntos (AND).
A combinação lógica especificada com OR garante que documentos atendendo a pelo menos um dos dois conjuntos de critérios sejam retornados. Essa consulta é útil para realizar buscas avançadas que utilizam operadores lógicos explícitos para refinar os resultados.


## **3.6.7. Simple Query String**

Versão mais simples e robusta da `query_string`, evitando alguns erros comuns de sintaxe.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "simple_query_string": {
      "query": "Carlos Costa -Avenida"
    }
  }
}
```
- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a funcionalidade simple_query_string, que oferece uma forma simplificada de realizar buscas com operadores lógicos. A consulta retorna documentos que:

Contenham os termos "Carlos" e "Costa".
Não contenham o termo "Avenida" (indicado pelo operador -).
Diferentemente de query_string, o simple_query_string é mais seguro e tolerante a erros de sintaxe, sendo ideal para aplicações onde os usuários finais podem digitar as consultas. É útil para buscas textuais refinadas com exclusão de termos específicos.

## **3.6.8 Term e Terms Query**

Busca por documentos que contêm um valor exato em um campo (não analisado).

```json
GET /cadastro_clientes/_search
{
  "query": {
    "term": {
      "sexo": "masculino"
    }
  }
}
```

- Descrição
Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query term, que busca documentos onde o campo sexo contenha exatamente o valor "masculino". Diferentemente de consultas como match, o term não realiza análise textual, o que significa que o valor deve ser armazenado no índice exatamente como especificado. Essa consulta é ideal para buscas precisas em campos não analisados, como palavras-chave, IDs ou valores categóricos.

Para múltiplos termos:

```json
GET /cadastro_clientes/_search
{
  "query": {
    "terms": {
      "codigo": [4, 7, 8]
    }
  }
}
```

## **3.6.9. Exists Query**

Encontra documentos onde um campo especificado existe.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "exists": {
      "field": "endereço"
    }
  }
}
```
-Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query terms, que busca documentos onde o campo codigo contenha qualquer um dos valores especificados na lista [4, 7, 8]. Essa consulta é útil para filtrar documentos com base em múltiplos valores exatos de um campo, sem a necessidade de realizar consultas separadas. O terms é ideal para campos categóricos ou numéricos que não passam por análise textual.

## **3.6.10. Fuzzy Query**

Usada para encontrar termos que são parecidos com o termo de pesquisa, baseando-se na distância de Levenshtein.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "fuzzy": {
      "nome_completo": {
        "value": "Tiexeira"
      }
    }
  }
}
```

- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query fuzzy, que busca documentos no campo nome_completo contendo termos semelhantes ao valor "Tiexeira". Essa consulta permite lidar com erros de digitação ou pequenas variações nos textos, como retornar resultados para "Teixeira" ao buscar por "Tiexeira". A fuzzy é útil para melhorar a experiência de busca em sistemas que precisam lidar com entradas imprecisas ou aproximadas, especialmente em campos analisados textualmente.


## **3.6.11. Range Query**

Permite encontrar documentos cujos valores estão dentro de um intervalo especificado.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "range": {
      "codigo": {
        "gte": 5,
        "lte": 10
      }
    }
  }
}
```

- Descrição 

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query range, que busca documentos onde o campo codigo contenha valores dentro do intervalo de 5 a 10, inclusive.

gte: Define o limite inferior, especificando que o valor deve ser maior ou igual a 5.
lte: Define o limite superior, especificando que o valor deve ser menor ou igual a 10.
Essa consulta é ideal para filtrar documentos com base em intervalos numéricos, datas ou outros tipos de valores ordenáveis. É frequentemente usada em análises temporais, limites de IDs ou valores categóricos contínuos

Cada um desses tipos de consultas oferece uma maneira única e poderosa de interagir com seus dados no Elasticsearch, permitindo desde buscas simples até análises complexas e detalhadas.

## **3.7 Utilizando Filters na Query DSL no Elasticsearch**

Os filtros (`filters`) no Elasticsearch são utilizados para refinar os resultados da busca com base em critérios específicos, sem levar em conta a relevância ou pontuação do documento (`scoring`). Eles são uma ferramenta poderosa para melhorar a performance das buscas, pois os resultados dos filtros são cacheáveis, o que acelera consultas subsequentes com os mesmos critérios.

- Vantagem em Relação à Performance

A principal vantagem dos filtros em relação às queries tradicionais é o desempenho. Quando um filtro é aplicado, o Elasticsearch pode utilizar caches de bitsets, que são maneiras eficientes de armazenar resultados de consultas em memória. Isso significa que, se o mesmo filtro for usado novamente, o Elasticsearch pode recuperar rapidamente o resultado do cache, em vez de recalculá-lo. Além disso, os filtros não calculam pontuações, reduzindo a carga computacional.

## **3.7.1. Term Filter****

- Exemplos de Uso de Filters

Utilizado para encontrar documentos que contêm exatamente o termo especificado em um campo.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "bool": {
      "filter": {
        "term": {
          "sexo": "masculino"
        }
      }
    }
  }
}
```

- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query bool com a cláusula filter. Ele busca documentos onde o campo sexo contenha exatamente o valor "masculino".

A cláusula filter aplica o critério sem influenciar a pontuação dos documentos, ou seja, ela é usada apenas para inclusão ou exclusão lógica, sem afetar a relevância do resultado.
Essa consulta é eficiente para filtragens exatas, como categorias ou rótulos, sendo ideal quando não há necessidade de ordenação por relevância.

## **3.7.2 Range Filter****

Permite encontrar documentos cujos valores estão dentro de um determinado intervalo.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "bool": {
      "filter": {
        "range": {
          "codigo": {
            "gte": 5,
            "lte": 10
          }
        }
      }
    }
  }
}
```

- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query bool com a cláusula filter, aplicando um filtro baseado em um intervalo (range). A consulta retorna documentos onde o campo codigo possui valores entre 5 e 10, inclusive:

- gte (greater than or equal): Define que o valor deve ser maior ou igual a 5.
- lte (less than or equal): Define que o valor deve ser menor ou igual a 10.
- A cláusula filter não influencia a pontuação dos documentos, sendo usada apenas para inclusão lógica dos resultados que atendem ao critério. Essa abordagem é eficiente para filtros exatos baseados em intervalos, como numéricos ou datas.


## **3.7.3 Exists Filter**

Busca por documentos em que um determinado campo está presente.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "bool": {
      "filter": {
        "exists": {
          "field": "endereço"
        }
      }
    }
  }
}
```

- Descrição 

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query bool com a cláusula filter, verificando a existência do campo endereço em cada documento.

A cláusula exists é usada para retornar apenas os documentos que possuem o campo endereço presente, independentemente do seu valor.
A consulta dentro de filter não influencia a pontuação dos resultados, funcionando apenas como um critério lógico.
Essa abordagem é útil para identificar documentos que possuem campos específicos preenchidos, ajudando a filtrar dados incompletos ou inválidos.

## **3.7.4. Bool Filter**

Combina vários filtros usando lógica booleana.

```json
GET /cadastro_clientes/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "sexo": "feminino"
          }
        },
        {
          "range": {
            "codigo": {
              "gte": 5
            }
          }
        }
      ]
    }
  }
}
```

- Descrição

Este JSON realiza uma consulta no índice cadastro_clientes utilizando a query bool com múltiplos filtros dentro da cláusula filter. A consulta retorna documentos que atendem simultaneamente às seguintes condições:

term: O campo sexo deve conter exatamente o valor "feminino".
range: O campo codigo deve ser maior ou igual a 5 (gte: 5).
A cláusula filter não influencia a pontuação dos documentos, sendo usada exclusivamente para filtrar os resultados com base nos critérios especificados. Essa abordagem é ideal para combinar condições lógicas simples, garantindo eficiência e precisão na filtragem de dados.

Usar filtros é essencial quando você está interessado apenas em determinar se um documento corresponde ou não aos critérios, sem se importar com a relevância ou ordenação por relevância. Ao aproveitar o cacheamento e evitar cálculos desnecessários de relevância, os filtros oferecem uma maneira rápida e eficiente de realizar buscas no Elasticsearch, especialmente em grandes volumes de dados.

## **3.8 - Uso de Agregações no Elasticsearch**

As agregações no Elasticsearch permitem que você sumarize, calcule e analise seus dados de maneiras complexas, possibilitando a extração de insights e padrões valiosos. As agregações podem ser categorizadas em diversos tipos, como métricas, bucket, e pipeline, cada uma com sua própria funcionalidade e caso de uso.

## **3.8.1 Capacidades e Possibilidades**

- **Metric Aggregations**: Calculam valores de métricas como média, soma, min, max, entre outros, a partir dos dados.
- **Bucket Aggregations**: Agrupam documentos em "buckets" com base em um campo ou critério, semelhante a uma cláusula "GROUP BY" em SQL.
- **Pipeline Aggregations**: Permitem combinar outras agregações para realizar cálculos e análises mais complexas e a consolidação dos cálculos do Bucket Aggregations.

As agregações podem ser usadas para:

- Calcular médias, somas ou estatísticas em campos específicos.
- Contar o número de ocorrências de termos ou categorias.
- Encontrar o valor máximo ou mínimo em um conjunto de dados.
- Criar histogramas ou distribuições de dados.
- E muito mais, dependendo da criatividade e necessidade do uso.

## **3.8.2 Exemplo de Agregação: Terms Aggregation**

Suponha que queremos contar o número de clientes para cada valor único de `sexo` no índice `cadastro_clientes`. Usaremos uma `terms aggregation` para isso.

```json
GET /cadastro_clientes/_search
{
  "size": 0, 
  "aggs": {
    "count_by_sexo": {
      "terms": {
        "field": "sexo"
      }
    }
  }
}
```

Este JSON realiza uma consulta no índice cadastro_clientes para contar e agrupar documentos com base no campo sexo.

Explicação:

- `"size": 0`: Não retorna os documentos em si, apenas o resultado da agregação.
- `"aggs"`: Define as agregações a serem realizadas.
- `"count_by_sexo"`: Nome da agregação.
- `"terms"`: Tipo da agregação, que nesse caso é uma agregação de termos.
- `"field": "sexo"`: Define o campo pelo qual os documentos serão agrupados.

O resultado dessa agregação mostrará quantos clientes existem para cada valor único do campo `sexo`. É uma maneira poderosa de resumir e entender melhor a distribuição dos seus dados.

## **3.8.3 - Laboratório**

Vamos agora montar um exemplo que abrange todas as funcionalidades de uma agregação

#### (a) Criando o Índice "saldo"

Primeiro, vamos definir o índice "saldo" com a estrutura de mapping especificada:

```json
PUT /saldo
{
  "mappings": {
    "properties": {
      "num_conta": { "type": "keyword" },
      "nome": { "type": "text" },
      "sexo": { "type": "keyword" },
      "cidade": { "type": "keyword" },
      "estado": { "type": "keyword" },
      "saldo": { "type": "double" }
    }
  }
}
```

- Descrição

Este JSON cria um índice chamado saldo no Elasticsearch com um mapeamento (mappings) que define a estrutura dos dados que serão armazenados. Cada campo possui um tipo específico para garantir a correta indexação e funcionalidade de busca:

num_conta: Tipo keyword, utilizado para valores exatos (como IDs ou números de conta) que não passam por análise textual.
nome: Tipo text, usado para realizar buscas analisadas, como correspondência parcial ou baseada em tokens.
sexo: Tipo keyword, ideal para valores categóricos fixos, como "masculino" ou "feminino".
cidade e estado: Tipo keyword, usado para valores exatos que não necessitam de análise, como nomes fixos de cidades ou estados.
saldo: Tipo double, utilizado para armazenar valores numéricos de ponto flutuante, como saldos bancários.
Este mapeamento define como o Elasticsearch deve armazenar e processar os dados para consultas e análises eficientes.

#### (b). Inserindo Documentos com a API Bulk

Agora, vamos inserir 10 documentos aleatórios no índice "saldo". Os dados são fictícios e servem apenas para ilustrar o exemplo.

```json
POST /_bulk
{ "index" : { "_index" : "saldo", "_id" : "1" } }
{ "num_conta": "1001", "nome": "Ana Beatriz", "sexo": "feminino", "cidade": "Recife", "estado": "PE", "saldo": 1000.00 }
{ "index" : { "_index" : "saldo", "_id" : "2" } }
{ "num_conta": "1002", "nome": "Carlos Eduardo", "sexo": "masculino", "cidade": "Rio de Janeiro", "estado": "RJ", "saldo": 3000.00 }
{ "index" : { "_index" : "saldo", "_id" : "3" } }
{ "num_conta": "1003", "nome": "Juliana Martins", "sexo": "feminino", "cidade": "Belo Horizonte", "estado": "MG", "saldo": 1500.00 }
{ "index" : { "_index" : "saldo", "_id" : "4" } }
{ "num_conta": "1004", "nome": "Roberto Silva", "sexo": "masculino", "cidade": "Porto Alegre", "estado": "RS", "saldo": 1800.00 }
{ "index" : { "_index" : "saldo", "_id" : "5" } }
{ "num_conta": "1005", "nome": "Fernanda Oliveira", "sexo": "feminino", "cidade": "Goiânia", "estado": "GO", "saldo": 2200.00 }
{ "index" : { "_index" : "saldo", "_id" : "6" } }
{ "num_conta": "1006", "nome": "Lucas Peixoto", "sexo": "masculino", "cidade": "Manaus", "estado": "AM", "saldo": 1900.00 }
{ "index" : { "_index" : "saldo", "_id" : "7" } }
{ "num_conta": "1007", "nome": "Patrícia Rocha", "sexo": "feminino", "cidade": "Recife", "estado": "PE", "saldo": 2100.00 }
{ "index" : { "_index" : "saldo", "_id" : "8" } }
{ "num_conta": "1008", "nome": "Eduardo Lima", "sexo": "masculino", "cidade": "Manaus", "estado": "AM", "saldo": 2300.00 }
{ "index" : { "_index" : "saldo", "_id" : "9" } }
{ "num_conta": "1009", "nome": "Sandra Gomes", "sexo": "feminino", "cidade": "Goiânia", "estado": "GO", "saldo": 2000.00 }
{ "index" : { "_index" : "saldo", "_id" : "10" } }
{ "num_conta": "1010", "nome": "André Fonseca", "sexo": "masculino", "cidade": "Goiânia", "estado": "GO", "saldo": 9000.00 }

```

Esses exemplos ilustram como você pode realizar agregações encadeadas e dependentes para extrair insights complexos de seus dados no Elasticsearch.

## **3.9 Cálculo da média do saldo para um conjunto de documentos**

## 3.9.1  Sem agregação: Aggretations

``` bash
GET /saldo/_search
{
  "size": 0,
  "aggs": {
    "media_saldo" :{
      "avg": {
        "field": "saldo"
      }
    }
  }
}
``` 

## 3.9.2 Com agregação: Aggregations

``` bash

GET /saldo/_search?filter_path=aggregations
{
  "size": 0,
  "aggs": {
    "media_saldo" :{
      "avg": {
        "field": "saldo"
      }
    }
  }
}

```
Resultado esperado: 

![image](https://github.com/user-attachments/assets/e1bafffa-9ecf-48b7-a96a-7bd312485f6f)

## Bucket Aggregations (Agrupando por Estado):

Agora, vamos agrupar os dados por estado e calcular a média do saldo para cada estado.

``` bash
GET /saldo/_search
{
  "size": 0,
  "aggs": {
    "saldo_por_estado": {
      "terms": {
        "field": "estado"
      },
      "aggs": {
        "media_saldo": {
          "avg": {
            "field": "saldo"
          }
        }
      }
    }
  }
}
``` 

Este JSON representa uma consulta no Elasticsearch com agregações aninhadas para calcular o saldo médio por estado. Vamos detalhar o funcionamento:

## 3.10 O que é agregação aninhada?

Uma agregação aninhada ocorre quando uma agregação é definida dentro de outra. Isso permite empilhar as análises e dividir os resultados em níveis. No exemplo fornecido:

O primeiro nível usa a agregação terms para agrupar documentos por estado.
O segundo nível aplica uma agregação avg dentro de cada grupo criado pelo primeiro nível para calcular a média do saldo.

## 3.10 Explicação do JSON

- Consulta

Define que a consulta não deve retornar os documentos do índice, apenas os resultados das agregações. Isso é comum em análises agregadas.

| Componente  | Explicação                                                   |
|-------------|-------------------------------------------------------------|
| `"size": 0` | Não retorna os documentos; apenas o resultado das agregações.|


- Primeira agregação ( terms ) 
Agrupa os documentos pelo campo estado. Cada valor único no campo será um bucket (ou grupo).

| Componente               | Explicação                                                         |
|---------------------------|-------------------------------------------------------------------|
| `"saldo_por_estado": {}` | Define a agregação principal por `terms`.                          |
| `"terms": {}`            | Especifica que será feito agrupamento com base nos valores únicos. |
| `"field": "estado"`      | Campo usado para agrupar os documentos (neste caso, `estado`).     |


- Agregação aninhada (avg)

Dentro de cada bucket criado pelo terms, calcula a média dos valores no campo saldo.

| Componente               | Explicação                                                         |
|---------------------------|-------------------------------------------------------------------|
| `"aggs": {}`             | Declara uma agregação filha para o bucket criado acima.            |
| `"media_saldo": {}`      | Nome da agregação filha que calculará a média.                    |
| `"avg": {}`              | Tipo de agregação: média.                                          |
| `"field": "saldo"`       | Campo numérico usado para calcular a média dentro de cada bucket. |


## 3.11 Métricas Aggregations ( Média do Saldo ) - Referência 

**Pipeline Aggregations (Diferença de Saldo entre os Sexos):**

Vamos criar uma agregação que primeiro agrupa por sexo, calcula a média do saldo e depois utiliza uma pipeline aggregation para calcular a média total das médias do bucket sexo.

```json
GET /saldo/_search
{
  "size": 0,
  "aggs": {
    "saldo_por_sexo": {
      "terms": {
        "field": "sexo"
      },
      "aggs": {
        "media_saldo": {
          "avg": {
            "field": "saldo"
          }
        }
      }
    },
    "media_saldo_buckets": {
          "avg_bucket": {
            "buckets_path": "saldo_por_sexo>media_saldo"
          }
      }
  }
}
```

## O que é um bucket: 

- Definição de Buckets

Um bucket é um contêiner lógico em uma agregação que agrupa documentos com base em:

Um valor compartilhado (por exemplo, o mesmo campo ou intervalo de valores). Um critério específico definido pela consulta de agregação.

Os buckets são criados por agregações de tipo bucket, como:

- terms
- range
- date_histogram
- filters

Como estão lindando com agregações vamos dar uma olhada na Estrutura Geral da Sintaxe das Agregações: 

| Componente             | Descrição                                                                                      |
|-------------------------|-----------------------------------------------------------------------------------------------|
| `"size": 0`            | Define o número de documentos retornados. Normalmente usado como `0` para focar apenas nas agregações. |
| `"aggs"`               | Define o bloco de agregações. Todas as agregações devem ser declaradas dentro deste bloco.     |
| `"nome_da_agregacao"`  | Identificador único para a agregação. É como o Elasticsearch se refere ao resultado dessa agregação. |
| `"tipo_de_agregacao"`  | Define o tipo de agregação (ex.: `terms`, `avg`, `sum`, etc.).                                  |
| `"field"`              | O campo no índice sobre o qual a agregação será aplicada.                                      |
| `"opcoes_adicionais"`  | Parâmetros opcionais específicos para o tipo de agregação, como `size`, `ranges`, etc.         |
| `"aggs"` (aninhadas)   | Permite adicionar agregações dentro de outras agregações, criando hierarquias.                 |

A patir da sua estrutura temos os Tipos Comuns de Agregações: 

| Tipo de Agregação    | Descrição                                    | Exemplo de Uso                 |
|-----------------------|----------------------------------------------|---------------------------------|
| `terms`              | Agrupa documentos por valores únicos.        | Ex: Agrupar por estado.            |
| `avg`                | Calcula a média dos valores de um campo.     | Ex: Média de salários.             |
| `sum`                | Soma os valores de um campo.                 | Ex: Soma de vendas.                |
| `max`                | Retorna o valor máximo de um campo.          | Ex: Maior preço de um produto.     |
| `min`                | Retorna o valor mínimo de um campo.          | Ex:Menor idade.                   |
| `range`              | Agrupa documentos em intervalos de valores.  | Ex: Faixas de preços.              |
| `date_histogram`     | Agrupa documentos em intervalos de datas.    | Ex: Agrupar por mês.               |
| `filters`            | Agrupa documentos com base em filtros.       | Ex: Dividir entre categorias.      |
| `histogram`          | Agrupa valores numéricos em intervalos fixos.| Ex: Agrupar por intervalos de idade. |
| `cardinality`        | Conta valores únicos de um campo.            | Ex: Número de usuários únicos.     |
| `percentiles`        | Calcula percentis para valores de um campo.  | Ex: Percentis de tempos de resposta. |
| `stats`              | Calcula estatísticas (soma, média, min, max).| Ex:Estatísticas de vendas.        |
| `value_count`        | Conta os documentos com valores em um campo. | Ex: Número de registros de vendas. |

## **3.12 Explorando o filter_path**

Um recurso muito poderoso é sem dúvida o filter_path. Ao usar o parâmetro filter_path, você pode especificar os caminhos (ou campos) da resposta que deseja incluir no retorno. Isso reduz a quantidade de dados processados e enviados pela API, tornando as consultas mais eficientes.

Vamos fazer uma consulta da média de saldo por estado: 

``` bash
GET /saldo/_search?filter_path=aggregations.saldo_por_estado.buckets.key,
aggregations.saldo_por_estado.buckets.media_saldo
{
  "size": 0,
  "aggs": {
    "saldo_por_estado": {
      "terms": {
        "field": "estado"
      }
    }
  }
}

```
Exemplo utilizando buckets.doc_count

``` bash
GET /saldo/_search?filter_path=aggregations.saldo_por_estado.buckets.key,
aggregations.saldo_por_estado.buckets.doc_count
{
  "size": 0,
  "aggs": {
    "saldo_por_estado": {
      "terms": {
        "field": "estado"
      }
    }
  }
}

```
## **3.13 Tipos de agregações**

| Tipo de Agregação       | Descrição                                                                 | Principais Campos/Opções            | Exemplo de Uso                       |
|--------------------------|---------------------------------------------------------------------------|--------------------------------------|---------------------------------------|
| `terms`                 | Agrupa documentos por valores únicos de um campo.                        | `field`, `size`, `order`             | Agrupar por estado ou categoria.     |
| `range`                 | Agrupa documentos em intervalos definidos.                               | `field`, `ranges`                    | Faixas de preços, idades.            |
| `date_histogram`        | Agrupa documentos em intervalos de tempo.                                | `field`, `calendar_interval`, `format`| Agrupar por meses, anos.             |
| `histogram`             | Agrupa valores numéricos em intervalos fixos.                            | `field`, `interval`, `min_doc_count` | Intervalos de dados como idades.     |
| `filters`               | Cria buckets com base em condições de filtro.                            | `filters`                            | Separar categorias por condição.     |
| `avg`                   | Calcula a média dos valores de um campo numérico.                        | `field`                              | Média de vendas ou salários.         |
| `sum`                   | Soma os valores de um campo numérico.                                    | `field`                              | Soma de transações ou valores.       |
| `min`                   | Retorna o menor valor de um campo numérico.                              | `field`                              | Menor preço ou idade.                |
| `max`                   | Retorna o maior valor de um campo numérico.                              | `field`                              | Maior valor de vendas.               |
| `value_count`           | Conta os documentos que possuem valores em um campo específico.          | `field`                              | Número de vendas registradas.        |
| `cardinality`           | Calcula o número de valores únicos em um campo.                          | `field`, `precision_threshold`       | Usuários únicos em um sistema.       |
| `percentiles`           | Calcula os percentis para valores de um campo numérico.                  | `field`, `percents`, `hdr`           | Percentis de tempos de resposta.     |
| `stats`                 | Retorna estatísticas como média, soma, min, max e contagem de documentos.| `field`                              | Estatísticas de vendas.              |
| `extended_stats`        | Retorna estatísticas adicionais, incluindo variância e desvio padrão.    | `field`                              | Análise de variação de dados.        |
| `bucket_script`         | Permite cálculos personalizados com buckets.                             | `script`, `buckets_path`             | Cálculos derivados de agregações.    |
| `top_hits`              | Retorna os documentos mais relevantes dentro de um bucket.               | `size`, `sort`, `_source`            | Exibir produtos mais vendidos.       |
| `geo_distance`          | Cria buckets com base na distância de um ponto geográfico.               | `field`, `origin`, `ranges`          | Faixas de distância de uma localização. |
| `nested`                | Realiza agregações dentro de campos aninhados (nested).                  | `path`                               | Agrupar dados em objetos aninhados.  |
| `reverse_nested`        | Permite sair de uma agregação nested para o nível pai.                   | `path`                               | Reverter para o escopo pai.          |
| `children`              | Agrupa documentos com base em relações pai-filho.                        | `type`                               | Contar documentos filhos por tipo.   |

## **3.14 Explicação dos Campos/Opções**

- field: Especifica o campo sobre o qual a agregação será aplicada.
- size: Define o número máximo de buckets retornados.
- interval: Tamanho dos intervalos em agregações como histogram.
- filters: Define as condições para a agregação filters.
- ranges: Define os intervalos para agregações como range ou geo_distance.
- buckets_path: Usado para referenciar buckets em cálculos personalizados (bucket_script).
- precision_threshold: Define a precisão para cálculos de valores únicos em cardinality.


#  Tarefa do Tornis !

Com base em na consulta da média de saldo por estado. Encontre a soma dos buckets do Estados. 

Quer saber mais sobre agregação ! Acesse o link: 
<a href="https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations.html" target="_blank">Documentação do Elasticsearch - Agregações</a>

Uma referência de busca do elasticsearch equivale ao conteúdo de consultado do Apache Lucene. - Query Parser Syntax
[Lucene Query Parser Syntax](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html)
