
## 11.1 Capacity Plan no ELasticsearch

O Capacity Plan no Elasticsearch refere-se ao planejamento e gerenciamento da capacidade do cluster para garantir que ele atenda às necessidades de desempenho, armazenamento e escalabilidade da aplicação, mesmo com o aumento de dados e consultas ao longo do tempo. Ele é essencial para evitar gargalos e interrupções no serviço.

Principais aspectos do Capacity Plan:
Previsão de Crescimento de Dados:

Estimar o volume de dados que será indexado no Elasticsearch ao longo do tempo.
Considerar o tamanho dos documentos e os índices a serem criados.
Armazenamento:

Calcular o espaço necessário para armazenar os índices, levando em conta a replicação (número de réplicas) e os overheads do Elasticsearch.
Planejar o armazenamento físico disponível nos nós do cluster.
Requisitos de Performance:

Determinar o volume de leituras (consultas) e escritas (indexações) esperadas.
Avaliar latência e throughput necessários para atender às demandas.
Dimensionamento do Cluster:

Decidir o número de nós e seus tipos (master, data, ingest, etc.).
Configurar adequadamente a quantidade de CPUs, memória RAM e armazenamento por nó.
Balancear a quantidade de shards para otimizar a performance.
Redundância e Alta Disponibilidade:

Configurar réplicas para garantir resiliência em caso de falhas.
Garantir que o cluster esteja distribuído em diferentes zonas de falha, se necessário.
Monitoramento e Ajustes Contínuos:

Implementar ferramentas de monitoramento (como Elastic Stack Monitoring, Metricbeat) para acompanhar o desempenho do cluster.
Revisar e ajustar o plano de capacidade conforme o uso e os padrões de crescimento.
Considerações de Custo:

Avaliar os custos de infraestrutura (servidores, cloud, armazenamento) com base nos requisitos de capacidade.
Otimizar o uso do cluster para reduzir custos sem comprometer a performance.
O planejamento da capacidade deve ser revisado periodicamente e ajustado com base em métricas reais do uso do cluster, garantindo a melhor experiência para os usuários e a integridade dos dados.

## 11.2 Tabela de recursos

| **Recurso**                | **Descrição**                                                                                                        | **Importância**                    |
|----------------------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| **Armazenamento**          | Capacidade de disco necessária para armazenar índices e réplicas, considerando o crescimento dos dados.             | Evita falta de espaço no cluster.  |
| **Shards e Réplicas**      | Planejamento do número de shards por índice e o fator de replicação para redundância e distribuição.                | Garante performance e resiliência. |
| **Nó Master**              | Responsável pela coordenação do cluster, gerenciando mudanças na topologia e distribuindo tarefas.                  | Essencial para estabilidade.       |
| **Nó Data**                | Armazena dados e processa consultas. O dimensionamento depende da quantidade de dados e da carga de trabalho.       | Crucial para armazenamento e busca.|
| **Memória RAM**            | Deve ser suficiente para armazenar segmentos frequentemente acessados, melhorando a performance.                   | Reduz latência nas operações.      |
| **CPU**                    | Poder de processamento para indexações e consultas, escalável com o aumento da carga.                              | Impacta diretamente a performance. |
| **Redundância**            | Réplicas e distribuição em diferentes zonas de falha para alta disponibilidade.                                    | Minimiza risco de perda de dados.  |
| **Latência e Throughput**  | Requisitos de desempenho para consultas e indexações (número de operações por segundo e tempo de resposta).        | Garante uma boa experiência.       |
| **Monitoramento**          | Ferramentas como Elastic Stack Monitoring e Metricbeat para acompanhar a saúde e a performance do cluster.         | Permite ajustes e diagnósticos.    |
| **Escalabilidade**         | Capacidade de adicionar mais nós para atender ao aumento de dados ou carga de trabalho.                            | Evita gargalos no crescimento.     |
| **Custo**                  | Planejamento do custo de hardware, cloud e manutenção para balancear orçamento e necessidades.                     | Garante viabilidade econômica.     |


Raiz: Elasticsearch
O núcleo do sistema, representado na raiz da árvore, é o Elasticsearch, que fornece a base para todas as funcionalidades de ingestão, armazenamento, consulta e análise de dados.

Primeira Divisão: Ingestão de Dados e Utilização de Dados
Ingestão de Dados:

Esse ramo representa como os dados entram no sistema.
Conexões iniciais se dividem em:
Logstash: Ferramenta de ETL (Extração, Transformação e Carregamento) que processa e transforma dados antes de enviá-los ao Elasticsearch.
Beats: Agentes leves usados para coletar e enviar dados de log, métricas ou outros tipos diretamente para o Elasticsearch ou via Logstash.
APIs: Permitem que os desenvolvedores enviem dados diretamente por meio de chamadas REST, com controle detalhado sobre o formato e as configurações.
Utilização de Dados:

Este ramo abrange como os dados processados são acessados e utilizados.
Conexões principais incluem:
Busca (Search): Funcionalidade principal de pesquisa.
Análise (Analytics): Processamento de agregações e métricas.
Monitoramento (Monitoring): Ferramentas para monitorar a saúde e o desempenho do cluster.
Subdivisões do Ramo de Ingestão de Dados
Cada método de ingestão (Logstash, Beats, APIs) se ramifica em:

Parsing de Dados: Identificação e segmentação das informações importantes dentro dos dados brutos.
Transformação: Ajuste dos dados para um formato uniforme, aplicação de filtros ou enriquecimento com metadados.
Indexação: Gravação final no Elasticsearch em índices bem estruturados.
Subdivisões do Ramo de Utilização de Dados
Cada funcionalidade de utilização se detalha ainda mais:

Busca (Search):

Busca Full-Text: Pesquisa em textos completos, essencial para grandes volumes de dados não estruturados, como artigos ou logs.
Busca Estruturada: Consultas em dados bem definidos, como números ou categorias.
Análise (Analytics):

Agregações: Agrupamento e análise dos dados em diferentes dimensões, como somatórios, médias ou contagens.
Visualização com Kibana: Ferramenta de visualização para criar dashboards e relatórios dinâmicos.
Monitoramento (Monitoring):

Saúde do Cluster: Verifica o status dos nós, shards e réplicas.
Métricas de Desempenho: Analisa o tempo de resposta, throughput e uso de recursos.
Sequência Lógica

Os dados são enviados ao Elasticsearch por meio de um dos métodos de Ingestão (Logstash, Beats ou APIs).
Após o processamento, os dados são indexados no cluster, onde estão organizados em shards e réplicas.
Os dados podem ser acessados para diferentes propósitos:

Consultas (Full-Text ou Estruturadas).
Análises Avançadas, como agregações.
Visualizações em dashboards.
Monitoramento do desempenho do cluster.

Conceitos: Capacity Plan Elasticsearch

Entendendo a fórmula: 

A fórmula básica para planejar a capacidade (Capacity Plan) de um nó no Elasticsearch, considerando a demanda de carga de ingestão diária, deve levar em conta os seguintes fatores:

Fórmula Básica:

![image](https://github.com/user-attachments/assets/66542472-301b-4625-bf55-adece571ae13)

Onde:

C = Número estimado de nós necessários.
D = Tamanho diário dos dados ingeridos (em GB ou TB).
O = Overhead adicional (gerado por réplicas, metadados e overhead de armazenamento, geralmente de 10% a 20%).
S = Capacidade de armazenamento efetiva por nó (em GB ou TB, considerando o espaço usado para shards primários e réplicas).
R = Fator de replicação (quantidade de réplicas configuradas no cluster, por exemplo, 1 para uma réplica, 2 para duas réplicas).

Passos para Aplicar a Fórmula:
Determinar o Volume Diário de Dados (D):

Estime a quantidade de dados ingeridos no Elasticsearch diariamente, incluindo índices e logs.
Exemplo: 500 GB/dia.
Incluir o Overhead (O):

Considere os metadados, o overhead do Elasticsearch, e o espaço reservado para operações internas.
Exemplo: 20% → 𝑂 = 0.2 

Calcular a Capacidade de Armazenamento por Nó (S):

Estime o espaço disponível em cada nó, descontando o sistema operacional e os limites de utilização.
Exemplo: 2 TB disponíveis por nó.

Definir o Fator de Replicação (R):

Inclua o número de réplicas para redundância e disponibilidade.
Exemplo: Uma réplica →  𝑅 = 2
R=2 (shard primário + 1 réplica).
Aplicar a Fórmula:

Substitua os valores na fórmula para estimar 
𝐶 C, o número de nós necessários.

Exemplo

![image](https://github.com/user-attachments/assets/55722b1e-1cc3-4d91-923c-5768e3319a64)

Nesse caso, a ingestão diária pode ser atendida com um nó, mas seria necessário planejar para picos de carga e crescimento futuro.

Considerações Adicionais:
Capacidade de CPU e Memória:

Além do armazenamento, avalie a carga de processamento (consultas por segundo, agregações) e o uso de memória por nó.
Configure 50% da RAM para a JVM heap e o restante para operações do sistema.
Escalabilidade Horizontal:

Caso a carga aumente, escale horizontalmente adicionando mais nós ao cluster.
Monitoramento Contínuo:

Use ferramentas como Elastic Stack Monitoring para ajustar o Capacity Plan com base no uso real.
Essa abordagem garante que o Elasticsearch atenda às demandas de ingestão diária, mantendo desempenho e resiliência.

Outro exemplo de cenário: 

Para que tenhamos o cálculo do Capacity Plan precisamos identificar os pré-requisitos da base de cálculo 

- Volume diário de dados ingeridos (D) - Quantidade de dados (em GB ou TB) que serão ingeridos no Elasticsearch por dia.
- Overhead adicional (O) - Percentual de overhead (como 10%, 20%) causado por réplicas, metadados e shards.
- Capacidade de armazenamento por nó (S) - Espaço utilizável em cada nó (em GB ou TB).
- Fator de replicação (R) - Número de réplicas para alta disponibilidade.
- Requisitos de performance (opcional) - Consultas por segundo ou operações esperadas por dia.
