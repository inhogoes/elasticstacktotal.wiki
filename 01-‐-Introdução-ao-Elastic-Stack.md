## **1.1 - História, evolução e futuro**

O Elastic Stack, anteriormente conhecido como ELK Stack, é uma coleção de produtos da Elastic, empresa com origem nos Estados Unidos e nos Países Baixos, que oferece software autogerenciado e serviços gerenciados em nuvem (SaaS). Os componentes têm condições de licenciamento próprias, detalhadas na seção 1.4. Ele utiliza pesquisa, fontes de dados, registros, padrões de observação e análises de desempenho que, juntos, formam uma solução poderosa para busca e análise de dados. A evolução do Elastic Stack tem sido notável, com a adição de novos produtos e recursos ao longo dos anos. O futuro do Elastic Stack é promissor, com a Elastic continuamente inovando e expandindo suas ofertas de produtos.

## **1.1.1 - A História por Trás do Elasticsearch: Do Armazenamento de Receitas à Gigante da Indexação**

O Elasticsearch é uma das soluções de indexação de dados mais utilizadas no mercado de tecnologia e teve um início humilde e inesperado. Sua história está intrinsecamente ligada à trajetória de seu fundador, Shay Banon, um empreendedor e desenvolvedor apaixonado por tecnologia.

## **1.1.2 O Início:**

Ao trabalhar em uma aplicação de receitas para sua esposa, Shay Banon buscou uma maneira de armazenar e pesquisar informações e desenvolveu o Compass, disponibilizado em 2005. Em 2009 começou a desenvolver um novo projeto, que viria a ser o Elasticsearch. Utilizando a linguagem de programação Java e a biblioteca Apache Lucene, Banon desenvolveu um protótipo que permitia buscas rápidas e precisas em grandes volumes de dados textuais.

## **1.1.3 O Nascimento do Elasticsearch:**

Impressionado com o potencial da tecnologia, Banon decidiu torná-la pública em 2010, sob o nome de Elasticsearch. A solução rapidamente ganhou popularidade entre a comunidade de desenvolvedores, atraindo a atenção de empresas que buscavam uma alternativa mais flexível e escalável aos tradicionais bancos de dados relacionais.

## **1.1.4 Evolução e Crescimento:**

Em 2012, Shay Banon, Steven Schuurman, Uri Boness e Simon Willnauer fundaram a empresa que se tornou a Elastic, responsável pelo desenvolvimento e comercialização do Elasticsearch. A empresa rapidamente se tornou líder no mercado de soluções de busca e análise de dados, com o Elasticsearch sendo utilizado por milhares de empresas em todo o mundo.

**Linha do tempo para fixação:** Compass em 2005; início do desenvolvimento do Elasticsearch em 2009; disponibilização pública em 2010; fundação da empresa em 2012. A história da aplicação de receitas é anterior ao lançamento do Elasticsearch. [Relato de Shay Banon](https://www.elastic.co/blog/licensing-change) e [linha do tempo oficial](https://www.elastic.co/celebrating-lucene/).

## **1.1.5 Fatores de Sucesso:**

Além da evolução dos produtos, a adoção do Elastic Stack está relacionada à integração entre coleta, processamento, busca e visualização. Para compreender essa proposta, pense em uma aplicação de comércio eletrônico: a mesma plataforma pode apoiar a busca de produtos, a investigação de erros e a análise de eventos de segurança, com modelos de dados e acessos adequados a cada uso.

## **1.1.6 O sucesso do Elasticsearch pode ser atribuído a diversos fatores, entre eles:**

* **Código Aberto:** A natureza open-source da plataforma permitiu que uma comunidade vibrante de desenvolvedores contribuísse para seu desenvolvimento e aprimoramento.
* **Flexibilidade e Escalabilidade:** O Elasticsearch oferece uma arquitetura altamente flexível e escalável, capaz de lidar com grandes volumes de dados em quase tempo real.
* **Facilidade de Uso:** O Kibana oferece uma interface gráfica intuitiva que facilita o gerenciamento e a análise dos dados.
* **Ampla Gama de Recursos:** O Elasticsearch oferece uma ampla gama de recursos, como buscas complexas, agregações de dados, machine learning e anomaly detection.

**Complemento para a versão 9.5.3:** além da busca textual, o ecossistema permite trabalhar com busca vetorial e semântica. Isso amplia as possibilidades de localizar conteúdo por significado. A escolha do modelo, os recursos de processamento e as condições de licença devem ser considerados antes do laboratório; instalar o Stack não disponibiliza automaticamente qualquer modelo de IA.

## 1.1.7 **Aplicações:**

O Elasticsearch é utilizado em diversos setores, como:

* **Tecnologia da Informação:** Monitoramento de infraestrutura, gerenciamento de logs, análise de segurança
* **Finanças:** Detecção de fraudes, análise de risco, compliance
* **Varejo:** Personalização de experiências, análise de comportamento do consumidor, otimização de campanhas de marketing
* **Saúde:** Análise de dados médicos, pesquisa clínica, monitoramento de pacientes

**Evolução:**

![image](https://github.com/user-attachments/assets/5ff5e6b1-cee9-47e8-8758-751d41a26cda)

## **1.2 Fundadores do Elasticsearch, Logstash e Kibana**

## **1.2.1 Elasticsearch**

O Elasticsearch foi criado por Shay Banon. Antes de desenvolver o Elasticsearch, Banon criou o Compass, um motor de busca baseado em Lucene que tinha limitações em termos de escalabilidade. A experiência com o Compass inspirou Banon a criar uma solução mais robusta, escalável e distribuída, levando ao desenvolvimento do Elasticsearch em 2010. Shay Banon é frequentemente reconhecido como o fundador do Elasticsearch e, posteriormente, da Elastic.

Apenas como forma de aprimorar o entendimento sobre o que é um motor de busca, uma breve explicação:

Motores de busca têm como objetivo encontrar informações diversas. Geralmente, levam em consideração a natureza da informação e utilizam indexação e critérios de relevância para localizar e ordenar resultados. Os rastreadores de dados (crawlers) têm outra função: coletar conteúdo que poderá ser indexado e pesquisado. Um motor de busca pode integrar-se a um crawler, mas os dois termos não são sinônimos. Para relacionar com serviços conhecidos: Google, Bing e Yahoo ajudam a ilustrar a experiência de pesquisar informações na web. O material histórico também citava Ask, AOL, Go e Live; essa lista representa a evolução desses serviços, não um ranking atual. O Elasticsearch permite construir busca para seus próprios dados e aplicações.

Até mesmo profissionais experientes têm dificuldades em entender este conceito.

![image](https://github.com/user-attachments/assets/8ee8eb01-e90b-4787-95db-a26c7a513c48)

- Produtos da Elasticsearch - Parte 1

![image](https://github.com/user-attachments/assets/ba271f9c-0ac1-4dd8-a225-2240b4e2cf49)

- Produtos da Elasticsearch - Parte 2

![image](https://github.com/user-attachments/assets/dfe96e1f-7e8c-4057-b589-949b36609a3e)

- Produtos da Elasticsearch - Parte 3

![image](https://github.com/user-attachments/assets/6e97a4c0-91f1-4fe1-94ef-c040c612b8e0)

- Produtos da Elasticsearch - Parte 4

![image](https://github.com/user-attachments/assets/72accafa-00e9-49f3-a9ec-364bddeaca69)

- Arquitetura Básica

![image](https://github.com/user-attachments/assets/d746c43b-4dcd-400a-919e-e71ec22039f2)

## Minha homenagem 

![image](https://github.com/user-attachments/assets/51529c9a-f84d-410f-ae0b-adde5c83f7e6)

## **1.2.2 Logstash**

Logstash foi criado por Jordan Sissel. Jordan iniciou o Logstash como um projeto para facilitar a gestão e o processamento de logs. O Logstash foi inicialmente desenvolvido para ser uma ferramenta independente, mas sua integração com o Elasticsearch e o Kibana acabou se tornando uma parte crucial do Elastic Stack, oferecendo uma solução abrangente para o processamento e análise de logs.

## **1.2.3 Kibana**

Kibana foi criado por Rashid Khan. Inicialmente desenvolvido como uma interface de usuário para visualizar logs indexados pelo Logstash no Elasticsearch, o Kibana rapidamente evoluiu para se tornar uma plataforma poderosa de visualização e análise de dados. O projeto ganhou tração significativa e evoluiu junto ao ecossistema Elastic, tornando-se um componente essencial do que agora é conhecido como Elastic Stack.

## **1.2.4 Fundadores da Elastic BV**

A Elastic BV foi oficialmente fundada por Shay Banon, Uri Boness, Steven Schuurman e Simon Willnauer.

- **Shay Banon**: Além de ser o criador do Elasticsearch, Banon assumiu o papel de CEO na Elastic, guiando a visão e o desenvolvimento da empresa.

- **Uri Boness**: Uri teve um papel fundamental no desenvolvimento inicial do Elasticsearch e na formação da empresa, contribuindo com sua experiência em tecnologias de busca e análise.

- **Steven Schuurman**: Co-fundador e o primeiro CEO da Elastic, Schuurman teve um papel crucial na estratégia empresarial e no crescimento inicial da companhia.

- **Simon Willnauer**: Um dos contribuidores principais do Apache Lucene, Simon trouxe sua expertise técnica para o Elasticsearch e a Elastic, ajudando a moldar a tecnologia subjacente.

Juntos, esses fundadores criaram uma empresa que se tornou sinônimo de busca e análise de dados, oferecendo um conjunto de ferramentas amplamente utilizado por desenvolvedores e empresas ao redor do mundo.

## **1.3 - Produtos que compõem o Elastic Stack**

## **1.3.1 Elasticsearch**

O Elasticsearch é um mecanismo de busca e análise distribuído, projetado para lidar com grandes volumes de dados em quase tempo real. Utiliza uma estrutura baseada em documentos, que são indexados e podem ser pesquisados com uma linguagem de consulta própria. Suporta operações complexas de busca, incluindo filtragem, agregação de dados e análises textuais. A escalabilidade e a capacidade de recuperação são pontos fortes do Elasticsearch, permitindo que ele distribua dados e consultas em vários nós para garantir desempenho e disponibilidade.

Nunca esqueça:

A indexação de documentos é um processo que tem como objetivo identificar e, consequentemente, possibilitar que o conteúdo desse documento possa ser descrito. Seu objetivo principal sempre será a localização e a recuperação desse documento.

**Como isso aparece na prática:** um documento JSON representa uma informação, como um evento de aplicação:

```json
{
  "servico": "checkout",
  "nivel": "ERROR",
  "mensagem": "Falha ao confirmar pagamento",
  "duracao_ms": 850
}
```

Depois de indexado, podemos pesquisar a mensagem, filtrar pelo serviço e calcular métricas sobre `duracao_ms`. O mapping determina como os campos serão interpretados; por exemplo, texto analisado para pesquisa e número para cálculos. Mapping dinâmico não significa ausência de esquema.

**Quase em tempo real:** uma escrita confirmada não implica visibilidade imediata em uma pesquisa. O refresh torna as alterações pesquisáveis. Esse detalhe será importante quando indexarmos um documento e o pesquisarmos logo em seguida. [Refresh e busca](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search).

**Linguagens de consulta:** Query DSL utiliza JSON para expressar consultas; KQL é utilizada para filtrar dados em interfaces do Kibana; ES|QL permite filtrar, transformar e agregar com comandos encadeados por `|`. São interfaces diferentes, não nomes intercambiáveis. [Linguagens do Elastic](https://www.elastic.co/docs/explore-analyze/query-filter/languages).

Exemplo conceitual de ES|QL, para um índice `eventos-aplicacao` que tenha os campos `servico` como `keyword` e `duracao_ms` como numérico:

```esql
FROM eventos-aplicacao
| STATS duracao_media = AVG(duracao_ms) BY servico
| SORT duracao_media DESC
```

Leia da primeira para a última linha: selecionar a origem, calcular a média por serviço e ordenar os resultados. O índice precisa existir para executar a consulta; a criação e ingestão serão trabalhadas nos laboratórios. [Referência ES|QL](https://www.elastic.co/docs/reference/query-languages/esql).

## **1.3.2 Kibana**

Kibana é uma interface de usuário gráfica para visualização de dados armazenados no Elasticsearch. Permite aos usuários criar e compartilhar dashboards dinâmicos, que exibem gráficos e visualizações variadas para analisar e interpretar grandes volumes de dados. O Kibana oferece recursos como descoberta de dados, visualização e gerenciamento do Elastic Stack, facilitando o entendimento e a apresentação dos dados de forma intuitiva.

É importante ressaltar que o Kibana é uma aplicação web com interface de usuário (front-end) e serviço de backend; conforme já apresentado, oferece visualização de dados e também recursos de exploração e administração do Elastic Stack.

**Na rotina do aluno:** Discover ajuda a explorar eventos; Lens e Dashboards ajudam a construir visualizações; Dev Tools oferece a Console para chamadas de API. Uma aplicação desenvolvida por sua equipe pode consultar diretamente o Elasticsearch. O Kibana não é uma passagem obrigatória para toda consulta.

## **1.3.3 Beats**

Beats é uma plataforma de agentes leves de envio de dados que podem ser instalados em servidores para coletar diferentes tipos de dados operacionais, como logs, métricas e tráfego de rede. Cada Beat é projetado para uma finalidade específica, e os dados coletados podem ser enviados diretamente para o Elasticsearch ou para o Logstash para processamento adicional. O Beats simplifica a coleta de dados de vários pontos da infraestrutura e sua centralização no Elasticsearch.

Os agentes leves de envio de dados são softwares que têm como objetivo a coleta e a transmissão de informações de um sistema para outro. Esse processo é executado de forma otimizada, visando a diminuição do uso de recursos.

**Complemento: Elastic Agent e Fleet.** Além dos Beats, o Elastic Agent permite executar integrações de coleta e proteção. Fleet, no Kibana, centraliza o gerenciamento de políticas e agentes; Fleet Server participa da comunicação de gerenciamento. Beats continuam sendo coletores especializados e sua escolha depende das necessidades da integração. [Fleet e Elastic Agent](https://www.elastic.co/docs/reference/fleet).

Uma política define o que o agente deve executar. Alterar a política não é o mesmo que consultar os dados já indexados: gerenciamento de agentes e análise dos eventos são atividades distintas.

## **1.3.4 Logstash**

Logstash é um pipeline de processamento de dados que coleta, transforma e envia dados para um destino configurado, como o Elasticsearch. Suporta uma vasta gama de inputs, filters e outputs, permitindo aos usuários enriquecer, limpar e transformar dados de diversas fontes antes de armazená-los. O Logstash é extensivamente utilizado para análise de logs, permitindo a extração de insights valiosos de dados brutos.

**Exemplo do fluxo:** um input lê eventos; um filter extrai ou transforma campos; um output envia o resultado ao destino. Nem todo cenário precisa de Logstash: alguns coletores enviam diretamente ao Elasticsearch, que também oferece ingest pipelines. A escolha depende do processamento necessário e das fontes de dados.

```text
Aplicação → coletor → Logstash (quando necessário) → Elasticsearch
                                                       ↑
                                                     Kibana
```

O desenho resume um fluxo possível de dados e acesso. Não representa uma dependência obrigatória entre todos os componentes.

## **1.3.5 Elastic Observability**

Elastic Observability é uma solução unificada que combina logs, métricas e rastreamento de aplicações, permitindo aos usuários monitorar e analisar o desempenho de suas infraestruturas e aplicações em tempo real. A integração entre o Elasticsearch, Kibana, Beats e APM (Application Performance Monitoring) possibilita uma visão abrangente e detalhada dos ambientes monitorados, facilitando a detecção e a solução de problemas.

**Exemplo para discussão:** um aumento de latência aparece nas métricas; os traces ajudam a identificar a etapa lenta de uma requisição; os logs registram eventos e mensagens relacionados à falha. Correlacionar essas informações ajuda a compreender a causa, em vez de apenas observar o sintoma. A disponibilidade dessa correlação depende de instrumentação e dados consistentes.

## **1.3.6 Elastic Security**

Elastic Security oferece recursos avançados para prevenir, detectar e responder a ameaças cibernéticas. Com a integração de machine learning, análise de comportamento e inteligência de ameaças, fornece uma plataforma abrangente para proteger contra ataques e vulnerabilidades. O Elastic Security integra-se perfeitamente ao Elastic Stack, permitindo a utilização de dados de logs, rede e endpoints para uma visão holística da segurança.

**Distinção importante:** os recursos de autenticação, autorização e TLS protegem o acesso ao próprio Stack. Elastic Security é a solução de análise, detecção e resposta a ameaças. Ativar segurança no Elasticsearch não equivale a configurar automaticamente todos os recursos de detecção da solução.

## **1.3.7 Elastic Cloud Enterprise (ECE)**

Elastic Cloud Enterprise é uma solução que permite implantar, gerenciar e escalar deployments Elastic na infraestrutura administrada pela organização, conforme os requisitos de suporte do produto. Com o ECE, os usuários podem criar, gerenciar e monitorar clusters do Elasticsearch e Kibana em uma plataforma centralizada, simplificando a operacionalização e o gerenciamento de ambientes Elastic em grande escala.

## **1.3.8 Elastic Cloud on Kubernetes (ECK)**

Elastic Cloud on Kubernetes é uma solução orquestrada que simplifica a implantação, gestão e escalonamento do Elastic Stack em ambientes Kubernetes. O ECK estende o Kubernetes com operadores customizados para gerenciar recursos do Elastic Stack, automatizando tarefas como deployment, upgrades e configuração de clusters Elasticsearch e Kibana, aproveitando a flexibilidade e a portabilidade do Kubernetes.

Essas são as principais ferramentas e soluções oferecidas pelo Elastic Stack, cada uma desempenhando um papel crucial na coleta, processamento, análise e visualização de dados em larga escala.

**Formas de implantação:** neste treinamento instalaremos os componentes em Linux, no modelo self-managed. No Elastic Cloud Hosted, a Elastic gerencia deployments; no Serverless, mais aspectos da operação são abstraídos. ECE e ECK são opções de orquestração para contextos próprios. Por isso, comandos de binários, portas e escolha de versão do nosso laboratório não se aplicam literalmente a toda modalidade. [Implantação e gerenciamento](https://www.elastic.co/docs/deploy-manage).

## **1.4 - Licenças da Elastic e Subscrições**

A Elastic NV, empresa por trás do Elastic Stack, historicamente utilizou a licença Apache 2.0 para muitos de seus produtos, incluindo Elasticsearch e Kibana. Isso permitiu que a comunidade e as empresas usassem, modificassem e distribuíssem seu código de forma bastante livre.

## **1.4.1 Mudança de Licenciamento em 2021**

Em janeiro de 2021, a Elastic anunciou uma mudança significativa em seu modelo de licenciamento. O código do Elasticsearch e do Kibana antes coberto pela Apache 2.0 passou a ser disponibilizado sob opções de Elastic License e Server Side Public License (SSPL). A Elastic License 2.0 foi anunciada em fevereiro de 2021. Essa mudança foi feita para restringir provedores de cloud, como a Amazon Web Services (AWS), de oferecer esses produtos como um serviço sem colaborar com a Elastic.

A Elastic License 2.0 permite uso, modificação e distribuição, com restrições específicas: oferta como serviço hospedado ou gerenciado que exponha parte substancial das funcionalidades, contorno de mecanismos de licença e remoção de avisos de licença e direitos. A SSPL estabelece condições próprias para disponibilização como serviço, incluindo obrigações de disponibilizar código do serviço. Os textos das licenças e seus exemplos devem orientar a interpretação, pois as duas licenças não são equivalentes.

**Atualização de 2024 em diante:** a AGPLv3 foi acrescentada como opção para partes gratuitas do código-fonte do Elasticsearch e Kibana, junto às opções SSPL e ELv2 aplicáveis. A distribuição oficial padrão permanece sob ELv2; não houve retorno geral à Apache 2.0. A licença de cada componente ou arquivo deve ser conferida separadamente. [FAQ oficial de licenciamento](https://www.elastic.co/pricing/faq/licensing).

## **1.5 Briga Jurídica com a AWS**

A mudança nas licenças foi, em parte, uma resposta à competição entre a Elastic e a AWS. A AWS oferecia o Amazon Elasticsearch Service, um serviço gerenciado baseado no Elasticsearch, o que causou tensões entre as duas empresas. A Elastic acusou a AWS de se aproveitar do Elasticsearch, monetizando o produto sem contribuir adequadamente para o seu desenvolvimento.

A AWS respondeu à mudança de licenciamento criando o OpenSearch, um fork do Elasticsearch e Kibana, que continua sob a licença Apache 2.0. O OpenSearch é mantido pela AWS e pela comunidade, permitindo que usuários e fornecedores de serviços em nuvem tenham uma alternativa ao Elasticsearch sem as restrições das novas licenças da Elastic.

Essa disputa destaca as complexidades do mundo do software de código aberto e como as empresas navegam na monetização enquanto equilibram as contribuições e o uso comunitário. A decisão da Elastic de alterar suas licenças gerou debates na comunidade sobre open source, governança de projetos e sustentabilidade de modelos de negócios baseados em código aberto.

Aqui está a tabela histórica do treinamento, resumindo licenças e modelos de subscrição apresentados naquela edição. Ela foi preservada para manter o material e deve ser lida junto às atualizações abaixo:

![image](https://github.com/user-attachments/assets/aae5ce98-b8e4-4661-b402-42f25e58874b)

- **Elastic Stack Basic**: Gratuito, oferece recursos essenciais do Elastic Stack, incluindo os necessários para os laboratórios iniciais. Não habilita automaticamente todas as funcionalidades premium.
- **Elastic Stack Gold**: Referência histórica do material, associada a recursos adicionais e suporte técnico. Para novas contratações self-managed, não deve ser apresentada como oferta atual; confira a matriz vigente e as condições de contratos existentes.
- **Elastic Stack Platinum/Enterprise**: Assinaturas com recursos avançados e condições de suporte específicas, incluindo determinadas funcionalidades de machine learning. Alertas, relatórios e segurança possuem recursos distribuídos entre níveis; confira cada funcionalidade na matriz de assinaturas. Na matriz self-managed consultada nesta revisão, Platinum é indicado para clientes existentes; não o apresente como opção geral para novas contratações.
- **Elastic Cloud Standard**: Nível de assinatura do serviço gerenciado, sujeito à oferta e às condições vigentes do Elastic Cloud. Não deve ser confundido com o produto ECE.
- **Elastic Cloud Enterprise (ECE)**: Produto de orquestração para administrar deployments Elastic em infraestrutura própria ou contratada. Não é simplesmente uma versão mais avançada do serviço Elastic Cloud Hosted.

Essa estrutura de licenciamento permite que a Elastic atenda a uma ampla gama de usuários, desde indivíduos e pequenas empresas que podem se beneficiar da versão Basic gratuita até grandes organizações que necessitam de recursos avançados e suporte abrangente conforme os níveis de assinatura e as condições de contratação aplicáveis, incluindo Platinum e Enterprise. Gold permanece como referência histórica nesta página.

**Como usar isso no curso:** diferencie licença do código-fonte, assinatura de funcionalidades e suporte comercial. Para os módulos 1 e 2, os recursos básicos de instalação, autenticação e busca não exigem iniciar um trial. Antes dos módulos avançados, confira a funcionalidade específica e a modalidade de implantação na [matriz oficial de assinaturas](https://www.elastic.co/subscriptions).

## **1.6 - Termos e definições**

**Análise de Dados:**\
Processo de inspeção, limpeza e modelagem de dados para descobrir informações úteis, apoiar decisões e identificar padrões.

**Indexação de Dados:**\
Método de organizar dados para facilitar o acesso e a busca eficiente em grandes volumes de informações.

**Java:**\
Linguagem de programação de alto nível, orientada a objetos, amplamente utilizada no desenvolvimento de aplicações web, móveis e corporativas.

**Biblioteca Apache Lucene:**\
Biblioteca de código aberto em Java para a indexação e busca de textos, proporcionando suporte a pesquisas em documentos e sistemas de informação.

**Open Source:**\
Software distribuído sob uma licença open source, que concede direitos de uso, estudo, modificação e redistribuição conforme suas condições. Código-fonte publicamente acessível, por si só, não torna uma licença open source.

**Motor de Busca:**\
Sistema que permite a pesquisa e recuperação de informações armazenadas em um banco de dados ou na internet, utilizando algoritmos para ordenar resultados.

**Logstash:**\
Ferramenta de processamento de dados em tempo real que coleta, transforma e envia logs e eventos para um armazenamento de dados, como Elasticsearch.

**Kibana:**\
Interface de visualização de dados que permite explorar e interagir com dados armazenados no Elasticsearch, oferecendo dashboards e gráficos.

**Gestão de Logs:**\
Prática de coletar, armazenar, analisar e monitorar logs de sistemas e aplicações para identificar problemas e melhorar a performance.

**Elastic BV:**\
Denominação jurídica presente na história da empresa; a sigla BV, nesse contexto, não significa Business Value.

**Business Value (Valor de Negócio):**\
Valor agregado que uma organização obtém ao usar soluções da Elastic, como melhorias na eficiência e na capacidade de resposta.

**Mecanismo de Busca:**\
Conjunto de algoritmos e processos que permite a busca e a recuperação de informações em um sistema de dados.

**Escalabilidade:**\
Capacidade de um sistema ou rede de aumentar sua capacidade e performance ao adicionar recursos, como hardware ou software.

**Dashboards:**\
Interfaces visuais que exibem dados e métricas em tempo real, permitindo monitoramento e análise rápida de informações.

**Beats:**\
Coletores de dados leves desenvolvidos pela Elastic, que enviam dados para o Logstash ou Elasticsearch.

**Elastic Observability:**\
Conjunto de ferramentas e práticas da Elastic para monitorar e visualizar a performance de aplicações e sistemas em tempo real.

**Elastic Cloud Enterprise(ECE):**\
Plataforma que permite gerenciar múltiplas instâncias do Elastic Stack em ambientes de nuvem, facilitando a operação em larga escala.

**Elastic Cloud on Kubernetes(ECK):**\
Solução que permite implantar e gerenciar o Elastic Stack em ambientes Kubernetes, aproveitando a orquestração de contêineres.

**Documento:**\
Unidade de informação representada em JSON. Um evento, produto ou cadastro pode ser representado por um documento.

**Índice:**\
Coleção lógica de documentos, acompanhada de configurações e mapping. A analogia com uma tabela relacional ajuda no início, mas não estabelece equivalência completa entre os modelos.

**Mapping:**\
Define os campos e seus tipos. `text` permite análise textual; `keyword` representa valores para correspondência exata, agrupamento e ordenação, conforme a configuração.

**Cluster e Nó:**\
Um nó é um processo Elasticsearch. Um cluster reúne nós que cooperam. Três processos na mesma VM continuam compartilhando os recursos e o risco de falha dessa máquina.

**Shard e Réplica:**\
Um shard é uma partição de um índice. Uma réplica é uma cópia de um shard primário, alocada em outro nó. A quantidade de nós não define automaticamente a quantidade de réplicas de cada índice.

**Snapshot:**\
Recurso de backup para recuperação. Réplicas acompanham o estado corrente, inclusive exclusões; não substituem snapshots.

**Busca semântica:**\
Busca que utiliza representações do significado para recuperar conteúdo relevante. No Elasticsearch, `semantic_text` integra campos textuais a um endpoint de inferência para gerar embeddings. Seu funcionamento depende da configuração e disponibilidade desse serviço. [Busca com semantic_text](https://www.elastic.co/docs/solutions/search/semantic-search/semantic-search-semantic-text).

**Verificação de entendimento antes do módulo 2:**

1. Qual componente armazena e pesquisa os documentos?
2. Qual é a diferença entre o papel de um coletor, do Logstash e do Kibana?
3. Por que três nós na mesma VM não protegem contra a perda dessa VM?
4. Uma réplica substitui o backup?
5. Licença de código-fonte e assinatura de funcionalidades são a mesma coisa?

**Respostas esperadas:** Elasticsearch; coletar, processar e explorar/visualizar dados; os processos compartilham o host; não; não. Relacione cada resposta ao fluxo apresentado antes de iniciar a instalação.
