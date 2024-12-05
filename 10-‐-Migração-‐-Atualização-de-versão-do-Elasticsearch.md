## Introdução 


| **Alterações Principais**                                                      | **Versão 8.12**                                                                                      | **Versão 8.15**                                                                                      |
|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **Atualizações de Core**                                                       | Integração com Apache Lucene 9.9 para maior desempenho.                                              | Implementação de vetores de bits, aceleração SIMD e quantização int4 para busca vetorial.            |
| **Novos Recursos**                                                             | Melhorias no ES|QL, incluindo funcionalidades para consulta e edição direta no Dashboard.                       | Introdução do tipo de campo `semantic_text` para buscas semânticas e geração de embeddings.          |
| **Correções de Bugs**                                                          | Solução de problemas em agregações, autenticação, autorização e estabilidade geral.                  | Resolução de falhas relacionadas a agregações, ES|QL e outros componentes.                            |

## Previsão das alterações 8.16

| **Melhorias**                                | **Descrição**                                                                                                                      |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Better Binary Quantization (BBQ)**         | Introdução de uma técnica avançada de quantização vetorial que oferece até 32 vezes mais compressão sem comprometer a precisão.     |
| **Inference API**                            | Disponibilidade geral do Inference API, permitindo acesso robusto a modelos de IA para buscas semânticas e recursos de inteligência. |
| **Reciprocal Rank Fusion (RRF)**             | Implementação para uso em produção, permitindo a combinação de métodos de busca para resultados mais precisos e relevantes.        |
| **Melhorias no Kibana Discover**             | Adaptação dinâmica de tabelas de dados no Discover com base no tipo de informação analisada, facilitando a exploração de dados.    |


## Modelo 

## **2.2.12 Baixando o binário da instalação do Elasticsearch**

A Partir deste ponto é muito importante que fiquemos atentos quanto ao usuário que estar realizando todos os passos de configuração do elasticsearch. Estaremos utilizando o usuário < elastic >. Até aqui todos as configurações foram utilizadas com usuário < root > é só seguir os passos abaixo. 

| Passo       | Sintaxe do comando       | Resultado esperado      |
|----------------|----------------|----------------|
| 01   | su – elastic    | Mudando para o usuário elastic   |
| 02    | pwd     | Mostra o diretório corrente.    |
| 03    |wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.12.1-linux-x86_64.tar.gz   | Download da versão de trabalho do elasticsearch    |
| 04   | tar zxfv elasticsearch-8.12.1-linux-x86_64.tar.    | Descompactando o arquivo binário do elasticsearch    |
| 05    | mv elasticsearch-8.12.1 elastic-instancia1    |Renomeando o diretório elasticsearch-8.12.1 para elastic-instancia1  |
| 06   | mkdir elastic-instancia1/config/certs    | Criando dentro do diretório elastic-instancia1/config/certs    |
| 07    | mv elasticsearch-8.12.1 elastic-instancia1   | O comando mv nesse contexto tem o objetivo de renomear o diretório elasticsearch-8.12.1 para elastic-instancia1.     |

**Passo: 01**
```bash
su – elastic

```

**Passo: 02**
```bash
pwd

```
**Passo: 03**
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.12.1-linux-x86_64.tar.gz

```

**Passo: 04**
```bash
tar zxfv elasticsearch-8.12.1-linux-x86_64.tar

```

**Passo: 05**
```bash
mv elasticsearch-8.12.1 elastic-instancia1

```

**Passo: 06**
```bash
mkdir elastic-instancia1/config/certs

```

**Passo: 07**
```bash
mv elasticsearch-8.12.1 elastic-instancia1

```
**Passo: 08**
```bash
mkdir elastic-instancia1/config/certs

```
