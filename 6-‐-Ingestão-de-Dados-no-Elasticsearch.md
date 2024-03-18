### 6.1 - Fundamentos da Ingestão de Dados no Elasticsearch 

A ingestão de dados é um aspecto crucial do uso do Elasticsearch, permitindo que você colete, enriqueça, transforme e indexe seus dados de várias fontes. Várias ferramentas podem ser usadas para esse fim, cada uma com suas particularidades: Ingest Pipelines, Beats, Elastic Agent e Logstash.

#### Ingest Pipelines

![Ingest Pipeline](https://cdn.vidyard.com/thumbnails/owVvu8_KQD1sOy2Z-D2KLw/b3192101fc5b4e186425f3.jpg)

O Ingest Pipeline é um recurso do Elasticsearch que permite definir uma série de processadores que transformam, enriquecem ou manipulam dados antes de serem indexados. Esses pipelines são executados no momento da indexação, diretamente no nó do Elasticsearch, proporcionando uma maneira conveniente e eficiente de pré-processar os dados.

- **Funcionalidades**: Pode incluir a remoção de campos desnecessários, conversão de formatos de data, extração de partes de strings, entre outras transformações.
- **Aplicabilidade**: Ideal para transformações leves e quando não se necessita de um processamento externo complexo.

#### Beats

![Beats ](https://www.elastic.co/guide/en/beats/libbeat/current/images/beats-platform.png)

Beats são agentes leves de envio de dados que são instalados nas máquinas para coletar dados e enviá-los diretamente para o Elasticsearch ou para o Logstash para processamento adicional. Existem vários Beats para diferentes propósitos, como Filebeat para logs, Metricbeat para métricas, Packetbeat para tráfego de rede, etc.

- **Funcionalidades**: Cada Beat é projetado para uma fonte de dados específica, coletando dados e metadados relevantes.
- **Aplicabilidade**: Útil quando você deseja coletar dados diretamente das fontes sem transformações complexas.

#### Elastic Agent

![Elastic Agent ](https://miro.medium.com/v2/resize:fit:2000/1*jlpgBjXK8Yr3pu44J6u2eQ.png)

O Elastic Agent é uma ferramenta mais recente e unificada para observabilidade e segurança, podendo gerenciar vários Beats e integrar-se com o Fleet para gerenciamento centralizado. O Elastic Agent simplifica a coleta, transformação e envio de dados para o cluster do Elasticsearch.

- **Funcionalidades**: Oferece uma maneira unificada de implantar e gerenciar a coleta de dados em sua infraestrutura, podendo substituir o uso de múltiplos Beats.
- **Aplicabilidade**: Ideal para cenários onde é necessário uma solução de ingestão e gestão mais holística e integrada.

#### Logstash

![Logstash e Seus Pipelines](https://www.elastic.co/guide/en/logstash/current/static/images/basic_logstash_pipeline.png)

Logstash é uma ferramenta robusta de ingestão de dados que pode coletar, transformar e enviar dados para o Elasticsearch. Diferentemente dos Beats, o Logstash oferece uma ampla variedade de plugins de entrada, filtros e saídas, permitindo processamentos mais complexos e transformações de dados.

- **Funcionalidades**: Pode filtrar, analisar e transformar dados de diversas formas, com uma vasta gama de plugins disponíveis.
- **Aplicabilidade**: Recomendado para situações em que é necessário um processamento de dados mais complexo ou quando se trabalha com uma variedade mais ampla de fontes de dados.

#### Relacionamento entre as Ferramentas

- **Beats e Elastic Agent**: Direcionados para a coleta rápida e eficiente de dados de várias fontes, com o Elastic Agent oferecendo uma abordagem mais unificada e gerenciável.
- **Logstash e Ingest Pipelines**: Enquanto o Logstash é adequado para processamentos mais pesados e complexos, os Ingest Pipelines oferecem uma solução mais leve e direta dentro do próprio Elasticsearch.
- **Integração**: Todos esses componentes podem ser combinados de várias maneiras, dependendo dos requisitos específicos de ingestão, processamento e análise de dados.

Possíveis arquiteturas: 

![Beats Only](https://www.elastic.co/guide/en/logstash/current/static/images/deploy1.png)

![Hibrida ](https://www.golinuxcloud.com/wp-content/uploads/2020/01/ELK_Stack_component.jpg)

