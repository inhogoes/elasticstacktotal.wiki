### 5.1 - Mapping

**Importância e Benefícios:** 

O mapping no Elasticsearch define como os dados são armazenados e indexados. Uma configuração de mapping adequada permite que você otimize o armazenamento, melhore a performance das consultas e controle a análise de texto.

**Exemplo de Uso:**

```json
PUT /clientes
{
  "mappings": {
    "properties": {
      "nome": { "type": "text" },
      "idade": { "type": "integer" },
      "email": { "type": "keyword" }
    }
  }
}
```

Este exemplo define um índice `clientes` com campos específicos e tipos de dados definidos.

**Dynamic Mapping:**

O Elasticsearch pode inferir os tipos de dados dos campos durante a indexação. No entanto, para um controle mais refinado, é recomendável definir o mapping explicitamente.

**Exemplo de Dynamic Mapping:**

Se você não definir um mapping e indexar um documento, o Elasticsearch criará um mapping automaticamente.

```json
POST /clientes/_doc/1
{
  "nome": "Maria",
  "idade": 28
}
```

Neste caso, o Elasticsearch inferirá `nome` como `text` e `idade` como `integer`.

**Dynamic Templates:**

Permitem definir regras de mapping para campos com base em padrões de nome, tipo ou outras condições.

**Exemplo de Dynamic Template:**

```json
PUT /clientes
{
  "mappings": {
    "dynamic_templates": [
      {
        "strings_as_keywords": {
          "match_mapping_type": "string",
          "mapping": {
            "type": "keyword"
          }
        }
      }
    ]
  }
}
```

Este template trata todos os novos campos de string como `keyword`.

**Field Data Types:**

Os tipos de dados de campo incluem `text`, `keyword`, `date`, `integer`, `float`, `boolean` e muitos outros.

**Exemplo de Multi-Field:**

```json
PUT /clientes
{
  "mappings": {
    "properties": {
      "nome": {
        "type": "text",
        "fields": {
          "raw": { 
            "type":  "keyword"
          }
        }
      }
    }
  }
}
```

Neste exemplo, `nome` é indexado como `text` e como `keyword` no subcampo `raw`.

### 5.2 - Análise de Texto: Analysis, Analyzers, Tokenization e Normalizers

#### Analysis

![Analysis Elastic](https://codingexplained.com/wp-content/uploads/Introduction-to-analysis.png)

A análise de texto no Elasticsearch é um processo fundamental que transforma texto bruto em termos ou tokens que podem ser indexados. Esse processo é composto por várias etapas, incluindo tokenização, filtragem de tokens, e, em alguns casos, normalização. A análise é essencial para realizar buscas eficientes em campos de texto, permitindo que o Elasticsearch entenda e compare os dados de texto.

#### Analyzers

![Analyzers Elastic](https://codingexplained.com/wp-content/uploads/Analyzer-flow-1024x326.png)


Um analyzer no Elasticsearch é uma ferramenta que encapsula o processo de análise de texto, combinando três componentes principais: o tokenizer e, opcionalmente, vários token filters e character filters.

- **Tokenizers**: Divide o texto em tokens (geralmente palavras). Por exemplo, o tokenizer `standard` divide o texto em palavras com base em certos critérios de separação, como espaços e pontuação.
  
- **Token Filters**: Processam a sequência de tokens gerados pelo tokenizer. Eles podem modificar, adicionar ou remover tokens. Exemplos incluem `lowercase` (converte todos os tokens em letras minúsculas) e `stop` (remove palavras comuns, também conhecidas como stopwords).
  
- **Character Filters**: Processam o texto antes da tokenização, permitindo a substituição ou remoção de caracteres. Por exemplo, um character filter pode remover HTML ou converter caracteres HTML em seus equivalentes de texto.

**Exemplo de Analyzer:**

```json
GET /_analyze
{
  "analyzer": "standard",
  "text": "Text for analysis!"
}
```

Este exemplo demonstra como um texto será analisado usando o analyzer `standard`.

#### Tokenization

Tokenization é o processo de dividir o texto em uma série de tokens ou termos. É o primeiro passo crítico na análise de texto, pois determina a granularidade dos dados que serão indexados e pesquisados.

**Exemplo de Tokenization:**

```json
POST /_analyze
{
  "tokenizer": "standard",
  "text": "Quick brown fox."
}
```

Este exemplo mostra como o texto será dividido em tokens usando o tokenizer `standard`.

#### Normalizers

Os normalizers são usados para campos do tipo `keyword` e aplicam uma transformação de normalização de texto. Diferentemente dos analyzers, que podem alterar o número de termos, os normalizers sempre produzem exatamente um termo por termo de entrada, sendo úteis para normalizar tokens para buscas consistentes, como converter textos para minúsculas.

**Exemplo de Normalizer:**

Suponha que você tenha definido um normalizer no seu mapping que converte texto para minúsculas:

```json
PUT /meu_index
{
  "settings": {
    "analysis": {
      "normalizer": {
        "meu_normalizer": {
          "type": "custom",
          "char_filter": [],
          "filter": ["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "meu_campo_keyword": {
        "type": "keyword",
        "normalizer": "meu_normalizer"
      }
    }
  }
}
```

Este normalizer pode ser usado para garantir que todos os dados no campo `meu_campo_keyword` sejam armazenados em letras minúsculas.

### 5.3 - Alias

**Aliases e sua Aplicabilidade:**

Um alias é um nome alternativo para um índice que pode ser usado para ocultar detalhes de implementação aos usuários ou aplicações.

**Exemplo de Criação de Alias:**

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "clientes",
        "alias": "clientes_atuais"
      }
    }
  ]
}
```

Agora, `clientes_atuais` pode ser usado no lugar do nome do índice `clientes`.

**Aliases com Filtros:**

**Exemplo de Alias com Filtro:**

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "clientes",
        "alias": "clientes_adultos",
        "filter": { "range": { "idade": { "gte": 18 } } }
      }
    }
  ]
}
```

Este alias `clientes_adultos` só expõe documentos de clientes com 18 anos ou mais.