## 5.1 - Mapping

No Elasticsearch, existem três tipos principais de mapeamento para definir como os dados são estruturados e processados.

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

[Documentação oficial sobre mapeamento no Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)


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
  "idade": 28,
  "genero: "Feminino"

}
```
Resultado esperado: 

![image](https://github.com/user-attachments/assets/6844af3b-64f2-4e25-abbb-6c21fe7ce701)

Olha como fica: 

![image](https://github.com/user-attachments/assets/ffb05937-f4d1-416b-9640-bf8342fa15fe)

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

```json
POST clientes/_doc/1
{
  "frase": "Boa tarde a todos"  
}

GET clientes/_mapping
```

Analisando o mapeamento do campo criado, observa-se que o dynamic template reconheceu o novo campo como string e o indexou como keyword.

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

## 5.2 - Análise de Texto: Analysis, Analyzers, Tokenization e Normalizers

## 5.2.1 Analysis

![Analysis Elastic](https://codingexplained.com/wp-content/uploads/Introduction-to-analysis.png)

A análise de texto no Elasticsearch é um processo fundamental que transforma texto bruto em termos ou tokens que podem ser indexados. Esse processo é composto por várias etapas, incluindo tokenização, filtragem de tokens, e, em alguns casos, normalização. A análise é essencial para realizar buscas eficientes em campos de texto, permitindo que o Elasticsearch entenda e compare os dados de texto.

## 5.2.2 Analyzers

![Analyzers Elastic](https://codingexplained.com/wp-content/uploads/Analyzer-flow-1024x326.png)

Link oficial para Builti-in analyzer reference
https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-analyzers.html?ref=lucassaldanha.com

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

## 5.2.3 Tokenization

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

## 5.2.4 Normalizers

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

```json
POST meu_index/_doc/
{
  "meu_campo_keyword": "BOA TARDE"
}
```

```json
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

## 5.4 - Laboratório 1: Criando um Índice com Mapeamento Específico no Elasticsearch

Neste laboratório, vamos criar um índice no Elasticsearch chamado `clientes` com um mapeamento específico para os campos `codigo`, `nome`, `sexo`, `estado_civil`, `data_nascimento` e `caracteristicas`. Além disso, configuraremos um mapeamento dinâmico para campos com o prefixo `logradouro` para serem tratados como `keyword`.

## 5.4.1  Etapa 1: Criar o Índice com Mapeamento

1. **Definir o Índice e o Mapeamento:**

```json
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
- `dynamic_templates`: Template dinâmico que aplica o tipo `keyword` a qualquer campo que comece com `logradouro`.

## 5.4.2 Etapa 2: Indexando Documentos de Exemplo

Agora, vamos indexar um documento de exemplo para ver o mapeamento em ação.

```json
POST /clientes/_doc/1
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

```json
GET /clientes/_mapping
```

Essa chamada retornará o mapeamento atual do índice `clientes`, permitindo que você confirme se todos os campos estão configurados conforme desejado.

## 5.4.4 Etapa 4: Acrescentando Parâmetro Dynamic no Mapeamento

O parâmetro `dynamic` no mapeamento do Elasticsearch controla como os campos não especificados no mapeamento são tratados quando novos documentos são indexados. Ele pode ter três valores: `true`, `false` e `strict`.

1. **Dynamic: true**

   Este é o valor padrão. Quando `dynamic` está configurado como `true`, o Elasticsearch detecta automaticamente os tipos de campo dos campos não mapeados e os adiciona ao mapeamento.

   **Exemplo:**

   Se indexarmos um novo documento com um campo não definido no mapeamento, como `novo_campo`, o Elasticsearch adicionará automaticamente `novo_campo` ao mapeamento com um tipo inferido.

2. **Dynamic: false**

   Quando configurado como `false`, o Elasticsearch não adicionará novos campos ao mapeamento. Os campos não mapeados serão aceitos e indexados, mas não serão pesquisáveis.

   **Exemplo de Mapeamento com Dynamic False:**

   ```json
   PUT /clientes
   {
     "mappings": {
       "dynamic": "false",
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
         }
         // outros campos mapeados
       }
     }
   }
   ```

   Se indexarmos um documento com um campo que não esteja no mapeamento, esse campo será armazenado, mas não será adicionado ao mapeamento.

3. **Dynamic: strict**

   Se `dynamic` for configurado como `strict`, o Elasticsearch rejeitará documentos que contêm campos não mapeados, retornando um erro.

   **Exemplo de Mapeamento com Dynamic Strict:**

   ```json
   PUT /clientes
   {
     "mappings": {
       "dynamic": "strict",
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
         }
         // outros campos mapeados
       }
     }
   }
   ```

   Nesse caso, se tentarmos indexar um documento com um campo que não esteja no mapeamento, receberemos um erro.

Ao definir `dynamic` como `strict`, o Elasticsearch garantirá que somente os campos definidos no mapeamento possam ser indexados, oferecendo um controle estrito sobre a estrutura dos dados no índice.

## 5.5 - Laboratório 2 - Customizando Analysis e Analyzers

Neste laboratório, vamos aprender a customizar um analyzer no Elasticsearch usando o tokenizer `edge_ngram`. Vamos aplicar isso no contexto de um índice chamado `fornecedor`, focando na tokenização do campo `nome_fornecedor` para aprimorar as buscas.

## 5.5.1 Passo 1: Criando o Índice com Analyzer Customizado

1. **Defina o índice `fornecedor` com o analyzer customizado:**

   ```json
   PUT /fornecedor
   {
     "settings": {
       "analysis": {
         "analyzer": {
           "my_analyzer_ngram_3": {
             "tokenizer": "split_3_ngram"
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
           "search_analyzer": "my_analyzer_ngram_3",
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

```json
POST fornecedor/_analyze
{
  "tokenizer": "split_3_ngram",
  "text": "GOLLINHASAEREAS"
}
```

Esse comando irá demonstrar como o texto "GOLLINHASAEREAS" será dividido em tokens pelo tokenizer customizado `my_analyzer_ngram_3`.

## 5.5.3 Passo 3: Inserindo Documentos para Teste

1. **Insira o primeiro documento:**

   ```json
   POST /fornecedor/_doc/1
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

   ```json
   POST /fornecedor/_doc/1
   {
     "codigo": 124,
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

```json
GET fornecedor/_search
{
  "query": {
    "match": {
      "nome_fornecedor_engram": "TAMLINHASAEREAS"
    }
  }
}
```

Nessa busca, estamos procurando por "TAMLINHASAEREAS" no campo `nome_fornecedor_engram`. Graças ao nosso analyzer customizado, mesmo que não haja uma correspondência exata, a busca será capaz de encontrar "TAM Linhas Aereas" graças à tokenização feita pelo `edge_ngram`.

## 5.5.5 Conclusão

Neste laboratório, você aprendeu a criar um analyzer customizado usando `edge_ngram` no Elasticsearch, aplicá-lo a um campo específico e testar sua funcionalidade. Além disso, você viu como inserir dados e realizar uma busca efetiva utilizando o analyzer customizado para melhorar a relevância dos resultados.

## 5.6 - Laboratório 3 - Criando Aliases de Índices

Neste laboratório, aprenderemos a unificar e organizar o acesso a múltiplos índices no Elasticsearch usando aliases. Primeiramente, criaremos dois índices, `fornecedor_matriz` e `fornecedor_filial`, e depois configuraremos aliases para unificá-los e criar uma visão filtrada.

## 5.6.1 Passo 1: Criação dos Índices

1. **Crie o índice `fornecedor_matriz`:**

   ```json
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

   ```json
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

   ```json
   POST /fornecedor_matriz/_doc/1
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

   ```json
   POST /fornecedor_filial/_doc/1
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

   ```json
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

   ```json
   GET corporacao/_search
   ```

   Essa busca retornará resultados de ambos os índices, `fornecedor_matriz` e `fornecedor_filial`.

## 5.6.4 Passo 4: Criando um Alias Filtrado "fornecedores_sp"

1. **Crie um alias `fornecedores_sp` com um filtro para a UF "SP":**

   ```json
   POST _aliases
   {
     "actions": [
       {
         "add": {
           "index": "fornecedor_*",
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

   ```json
   GET fornecedores_sp/_search
   ```

   A consulta retornará apenas os documentos do estado de São Paulo.

## 5.6.5  Conclusão

Você aprendeu a criar e configurar aliases para unificar o acesso a múltiplos índices no Elasticsearch, além de poder restringir o acesso a informações especificas de determinados índices. Com o alias, também é possível aplicar o versionamento de um índice sem que o seu nome original seja alterado. 
