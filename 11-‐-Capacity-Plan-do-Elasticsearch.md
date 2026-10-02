## 11.1 Capacity Plan no Elasticsearch

Capacity planning é o planejamento de recursos para atender ao crescimento dos dados, às consultas e às metas de disponibilidade. O objetivo é responder: **quanto armazenaremos, qual carga precisamos atender e como o ambiente funcionará durante uma falha?**

Neste capítulo, começaremos pela arquitetura, calcularemos uma estimativa de armazenamento e compararemos cenários de memória. Ao final, usaremos métricas dos índices já criados para entender como substituir premissas por medições.

| Aspecto | Pergunta que precisamos responder |
|---|---|
| Crescimento | Quantos dados chegam por dia e quais são os picos? |
| Retenção | Por quanto tempo cada conjunto ficará disponível? |
| Armazenamento | Quanto os dados indexados, réplicas e operações internas ocupam? |
| Performance | Qual taxa de ingestão e de consultas deve ser atendida, com qual latência? |
| Arquitetura | Quais funções e camadas de dados precisam de recursos? |
| Disponibilidade | O cluster deve continuar operando com a perda de um nó ou de uma zona? |
| Custo | Quanto custam os recursos ativos, o repositório de snapshots e a operação? |

Uma conta de disco é um ponto de partida. Ela **não comprova capacidade de CPU, RAM ou atendimento das consultas**. O dimensionamento precisa ser validado com dados, consultas e hardware representativos e revisado conforme o uso cresce.

## 11.2 Tabela de recursos

| Recurso | O que dimensionar | O que observar |
|---|---|---|
| Armazenamento | Capacidade útil e velocidade do disco | Espaço livre, latência de I/O, merges e recuperação |
| Shards e réplicas | Quantidade, tamanho e distribuição | Shards pequenos em excesso, shards grandes e tempo de recuperação |
| Master | Recursos para gerir o estado do cluster | Quantidade de índices, shards, campos e mudanças de metadados |
| Data | Recursos para armazenar, indexar e pesquisar | Disco, CPU, heap e cache do sistema operacional |
| Ingest | Processamento antes da indexação | Custo de parsing, enriquecimento e inferência |
| RAM | Heap, memória nativa e cache de arquivos | Pressão de memória e garbage collection |
| CPU | Trabalho de ingestão e consulta | Utilização, filas e operações rejeitadas |
| Rede | Tráfego entre nós e clientes | Replicação, movimentação de shards e recuperação |
| Disponibilidade | Distribuição entre domínios de falha | Capacidade restante após perder um nó ou uma zona |
| Monitoramento | Histórico de utilização e comportamento | Crescimento, latência p95/p99 e picos simultâneos |
| Custo | Infraestrutura e serviços externos | Recursos, snapshots, tráfego e manutenção |

**Latência** é o tempo de resposta; **throughput** é a quantidade de trabalho atendida por unidade de tempo. A média pode esconder picos: registre também percentis, como p95, e concorrência.

## 11.3 Arquitetura

O consumo de recursos acompanha o caminho dos dados: **coleta → processamento → indexação → consulta**. Kibana, Logstash, agentes e modelos também consomem recursos e devem entrar no planejamento.

### 11.3.1 Ingestão de dados

Avalie a taxa média e a de pico, o tamanho dos documentos e o custo do processamento. Uma ingestão com enriquecimentos ou inferência, como o pipeline do capítulo 9, tem um custo diferente de apenas gravar documentos prontos.

### 11.3.2 Conexões iniciais

| Entrada | Papel | Impacto no planejamento |
|---|---|---|
| Logstash | Recebe, transforma e encaminha eventos | CPU, heap, filas, plugins e capacidade de saída |
| Elastic Agent / Beats | Coletam e enviam dados | Volume de fontes, buffers e tráfego |
| APIs, incluindo Bulk | Aplicações enviam documentos | Concorrência, tamanho dos lotes e tratamento de rejeições |
| Ingest pipelines | Processam documentos no Elasticsearch | Trabalho adicional nos nós ingest e nos modelos usados |

Considere parsing, normalização, enriquecimento e indexação separadamente. Um gargalo no coletor não será necessariamente resolvido adicionando um nó de dados.

### 11.3.3 Busca (Search)

Busca textual, filtros e busca vetorial têm custos diferentes. Registre consultas representativas, quantidade de usuários simultâneos, tamanho das respostas e metas de latência. Vetores, como os da aula 9, acrescentam estruturas de armazenamento e necessidades próprias de memória.

### 11.3.4 Análise (Analytics) e monitoramento

Agregações e dashboards podem enviar várias consultas para muitos shards. Avalie filtros temporais, quantidade de painéis, frequência de atualização e cardinalidade dos campos usados nas agregações.

Em Stack Monitoring, quando a coleta estiver configurada, acompanhe os nós e seu histórico. As APIs apresentadas adiante permitem conferir o estado atual mesmo sem essa coleta.

> No nosso laboratório, três processos Elasticsearch compartilham uma VM, seu disco e sua RAM. Isso permite estudar o funcionamento do cluster, mas não representa três servidores independentes nem protege contra a perda da VM.

## 11.4 Conceitos: Capacity Plan Elasticsearch

### 11.4.1 Entendendo a fórmula

Antes de calcular, separe três fatores que não significam a mesma coisa:

| Fator | Significado | Exemplo |
|---|---|---|
| Fator de indexação `F` | Tamanho dos shards primários dividido pelo volume bruto equivalente | `1,2`: 100 GB brutos resultam em 120 GB de primários |
| Fator de cópias `R` | Primário mais réplicas: `1 + number_of_replicas` | Uma réplica significa `R = 2` |
| Relação disco/RAM `Q` | GB de dados locais por GB de RAM | `Q = 32`: 32 GB de dados por 1 GB de RAM, como hipótese de teste |

`F` deve ser medido com uma amostra representativa: mappings, compressão, campos indexados e vetores podem aumentar ou reduzir o tamanho em relação à fonte. Não há um overhead universal de 10% ou 20% válido para toda base.

### 11.4.2 Fórmula básica

Para um conjunto com ingestão diária aproximadamente constante:

```text
Volume dos primários = D × T × F
Volume das cópias    = D × T × F × R
Capacidade útil/nó  = S × U
Nós por disco       = arredondar para cima(Volume das cópias ÷ Capacidade útil/nó)
```

| Símbolo | Definição |
|---|---|
| `D` | Volume bruto diário |
| `T` | Dias de retenção |
| `F` | Fator de indexação medido |
| `R` | Número total de cópias, incluindo o primário |
| `S` | Disco por nó destinado ao Elasticsearch, descontados outros usos |
| `U` | Fração desse disco planejada para uso regular, por exemplo `0,70` |

Use a mesma unidade em todos os volumes; não misture GB e GiB ou TB e TiB. `U` reserva folga para crescimento, merges e movimentação de shards. O valor de 70% é uma **premissa do exercício**, não uma configuração obrigatória do produto.

Esta fórmula estima armazenamento local com cópias completas. Snapshots têm orçamento separado. Camadas com searchable snapshots exigem um cálculo próprio para repositório remoto e cache local.

### 11.4.3 Passos para aplicar a fórmula

Vamos considerar **500 GB/dia**, **10 dias de retenção**, fator de indexação **1,2**, **uma réplica**, **2.000 GB por nó** e utilização planejada de **70%**.

| Etapa | Cálculo | Resultado |
|---|---|---|
| Primários por dia | 500 × 1,2 | 600 GB |
| Primários retidos | 600 × 10 | 6.000 GB |
| Primários e réplicas | 6.000 × 2 | 12.000 GB |
| Capacidade útil por nó | 2.000 × 0,70 | 1.400 GB |
| Nós por armazenamento | Arredondar para cima(12.000 ÷ 1.400) | **9 nós de dados** |

São nove nós **pelo critério de disco**. Ainda precisamos validar performance e o cenário de falha; esse número não inclui automaticamente nós dedicados a master ou outros componentes.

### 11.4.4 Calcular a capacidade de armazenamento por nó

O espaço nominal do disco não é todo utilizável pelos índices. Considere sistema operacional, logs, outros serviços, translog, operações temporárias e a margem necessária para recuperação.

O Elasticsearch utiliza **disk watermarks** para controlar a alocação e, em situação crítica, proteger o cluster com bloqueios de escrita. Eles são proteções operacionais, não metas de ocupação. Confira os valores efetivos, inclusive os limites de espaço livre definidos por `max_headroom`, antes de planejar grandes discos. [Configurações de alocação e disco](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings).

Para manter a utilização planejada após a perda de um nó homogêneo:

```text
(N − 1) × S × U ≥ Volume das cópias
```

No exemplo, nove nós deixam oito após a falha: `8 × 1.400 = 11.200 GB`, abaixo dos 12.000 GB planejados. **Dez nós** atenderiam a esse critério simplificado. Perder uma zona inteira exige calcular a capacidade de todos os nós restantes, além de verificar distribuição e alocação.

### 11.4.5 Definir o fator de replicação

| `number_of_replicas` | Cópias por shard `R` | Volume local aproximado |
|---|---|---|
| 0 | 1 | Volume dos primários |
| 1 | 2 | Duas vezes o volume dos primários |
| 2 | 3 | Três vezes o volume dos primários |

Uma réplica não é `R = 1`: temos um primário e uma réplica, totalizando duas cópias. As cópias do mesmo shard precisam de nós elegíveis diferentes. Três cópias exigem pelo menos três nós elegíveis, mas isso não garante capacidade nem tolerância à perda de uma zona.

Réplicas podem ajudar a distribuir consultas e permitir continuidade após falhas. Também aumentam armazenamento e trabalho de indexação. **Não substituem snapshots**: uma exclusão de documentos é replicada.

## 11.5 Considerações adicionais

### 11.5.1 Capacidade de CPU e memória

O Elasticsearch pode dimensionar o heap automaticamente. Se houver ajuste manual, `Xms` e `Xmx` devem ser iguais, e o heap deve ficar no máximo em 50% da memória disponível ao processo, considerando os demais processos da máquina. O restante atende memória nativa e cache de arquivos; alocar mais heap não garante melhor desempenho. [Configuração de memória JVM](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings).

Na VM da turma, não atribua metade da RAM física a **cada** instância: as três compartilham a memória com Kibana, Logstash, sistema operacional e ML.

| Sinal | O que investigar |
|---|---|
| CPU alta durante picos | Consultas, pipelines, concorrência e ingestão |
| GC frequente e heap pressionado | Agregações, mappings, shards e carga |
| Disco lento com recuperação demorada | I/O, merges e tamanho dos shards |
| Filas e rejeições crescentes | Saturação e comportamento dos clientes |
| Memória nativa pressionada | ML, modelos implantados e outros processos |

Planeje também shards. Shards muito pequenos aumentam o trabalho de gerenciamento; muito grandes podem dificultar a recuperação. Faça benchmarks antes de adotar uma quantidade ou tamanho como padrão. [Dimensionamento de shards](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards).

### 11.5.2 Cenário

Para comparar a relação disco/RAM, utilizaremos:

| Premissa | Valor |
|---|---|
| Ingestão bruta | 100 GB/dia |
| Retenção | 10 dias |
| Fator de indexação | 1,0, apenas para simplificar o exercício |
| Réplicas | Uma, portanto duas cópias |
| Primários retidos | 1.000 GB |
| Total local de primários e réplicas | 2.000 GB |

Agora manteremos o mesmo volume de 2.000 GB e variaremos somente `Q`, a relação entre dados locais e RAM. Não estamos alterando o número de réplicas.

### 11.5.3 Impacto do ratio na escalabilidade

Neste exercício, **ratio significa disco/RAM**, não um multiplicador de volume:

```text
RAM total estimada = Volume local de dados ÷ Q
```

Um `Q` maior representa mais dados por GB de RAM. Isso reduz a RAM estimada pela conta, mas precisa ser validado frente à carga. Não torna as consultas automaticamente mais rápidas ou mais lentas, nem determina a camada de dados.

| Ao aumentar… | O que muda |
|---|---|
| Retenção | Mais dados permanecem armazenados |
| Número de réplicas | Mais cópias completas ficam no cluster |
| Fator de indexação | Cada GB bruto ocupa mais espaço em primários |
| Relação disco/RAM `Q` | A conta estima menos RAM para o mesmo volume |
| Concorrência de consultas | Pode exigir mais CPU, RAM ou nós sem aumentar os dados |

### 11.5.4 Para garantir uma escalabilidade eficaz

Escolha a capacidade com base nas exigências de ingestão, consulta, retenção e falha. Adicionar nós pode aliviar recursos, mas também envolve movimentação de shards e não corrige automaticamente mappings ou consultas inadequadas.

Associe cada premissa a uma medição ou a um teste pendente. Não aumente a relação disco/RAM apenas para reduzir o custo apresentado na conta.

### 11.5.5 Caso de uso

Aplicando as cinco relações ao volume local de **2.000 GB**, incluindo uma réplica:

| Relação disco/RAM `Q` | Cálculo | RAM total estimada |
|---|---|---|
| 16 | 2.000 ÷ 16 | 125 GB |
| 32 | 2.000 ÷ 32 | 62,5 GB |
| 64 | 2.000 ÷ 64 | 31,25 GB |
| 128 | 2.000 ÷ 128 | 15,625 GB |
| 256 | 2.000 ÷ 256 | 7,8125 GB |

Essas relações são **hipóteses de comparação**, não recomendações universais da Elastic nem uma promessa de que essa quantidade de RAM seja suficiente. A tabela estima RAM total dos nós de dados considerados, não heap Java, memória por nó ou memória de todo o Elastic Stack.

### 11.5.6 Interpretação dos dados

Observe que o volume permanece igual nas cinco linhas. O que muda é a RAM calculada, que **diminui** quando `Q` aumenta. Multiplicar 1.000 GB por 16, 32 ou 64 trataria a relação disco/RAM como fator de cópias e responderia a outra pergunta.

As camadas **hot, warm, cold e frozen** são escolhidas pelo padrão de acesso, retenção, hardware e mecanismos de armazenamento. Não existe uma regra em que “ratio 32 significa warm” ou “ratio 128 significa frozen”. Relacione essa decisão às políticas de ILM estudadas no capítulo 8. [Camadas de dados](https://www.elastic.co/docs/manage-data/lifecycle/data-tiers).

<details>
<summary>Exercício de leitura crítica das representações de capacidade</summary>

Ao avaliar tabelas ou imagens de dimensionamento, confira sempre o significado do ratio. Use as referências abaixo para identificar três perguntas: o volume foi multiplicado por cópias ou por uma relação disco/RAM? A conta inclui retenção? A camada foi escolhida por requisitos ou apenas por um número?

![Representação de relações para comparar com as premissas do exercício](https://github.com/user-attachments/assets/554dd949-0791-40ee-956e-41c23d7688de)

![Representação de volume e memória para análise crítica](https://github.com/user-attachments/assets/fa6cee1e-9ec2-4fb6-98d6-152d85bd3ec0)

Para o cálculo desta aula, use as definições e a tabela de 11.5.5. Uma representação que aumenta o volume ao multiplicar pelo ratio disco/RAM não corresponde a esse cálculo.

</details>

## 11.6 Planilha de cálculo baseada em volumetria e retenção

Uma planilha deve separar **entradas**, **fórmulas** e **premissas a validar**. Isso permite entender por que o resultado mudou.

| Entrada ou resultado | Fórmula ou preenchimento |
|---|---|
| Ingestão diária `D` | Medição da fonte |
| Retenção `T` | Requisito de negócio |
| Fator de indexação `F` | Medição de uma carga representativa |
| Réplicas `r` | Configuração do índice |
| Cópias `R` | `1 + r` |
| Primários retidos | `D × T × F` |
| Total de cópias | `D × T × F × R` |
| Disco útil por nó | `S × U` |
| Nós por disco | Arredondar para cima(total de cópias ÷ disco útil) |
| RAM por relação disco/RAM | Total de cópias ÷ `Q`, como hipótese |
| Capacidade após falha | Recalcular com os nós ou zonas restantes |

A [planilha de apoio do treinamento](https://docs.google.com/spreadsheets/d/1wbGfkkABkfpdU2rcKkNY3BwiJtq1FPEzPEcrM-YV5Yo/edit?gid=0) pode ser usada como base para exercícios. Antes de usar seus resultados, confira se as fórmulas seguem as definições acima. Multiplicar o volume pelo ratio disco/RAM ou classificar camadas automaticamente por esse ratio não é um dimensionamento validado.

Para políticas com várias camadas, calcule o volume e a retenção de **cada camada** separadamente. Considere também rollover, tempo de exclusão efetivo e índices existentes. A relação disco/RAM para dados locais com cópias completas não deve ser aplicada diretamente ao cache de searchable snapshots.

### 11.6.1 Medindo os índices da turma

No **Dev Tools → Console**, execute consultas somente de leitura:

```http
GET /

GET /_cat/indices/fipe-2022,brasil-conflito?v&bytes=b&h=index,pri,rep,docs.count,pri.store.size,store.size

GET /brasil-conflito/_stats/store,docs

GET /_cat/allocation?v&bytes=gb

GET /_cat/shards/brasil-conflito?v&bytes=mb&h=index,shard,prirep,state,store,node

GET /_cat/nodes?v&h=name,heap.percent,heap.max,ram.percent,cpu,load_1m

GET /_nodes/stats/jvm,fs,thread_pool
```

| Campo | Como interpretar |
|---|---|
| `pri.store.size` | Espaço dos shards primários; ponto de partida para medir indexação |
| `store.size` | Espaço reportado para primários e réplicas alocadas |
| `docs.count` | Contagem reportada; modelos com documentos nested exigem cuidado na comparação |
| `_stats._primaries.store.size_in_bytes` | Armazenamento dos primários em bytes |
| `disk.avail` e `disk.percent` | Espaço e ocupação do sistema de arquivos visto pelo nó |
| `heap.percent` e GC | Pressão sobre heap; observe ao longo do tempo |
| `thread_pool` | Filas e contadores de rejeições por tipo de operação |

Na VM compartilhada, o mesmo sistema de arquivos pode aparecer em vários nós: **não some sua capacidade como se fossem discos independentes**. O armazenamento dos índices também não inclui todo o uso da máquina, como binários, logs e o repositório de snapshots.

Para medir `F`, compare o armazenamento dos primários com o volume bruto **equivalente aos documentos realmente importados**, usando a mesma unidade. Não compare um índice com o tamanho de um ZIP que contém outras bases. FIPE e conflitos são cargas estáticas: não representam, sozinhas, uma taxa diária contínua de produção.

### 11.6.2 Atividade

1. Registre primários, réplicas e espaço usado por `brasil-conflito`.
2. Confira onde suas cópias estão alocadas e se o índice está saudável.
3. Recalcule o cenário de 100 GB/dia com retenção de 30 dias, mantendo `F = 1` e uma réplica.
4. Compare com 10 dias e explique o efeito da retenção.
5. Liste o que ainda falta medir para recomendar hardware: ingestão de pico, consultas, concorrência, recuperação e uso de memória.

Com 30 dias, os primários somam **3.000 GB**, e as duas cópias somam **6.000 GB**. A retenção triplicou o volume; a quantidade de réplicas permaneceu igual. Não altere a retenção nem as réplicas dos índices reais para resolver esta atividade.

## 11.7 Visão gráfica da tabela

Uma representação gráfica ajuda a comparar cenários, mas precisa manter as grandezas separadas. Para a tabela de 11.5.5:

- Eixo horizontal: relação disco/RAM `Q`.
- Eixo vertical: RAM total estimada em GB.
- Volume local fixo: 2.000 GB.

A curva de RAM é decrescente: `RAM = 2.000 ÷ Q`. Um gráfico que cresce por multiplicar o volume por `Q` representa uma premissa diferente e não deve orientar esse cálculo.

<details>
<summary>Referência visual para conferir a interpretação dos eixos</summary>

![Representação gráfica para comparação com a relação disco/RAM](https://github.com/user-attachments/assets/2f057275-694f-4cea-ac08-ace711d0f9d7)

Identifique a fórmula que gerou cada série antes de interpretar o gráfico. Compare-a com o volume fixo e a RAM estimada na tabela da aula; não associe uma curva a hot, warm ou frozen sem requisitos de acesso e armazenamento.

</details>

Ao apresentar um plano de capacidade, entregue o volume previsto, a arquitetura, as premissas de falha e os resultados dos testes. **O resultado das contas deve ser explicado, não apenas convertido em uma quantidade de máquinas.**
