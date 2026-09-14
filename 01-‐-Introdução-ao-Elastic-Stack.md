# 1 — Introdução ao Elastic Stack

Versão de referência: **9.5.3**. Revisão documental: **14/09/2026**.

## 1.1 Objetivos da aula

Ao final deste módulo, você deverá conseguir explicar o papel dos principais componentes do Elastic Stack, distinguir indexação de pesquisa e identificar os serviços que instalaremos no laboratório.

## 1.2 História e evolução

Shay Banon desenvolveu o Compass antes do Elasticsearch, ao trabalhar em uma aplicação de receitas. O projeto Elasticsearch foi disponibilizado em **2010**; a empresa foi fundada em **2012**. Esses dois eventos não devem ser confundidos. [Relato do criador](https://www.elastic.co/blog/licensing-change).

A empresa foi fundada por Shay Banon, Steven Schuurman, Uri Boness e Simon Willnauer. A biblioteca Apache Lucene é a base dos mecanismos de indexação e busca do Elasticsearch. [Linha do tempo oficial](https://www.elastic.co/celebrating-lucene/).

O nome **ELK** reúne Elasticsearch, Logstash e Kibana. O nome **Elastic Stack** abrange o conjunto ampliado de componentes e integrações.

## 1.3 Componentes e responsabilidades

| Componente | Responsabilidade | Exemplo no treinamento |
|---|---|---|
| Elasticsearch | Armazenar, indexar e pesquisar documentos; executar agregações | Encontrar eventos de erro e contar ocorrências por serviço |
| Kibana | Interface web para explorar dados, criar visualizações e administrar recursos | Consultar dados no Discover e usar o Console do Dev Tools |
| Logstash | Processar eventos por meio de inputs, filters e outputs | Ler dados, transformar campos e enviá-los ao Elasticsearch |
| Beats | Coletores especializados | Filebeat para arquivos de log; Metricbeat para métricas |
| Elastic Agent | Executar integrações de coleta e proteção | Reunir logs e métricas de um servidor |
| Fleet | Gerenciar políticas e agentes pela interface do Kibana | Distribuir uma política para vários agentes |

Fleet Server participa da comunicação de gerenciamento dos agentes. O tráfego de dados segue o output configurado; não é necessário enviar os eventos através do Kibana. [Fleet e Elastic Agent](https://www.elastic.co/docs/reference/fleet).

Um fluxo possível é:

```text
Aplicação → arquivo de log → coletor → Elasticsearch ← Kibana ← navegador
                                         ↑
                                 aplicação via API
```

Logstash é opcional: sua presença depende das necessidades de processamento e integração. Também é possível enviar documentos diretamente pela API do Elasticsearch.

Kibana é uma aplicação web com interface de usuário e serviço de backend. Além de gráficos, permite configurar vários recursos do Stack. A aplicação que utiliza a busca pode consultar o Elasticsearch diretamente.

## 1.4 Casos de uso e formas de implantação

**Busca:** pesquisa textual, filtros, agregações e recursos de busca vetorial e semântica.

**Observabilidade:** investigação de logs, métricas e traces para compreender o comportamento de sistemas.

**Segurança:** análise e investigação de eventos e ameaças com os recursos do Elastic Security.

| Implantação | Quem administra a infraestrutura |
|---|---|
| Self-managed | Sua equipe instala e opera os componentes; é o cenário deste laboratório |
| Elastic Cloud Hosted | Serviço gerenciado de deployments |
| Elastic Cloud Serverless | Serviço com operação e capacidade abstraídas; não se escolhe a versão como neste laboratório |
| Elastic Cloud Enterprise — ECE | Plataforma para sua organização gerenciar deployments em sua infraestrutura |
| Elastic Cloud on Kubernetes — ECK | Operador para gerenciar recursos Elastic em Kubernetes |

ECE é um produto de orquestração; não deve ser apresentado simplesmente como um plano superior do Elastic Cloud Hosted. [Opções de implantação](https://www.elastic.co/docs/deploy-manage).

## 1.5 Licenciamento e recursos disponíveis

A licença do código-fonte e o nível de assinatura que habilita funcionalidades são assuntos diferentes.

Partes gratuitas do código-fonte do Elasticsearch e Kibana têm opções de licença AGPLv3, SSPL e ELv2, conforme o arquivo. A distribuição oficial padrão continua sob **Elastic License 2.0**. Portanto, evite afirmar que todos os componentes, arquivos e recursos do Stack possuem a mesma licença. [FAQ oficial de licenciamento](https://www.elastic.co/pricing/faq/licensing).

Para as atividades básicas de instalação, autenticação, indexação e busca destes módulos, utilizaremos os recursos gratuitos da distribuição. Não é necessário ativar uma avaliação paga para iniciar o laboratório. Recursos de módulos posteriores, especialmente certos recursos de machine learning, exigem conferir os requisitos na [matriz de assinaturas](https://www.elastic.co/subscriptions).

Não memorize uma tabela comercial antiga: confira o recurso e o tipo de implantação na matriz vigente antes da aula correspondente.

## 1.6 Conceitos essenciais

| Conceito | Significado |
|---|---|
| Documento | Unidade de informação representada em JSON |
| Campo | Atributo do documento, como `mensagem`, `status` ou `data` |
| Índice | Coleção lógica de documentos com configurações e mapping |
| Mapping | Definição dos campos e de como seus valores serão tratados |
| Nó | Processo Elasticsearch em execução |
| Cluster | Conjunto de nós que cooperam e compartilham o estado do cluster |
| Shard primário | Partição de um índice |
| Réplica | Cópia de um shard primário, alocada em outro nó |
| Segmento | Estrutura de armazenamento e pesquisa do Lucene dentro de um shard |
| API REST | Interface HTTP utilizada por aplicações e ferramentas para acessar o Elasticsearch |
| TLS | Proteção criptográfica das conexões |

Um mesmo `cluster.name` é necessário para os nós deste laboratório, mas **não basta para uni-los**. Também precisamos de descoberta, conectividade e confiança entre certificados. Cada nó terá um `node.name` diferente.

A indexação torna a informação pesquisável. A busca do Elasticsearch é **quase em tempo real**: o refresh torna alterações visíveis às pesquisas. Isso não significa que todo documento seja pesquisável imediatamente após a confirmação de escrita. [Near real-time search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search).

Uma réplica ajuda na disponibilidade, mas não substitui um snapshot. Uma exclusão válida também se propaga para as réplicas.

## 1.7 Preparação para a prática

Utilizaremos Linux, um usuário administrativo com `sudo` e o usuário de serviço `elastic`. São identidades do sistema operacional. O usuário **`elastic` do Elasticsearch** é outra identidade, autenticada pela aplicação, mesmo tendo o mesmo nome.

No terminal Linux, execute: