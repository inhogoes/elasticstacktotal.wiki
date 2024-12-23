## 8.1 Introdução ao ILM

O **Index Lifecycle Management (ILM)** no Elasticsearch é uma funcionalidade que automatiza o gerenciamento de índices ao longo de seu ciclo de vida. Ele é projetado para lidar com grandes volumes de dados, distribuindo os índices por fases, como **hot**, **warm**, **cold**, e **delete**, de acordo com a sua relevância e frequência de uso. Essa automação otimiza o armazenamento e o desempenho ao mover os dados entre camadas ou fases com base em políticas configuradas. O ILM facilita a rotação, arquivamento e exclusão automática de índices, liberando espaço de armazenamento e garantindo a eficiência de performance.

As principais fases do ILM incluem:
- **Hot**: Dados de ingestão e acesso frequente.
- **Warm**: Dados acessados com menos frequência, mas que ainda precisam ser armazenados.
- **Cold**: Dados raramente acessados, porém ainda disponíveis.
- **Delete**: Dados que chegaram ao fim de seu ciclo de vida e podem ser excluídos.

![image](https://github.com/user-attachments/assets/bc473fd1-d355-46ea-bf35-d98922a6ec53)

## 8.1.1 Funcionalidades do ILM
O ILM permite definir políticas que especificam quando um índice deve ser **rotacionado** (rollover), movido entre fases ou excluído. Isso pode ser feito com base em critérios como:
- **Número de documentos**.
- **Tamanho do índice**.
- **Idade do índice**.

Com essas políticas, o ILM automatiza a manutenção de índices, mantendo dados críticos disponíveis e controlando o custo de armazenamento com a exclusão de dados antigos ou irrelevantes.

Antes de darmos início ao nosso laboratório vamos dar uma olhada no que significa Rollover

Rollover no Elasticsearch é uma funcionalidade usada para gerenciar a criação de novos índices automaticamente quando determinados critérios são atendidos. Ele é especialmente útil para lidar com dados que crescem rapidamente, como logs ou métricas, garantindo que os índices não fiquem grandes demais ou ineficientes para consultas.

## 8.1.1.1 Como Funciona o Rollover

Rollover Alias:

Um alias (um nome lógico) é atribuído ao índice. Esse alias é usado para rotear gravações e leituras para o índice atual.
O Rollover mantém o alias sempre apontando para o índice mais recente.

Critérios para o Rollover:

Você define condições que, quando atendidas, disparam a criação de um novo índice.

Os critérios comuns incluem:

- Tamanho Máximo do Índice: Por exemplo, 50GB.
- Número Máximo de Documentos: Por exemplo, 100 milhões de documentos.
- Idade Máxima do Índice: Por exemplo, 30 dias.

Novo Índice:

Quando as condições são atendidas, o Elasticsearch cria automaticamente um novo índice com base em um padrão de nomenclatura especificado.
O alias é atualizado para apontar para o novo índice, e o índice antigo permanece disponível para leitura (mas não para gravação, dependendo da configuração).

## 8.2 Passo a passo para configurar um ciclo de vida com ILM para índices

Pequena explicação sobre o Ciclo de vida do índice

![image](https://github.com/user-attachments/assets/39727fce-a7c2-4d7e-9d21-6586db6cfc54)


## 8.2.1 Criação do Index Template

![image](https://github.com/user-attachments/assets/eb81ab01-295e-4610-bbc0-a432cfbff1af)

Para a criação do nosso Template estaremos realizando 2 ( duas ) configurações são elas: 

- Name: 

## 8.2.1.1 Identificando o Template

- Index patterns

matriz-* - Todo índice que inicializar com matriz-* o template será aplicado. 

Não estaremos utilizando associação de componente

![image](https://github.com/user-attachments/assets/63923813-e54d-4b07-862b-7aa42fe1ea98)

## 8.2.1.1 Configurando settings

No index settings utilizar 0 para "number_of_replicas"

```bash
{
 "number_of_replicas": 0
}

````

![image](https://github.com/user-attachments/assets/575b40fb-bceb-4c39-bbc2-13e61852cfb0)

- Criando nosso mapeamento: 

![image](https://github.com/user-attachments/assets/d65f89a6-8889-4c7a-8a9e-469d62610f94)


## 8.2.1.4 Aliases

 Não estaremos trabalhando com Álias


## 8.2.1.5 Revisando nosso Template

![image](https://github.com/user-attachments/assets/c5c0b9b0-542b-4e1b-9f7c-f80917490d9e)

- Finalização da criação do Template

![image](https://github.com/user-attachments/assets/a33a38b5-7a02-435e-80fb-c45f19a289e6)

## 8.2.1.6 Identificando nosso template

![image](https://github.com/user-attachments/assets/fb2b0f3e-3d48-4bdc-b4a7-b4d3eb0c404f)


## 8.2.3 

A Elasticsearch iniciou um processo de mudança de rotacioamento de índice. A Elasticsearch utilizava o elastic/curator: Tending your ELasticsearch indices 

Referência: 
https://github.com/elastic/curator

Projeto utilizado 

## 8.2.1 Criar a política de ILM chamada `matriz-ilm`

Neste exemplo, criaremos uma política chamada `matriz-ilm`, que rotaciona o índice (rollover) após atingir **5 documentos** na camada hot e, em seguida, deleta o índice após **5 minutos**.

Execute o seguinte comando:

```bash
PUT _ilm/policy/matriz-ilm
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_docs": 5
          }
        }
      },
      "delete": {
        "min_age": "1m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

#### 8.2.2 Criar o template de índice `matriz-template`

Agora, criaremos o template de índice para o padrão de índices `matriz-*`. Ele define três campos principais: `nome`, `codigo` e `endereco`. Esse template associa o índice à política de ILM `matriz-ilm` criada anteriormente.

```bash
PUT _index_template/matriz-template
{
  "index_patterns": ["matriz-*"],
  "template": {
    "settings": {
      "index.lifecycle.name": "matriz-ilm",
      "index.lifecycle.rollover_alias": "matriz-alias"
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
```

#### 8.2.3 Criar o índice de bootstrap

Agora vamos criar o **índice de bootstrap**, que será o primeiro índice a ser gerado antes do ILM aplicar o rollover.

```bash
PUT matriz-alias-000001
{
  "aliases": {
    "matriz-alias": {
      "is_write_index": true
    }
  }
}
```

- **`matriz-alias-000001`**: Esse é o primeiro índice criado.
- **`matriz-alias`**: Alias que será usado para escrever dados e que será rotacionado automaticamente pelo ILM.

#### 8.2.4 Inserir documentos no índice de bootstrap

Agora vamos inserir **7 documentos** no índice de bootstrap. Após o quinto documento, o rollover ocorrerá automaticamente, criando o próximo índice (`matriz-alias-000002`).

```bash
POST matriz-alias/_doc
{
  "nome": "João Silva",
  "codigo": "001",
  "endereco": "Rua A, 123"
}

POST matriz-alias/_doc
{
  "nome": "Maria Souza",
  "codigo": "002",
  "endereco": "Rua B, 456"
}

POST matriz-alias/_doc
{
  "nome": "Carlos Alberto",
  "codigo": "003",
  "endereco": "Rua C, 789"
}

POST matriz-alias/_doc
{
  "nome": "Ana Paula",
  "codigo": "004",
  "endereco": "Rua D, 101"
}

POST matriz-alias/_doc
{
  "nome": "José Pereira",
  "codigo": "005",
  "endereco": "Rua E, 202"
}

POST matriz-alias/_doc
{
  "nome": "Pedro Santos",
  "codigo": "006",
  "endereco": "Rua F, 303"
}

POST matriz-alias/_doc
{
  "nome": "Roberta Lima",
  "codigo": "007",
  "endereco": "Rua G, 404"
}
```

Os cinco primeiros documentos serão inseridos no índice `matriz-alias-000001`, enquanto os dois últimos documentos serão inseridos automaticamente no novo índice `matriz-alias-000002`, após o rollover.

#### 8.2.5 Monitorar o estágio do índice com ILM

Para monitorar o estágio atual do ciclo de vida do índice, você pode utilizar a seguinte API:

```bash
GET matriz-alias-000001/_ilm/explain
```

Isso mostrará o status atual do ciclo de vida do índice. Um exemplo de resposta seria:

```json
{
  "indices": {
    "matriz-alias-000001": {
      "index": "matriz-alias-000001",
      "managed": true,
      "policy": "matriz-ilm",
      "lifecycle_date_millis": 1696412374627,
      "age": "10m",
      "phase": "hot",
      "phase_time_millis": 1696412374728,
      "action": "rollover",
      "action_time_millis": 1696412384730,
      "step": "check-rollover-ready",
      "step_time_millis": 1696412384730,
      "phase_execution": {
        "policy": "matriz-ilm",
        "version": 1,
        "modified_date_in_millis": 1696412374728
      }
    }
  }
}
```

Nesse exemplo, o índice está na **fase hot** e o sistema está verificando se o índice está pronto para o rollover.

Você também pode verificar o status geral dos índices e suas políticas ILM:

```bash
GET _ilm/explain
```

Isso fornecerá uma visão abrangente dos índices e suas fases, ações e passos em curso no ciclo de vida.

### 8.3 Configurando um ciclo de vida de datastream com ILM

Agora, além de gerenciar um ciclo de vida de índice, vamos configurar o **Index Lifecycle Management (ILM)** para um **datastream**. Datastreams são utilizados para armazenar grandes volumes de dados de forma eficiente, especialmente para dados de séries temporais.

#### 8.3.1 Criar a política de ILM para o datastream

O processo de criação da política ILM para um datastream é o mesmo utilizado para um índice. Vamos reutilizar a política `matriz-ds-ilm` criada anteriormente:

```bash
PUT _ilm/policy/matriz-ds-ilm
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_docs": 5
          }
        }
      },
      "delete": {
        "min_age": "1m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

#### 8.3.2 Criar o template de datastream `matriz-template`

O template para um datastream também define os campos do índice e associa o datastream à política de ILM `matriz-ds-ilm`.

```bash
PUT _index_template/matriz-ds-template
{
  "index_patterns": ["matriz-ds-*"],
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "matriz-ds-ilm"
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
```

#### 8.3.3 Criar o datastream

Agora, vamos criar o **datastream** que usará o template e a política ILM configurada:

```bash
PUT /_data_stream/matriz-ds-teste
```

#### 8.3.4 Inserir documentos no datastream

Agora, podemos inserir documentos no datastream da mesma forma que fizemos com os índices. A inserção de documentos causará o rollover automaticamente após o quinto documento:

```bash
POST /matriz-ds-teste/_doc/
{
  "nome": "João Silva",
  "codigo": "001",
  "endereco": "Rua A, 123"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "Maria Souza",
  "codigo": "002",
  "endereco": "Rua B, 456"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "Carlos Alberto",
  "codigo": "003",
  "endereco": "Rua C, 789"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "Ana Paula",
  "codigo": "004",
  "endereco": "Rua D, 101"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "José Pereira",
  "codigo": "005",
  "endereco": "Rua E, 202"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "Pedro Santos",
  "codigo": "006",
  "endereco": "Rua F, 303"
}

POST /matriz-ds-teste/_doc/
{
  "nome": "Roberta Lima",
  "codigo": "007",
  "endereco": "Rua G, 404"
}
```

Assim como no índice, após o quinto documento o datastream será rotacionado.

```bash
GET matriz-ds-teste/_ilm/explain
```

#### 8.3.5 Monitorar o estágio do datastream com ILM

Para monitorar o ciclo de vida do datastream, você pode utilizar o mesmo comando utilizado para os índices:

```bash
GET /_ilm/explain
```

Esse comando fornecerá o status do ciclo de vida do datastream, informando se ele foi rotacionado ou está aguardando a exclusão.

### Conclusão

O **Index Lifecycle Management (ILM)** é uma funcionalidade poderosa para automatizar o gerenciamento de dados, seja em índices ou datastreams. Através de políticas bem definidas, como as criadas neste exemplo, é possível garantir a rotação automática dos índices e a exclusão de dados desnecessários, mantendo um armazenamento eficiente. Além disso, ao aplicar ILM em **datastreams**, você gerencia séries temporais com facilidade e otimiza recursos de armazenamento no Elasticsearch.