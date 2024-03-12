### 3.1 - Query DSL: Searches, Filters e Aggregations

A Query DSL (Domain-Specific Language) do Elasticsearch é uma poderosa linguagem de consulta baseada em JSON que permite aos usuários realizar pesquisas complexas, filtrar dados e executar agregações para extrair insights significativos de seus dados armazenados no Elasticsearch.

#### Searches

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

#### Filters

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

#### Aggregations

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

### 3.2 - Laboratório: Inserindo Documentos de Cadastro de Clientes no Elasticsearch

Neste laboratório, você aprenderá a inserir documentos em um índice do Elasticsearch representando um cadastro de clientes. Cada documento conterá informações como `nome_completo`, `sexo`, `codigo` e `endereço`.

#### Pré-requisitos:
- Ter o Elasticsearch instalado e em execução na sua máquina.
- Acesso ao terminal ou a um cliente REST como Postman ou Kibana Dev Tools para enviar requisições ao Elasticsearch.

#### Passo 1: Definindo o Índice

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

#### Passo 2: Inserindo Documentos

Após definir o índice, insira os documentos representando cada cliente. Abaixo está o exemplo de como inserir um documento. Repita o processo para inserir um total de 10 documentos.

```json
POST /_bulk
{ "index" : { "_index" : "cadastro_clientes", "_id" : "1" } }
{ "nome_completo" : "João da Silva", "sexo" : "masculino", "codigo" : 1, "endereço" : "Rua Exemplo, 123, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "2" } }
{ "nome_completo" : "Maria Oliveira", "sexo" : "feminino", "codigo" : 2, "endereço" : "Avenida Exemplo, 456, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "3" } }
{ "nome_completo" : "Roberto Carlos", "sexo" : "masculino", "codigo" : 3, "endereço" : "Travessa Exemplo, 789, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "4" } }
{ "nome_completo" : "Ana Maria", "sexo" : "feminino", "codigo" : 4, "endereço" : "Rua Segunda, 101, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "5" } }
{ "nome_completo" : "Paulo Souza", "sexo" : "masculino", "codigo" : 5, "endereço" : "Avenida Principal, 202, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "6" } }
{ "nome_completo" : "Clara Luz", "sexo" : "feminino", "codigo" : 6, "endereço" : "Rua Terceira, 303, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "7" } }
{ "nome_completo" : "Pedro Marques", "sexo" : "masculino", "codigo" : 7, "endereço" : "Avenida Quarta, 404, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "8" } }
{ "nome_completo" : "Sandra Gomes", "sexo" : "feminino", "codigo" : 8, "endereço" : "Rua Quinta, 505, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "9" } }
{ "nome_completo" : "Ricardo Almeida", "sexo" : "masculino", "codigo" : 9, "endereço" : "Avenida Sexta, 606, Cidade, Estado" }
{ "index" : { "_index" : "cadastro_clientes", "_id" : "10" } }
{ "nome_completo" : "Tereza Costa", "sexo" : "feminino", "codigo" : 10, "endereço" : "Rua Sétima, 707, Cidade, Estado" }

```

Altere os valores de `nome_completo`, `sexo`, `codigo`, e `endereço` para refletir as informações de cada cliente. O número após `_doc/` representa o ID do documento, que deve ser único para cada cliente (neste caso, de 1 a 10).

#### Passo 3: Verificando a Inserção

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
