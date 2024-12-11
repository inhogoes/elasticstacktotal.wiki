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

## 11.3 Arquitetura

Raiz: Elasticsearch
O núcleo do sistema, representado na raiz da árvore, é o Elasticsearch, que fornece a base para todas as funcionalidades de ingestão, armazenamento, consulta e análise de dados.

Primeira Divisão: Ingestão de Dados e Utilização de Dados

## 11.3.1 Ingestão de Dados:

Esse ramo representa como os dados entram no sistema.

## 11.3.2 Conexões iniciais se dividem em:

- Logstash:

Ferramenta de ETL (Extração, Transformação e Carregamento) que processa e transforma dados antes de enviá-los ao Elasticsearch.
Beats: Agentes leves usados para coletar e enviar dados de log, métricas ou outros tipos diretamente para o Elasticsearch ou via Logstash.

- APIs: 
Permitem que os desenvolvedores enviem dados diretamente por meio de chamadas REST, com controle detalhado sobre o formato e as configurações.

Utilização de Dados:

Este ramo abrange como os dados processados são acessados e utilizados.

**Conexões principais incluem:**

- Busca (Search): Funcionalidade principal de pesquisa.
- Análise (Analytics): Processamento de agregações e métricas.
- Monitoramento (Monitoring): Ferramentas para monitorar a saúde e o desempenho do cluster.
- Subdivisões do Ramo de Ingestão de Dados
- Cada método de ingestão (Logstash, Beats, APIs) se ramifica em:

- Parsing de Dados:
Identificação e segmentação das informações importantes dentro dos dados brutos.

- Transformação:
Ajuste dos dados para um formato uniforme, aplicação de filtros ou enriquecimento com metadados.

- Indexação:
Gravação final no Elasticsearch em índices bem estruturados.
Subdivisões do Ramo de Utilização de Dados
Cada funcionalidade de utilização se detalha ainda mais:

## 11.3.3 Busca (Search):

- Busca Full-Text:
Pesquisa em textos completos, essencial para grandes volumes de dados não estruturados, como artigos ou logs.

- Busca Estruturada:

Consultas em dados bem definidos, como números ou categorias.

## 11.3.4 Análise (Analytics):

- Agregações:

Agrupamento e análise dos dados em diferentes dimensões, como somatórios, médias ou contagens.
Visualização com Kibana: Ferramenta de visualização para criar dashboards e relatórios dinâmicos.
Monitoramento (Monitoring):

- Saúde do Cluster:

Verifica o status dos nós, shards e réplicas.
Métricas de Desempenho: Analisa o tempo de resposta, throughput e uso de recursos.
Sequência Lógica

Os dados são enviados ao Elasticsearch por meio de um dos métodos de Ingestão (Logstash, Beats ou APIs).
Após o processamento, os dados são indexados no cluster, onde estão organizados em shards e réplicas.
Os dados podem ser acessados para diferentes propósitos:

- Consultas (Full-Text ou Estruturadas).
- Análises Avançadas, como agregações.
- Visualizações em dashboards.
- Monitoramento do desempenho do cluster.

11.4 Conceitos: Capacity Plan Elasticsearch

11.4.1 Entendendo a fórmula: 

A fórmula básica para planejar a capacidade (Capacity Plan) de um nó no Elasticsearch, considerando a demanda de carga de ingestão diária, deve levar em conta os seguintes fatores:

## 11.4.2 Fórmula Básica:

![image](https://github.com/user-attachments/assets/66542472-301b-4625-bf55-adece571ae13)

Onde:

C = Número estimado de nós necessários.
D = Tamanho diário dos dados ingeridos (em GB ou TB).
O = Overhead adicional (gerado por réplicas, metadados e overhead de armazenamento, geralmente de 10% a 20%).
S = Capacidade de armazenamento efetiva por nó (em GB ou TB, considerando o espaço usado para shards primários e réplicas).
R = Fator de replicação (quantidade de réplicas configuradas no cluster, por exemplo, 1 para uma réplica, 2 para duas réplicas).

## 11.4.3 Passos para Aplicar a Fórmula:

Determinar o Volume Diário de Dados (D):

Estime a quantidade de dados ingeridos no Elasticsearch diariamente, incluindo índices e logs.
Exemplo: 500 GB/dia.
Incluir o Overhead (O):

Considere os metadados, o overhead do Elasticsearch, e o espaço reservado para operações internas.
Exemplo: 20% → 𝑂 = 0.2 

## 11.4.4 Calcular a Capacidade de Armazenamento por Nó (S):

Estime o espaço disponível em cada nó, descontando o sistema operacional e os limites de utilização.
Exemplo: 2 TB disponíveis por nó.

## 11.4.5 Definir o Fator de Replicação (R):

Inclua o número de réplicas para redundância e disponibilidade.
Exemplo: Uma réplica →  𝑅 = 2
R=2 (shard primário + 1 réplica).

Aplicar a Fórmula:

Substitua os valores na fórmula para estimar 
𝐶 C, o número de nós necessários.

Exemplo

![image](https://github.com/user-attachments/assets/55722b1e-1cc3-4d91-923c-5768e3319a64)

Nesse caso, a ingestão diária pode ser atendida com um nó, mas seria necessário planejar para picos de carga e crescimento futuro.

## 11.5 Considerações Adicionais

## 11.5.1 Capacidade de CPU e Memória:

Além do armazenamento, avalie a carga de processamento (consultas por segundo, agregações) e o uso de memória por nó.
Configure 50% da RAM para a JVM heap e o restante para operações do sistema.
Escalabilidade Horizontal:

Caso a carga aumente, escale horizontalmente adicionando mais nós ao cluster.
Monitoramento Contínuo:

Use ferramentas como Elastic Stack Monitoring para ajustar o Capacity Plan com base no uso real.
Essa abordagem garante que o Elasticsearch atenda às demandas de ingestão diária, mantendo desempenho e resiliência.

## 11.5.2 Outro exemplo de cenário: 

Para que tenhamos o cálculo do Capacity Plan precisamos identificar os pré-requisitos da base de cálculo 

- Volume diário de dados ingeridos (D) - Quantidade de dados (em GB ou TB) que serão ingeridos no Elasticsearch por dia.
- Overhead adicional (O) - Percentual de overhead (como 10%, 20%) causado por réplicas, metadados e shards.
- Capacidade de armazenamento por nó (S) - Espaço utilizável em cada nó (em GB ou TB).
- Fator de replicação (R) - Número de réplicas para alta disponibilidade.
- Requisitos de performance (opcional) - Consultas por segundo ou operações esperadas por dia.

O ratio no contexto de planejamento de capacidade do Elasticsearch refere-se ao fator de multiplicação que determina o impacto da replicação de dados, alocação de shards e requisitos de recursos (como RAM e armazenamento). Compreender como o ratio afeta a escalabilidade é crucial para equilibrar desempenho, armazenamento e custos do sistema.

## 11.5.3 Impacto do Ratio na Escalabilidade

Volume de Dados e Requisitos de Armazenamento:

| **Aspecto**                          | **Ratios Altos**                                                                 | **Ratios Baixos**                                                              | **Impacto na Escalabilidade**                                                        |
|--------------------------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Tamanho Total de Dados**           | Aumentam significativamente o tamanho total dos dados.                          | Reduzem o tamanho total de dados a ser gerenciado.                            | Demandam mais espaço em disco e nós adicionais para escalar horizontalmente.        |
| **Capacidade de Armazenamento**      | Exigem maior capacidade para réplicas e índices derivados.                      | Menor necessidade de armazenamento, mas menos tolerância a falhas.            | Necessitam de infraestrutura mais robusta para suportar réplicas.                  |
| **Utilização de Memória (RAM)**      | Necessitam de mais RAM devido ao conjunto maior de dados.                       | RAM reduzida, pois o volume de dados é menor.                                 | Mais nós ou maior RAM para manter desempenho durante ingestão e consultas.         |
| **Desempenho e Throughput de Consultas** | Podem impactar latência e throughput devido ao volume maior.                    | Menor tempo de processamento devido ao menor volume.                          | Requerem mais recursos computacionais para lidar com cargas maiores.               |
| **Redundância e Tolerância a Falhas** | Maior número de réplicas, garantindo alta disponibilidade.                      | Redundância limitada, maior risco de perda de dados.                          | Aumentam a resiliência, mas impactam os custos de escalabilidade.                  |
| **Implicações de Custo**             | Demandam mais nós, armazenamento e memória, resultando em custos altos.         | Reduzem custos, mas podem comprometer desempenho e disponibilidade.           | Devem ser equilibrados com necessidades de desempenho e custo.                     |


## 14.5.4 Para garantir uma escalabilidade eficaz:

Utilize ratios altos em sistemas que exigem alta tolerância a falhas, disponibilidade e cargas intensivas de consultas.
Utilize ratios baixos em cenários sensíveis a custos, onde armazenamento e memória são as principais preocupações.
Monitore regularmente métricas do sistema (como uso de armazenamento e latências de consulta) para ajustar os ratios à medida que o volume de dados e a carga de trabalho evoluem.

Em última análise, a escolha do ratio impacta não apenas a escalabilidade, mas também o equilíbrio geral entre desempenho, disponibilidade e custo em clusters Elasticsearch.

Para que tenhamos o conceito bem consolidado, vamos dar mais uma olhada nos parâmetros: 

## 14.5.5 Caso de uso: 

Vamos considerar que tenhamos uma quantidade de dados em GBs de ingestão diária x dias de retenção, para  100GB/dia * retenção igual a 10 dias, o Ratio pode ser de 16,32,64,128 e 256 apresente os dados em bloco para os 5 tipos de ratio, considerando que para cada 1GB RAM são gerenciados 16GB de dados - HOT

![image](https://github.com/user-attachments/assets/554dd949-0791-40ee-956e-41c23d7688de)

Entendimento dos Parâmetros

ngestão diária: 

**Passo 01:**

100 GB de dados ingeridos por dia. Representa o volume bruto de dados armazenado e gerenciado diariamente

**Passo 02:**

Dias de retenção: 10 dias 

Total de dados armazenados: 100 GB x 10 dias = 1000GB. 

**Passo 03: Ratio: 16,32,64,128,256**

Fato que multiplica o volume de dados considerando réplicas e overhead

**Passo 04:**

Memória RAM: 1 GB Gerencia 16 GB de ados. Necessita de RAM calcula com base no volume ajustado e capacidade de gerenciamento

- Cálculo para cada Ratio

**Passo 05:**

Volume Ajustado ( GB ) 
- Multiplica o total de dados ( 1000 GB ) pelo ratio. 
- EXEMPLO (Ratio 16): 1000 X 016 = 16000 GB

**Passo 06:** 

## 14.5.6 **Interpretação dos dados: **

**Memória necessária (GB):**

- Divide o volume ajustado pelo fator de Gerenciamento de RAM (16 GB/ dado por 1 GB de RAM)
- Exemplo ( Ratio 16): 16000 / 16 = 1000 GB. 

**Volume Ajustado:**

Conforme o ratio aumenta, o volume total de dados gerenciados cresce, o que reflete em mais espaço para réplicas, índices derivados ou dados de backup.
Memória Necessária:

A quantidade de RAM necessária cresce proporcionalmente ao ratio e ao volume ajustado. Essa memória é essencial para manter o desempenho do cluster no tier HOT.

**Implicação na Infraestrutura:**

Ratios mais altos indicam maior necessidade de armazenamento e RAM, impactando diretamente os custos e a escalabilidade.
A escolha do ratio deve considerar as demandas de desempenho, redundância, e tolerância a falhas.

![image](https://github.com/user-attachments/assets/fa6cee1e-9ec2-4fb6-98d6-152d85bd3ec0)

## 14.6 Planilha de Cálculo baseado em Volumetria baseado em retenção

Para que tenhamos uma experiência com a base de cálculo de cenário de arquitetura Hot/Warm/Cold estaremos disponibilizado a base de cálculo para que você tenha uma experiência real 

https://docs.google.com/spreadsheets/d/1wbGfkkABkfpdU2rcKkNY3BwiJtq1FPEzPEcrM-YV5Yo/edit?pli=1&gid=0#gid=0

Dados de simulação: 

| **Bloco**           | **Descrição**                                                                                                                                                              |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Bloco 1: Objetivo** | A planilha foi desenvolvida para auxiliar no planejamento de capacidade do Elasticsearch, fornecendo:                                                                   |
|                      | - **Cálculos detalhados** do volume ajustado de dados em função do ratio.                                                                                                |
|                      | - **Memória necessária** para gerenciar o volume ajustado.                                                                                                               |
|                      | - **Classificação das camadas de armazenamento** (HOT, WARM, FROZEN) com base no volume de dados gerenciado.                                                              |
| **Bloco 2: Estrutura**| Estrutura da planilha:                                                                                                                                                   |
|                      | - **Ratio**: Representa o multiplicador aplicado ao volume base de dados (valores comuns: 16, 32, 64, 128, 256).                                                         |
|                      | - **Volume Ajustado (GB)**: Calcula o volume total de dados multiplicando o volume diário pelo número de dias de retenção e pelo ratio.                                   |
|                      | - **Memória Necessária (GB)**: Indica a RAM necessária para gerenciar o volume ajustado no tier HOT, com regra de 1 GB RAM para 16 GB de dados.                          |
|                      | - **Camada Aplicável**: Classifica os dados como HOT, WARM ou FROZEN.                                                                                                     |
| **Bloco 3: Uso**     | Passo a passo para utilização:                                                                                                                                           |
|                      | 1. Informe os dados de **ingestão diária**, **dias de retenção** e **ratios** a serem analisados.                                                                         |
|                      | 2. A planilha calcula automaticamente o volume ajustado, memória necessária e a camada aplicável.                                                                        |
|                      | 3. Use os resultados para dimensionar infraestrutura e planejar a escalabilidade.                                                                                        |
| **Bloco 4: Exemplos**| **Cenário 1:**                                                                                                                                                            |
|                      | - Ingestão diária: 100 GB; Dias de retenção: 10; Ratio: 16.                                                                                                              |
|                      | - Volume Ajustado: 100 × 10 × 16 = 16,000 GB.                                                                                                                            |
|                      | - Memória Necessária: 16,000 ÷ 16 = 1,000 GB.                                                                                                                            |
|                      | - Camada Aplicável: **HOT**.                                                                                                                                            |
|                      | **Cenário 2:**                                                                                                                                                            |
|                      | - Ingestão diária: 100 GB; Dias de retenção: 10; Ratio: 32.                                                                                                              |
|                      | - Volume Ajustado: 100 × 10 × 32 = 32,000 GB.                                                                                                                            |
|                      | - Memória Necessária: 32,000 ÷ 16 = 2,000 GB.                                                                                                                            |
|                      | - Camada Aplicável: **WARM**.                                                                                                                                            |
|                      | **Cenário 3:**                                                                                                                                                            |
|                      | - Ingestão diária: 100 GB; Dias de retenção: 10; Ratio: 64.                                                                                                              |
|                      | - Volume Ajustado: 100 × 10 × 64 = 64,000 GB.                                                                                                                            |
|                      | - Memória Necessária: 64,000 ÷ 16 = 4,000 GB.                                                                                                                            |
|                      | - Camada Aplicável: **WARM**.                                                                                                                                            |
|                      | **Cenário 4:**                                                                                                                                                            |
|                      | - Ingestão diária: 100 GB; Dias de retenção: 10; Ratio: 128.                                                                                                             |
|                      | - Volume Ajustado: 100 × 10 × 128 = 128,000 GB.                                                                                                                          |
|                      | - Memória Necessária: 128,000 ÷ 16 = 8,000 GB.                                                                                                                           |
|                      | - Camada Aplicável: **FROZEN**.                                                                                                                                          |
|                      | **Cenário 5:**                                                                                                                                                            |
|                      | - Ingestão diária: 100 GB; Dias de retenção: 10; Ratio: 256.                                                                                                             |
|                      | - Volume Ajustado: 100 × 10 × 256 = 256,000 GB.                                                                                                                          |
|                      | - Memória Necessária: 256,000 ÷ 16 = 16,000 GB.                                                                                                                          |
|                      | - Camada Aplicável: **FROZEN**.                                                                                                                                          |
| **Bloco 5: Benefícios**| 1. **Precisão nos cálculos**: Resultados detalhados para o planejamento.                                                                                                |
|                      | 2. **Facilidade de uso**: Automatiza cálculos e classificação.                                                                                                           |
|                      | 3. **Otimização de recursos**: Melhora a alocação de infraestrutura.                                                                                                     |
|                      | 4. **Planejamento escalável**: Base para decisões estratégicas.                                                                                                          |
| **Bloco 6: Considerações Finais** | A planilha **calculaCamada** é essencial para o gerenciamento de dados no Elasticsearch, otimizando custos e garantindo eficiência na operação do cluster.      |

## 14.7 Visão Gráfica da tabela

![image](https://github.com/user-attachments/assets/2f057275-694f-4cea-ac08-ace711d0f9d7)

