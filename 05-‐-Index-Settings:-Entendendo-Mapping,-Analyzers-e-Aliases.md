Execute as requisições no Console do Kibana. Os exemplos introdutórios usam índices separados dos laboratórios, para que possam ser feitos em sequência. Crie-os uma vez; se já existirem de outra tentativa, confira o mapping antes de continuar.

## 5.1 - Mapping

O mapping descreve os campos e como são tratados. Podemos defini-lo explicitamente, permitir inferência dinâmica e utilizar runtime fields; essas opções podem coexistir no mesmo índice.

- O Dynamic Mapping:

Cria automaticamente os campos no índice com base nos valores dos documentos inseridos, sendo ideal para cenários com esquemas indefinidos, mas com risco de inferir tipos incorretos. 

- O Explicit Mapping:

Oferece controle total sobre a estrutura e o comportamento dos campos, exigindo que o esquema seja definido manualmente antes de indexar, o que o torna ideal para ambientes de produção onde consistência é essencial.

- O Runtime Mapping:

Introduzido em versões mais recentes, permite definir campos calculados dinamicamente no momento da consulta, sem armazená-los no índice, sendo útil para análises temporárias ou experimentação, embora possa impactar a performance em consultas complexas.


| **Tipo de Mapping**    | **Descrição**                                                                 | **Vantagens**                                                | **Desvantagens**                                              |
|-------------------------|-------------------------------------------------------------------------------|-------------------------------------------------------------|--------------------------------------------------------------|
| **Dynamic Mapping**     | Cria automaticamente campos no índice à medida que novos documentos chegam. | Conveniente para índices com esquema indefinido.            | Pode inferir tipos incorretamente, gerando inconsistências.  |
| **Explicit Mapping**    | Esquema definido manualmente antes de indexar documentos.                   | Controle total sobre estrutura e comportamento dos campos.  | Requer esforço inicial para configurar o índice.            |
| **Runtime Mapping**     | Campos calculados dinamicamente no momento da consulta, sem armazenamento.  | Flexível e reduz o tamanho do índice.                       | Pode ser mais lento devido ao cálculo em tempo de execução. |

Referência: 

[Documentação oficial sobre mapeamento no Elasticsearch](https://www.elastic.co/docs/manage-data/data-store/mapping)


**Importância e Benefícios:** 

O mapping no Elasticsearch define como os dados são armazenados e indexados. Uma configuração de mapping adequada permite que você otimize o armazenamento, melhore a performance das consultas e controle a análise de texto.

**Exemplo de Uso:**

```http
PUT /clientes_mapping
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

Este exemplo define o índice `clientes_mapping`. É possível adicionar campos depois, mas alterar o tipo de um campo existente geralmente exige criar outro índice e reindexar os documentos.

**Dynamic Mapping:**

O Elasticsearch pode inferir os tipos de dados dos campos durante a indexação. No entanto, para um controle mais refinado, é recomendável definir o mapping explicitamente.

**Exemplo de Dynamic Mapping:**

Ao inserir um campo novo com `dynamic: true`, o Elasticsearch infere seu tipo. Neste exemplo, `nome` e `idade` já estão definidos; apenas `genero` será acrescentado dinamicamente.

```http
PUT /clientes_mapping/_doc/1?refresh=wait_for
{
  "nome": "Maria",
  "idade": 28,
  "genero": "Feminino"

}
```
Resultado esperado: 

![image](https://github.com/user-attachments/assets/6844af3b-64f2-4e25-abbb-6c21fe7ce701)

Olha como fica: 

![image](https://github.com/user-attachments/assets/ffb05937-f4d1-416b-9640-bf8342fa15fe)

Confira com `GET clientes_mapping/_mapping`: `genero` será, por padrão, `text` com subcampo `keyword`. `idade` permanece `integer` porque foi declarada antes; sem essa declaração, um inteiro JSON normalmente seria inferido como `long`. [Inferência dinâmica](https://www.elastic.co/docs/manage-data/data-store/mapping/dynamic-field-mapping).

**Dynamic Templates:**

Permitem definir regras de mapping para campos com base em padrões de nome, tipo ou outras condições.

**Exemplo de Dynamic Template:**

```http
PUT /clientes_template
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

Este template trata novos campos detectados como `string` como `keyword`; não muda campos já mapeados.

```http
PUT clientes_template/_doc/1?refresh=wait_for
{
  "frase": "Boa tarde a todos"  
}

GET clientes_template/_mapping
```

Analisando o mapeamento do campo criado, observa-se que o dynamic template reconheceu o novo campo como string e o indexou como keyword.

**Field Data Types:**

Os tipos de dados de campo incluem `text`, `keyword`, `date`, `integer`, `float`, `boolean` e muitos outros.

**Exemplo de Multi-Field:**

```http
PUT /clientes_multifield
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

Neste exemplo, `nome` atende à busca textual e `nome.raw` à busca exata, ordenação e agregações. O documento enviado contém apenas `nome`; o subcampo é preenchido pela indexação.

## 5.2 - Análise de Texto: Analysis, Analyzers, Tokenization e Normalizers

## 5.2.1 Analysis

![Analysis Elastic](https://codingexplained.com/wp-content/uploads/Introduction-to-analysis.png)

A análise de texto no Elasticsearch é um processo fundamental que transforma texto bruto em termos ou tokens que podem ser indexados. Esse processo é composto por várias etapas, incluindo tokenização, filtragem de tokens, e, em alguns casos, normalização. A análise é essencial para realizar buscas eficientes em campos de texto, permitindo que o Elasticsearch entenda e compare os dados de texto.

## 5.2.2 Analyzers

![Analyzers Elastic](https://codingexplained.com/wp-content/uploads/Analyzer-flow-1024x326.png)

[Referência dos analyzers](https://www.elastic.co/docs/reference/text-analysis/analyzer-reference).

Um analyzer no Elasticsearch é uma ferramenta que encapsula o processo de análise de texto, combinando três componentes principais: o tokenizer e, opcionalmente, vários token filters e character filters.

- **Tokenizers**: Divide o texto em tokens (geralmente palavras). Por exemplo, o tokenizer `standard` divide o texto em palavras com base em certos critérios de separação, como espaços e pontuação.
  
- **Token Filters**: Processam a sequência de tokens gerados pelo tokenizer. Eles podem modificar, adicionar ou remover tokens. Exemplos incluem `lowercase` (converte todos os tokens em letras minúsculas) e `stop` (remove palavras comuns, também conhecidas como stopwords).
  
- **Character Filters**: Processam o texto antes da tokenização, permitindo a substituição ou remoção de caracteres. Por exemplo, um character filter pode remover HTML ou converter caracteres HTML em seus equivalentes de texto.

**Exemplo de Analyzer:**

```http
GET /_analyze
{
  "analyzer": "standard",
  "text": "Text for analysis!"
}
```

Os tokens esperados são `text`, `for` e `analysis`. O `standard` não aplica stemming nem remove stopwords por padrão.

```mermaid
flowchart LR
    T["Texto"] --> C["Character filters<br/>opcionais"]
    C --> K["Tokenizer"]
    K --> F["Token filters<br/>opcionais"]
    F --> R["Tokens"]
```

## 5.2.3 Tokenization

Tokenization é o processo de dividir o texto em uma série de tokens ou termos. Ela ocorre depois dos character filters, quando presentes, e antes dos token filters.

**Exemplo de Tokenization:**

```http
POST /_analyze
{
  "tokenizer": "standard",
  "text": "Quick brown fox."
}
```

Usando apenas o tokenizer, os tokens são `Quick`, `brown` e `fox`: não há filtro `lowercase` para converter `Quick`. Compare com o analyzer completo da seção anterior.

## 5.2.4 Normalizers

Os normalizers são usados para campos do tipo `keyword` e aplicam uma transformação de normalização de texto. Diferentemente dos analyzers, que podem alterar o número de termos, os normalizers sempre produzem um único token por valor de entrada, sendo úteis para normalizar tokens para buscas consistentes, como converter textos para minúsculas.

**Exemplo de Normalizer:**

Suponha que você tenha definido um normalizer no seu mapping que converte texto para minúsculas:

```http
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

O valor indexado será normalizado para minúsculas; o `_source` padrão mantém o texto original. Na agregação abaixo, o bucket será `boa tarde`, embora o documento enviado contenha `BOA TARDE`. [Normalizer](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/normalizer).

```http
PUT meu_index/_doc/1?refresh=wait_for
{
  "meu_campo_keyword": "BOA TARDE"
}
```

```http
GET meu_index/_search
{
  "size": 0, 
  "aggs": {
    "my_aggs": {
      "terms": {
        "field": "meu_campo_keyword"
      }
    }
  }
}
```

## 5.3 - Alias

**Aliases e sua Aplicabilidade:**

Um alias pode apontar para um ou vários índices. A aplicação usa esse nome estável enquanto os índices físicos podem mudar.

**Exemplo de Criação de Alias:**

```http
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "clientes_mapping",
        "alias": "clientes_atuais"
      }
    }
  ]
}
```

Agora, `clientes_atuais` pode ser usado no lugar do nome do índice `clientes_mapping`.

**Aliases com Filtros:**

**Exemplo de Alias com Filtro:**

```http
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "clientes_mapping",
        "alias": "clientes_adultos",
        "filter": { "range": { "idade": { "gte": 18 } } }
      }
    }
  ]
}
```

Ao pesquisar por `clientes_adultos`, o filtro seleciona documentos com `idade >= 18`. Filtros de alias não são aplicados ao GET por ID e não substituem permissões de segurança.

## 5.4 - Laboratório 1: Criando um Índice com Mapeamento Específico no Elasticsearch

Neste laboratório, vamos criar um índice no Elasticsearch chamado `clientes` com um mapeamento específico para os campos `codigo`, `nome`, `sexo`, `estado_civil`, `data_nascimento` e `caracteristicas`. Além disso, configuraremos um mapeamento dinâmico para campos com o prefixo `logradouro` para serem tratados como `keyword`.

## 5.4.1  Etapa 1: Criar o Índice com Mapeamento

1. **Definir o Índice e o Mapeamento:**

```http
PUT /clientes
{
  "mappings": {
    "dynamic_templates": [
      {
        "logradouros_as_keywords": {
          "match_mapping_type": "string",
          "match_pattern": "regex",
          "match": "^logradouro.*",
          "mapping": {
            "type": "keyword"
          }
        }
      }
    ],
    "properties": {
      "codigo": {
        "type": "integer"
      },
      "nome": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword"
          }
        }
      },
      "sexo": {
        "type": "keyword"
      },
      "estado_civil": {
        "type": "keyword"
      },
      "data_nascimento": {
        "type": "date"
      },
      "caracteristicas": {
        "type": "text"
      }
    }
  }
}
```

Explicação:

- `codigo`: Campo do tipo `integer`.
- `nome`: Campo do tipo `text` com um subcampo `keyword` para permitir buscas exatas e baseadas em texto.
- `sexo` e `estado_civil`: Campos do tipo `keyword` para buscas exatas.
- `data_nascimento`: Campo do tipo `date` para armazenar datas.
- `caracteristicas`: Campo do tipo `text` para armazenar texto livre.
- `dynamic_templates`: Regra para novos campos detectados como string cujo nome comece com `logradouro`. Ela não transforma um número em string nem muda campos existentes.

## 5.4.2 Etapa 2: Indexando Documentos de Exemplo

Agora, vamos indexar um documento de exemplo para ver o mapeamento em ação.

```http
PUT /clientes/_doc/1?refresh=wait_for
{
  "codigo": 123,
  "nome": "João Silva",
  "sexo": "masculino",
  "estado_civil": "casado",
  "data_nascimento": "1980-05-15",
  "caracteristicas": "Amigável, extrovertido, atencioso",
  "logradouro_principal": "Rua das Flores",
  "logradouro_secundario": "Avenida das Árvores"
}
```

Neste exemplo, os campos `logradouro_principal` e `logradouro_secundario` são tratados como `keyword` devido ao nosso mapeamento dinâmico.

## 5.4.3 Etapa 3: Validando o Mapeamento

Você pode verificar o mapeamento efetivo usando a seguinte chamada API:

```http
GET /clientes/_mapping
```

Essa chamada retornará o mapeamento atual do índice `clientes`, permitindo que você confirme se todos os campos estão configurados conforme desejado.

## 5.4.4 Etapa 4: Acrescentando Parâmetro Dynamic no Mapeamento

O parâmetro `dynamic` controla campos novos. Ele não altera o tratamento dos campos já mapeados.

| Valor | Campo novo |
|---|---|
| `true` | É mapeado e indexado, considerando os dynamic templates. |
| `false` | Permanece no `_source` padrão, mas não é indexado nem pesquisável. |
| `strict` | Faz a indexação do documento ser rejeitada. |
| `runtime` | Cria runtime fields para os tipos suportados, calculados na consulta. |

Como `clientes` já existe, use `_mapping` para mudar o comportamento:

```http
PUT /clientes/_mapping
{
  "dynamic": false
}

PUT /clientes/_doc/2?refresh=wait_for
{
  "codigo": 124,
  "nome": "Maria Souza",
  "observacao_livre": "Contato por telefone"
}

GET /clientes/_doc/2
GET /clientes/_mapping
```

`observacao_livre` aparece no `_source`, mas não no mapping. Agora compare com `strict`:

```http
PUT /clientes/_mapping
{
  "dynamic": "strict"
}

PUT /clientes/_doc/3
{
  "codigo": 125,
  "campo_nao_mapeado": "teste"
}
```

**Resultado esperado:** HTTP 400, com `strict_dynamic_mapping_exception`; o documento 3 não é criado. Dynamic templates não liberam campos novos quando `dynamic` é `false` ou `strict`.

Restaure a inferência para os próximos exercícios:

```http
PUT /clientes/_mapping
{
  "dynamic": true
}
```

Isso não indexa retroativamente o campo ignorado no documento 2. [Parâmetro dynamic](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dynamic).

## 5.5 - Laboratório 2 - Customizando Analysis e Analyzers

Neste laboratório, vamos aprender a customizar um analyzer no Elasticsearch usando o tokenizer `edge_ngram`. Vamos aplicar isso no contexto de um índice chamado `fornecedor`, focando na tokenização do campo `nome_fornecedor` para aprimorar as buscas.

## 5.5.1 Passo 1: Criando o Índice com Analyzer Customizado

1. **Defina o índice `fornecedor` com o analyzer customizado:**

```http
PUT /fornecedor
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_analyzer_ngram_3": {
          "tokenizer": "split_3_ngram",
          "filter": ["lowercase"]
        }
      },
      "tokenizer": {
        "split_3_ngram": {
          "type": "edge_ngram",
          "min_gram": 3,
          "max_gram": 15,
          "token_chars": [
            "letter",
            "digit"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "codigo": { "type": "integer" },
      "nome_fornecedor": { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
      "nome_fornecedor_engram": {
        "type": "text",
        "analyzer": "my_analyzer_ngram_3",
        "search_analyzer": "standard",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "cnpj": { "type": "keyword" },
      "endereco": { "type": "keyword" },
      "bairro": { "type": "keyword" },
      "cidade": { "type": "keyword" },
      "uf": { "type": "keyword" }
    }
  }
}
```

   Aqui, criamos um tokenizer `edge_ngram` chamado `split_3_ngram`, que gera tokens com um comprimento de 3 a 15 caracteres. Este tokenizer é usado no analyzer `my_analyzer_ngram_3`, que é aplicado ao campo `nome_fornecedor_engram`.

## 5.5.2 Passo 2: Testando o Tokenizer

Para entender como o texto será tokenizado, você pode usar o seguinte comando:

```http
POST fornecedor/_analyze
{
  "analyzer": "my_analyzer_ngram_3",
  "text": "GOL Linhas Aereas"
}
```

O analyzer combina o tokenizer `split_3_ngram` com `lowercase`. Os tokens esperados são `gol`, `lin`, `linh`, `linha`, `linhas`, `aer`, `aere`, `aerea` e `aereas`. São prefixos de cada palavra, não todas as substrings do texto.

## 5.5.3 Passo 3: Inserindo Documentos para Teste

1. **Insira o primeiro documento:**

```http
PUT /fornecedor/_doc/1?refresh=wait_for
{
  "codigo": 124,
  "nome_fornecedor": "GOL Linhas Aereas",
  "nome_fornecedor_engram": "GOL Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Caxias",
  "uf": "RJ"
}
```

2. **Insira o segundo documento:**

```http
PUT /fornecedor/_doc/2?refresh=wait_for
{
  "codigo": 125,
  "nome_fornecedor": "TAM Linhas Aereas",
  "nome_fornecedor_engram": "TAM Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Caxias",
  "uf": "RJ"
}
```

## 5.5.4 Passo 4: Realizando uma Busca

Agora, vamos realizar uma busca para verificar a eficácia do nosso analyzer:

```http
GET fornecedor/_search
{
  "query": {
    "match": {
      "nome_fornecedor_engram": {
        "query": "tam linh",
        "operator": "and"
      }
    }
  }
}
```

O resultado esperado é o fornecedor TAM, documento 2. Na indexação, `edge_ngram` produziu os prefixos; na busca, `standard` gera apenas `tam` e `linh`, ambos exigidos por `operator: "and"`. Esse exemplo implementa busca por prefixos de palavras, não remoção automática de espaços. Prefixos menores que três caracteres e termos maiores que quinze não são cobertos por esse campo. [Edge n-gram](https://www.elastic.co/docs/reference/text-analysis/analysis-edgengram-tokenizer).

## 5.5.5 Conclusão

Neste laboratório, você aprendeu a criar um analyzer customizado usando `edge_ngram` no Elasticsearch, aplicá-lo a um campo específico e testar sua funcionalidade. Além disso, você viu como inserir dados e realizar uma busca efetiva utilizando o analyzer customizado para melhorar a relevância dos resultados.

## 5.6 - Laboratório 3 - Criando Aliases de Índices

Neste laboratório, aprenderemos a unificar e organizar o acesso a múltiplos índices no Elasticsearch usando aliases. Primeiramente, criaremos dois índices, `fornecedor_matriz` e `fornecedor_filial`, e depois configuraremos aliases para unificá-los e criar uma visão filtrada.

## 5.6.1 Passo 1: Criação dos Índices

1. **Crie o índice `fornecedor_matriz`:**

```http
PUT /fornecedor_matriz
{
  "mappings": {
    "properties": {
      "codigo": { "type": "integer" },
      "nome_fornecedor": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "cnpj": { "type": "keyword" },
      "endereco": { "type": "keyword" },
      "bairro": { "type": "keyword" },
      "cidade": { "type": "keyword" },
      "uf": { "type": "keyword" }
    }
  }
}
```

2. **Crie o índice `fornecedor_filial`:**

```http
PUT /fornecedor_filial
{
  "mappings": {
    "properties": {
      "codigo": { "type": "integer" },
      "nome_fornecedor": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "cnpj": { "type": "keyword" },
      "endereco": { "type": "keyword" },
      "bairro": { "type": "keyword" },
      "cidade": { "type": "keyword" },
      "uf": { "type": "keyword" }
    }
  }
}
```

## 5.6.2 Passo 2: Inserindo Documentos nos Índices

1. **Insira um documento no `fornecedor_matriz`:**

```http
PUT /fornecedor_matriz/_doc/1?refresh=wait_for
{
  "codigo": 124,
  "nome_fornecedor": "TAM Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Caxias",
  "uf": "RJ"
}
```

2. **Insira um documento no `fornecedor_filial`:**

```http
PUT /fornecedor_filial/_doc/1?refresh=wait_for
{
  "codigo": 124,
  "nome_fornecedor": "GOL Linhas Aereas",
  "cnpj": "12222334000102",
  "endereco": "Rua tal e etc",
  "bairro": "Fulano",
  "cidade": "Santos",
  "uf": "SP"
}
```

## 5.6.3 Passo 3: Criando o Alias "corporacao"

1. **Configure o alias `corporacao` para unificar os dois índices:**

```http
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "fornecedor_matriz",
        "alias": "corporacao"
      }
    },
    {
      "add": {
        "index": "fornecedor_filial",
        "alias": "corporacao"
      }
    }
  ]
}
```

2. **Teste a busca pelo alias `corporacao`:**

```http
GET corporacao/_search
```

   O resultado esperado é de dois documentos, um por índice. Observe `_index`: ambos podem ter `_id: 1` porque o identificador é único dentro de cada índice. Para escrever por um alias com vários índices, é necessário definir um deles como `is_write_index: true`; este exercício usa o alias apenas para leitura.

## 5.6.4 Passo 4: Criando um Alias Filtrado "fornecedores_sp"

1. **Crie um alias `fornecedores_sp` com um filtro para a UF "SP":**

```http
POST _aliases
{
  "actions": [
    {
      "add": {
        "indices": ["fornecedor_matriz", "fornecedor_filial"],
        "alias": "fornecedores_sp",
        "filter": {
          "term": {
            "uf": "SP"
          }
        }
      }
    }
  ]
}
```

2. **Realize uma consulta pelo alias `fornecedores_sp`:**

```http
GET fornecedores_sp/_search
```

   Com os dados deste exercício, a consulta retorna somente o documento GOL do índice `fornecedor_filial`, com `uf: SP`. O filtro é aplicado à busca, não ao GET por ID.

## 5.6.5  Conclusão

Aliases fornecem um nome de acesso estável e podem reunir índices ou filtrar buscas. Trocar os índices associados não renomeia nem copia dados. Para controle de acesso, use os recursos de segurança apropriados; o filtro do alias não é uma barreira de autorização. [Aliases](https://www.elastic.co/docs/manage-data/data-store/aliases).
