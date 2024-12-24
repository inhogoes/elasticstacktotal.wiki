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


## 8.2.3 Rotacionamento de Índice

O rotacionamento de índices (ou index rotation) é uma prática comum em sistemas de armazenamento e consulta de dados, como o Elasticsearch, para gerenciar o crescimento contínuo de índices e melhorar a performance e a manutenção do cluster.

## 8.2.3.1 Objetivos do Rotacionamento

Gerenciar Crescimento do Índice:
Conforme os dados aumentam, os índices podem crescer muito, tornando operações de consulta e gravação mais lentas.

Manutenção e Arquivamento:

Rotacionar facilita o arquivamento de índices antigos ou a exclusão de dados que já não são necessários.

Otimizar Recursos:

- Reduz a carga nos nós do cluster, melhorando o uso de memória, CPU e armazenamento.

## 8.2.3.2 Estratégias de Rotacionamento

O rotacionamento pode ser baseado em diferentes critérios:

## Tempo:

Rotacionar os índices por dia, semana ou mês. Exemplo: criar um novo índice para logs diários (logs-2024-12-24).
Tamanho:

Criar um novo índice quando o atual atinge um limite de tamanho especificado, como 50 GB.

## 8.2.3.3 Número de Documentos:

- Dividir o índice quando um número máximo de documentos for atingido.
- Técnicas para Implementar o Rotacionamento
- Índices com Sufixos:

Cada novo índice recebe um sufixo para diferenciá-lo. Exemplo: meu-indice-1, meu-indice-2.

## 8.2.3.4 Aliases (Apelidos):

Utiliza um alias para apontar para o índice ativo. Quando há um novo índice, o alias é atualizado, garantindo que as aplicações continuem funcionando sem alterações.

Exemplo: O alias logs pode apontar para logs-2024-12-24.
Uso de ILM (Index Lifecycle Management):


## 8.2.3.5 Políticas automáticas do ciclo de vida

No Elasticsearch, você pode usar o ILM para definir políticas automáticas de rotação e gerenciamento de ciclo de vida. Isso inclui:

- Rolar índices para novos automaticamente.
- Mover índices antigos para camadas de armazenamento mais baratas.
- Excluir índices antigos após certo tempo.
- Benefícios do Rotacionamento

## 8.2.3.6 Performance Melhorada:

- Índices menores são mais rápidos para consultar e gerenciar.
- Facilidade de Gerenciamento:
- Dados antigos podem ser facilmente arquivados ou excluídos.

## 8.2.3.7 Escalabilidade:

Garante que o sistema continue eficiente mesmo com o aumento dos dados.

## 8.2.3.8  Breve explicação da Curator da Elasticsearch

A Elasticsearch iniciou um processo de mudança de rotacioamento de índice. A Elasticsearch utilizava o elastic/curator: Tending your ELasticsearch índices 

## 8.2.3.8 Referência: 

https://github.com/elastic/curator

O curator era um projeto idêntico ao logstash. Naquele período a Elasticsearch não tinha  um projeto de rotacionamento de índice. Esse recurso foi utilizado até a versão 7.0 da Elasticsearch.  A Elasticsearch tomo a decisão, após a comprar os direitos da curator, de inicializar o processo de transição do modelo lógico, ou seja, passou a utilizar o conceito de ILM. 

Para garantir que o IML fizesse o rotacionamento do índice, garantindo que o próximo índice que fosse criado, recebesse o direito da escrita, foi implementado um sequencial de 6 ( seis ) dígitos. Ajustando o aliases, para quem estivesse fazendo a indexação, inicializasse a indexação no próximo índice que tivesse o atributo de aliases de escrita. 


## 8.2.3.9 Criação do índice de bootstrap

Questão de ordem: Porque tenho que criar o índice de bootstrap

O Template e o ILM Policy, não executa nenhuma ação quando tiver uma ação de criação de índice. Nesse contexto será necessário criar o primeiro índice para que ele comece a inicializar o processo de rotacionamento. 

```bash
PUT matriz-000001
{
   "aliases": {
       "matriz": {
         "is_write_index": true
    }
  }
}
```
## 8.2.3.10  Método HTTP: PUT

O método PUT no Elasticsearch é usado para criar ou substituir um índice, documento ou configuração. Neste caso, está criando o índice matriz-000001.

- Nome do Índice: matriz-000001
O nome matriz-000001 segue um padrão comum para rotacionamento de índices, onde:

- matriz é o nome base.

000001 indica que este é o primeiro índice da série, sugerindo que pode haver outros índices com nomes incrementados, como matriz-000002.

## Corpo da Requisição (JSON)
##. "aliases": { ... }

O bloco aliases cria um alias chamado matriz para o índice recém-criado (matriz-000001). Um alias é como um "nome amigável" que pode ser usado para referenciar o índice.

## "matriz": { "is_write_index": true }

matriz: Nome do alias.

"is_write_index": true:
Indica que o índice matriz-000001 é o índice designado para receber gravações quando o alias matriz for usado.
Isso é útil em cenários de rotacionamento de índices, onde você pode ter vários índices com o mesmo alias, mas apenas um deles será usado para gravação.

## 8.2.3.11 Cenário de Uso
 
## Rotacionamento de Índices:

Ao usar índices rotacionados (matriz-000001, matriz-000002, etc.), você pode associar todos a um único alias, como matriz.
A gravação sempre ocorrerá no índice configurado com "is_write_index": true.

- Consultas em Conjunto:

Um alias permite consultar dados em todos os índices associados ao mesmo alias, facilitando o acesso aos dados históricos.
Resultado

Após executar este código:

O índice matriz-000001 será criado.
O alias matriz será associado ao índice.
O índice matriz-000001 será o único índice que receberá novas gravações ao usar o alias matriz.

## 8.3 Criando Policy

![image](https://github.com/user-attachments/assets/01a3de7b-0965-44dc-9320-379254a413ab)


Nosso objetivo é criar uma Policy considerando a perspectiva de que este dado tenha um ciclo de vida, ou seja, até um determinado período. Considerando este contexto será necessário configurar o ciclo de manutenção do dado de infinito para que o mesmo seja excluído. 

![image](https://github.com/user-attachments/assets/7beb4477-518c-4f66-a9ea-e56ba2e848c0)

Estaremos configurando nossa Policy direto para Deleção conforme já explicado. 

![image](https://github.com/user-attachments/assets/dddcd810-1240-4dd2-94df-2748e2d7db4b)

Abaixo temos algumas orientações a respeito do Avanced Settings 

![image](https://github.com/user-attachments/assets/00b9541d-1df6-42d8-b066-459d567959d8)

## 8.3.1  Promovendo o índice para que o mesmo possa ser deletado

Devemos estar atentos a linha temporal de aptidão do índice estar passível de deleção, nesse contexto a partir de quanto tempo ? Podendo ser deletado a partir do seu primeiro Rollover. 

- Evento do Rollover; 
- índice apto para ser movido para a fase de deleção;
-  Após o 5 ( cinco ) minutos; 
- Deleção do índice. 

## 8.3.2 Adicionando policy "matriz" to index template

Assim que nossa Policy for salva, ela será criada mas não estará associada a nenhum index template. É necessário que seja feita essa associação para que no momento em que o índice for criado, o template passa a escrever juntamente com a apólice que será aplicada no índice.

![image](https://github.com/user-attachments/assets/9fb2110d-286b-434f-8ab9-65d65ab0446f)

Gerando o índice de Bootsratp 

## 8.3.3 Associando Index template a minha Policy

Tudo ocorre em função do rotacionamento, que será instruído a criar um aliases a partir de um próximo índice. Para nosso exemplo nosso "aliases: matriz".  Assim que ocorrer o Rollover, será criado um índice 2, será criado um aliases chamado "matriz", que terá a função de montar o true para o novo índice. 

![image](https://github.com/user-attachments/assets/6de7110e-4d70-413c-afb6-4baeae3ac97f)

## 8.3.4 Criação do índice de Bootstrap

```bash
PUT matriz-000001
{
  "aliases": {
    "matriz": {
      "is_write_index": true
    }
  }
  
}
```
Resultado esperado:

![image](https://github.com/user-attachments/assets/ea60ffc1-dab7-4ebc-9724-95c9b075a662)

Observando a estrutura do índice:

![image](https://github.com/user-attachments/assets/24e848fc-4dd6-4a24-9542-429a74a79118)

Visão da entrada para o Template e Política de ILM ao template e não diretamente ao índice

![image](https://github.com/user-attachments/assets/b7f5c572-1d44-4885-930c-223c67083de9)

## 8.3.5 Forçando um Rollover

Neste contexto estamos propondo que o índice seja depreciado e o IML crie o segundo Índice

```bash
POST matriz/_rollover

```

Resultado esperado: 

{
  "acknowledged": true,
  "shards_acknowledged": true,
  "old_index": "matriz-000001",
  "new_index": "matriz-000002",
  "rolled_over": true,
  "dry_run": false,
  "lazy": false,
  "conditions": {}
}

![image](https://github.com/user-attachments/assets/ef99463b-b988-4400-ba18-807494f719d8)

## 8.3.6 Inspecionando o IML - Estatística

Esta é uma previsão do que irá acontecer com o índice a partir do motor do ILM

```bash
GET matriz-000001/_iml/explain

```

![image](https://github.com/user-attachments/assets/fcbfb1c4-0c9f-4bfd-9328-00db1e59fb7a)

## 8.4 Projeto utilizado 

## 8.4.1 Criar a política de ILM chamada `matriz-ilm`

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

## 8.4.2 Criar o template de índice `matriz-template`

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

## 8.4.3 Criar o índice de bootstrap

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

## 8.4.4 Inserir documentos no índice de bootstrap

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

## 8.4.5 Monitorar o estágio do índice com ILM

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

## 8.4.6 Configurando um ciclo de vida de datastream com ILM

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

## 8.4.7 Criar o template de datastream `matriz-template`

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

## 8.4.8 Criar o datastream

Agora, vamos criar o **datastream** que usará o template e a política ILM configurada:

```bash
PUT /_data_stream/matriz-ds-teste
```

## 8.4.9 Inserir documentos no datastream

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

## 8.4.10 Monitorar o estágio do datastream com ILM

Para monitorar o ciclo de vida do datastream, você pode utilizar o mesmo comando utilizado para os índices:

```bash
GET /_ilm/explain
```

Esse comando fornecerá o status do ciclo de vida do datastream, informando se ele foi rotacionado ou está aguardando a exclusão.

## 8.5 Conclusão

O **Index Lifecycle Management (ILM)** é uma funcionalidade poderosa para automatizar o gerenciamento de dados, seja em índices ou datastreams. Através de políticas bem definidas, como as criadas neste exemplo, é possível garantir a rotação automática dos índices e a exclusão de dados desnecessários, mantendo um armazenamento eficiente. Além disso, ao aplicar ILM em **datastreams**, você gerencia séries temporais com facilidade e otimiza recursos de armazenamento no Elasticsearch.