**Versão do laboratório: Elastic Stack 9.5.3.**

Nesta aula, vamos inserir documentos, praticar CRUD, construir consultas e calcular agregações. Continue com o ambiente configurado na seção 2.

Momento Linux !

![image](https://github.com/user-attachments/assets/8855c984-11e3-4494-8b79-bc59e6420bcd)

Uma boa prática que estaremos desenvolvendo, sempre que iniciarmos um laboratório, será verificar como está nosso ambiente. Não esqueça ! Devemos executar nossas atividades com o usuário Linux `elastic`. 

Verificando se a instância 1 está no ar: 

```bash
ss -lntp
```
Caso você não tenha derrubado as instância ao finalizar um laboratório, você poderá verificar o seguinte resultado. 

![image](https://github.com/user-attachments/assets/8324e23e-9db9-4247-82ae-c40d40724709)

Importante: Os valores dos pid's que são apresentados foram utilizados apenas como referência.

Vamos imaginar o seguinte cenário. 

Ao executar o comando abaixo identificamos que as instância não estão no ar. Como você irá perceber não conseguimos identificar os respectivos pid's das respectivas instâncias: 

```bash
ss -lntp
```
![image](https://github.com/user-attachments/assets/e5341d7f-87ed-47df-a480-59231e562bd9)

Nesse contexto termos que levantar as instâncias, podendo ser uma a uma ou podemos levantar as três instâncias de uma vez. 

Inicie somente as instâncias que estiverem paradas. Use as seções 3.1.1 a 3.1.3 **ou** a alternativa 3.1.4; não execute as duas opções em sequência. 

## **3.1.1 Subindo a Instância 1:**

```bash
cd /opt/elastic/elastic-instancia1
./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: cd /opt/elastic/elastic-instancia1   | acesse o diretório da instancia1 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |

## **3.1.2 Subindo a Instância 2**

```bash
cd /opt/elastic/elastic-instancia2
./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: cd /opt/elastic/elastic-instancia2   | acesse o diretório da instancia2 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |

## **3.1.3 Subindo a Instância 3**

```bash
cd /opt/elastic/elastic-instancia3
./bin/elasticsearch -p pid -d
```

| Passo | Sintaxe do comando | Resultado esperado |
|----------|----------|----------|
| 01  | Diretório: cd /opt/elastic/elastic-instancia3   | acesse o diretório da instancia3 |
| 02 | `./bin/elasticsearch -p pid -d` | Inicialização do Elasticsearch liberando o terminal  |


No último laboratório nosso objetivo foi levantar as três instâncias + o kibana. Ainda temos mais uma verificação a ser realizada. Verificar se o kibana está no ar. 

Vamos verificar se existe algum processo relacionado com o kibana. Da mesma forma que fizemos a verificação por instância

```bash
pgrep -af '/opt/elastic/kibana'
```
![image](https://github.com/user-attachments/assets/9119c187-c1ce-497d-9f71-1037b9452d9e)

## **3.1.4 Subindo as 3 instâncias ao mesmo tempo**

```bash
(cd /opt/elastic/elastic-instancia1 && ./bin/elasticsearch -p pid -d)
(cd /opt/elastic/elastic-instancia2 && ./bin/elasticsearch -p pid -d)
(cd /opt/elastic/elastic-instancia3 && ./bin/elasticsearch -p pid -d)
```

```bash
ss -lntp
```
Resultado esperado: 

![image](https://github.com/user-attachments/assets/cf63c1ab-19cb-4e74-ae6c-434ef0e117b9)


As portas abertas não confirmam, sozinhas, a formação do cluster. Confira os três nós pela API; informe a senha do usuário `elastic` do Elasticsearch: 

```bash
curl --cacert /opt/elastic/elastic-instancia1/config/certs/http_ca.crt \
  -u elastic 'https://localhost:9200/_cat/nodes?v'
```

![image](https://github.com/user-attachments/assets/2962942d-6506-414b-a94b-7426307a40f3)

Podemos inclusive acrescentar o kibana para que fosse inicializado junto com as 3 ( três) instâncias, por uma questão didática vamos levantar o kibana separadamente.

## **3.2 Subindo o Kibana**

Como já foi demonstrado em outro laboratório, existem duas maneiras de se levantar o kibana: 

- Mantendo o terminal em atividade na visualização do processo. O kibana deve ser inicializado dentro do diretório  

Execute como usuário Linux `elastic`:

```bash
cd /opt/elastic/kibana
./bin/kibana
```

![image](https://github.com/user-attachments/assets/8742eb79-5f82-421a-b39f-a7a9b6bd4a62)

- Liberado o terminal 

Execute a alternativa abaixo apenas se o Kibana estiver parado:

```bash
cd /opt/elastic/kibana
mkdir -p logs
nohup ./bin/kibana > logs/console.log 2>&1 &
echo $! > kibana.pid
```

![image](https://github.com/user-attachments/assets/bad953bb-e2dc-4179-b84d-7801aad24658)

Uma dúvida recorrente em relação ao acesso ao kibana é como acessar a aplicação. No laboratório 2 (dois)  tratamos de forma detalhada a instalação e configuração do kibana, dessa forma, uma vez inicializado o kibana você poderá acessá-lo através do seu navegador da seguinte forma: 

- Abra o seu navegador e digite o endereço do servidor que você está acessando conforme exemplo abaixo: 

Acesse `https://NOME-OU-IP-DO-SERVIDOR:5601`, usando um nome ou IP presente no certificado configurado na seção 2. Se ainda não configurou o HTTPS do Kibana, use `http://NOME-OU-IP-DO-SERVIDOR:5601`.

![image](https://github.com/user-attachments/assets/a0feea7e-be76-444d-bab4-55664314cabb)


Resultado esperado:

Não esqueça que o endereço IP é o respectivo endereço do seu servidor de acesso, o endereço que foi utilizado é um endereço apenas para demonstração. 

![image](https://github.com/user-attachments/assets/41a65790-81f9-4757-b47f-a14ffa9a61ac)

Se tudo der certo ! Estaremos dentro do ambiente de trabalho do kibana. 

Resultado esperado

![image](https://github.com/user-attachments/assets/c7618cc8-3cdb-4e61-8cd2-aa77525fc479)

Para o desenvolvimento das nossas atividades estaremos utilizando a API do elastic

Abra **Dev Tools → Console** pelo menu ou pela busca do Kibana. A partir daqui, execute as requisições no Console, não no terminal Linux. 


![image](https://github.com/user-attachments/assets/59d2c978-7040-4ca9-893d-77e7b02a1e8f)

Teremos acesso a tela de Console do kibana

![image](https://github.com/user-attachments/assets/c8d3763e-c270-4ea9-b5bb-018a447ca313)

O Dev Tools é nossa ferramenta de interação com o elastic. O Dev Tools possui duas seções a saber. 

![image](https://github.com/user-attachments/assets/f23b5381-baef-4c3e-9a82-6d92647a46dc)


- Estaremos lidando com o API Cat da elastic. Este tópico foi detalhado no laboratório 02.

[Consulte a seção 2 para interpretar a saúde do cluster](https://github.com/inhogoes/elasticstacktotal/wiki/02-%E2%80%90-Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Elastic-Stack).

É muito importante que o conceitos relacionados ao ambiente de edição e de escrita das Query DSL, a estrutura de chamada da API e a função utilizada, estejam consistentes, a fim de aproveitar o máximo do aprendizado. Sempre que tiver dúvida pode recorrer a visão geral do Console do Kibana

![image](https://github.com/user-attachments/assets/0186cb4a-e0c8-41d3-b693-47e1682b6d14)

Ao executar o comando da chamada da função existe a opção de que você utilize a < verbosidade > para que seja inserido no resultado as colunas, facilitando assim o entendimento das informações mapeadas. 

Exemplo de chamada com cabeçalhos de coluna (`v`):

```http
GET _cat/health?v
```

![image](https://github.com/user-attachments/assets/9512c12a-4a7f-41b0-b2f4-0bc558dd26bb)


![image](https://github.com/user-attachments/assets/a7a6bc5d-1a45-4ae8-83f0-730ecb009023)

<details>
<summary>Relembrar as colunas de _cat/health</summary>

Os valores abaixo são ilustrativos: 

| **Coluna**               | **Descrição**                                                                                                                                       | **Resultado Mapeado**                       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| **epoch**                | Marca temporal (em segundos desde o início da era Unix, 1º de janeiro de 1970). Indica quando a verificação foi realizada.                           | `1732478476`                                |
| **timestamp**            | Data e hora legíveis para humanos. Representa o momento exato em que o estado do cluster foi registrado.                                             | `20:01:16`                                  |
| **cluster**              | Nome do cluster do Elasticsearch. Pode ser configurado no arquivo de configuração `elasticsearch.yml`.                                              | `cluster-sobrenome`                         |
| **status**               | Estado atual do cluster. Os possíveis valores são: `green` (primários e réplicas alocados), `yellow` (primários alocados, alguma réplica não alocada) e `red` (algum primário não alocado). | `green`                                     |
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

Os valores mudam conforme o estado do cluster no momento da consulta.

</details> 


Dica do Tornis!

O Kibana possui o recurso de auto completar, dessa forma, você pode digitar o comando completo ou pode utilizar esse recurso. Para isso você deve utilizar as teclas de atalho: 

 Ctrl  + SPACE 

![image](https://github.com/user-attachments/assets/3493bc23-fc28-4ba7-b47f-58c1fe594416)


## 3.3 Query DSL: Searches, Filters e Aggregations

A Query DSL (Domain-Specific Language) do Elasticsearch é uma poderosa linguagem de consulta baseada em JSON que permite aos usuários realizar pesquisas complexas, filtrar dados e executar agregações para extrair insights significativos de seus dados armazenados no Elasticsearch.

Os blocos das próximas três subseções mostram fragmentos de sintaxe. As requisições completas, com índice e dados do exercício, começam em 3.4.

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

No contexto de filtro, a consulta decide se o documento atende ao critério, sem calcular `_score`. O Elasticsearch pode reutilizar filtros elegíveis em cache; isso não garante ganho de desempenho em toda consulta. `term` e `range` tornam-se filtros quando usados, por exemplo, dentro de `bool.filter`.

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

## 3.4 Laboratório: Inserindo Documentos de Cadastro de Clientes no Elasticsearch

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

`PUT` é um método HTTP; o endpoint determina a operação. `PUT /indice` cria um índice, `PUT /indice/_mapping` adiciona definições permitidas ao mapping e `PUT /indice/_doc/id` indexa ou substitui um documento. Criar novamente um índice existente gera erro; não atualiza sua configuração.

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

Partiu laboratório! 

Para iniciarmos nossas atividades precisaremos do nosso ambiente no ar. Estaremos utilizado o kibana para execução de todas as atividades. Se tiver qualquer dúvida pode dar uma olhada no item referente a como inicializar o kibana

[Voltar para "Subindo o Kibana"](#32-subindo-o-kibana)

Primeiramente, defina um índice onde os documentos serão armazenados. Você pode fazer isso via Kibana Dev Tools ou um cliente REST. O nome do índice será `cadastro_clientes`. Use um índice exclusivo desta aula. Se já existir de uma tentativa anterior, confira seu mapping antes de continuar; não execute os exercícios de alteração e exclusão sobre dados reais.

```http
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
| **PUT /cadastro_clientes** | Criação de um índice chamado `cadastro_clientes`.                                            | Endpoint usado para criar o índice; retorna erro se ele já existir.                                                       |
| **settings**            | Configurações do índice que definem como ele será estruturado e replicado.                     |                                                                                                         |
| `"number_of_shards"`    | Número de shards (partições) que dividem os dados do índice.                                    | `1` - Apenas um shard será criado para este índice.                                                    |
| `"number_of_replicas"`  | Número de réplicas de cada shard, garantindo tolerância a falhas.                               | `1` - Uma réplica para cada shard.                                                                     |
| **mappings**            | Define o esquema de dados (estrutura e tipos dos campos) que o índice suportará.               |                                                                                                         |
| `"properties"`          | Conjunto de propriedades (campos) definidas para os documentos no índice.                      |                                                                                                         |
| `"nome_completo"`       | Campo que armazena o nome completo do cliente.                                                 | **Tipo:** `text` - Busca textual; o analyzer padrão tokeniza e converte para minúsculas, sem stemming.           |
| `"sexo"`                | Campo categórico que armazena o sexo do cliente.                                               | **Tipo:** `keyword` - Ideal para dados estruturados ou valores fixos (ex.: "Masculino", "Feminino").    |
| `"codigo"`              | Código do cliente; o tipo `integer` não impõe unicidade.                                                         | **Tipo:** `integer` - Número inteiro usado para identificações.                                        |
| `"endereço"`            | Campo que armazena o endereço do cliente.                                                      | **Tipo:** `text` - Suporta buscas parciais ou completas com análise textual.                           |

## **3.4.6 Uma abordagem sobre o Efeito do aumento do número de Réplicas**

| Aspecto | Efeito das réplicas |
|---|---|
| Disponibilidade | Uma réplica em sincronia pode assumir como primário em caso de falha. |
| Leitura | As buscas podem usar primários e réplicas; o ganho depende da carga e dos recursos. |
| Recursos | Cada cópia ocupa disco e consome CPU e memória. |
| Escrita | O primário coordena a operação e a encaminha às réplicas, que também a executam. Mais réplicas não aumentam a capacidade de indexação. |
| Alocação | Primário e réplicas do mesmo shard ficam em nós distintos. Com três nós elegíveis, até duas réplicas por shard podem ser alocadas; configurar mais deixa cópias sem alocação. |

Como os três nós desta aula estão na mesma VM, as réplicas não protegem contra a perda dessa máquina.

## **3.4.7 Passo 2: Inserindo Documentos**

A API Bulk recebe **NDJSON**: uma linha de ação/metadados e, para a ação `index`, uma linha com o documento. Não envolva o conjunto em um array e mantenha uma quebra de linha após a última linha. Os campos do cliente pertencem ao documento, não aos metadados. Não utilize `_type`.

Execute o bloco completo uma vez para inserir os dez clientes. `refresh=wait_for` aguarda que os documentos possam ser pesquisados. Confira `"errors": false` na resposta; se for `true`, examine o erro de cada item. [API Bulk](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk).

```http
POST /_bulk?refresh=wait_for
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

Cada par de linhas do Bulk possui uma função:

| Parte | Exemplo | Significado |
|---|---|---|
| Ação | `index` | Cria o documento ou substitui o conteúdo quando o mesmo `_id` já existe. |
| Índice | `"_index": "cadastro_clientes"` | Destino da operação. |
| Identificador | `"_id": "1"` | Identifica o documento dentro do índice. |
| Documento | `"nome_completo": "João da Silva"` | Campos e valores armazenados no `_source`. |

O campo `codigo` faz parte do documento e não substitui o `_id`. Nos exemplos, ambos usam números semelhantes apenas para facilitar o acompanhamento.

## **3.4.9 Passo 3: Verificando a Inserção**

Para verificar se os documentos foram inseridos corretamente, você pode executar uma consulta de pesquisa simples.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "match_all": {}
  }
}
```

Por padrão, `_search` retorna até dez hits. Como acabamos de inserir dez clientes, confira `hits.total.value: 10` e os dez itens em `hits.hits`. `match_all` seleciona todos os documentos, mas não remove o limite de resultados da resposta.

## **3.5 Operações CRUD no Elasticsearch Usando APIs**

As operações CRUD (Create, Read, Update, Delete) são fundamentais para a interação com os dados armazenados no Elasticsearch. Vou demonstrar como realizar cada uma dessas operações usando o índice `cadastro_clientes` como exemplo.

| **Operação** | **Descrição**                                                             | **API Principal** | **Exemplo**                              |
|--------------|---------------------------------------------------------------------------|-------------------|------------------------------------------|
| **Create**   | Adiciona novos documentos ao índice.                                      | `POST`, `PUT`     | `POST /indice/_doc`                      |
| **Read**     | Recupera documentos específicos ou realiza buscas avançadas.             | `GET`             | `GET /indice/_doc/1`                     |
| **Update**   | Altera campos de documentos existentes, parcial ou completamente.        | `POST`, `PUT`     | `POST /indice/_update/1`                 |
| **Delete**   | Remove documentos ou índices inteiros.                                   | `DELETE`          | `DELETE /indice/_doc/1`                  |

## **3.5.1 Create (Criação)**

Use `PUT /indice/_doc/id` para fornecer o ID, ou `POST /indice/_doc` para gerar um ID automaticamente. Com `_doc/id`, repetir a requisição substitui o documento; para aceitar apenas a criação, use `PUT /indice/_create/id`. Repetir o `POST` sem ID cria outro documento.

- **Inserindo um documento com um ID específico:**

```http
PUT /cadastro_clientes/_doc/11?refresh=wait_for
{
  "nome_completo": "Carlos Teixeira",
  "sexo": "masculino",
  "codigo": 11,
  "endereço": "Rua Oito, 808, Cidade, Estado"
}
```

- **Inserindo um documento sem especificar um ID (o Elasticsearch gera um ID automaticamente):**

```http
POST /cadastro_clientes/_doc?refresh=wait_for
{
  "nome_completo": "Lucia Andrade",
  "sexo": "feminino",
  "codigo": 12,
  "endereço": "Avenida Nove, 909, Cidade, Estado"
}
```

Guarde o `_id` retornado na inserção sem ID. Ele permite consultar ou alterar esse documento depois.

## **3.5.2 Read (Leitura)**

Para ler ou buscar documentos, você pode usar a API `GET`. Para buscar um documento pelo ID, basta especificar o índice e o ID do documento.

- **Buscando um documento por ID:**

```http
GET /cadastro_clientes/_doc/1
```

Para realizar buscas mais complexas, você pode usar a API `search` com a Query DSL.

- **Buscando documentos com uma query:**

```http
GET /cadastro_clientes/_search
{
  "query": {
    "term": {
      "sexo": "feminino"
    }
  }
}
```

- Descrição: 

A consulta usa `term` porque `sexo` é um campo `keyword`. Ela seleciona o valor exato `feminino`; os hits continuam sujeitos ao limite de resultados de `_search`.

## **3.5.3 Update (Atualização)**

Para atualizar um documento, use a API `POST` com o endpoint `_update` e o ID do documento. Você pode usar a seção `doc` para especificar as alterações.

- **Atualizando um documento:**

```http
POST /cadastro_clientes/_update/1?refresh=wait_for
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

```http
DELETE /cadastro_clientes/_doc/1?refresh=wait_for
```

- Descrição:

Este JSON realiza a exclusão do documento com o ID 1 no índice cadastro_clientes. Utiliza o método DELETE no endpoint específico do documento (/_doc/1), removendo permanentemente o registro correspondente do índice. Após a execução, o documento não estará mais disponível para consultas ou atualizações. Se o documento não existir, a resposta indica `result: not_found` (HTTP 404).

## 3.5.5 Operações Avançadas de Atualização e Deleção no Elasticsearch

Além das operações básicas de CRUD, o Elasticsearch oferece métodos poderosos para atualizar e deletar documentos em massa, baseados em critérios específicos, utilizando `update_by_query` e `delete_by_query`.

## **3.5.6 Update by Query (Atualização por Consulta)**

A operação `update_by_query` permite atualizar múltiplos documentos com base em uma consulta. Essa abordagem é útil quando você precisa atualizar todos os documentos que correspondem a determinados critérios.

- **Exemplo de atualização por consulta:**

  Digamos que você queira atualizar o campo `endereço` para "Endereço Atualizado" para todos os clientes do sexo feminino.

```http

POST /cadastro_clientes/_update_by_query?refresh=true
 {
   "script": {
     "source": "ctx._source['endereço'] = 'Endereço Atualizado'",
     "lang": "painless"
   },
   "query": {
     "term": {
       "sexo": "feminino"
     }
   }
 }
```

- Descrição:

Este JSON realiza uma atualização em massa nos documentos do índice cadastro_clientes cujo campo sexo contenha o valor "feminino". Utiliza o endpoint _update_by_query e aplica um script em Painless para alterar o campo endereço, definindo-o como "Endereço Atualizado". Todos os documentos que correspondem ao critério da consulta `term` serão modificados, sem a necessidade de especificar IDs individuais. Essa abordagem é útil para realizar alterações simultâneas em múltiplos documentos com base em critérios de filtragem

Antes de prosseguir, confira `updated`, `version_conflicts` e `failures` na resposta. Uma falha não desfaz as alterações já concluídas.

## **3.5.7 Delete by Query (Deleção por Consulta)**

A operação `delete_by_query` permite deletar documentos com base em uma consulta. É uma forma eficaz de remover múltiplos registros que atendem a certos critérios sem a necessidade de deletá-los individualmente.

- **Exemplo de deleção por consulta:**

  Suponha que você queira deletar todos os clientes com o código menor que 5.

```http
POST /cadastro_clientes/_delete_by_query?refresh=true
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

Confira `deleted`, `version_conflicts` e `failures`. Executando a sequência uma única vez, o documento 1 já foi excluído e esta operação remove os códigos 2, 3 e 4. Os exemplos seguintes usam os documentos restantes.

Essas operações avançadas oferecem uma maneira poderosa e flexível de atualizar ou remover grandes conjuntos de documentos no Elasticsearch, tornando o gerenciamento de dados mais eficiente em cenários complexos.

## **3.6 Usando a Query DSL no Elasticsearch**

A Query DSL do Elasticsearch permite realizar buscas complexas e precisas através de uma variedade de consultas. Vamos explorar algumas dessas possibilidades:

## **3.6.1 Boolean Query**

`bool` combina condições. O contexto determina quais cláusulas contribuem para a relevância:

| Cláusula | Precisa corresponder? | Contribui para `_score`? |
|---|---|---|
| `must` | Sim, todas as condições | Sim, em contexto de consulta |
| `filter` | Sim, todas as condições | Não |
| `must_not` | Nenhuma das condições pode corresponder | Não |
| `should` | Depende de `minimum_should_match` | Sim, em contexto de consulta |

Quando há `should` sem `must` nem `filter`, o padrão de `minimum_should_match` é `1`. Com `must` ou `filter`, o padrão é `0`: nesse caso, `should` pode favorecer resultados sem ser obrigatório. [Consulta bool](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-bool-query).

## **3.6.2 Sobre uma Query DSL**

Use esta tabela como referência rápida para ler e montar as requisições dos próximos exemplos. 

Os atributos da Query DSL no Elasticsearch variam dependendo do tipo de consulta que você está construindo. Aqui estão os principais elementos usados na construção de Queries: 

| **#** | **Elemento**   | **Descrição**                                                                 |
|-------|-----------------|-------------------------------------------------------------------------------|
| 1     | `query`        | Define a consulta principal a ser executada. Pode incluir vários tipos de busca. |
| 2     | `match`        | Realiza buscas baseadas na análise de texto.                                 |
| 3     | `term`         | Busca exata por valores (não analisados).                                    |
| 4     | `range`        | Busca documentos com valores dentro de um intervalo (números, datas, etc.).  |
| 5     | `bool`         | Combina múltiplas condições (`must`, `should`, `must_not`, `filter`).         |
| 6     | `must`         | Define condições obrigatórias dentro de uma consulta `bool`.                 |
| 7     | `should`       | Define alternativas; a obrigatoriedade depende de `minimum_should_match`.     |
| 8     | `must_not`     | Exclui documentos que atendem a certas condições.                            |
| 9     | `filter`       | Aplica condições sem afetar a pontuação dos resultados.                      |
| 10    | `match_all`    | Seleciona todos os documentos; `size` limita os hits retornados.                                        |
| 11    | `boost`        | Ajusta o peso de um campo ou condição na relevância do resultado.            |
| 12    | `aggs`         | Realiza agregações para cálculos e agrupamentos (contagens, médias, etc.).   |
| 13    | `size`         | Define o número de documentos retornados na consulta.                        |
| 14    | `from`         | Controla a posição inicial para paginação dos resultados.                    |
| 15    | `sort`         | Ordena os documentos com base em campos específicos.                         |
| 16    | `exists`       | Verifica se um campo específico existe em um documento.                      |
| 17    | `must_not` + `exists` | Seleciona documentos sem valor indexado para o campo.                           |
| 18    | `wildcard`     | Realiza buscas utilizando curingas (`*` ou `?`).                             |
| 19    | `fuzzy`        | Busca valores semelhantes, tolerando erros de digitação ou variações.        |


A tabela anterior resume as cláusulas booleanas; a próxima reúne condições que podem ser combinadas nelas.

- Além dos operadores lógicos, podem ser agregados ao operadores booleanos os valores condicionais conforme tabela abaixo: 

| **Operador Condicional** | **Descrição**                               | **Exemplo**                                  |
|---------------------------|---------------------------------------------|----------------------------------------------|
| `lt`                     | Verifica se o valor é **menor que**.        | `{ "range": { "idade": { "lt": 30 } } }`    |
| `lte`                    | Verifica se o valor é **menor ou igual a**. | `{ "range": { "idade": { "lte": 30 } } }`   |
| `gt`                     | Verifica se o valor é **maior que**.        | `{ "range": { "idade": { "gt": 18 } } }`    |
| `gte`                    | Verifica se o valor é **maior ou igual a**. | `{ "range": { "idade": { "gte": 18 } } }`   |
| `range`                  | Define um intervalo de valores.             | `{ "range": { "data": { "gte": "2024", "lte": "2025" } } }` |
| `exists`                 | Verifica se um campo **existe** no documento. | `{ "exists": { "field": "endereco" } }`     |
| `must_not` + `exists` | Verifica a ausência de valor indexado para um campo. | `{ "bool": { "must_not": { "exists": { "field": "telefone" } } } }` |
| `wildcard`               | Realiza buscas com **caracteres curingas**. | `{ "wildcard": { "nome_completo": "jo*o" } }`        |
| `fuzzy`                  | Busca valores semelhantes com tolerância a erros. | `{ "fuzzy": { "nome_completo": "jonh" } }`          |


##  **3.6.3 Boolean Query  x  Estrutura lógica**

- Como objetivo de em demonstrar as correções entre a estrutura de construção dos elementos booleanos e modelos lógicos segue tabela da relação entre boolean Query e estrutura lógica de controle: 

![image](https://github.com/user-attachments/assets/63736b83-53fd-4b08-b273-ef10e0c582f7)

```http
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

Este JSON realiza uma consulta no índice cadastro_clientes para buscar documentos que atendam a critérios combinados. Na condição obrigatória (must), o campo nome_completo deve conter o valor "Costa" e o campo `endereço` deve conter o termo analisado "Atualizado". Na condição desejável (should), documentos com o campo sexo igual a "feminino" terão relevância aumentada. Por outro lado, a condição de exclusão (must_not) remove da consulta documentos onde o campo codigo tenha valores menores que 5. Essa combinação permite filtrar resultados com precisão, ordenando-os por relevância.

## **3.6.4. Boosting Query**

Diminui a relevância dos resultados que correspondem a uma condição indesejada.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "boosting": {
      "positive": {
        "term": {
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
Este JSON realiza uma consulta no índice cadastro_clientes utilizando o mecanismo de boosting para ajustar a relevância dos resultados. Somente documentos que atendem à condição `positive`, com `sexo` igual a `masculino`, são candidatos ao resultado. Por outro lado, documentos que atendem à condição negativa (negative) — onde o campo codigo é menor ou igual a 7 (lte: 7) — terão sua relevância reduzida, conforme o fator definido pelo parâmetro "negative_boost" (neste caso, 0.2). Isso significa que documentos com codigo menor ou igual a 7 ainda podem aparecer nos resultados, mas serão penalizados em termos de relevância. Essa consulta é útil para balancear resultados positivos e negativos de acordo com a prioridade desejada.

## **3.6.5 Intervals Query**

Permite refinar consultas de texto com regras específicas sobre os intervalos em que os termos ocorrem.

```http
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

## **3.6.6 Match Query**

Busca por documentos que correspondam ao texto fornecido, com análise de texto.

```http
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

`match` analisa "Sandra Gomes" e, por padrão, combina os termos com `OR`: pode encontrar "Sandra" ou "Gomes". Para exigir ambos, use `"match": {"nome_completo": {"query": "Sandra Gomes", "operator": "and"}}`. Erros de digitação não são tolerados automaticamente; isso exige `fuzziness`.

## **3.6.7 Match Phrase Query**

Busca por documentos que contenham uma sequência específica de palavras.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "match_phrase": {
      "endereço": "Avenida Sexta"
    }
  }
}
```

## **3.6.8 Query String**

Permite consultas complexas, incluindo operadores lógicos e curingas, em uma sintaxe de string.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "query_string": {
      "query": "endereço:(Avenida AND Sexta) OR (nome_completo:Carlos AND endereço:Rua)"
    }
  }
}
```
- Descrição

A consulta exige "Avenida" e "Sexta" no campo `endereço`, ou "Carlos" em `nome_completo` e "Rua" em `endereço`. Os campos estão explícitos para evitar pesquisar campos numéricos com texto. Uma expressão inválida em `query_string` retorna erro.

## **3.6.9 Simple Query String**

Versão mais simples e robusta da `query_string`, evitando alguns erros comuns de sintaxe.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "simple_query_string": {
      "query": "(Carlos | Costa) -Avenida",
      "fields": ["nome_completo", "endereço"],
      "default_operator": "and"
    }
  }
}
```
- Descrição

Seleciona "Carlos" **ou** "Costa" nos campos indicados e exige a ausência de "Avenida". O operador `|` representa OR; `default_operator: "and"` combina o grupo positivo com a exclusão. Diferentemente de `query_string`, partes inválidas da sintaxe são ignoradas. [Simple query string](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-simple-query-string-query).

## **3.6.10 Term e Terms Query**

Busca por documentos que contêm um valor exato em um campo (não analisado).

```http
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

```http
GET /cadastro_clientes/_search
{
  "query": {
    "terms": {
      "codigo": [4, 7, 8]
    }
  }
}
```

## **3.6.11 Exists Query**

Encontra documentos onde um campo especificado existe.

```http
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

`exists` verifica a presença de um valor indexado para `endereço`. Um campo com `null` ou `[]`, por padrão, não corresponde; uma string vazia pode corresponder. Para procurar a ausência, envolva `exists` em `bool.must_not`.

## **3.6.12 Fuzzy Query**

Usada para encontrar termos que são parecidos com o termo de pesquisa, baseando-se na distância de Levenshtein.

```http
GET /cadastro_clientes/_search
{
  "query": {
    "fuzzy": {
      "nome_completo": {
        "value": "tiexeira",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

- Descrição

`fuzzy` compara termos por distância de edição e não analisa o texto de entrada. Usamos `tiexeira` em minúsculas porque o analyzer padrão indexou `teixeira` dessa forma. `AUTO` permite as duas alterações necessárias neste exemplo para encontrar Carlos Teixeira, inserido em 3.5.1.

## **3.6.13 Range Query**

Permite encontrar documentos cujos valores estão dentro de um intervalo especificado.

```http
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

Agora vamos aplicar as consultas em `bool.filter`. Os critérios selecionam documentos sem calcular relevância; consultas elegíveis podem ser reutilizadas em cache. Os exemplos mantêm a mesma base `cadastro_clientes`. [Contexto de consulta e filtro](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-filter-context).

## **3.7.1. Term Filter**

- Exemplos de Uso de Filters

Utilizado para encontrar documentos que contêm exatamente o termo especificado em um campo.

```http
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

## **3.7.2 Range Filter**

Permite encontrar documentos cujos valores estão dentro de um determinado intervalo.

```http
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

```http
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

`exists` exige um valor indexado para `endereço`, conforme a regra apresentada em 3.6.11.
A consulta dentro de filter não influencia a pontuação dos resultados, funcionando apenas como um critério lógico.
Essa abordagem é útil para identificar documentos que possuem campos específicos preenchidos, ajudando a filtrar dados incompletos ou inválidos.

## **3.7.4. Bool Filter**

Combina vários filtros usando lógica booleana.

```http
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

Neste último exemplo, as duas condições do array `filter` precisam ser satisfeitas.

## **3.8 - Uso de Agregações no Elasticsearch**

As agregações no Elasticsearch permitem que você sumarize, calcule e analise seus dados de maneiras complexas, possibilitando a extração de insights e padrões valiosos. As agregações podem ser categorizadas em diversos tipos, como métricas, bucket, e pipeline, cada uma com sua própria funcionalidade e caso de uso.

```mermaid
flowchart LR
    D["Documentos"] --> B["Buckets<br/>por estado"]
    B --> M["Métrica<br/>média de cada estado"]
    M --> P["Pipeline<br/>cálculo sobre as médias"]
```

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

```http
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

Vamos usar uma segunda base para praticar agregações de métricas, buckets e pipeline.

#### (a) Criando o Índice "saldo"

Crie o índice `saldo` para este laboratório. Se já existir, confira o mapping antes de continuar:

```http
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
nome: Tipo text, usado para realizar buscas analisadas, com base em tokens; isso não significa busca automática por qualquer parte de uma palavra.
sexo: Tipo keyword, ideal para valores categóricos fixos, como "masculino" ou "feminino".
cidade e estado: Tipo keyword, usado para valores exatos que não necessitam de análise, como nomes fixos de cidades ou estados.
saldo: Tipo double, utilizado para armazenar valores numéricos de ponto flutuante, como saldos bancários.
Este mapeamento define como o Elasticsearch deve armazenar e processar os dados para consultas e análises eficientes.

#### (b). Inserindo Documentos com a API Bulk

Agora, vamos inserir 10 documentos aleatórios no índice "saldo". Os dados são fictícios e servem apenas para ilustrar o exemplo.

```http
POST /_bulk?refresh=wait_for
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

Confira `"errors": false` no Bulk. A base possui dez documentos, seis estados e saldo total de **26.800**; esses valores ajudarão a conferir as agregações.

## **3.9 Cálculo da média do saldo para um conjunto de documentos**

## 3.9.1 Média com resposta completa

```http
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

## 3.9.2 Média com resposta filtrada

```http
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

As duas consultas calculam a mesma média: **2.680**. `filter_path` muda apenas os campos retornados na resposta.

## Bucket Aggregations (Agrupando por Estado):

Agora, vamos agrupar os dados por estado e calcular a média do saldo para cada estado.

```http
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

Aqui, "aninhada" significa uma **subagregação** definida dentro de outra; não é a agregação `nested`, usada com campos de tipo `nested`. Isso permite empilhar as análises e dividir os resultados em níveis. No exemplo fornecido:

O primeiro nível usa a agregação terms para agrupar documentos por estado.
O segundo nível aplica uma agregação avg dentro de cada grupo criado pelo primeiro nível para calcular a média do saldo.

## 3.10.1 Explicação do JSON

| Parte da requisição | Função |
|---|---|
| `size: 0` | Omite os hits; mantém as agregações e os metadados da busca. |
| `saldo_por_estado` | Nome do agrupamento. |
| `terms` sobre `estado` | Cria um bucket para cada estado retornado. |
| `aggs` dentro de `saldo_por_estado` | Define o cálculo executado em cada bucket. |
| `media_saldo` com `avg` sobre `saldo` | Calcula a média dos documentos daquele estado. |

Por exemplo, Pernambuco possui dois documentos, com saldos 1.000 e 2.100: o bucket `PE` terá `doc_count: 2` e `media_saldo.value: 1550`.

## 3.11 Métricas Aggregations ( Média do Saldo ) - Referência 

**Pipeline Aggregations (Média das médias por sexo):**

Vamos criar uma agregação que primeiro agrupa por sexo, calcula a média do saldo e depois utiliza uma pipeline aggregation para calcular a média total das médias do bucket sexo.

```http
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

O resultado de `avg_bucket` é a média **não ponderada** das médias dos buckets. Nesta base, há cinco documentos em cada grupo: feminino = **1.760**, masculino = **3.600**, média das médias = **2.680**. Se os grupos tiverem tamanhos diferentes, essa média pode diferir da média global. [Average bucket](https://www.elastic.co/docs/reference/aggregations/search-aggregations-pipeline-avg-bucket-aggregation).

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

A seção 3.13 reúne os tipos de agregação para consulta durante os exercícios.

## **3.12 Explorando o filter_path**

Um recurso muito poderoso é sem dúvida o filter_path. Ao usar o parâmetro filter_path, você pode especificar os caminhos (ou campos) da resposta que deseja incluir no retorno. Isso reduz os campos enviados na resposta, mas não filtra documentos nem evita o cálculo das agregações solicitadas.

Vamos fazer uma consulta da média de saldo por estado: 

```http
GET /saldo/_search?filter_path=aggregations.saldo_por_estado.buckets.key,aggregations.saldo_por_estado.buckets.media_saldo
{
  "size": 0,
  "aggs": {
    "saldo_por_estado": {
      "terms": {
        "field": "estado"
      },
      "aggs": {
        "media_saldo": { "avg": { "field": "saldo" } }
      }
    }
  }
}
```
Exemplo utilizando buckets.doc_count

```http
GET /saldo/_search?filter_path=aggregations.saldo_por_estado.buckets.key,aggregations.saldo_por_estado.buckets.doc_count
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

Em `terms`, os buckets retornados são limitados por `size`; contagens podem ser aproximadas em buscas distribuídas. Use campos `keyword` para os agrupamentos textuais desta aula. [Terms aggregation](https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-terms-aggregation).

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
| `value_count`           | Conta valores extraídos do campo, não necessariamente documentos.          | `field`                              | Quantidade de valores de saldo.        |
| `cardinality`           | Estima a quantidade de valores distintos em um campo.                          | `field`, `precision_threshold`       | Usuários únicos em um sistema.       |
| `percentiles`           | Calcula os percentis para valores de um campo numérico.                  | `field`, `percents`, `hdr`           | Percentis de tempos de resposta.     |
| `stats`                 | Retorna média, soma, min, max e contagem de valores.| `field`                              | Estatísticas de vendas.              |
| `extended_stats`        | Retorna estatísticas adicionais, incluindo variância e desvio padrão.    | `field`                              | Análise de variação de dados.        |
| `bucket_script`         | Permite cálculos personalizados com buckets.                             | `script`, `buckets_path`             | Cálculos derivados de agregações.    |
| `top_hits`              | Retorna os documentos mais relevantes dentro de um bucket.               | `size`, `sort`, `_source`            | Exibir documentos mais relevantes de cada grupo.       |
| `geo_distance`          | Cria buckets com base na distância de um ponto geográfico.               | `field`, `origin`, `ranges`          | Faixas de distância de uma localização. |
| `nested`                | Realiza agregações dentro de campos aninhados (nested).                  | `path`                               | Agrupar dados em objetos aninhados.  |
| `reverse_nested`        | Permite sair de uma agregação nested para o nível pai.                   | `path`                               | Reverter para o escopo pai.          |
| `children`              | Agrupa documentos com base em relações pai-filho.                        | `type`                               | Contar documentos filhos por tipo.   |

## **3.14 Explicação dos Campos/Opções**

- field: Especifica o campo sobre o qual a agregação será aplicada.
- `size`: no nível da busca, limita hits; dentro de `terms`, limita buckets (padrão: 10). Para este laboratório, os seis estados cabem nesse limite.
- interval: Tamanho dos intervalos em agregações como histogram.
- filters: Define as condições para a agregação filters.
- ranges: Define os intervalos para agregações como range ou geo_distance.
- `buckets_path`: aponta para métricas ou contagens usadas por agregações pipeline.
- `precision_threshold`: ajusta a relação entre memória e precisão da estimativa de `cardinality`; não garante contagem exata.


#  Tarefa do Tornis !

Com base na consulta da média de saldo por estado, adicione uma agregação pipeline `sum_bucket` que some as **médias** dos estados. Use `buckets_path: "saldo_por_estado>media_saldo"`. Explique por que esse resultado não representa o saldo total dos dez documentos. 

Quer saber mais sobre agregação ! Acesse o link: 
<a href="https://www.elastic.co/docs/explore-analyze/query-filter/aggregations" target="_blank">Documentação do Elasticsearch - Agregações</a>

A sintaxe textual de `query_string` é diferente da estrutura JSON da Query DSL. Consulte a referência do Elasticsearch para os operadores aceitos:

[Query string](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-query-string-query).
