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

### 11.1.1 Transformando a necessidade em requisitos

Antes de escolher máquinas, descreva o serviço que será atendido. “Precisamos guardar logs” ainda não informa quanto chega, por quanto tempo, quem consulta nem qual atraso é aceitável.

Um requisito mais útil seria: “Recebemos 100 GB de logs por dia, precisamos consultar os últimos sete dias com frequência e manter 30 dias disponíveis. Durante o expediente há 20 usuários simultâneos, e os dashboards devem responder em até dois segundos no p95”. Esses valores são exemplos didáticos; os reais precisam ser acordados com os usuários do sistema.

O p95 de dois segundos significa que 95% das requisições medidas terminaram em até esse tempo, nas condições do teste. Ainda precisamos conhecer as requisições mais lentas, os erros e a carga aplicada: um bom p95 com pouca concorrência não comprova capacidade para o pico.

| Requisito | Exemplo de informação a levantar | Decisão que ele influencia |
|---|---|---|
| Atualidade | Eventos pesquisáveis em poucos segundos ou em minutos? | Ingestão, processamento e atualização dos índices |
| Retenção | Consulta por 30 dias; backup por outro prazo | Disco local, ILM e repositório de snapshots |
| Pico | Carga concentrada em uma hora | Taxa sustentada, buffers e recuperação do atraso |
| Consulta | Dashboards recentes ou pesquisa de todo o histórico? | Recursos de consulta e distribuição entre camadas |
| Falha | Continuar atendendo com um servidor indisponível? | Réplicas, distribuição e capacidade de reserva |

Registre também uma previsão de crescimento e seu horizonte. Um cluster suficiente para a carga atual pode deixar de atender antes de terminar o prazo necessário para adquirir ou provisionar mais recursos.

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

### 11.2.1 Como os recursos se relacionam

Disco, RAM e CPU não devem ser escolhidos isoladamente. Um servidor pode ter muito espaço livre e, mesmo assim, não conseguir indexar na velocidade necessária. Outro pode ter CPU disponível, mas passar grande parte do tempo esperando leituras no armazenamento.

O cache de arquivos mantido pelo sistema operacional ajuda a reutilizar dados lidos do disco. Por isso, RAM disponível fora do heap também importa. Quando o conjunto de dados acessado com frequência não cabe no cache, o desempenho passa a depender mais do armazenamento e do padrão de acesso.

Considere a diferença entre **capacidade** e **velocidade**: dois discos de 2 TB guardam um volume parecido, mas podem apresentar resultados muito diferentes em latência, operações por segundo e gravações concorrentes. O mesmo vale para CPUs com o mesmo número de núcleos em ambientes diferentes.

Em servidores virtuais, confira ainda limites e compartilhamento de CPU, disco e rede. Um teste realizado sem concorrência com outras VMs pode não representar o comportamento durante o horário mais movimentado.

## 11.3 Arquitetura

O consumo de recursos acompanha o caminho dos dados: **coleta → processamento → indexação → consulta**. Kibana, Logstash, agentes e modelos também consomem recursos e devem entrar no planejamento.

### 11.3.1 Ingestão de dados

Avalie a taxa média e a de pico, o tamanho dos documentos e o custo do processamento. Uma ingestão com enriquecimentos ou inferência, como o pipeline do capítulo 9, tem um custo diferente de apenas gravar documentos prontos.

**Volume diário e velocidade de ingestão são medidas diferentes.** Para converter volume em uma taxa média aproximada:

```text
Taxa média em MB/s = Volume diário em GB × 1.000 ÷ 86.400
```

Nesta conta usamos unidades decimais. Assim, 100 GB/dia correspondem a cerca de **1,16 MB/s** se a chegada for uniforme durante 24 horas. Se esse mesmo volume chegar em quatro horas, serão aproximadamente **6,94 MB/s** durante a janela de carga. A conta não inclui o tráfego adicional de protocolo, réplicas ou processamento.

Além dos bytes por segundo, registre documentos por segundo: muitos eventos pequenos podem ter um custo diferente de poucos documentos grandes com o mesmo volume total. Atualizações, exclusões e documentos rejeitados também fazem parte do trabalho.

Buffers permitem absorver variações temporárias, mas não criam capacidade de processamento. Se o sistema recebe continuamente mais do que consegue indexar, a fila cresce. Quando o pico termina, deve haver capacidade excedente para esvaziá-la dentro do prazo esperado.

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

Para o teste, selecione um conjunto de consultas em vez de repetir somente uma busca simples. Inclua uma consulta comum, uma agregação representativa e uma consulta de maior alcance temporal. Avalie a combinação com a ingestão acontecendo, pois as duas atividades disputam recursos.

O número de documentos retornados não representa todo o trabalho da pesquisa. Uma consulta que devolve dez resultados pode visitar muitos shards ou executar uma agregação sobre milhares de valores. Consultar um dia e consultar um ano também são cargas distintas, mesmo quando a resposta tem o mesmo tamanho.

### 11.3.4 Análise (Analytics) e monitoramento

Agregações e dashboards podem enviar várias consultas para muitos shards. Avalie filtros temporais, quantidade de painéis, frequência de atualização e cardinalidade dos campos usados nas agregações.

Em Stack Monitoring, quando a coleta estiver configurada, acompanhe os nós e seu histórico. As APIs apresentadas adiante permitem conferir o estado atual mesmo sem essa coleta.

> No nosso laboratório, três processos Elasticsearch compartilham uma VM, seu disco e sua RAM. Isso permite estudar o funcionamento do cluster, mas não representa três servidores independentes nem protege contra a perda da VM.

### 11.3.5 Distribuição de funções e domínios de falha

Em um ambiente pequeno, os nós podem acumular funções. Conforme a carga aumenta, pode fazer sentido separar responsabilidades para reduzir a competição entre gestão do cluster, ingestão, armazenamento e modelos.

| Função | Responsabilidade no dimensionamento |
|---|---|
| Master-eligible | Manter recursos e disponibilidade para as decisões e o estado do cluster |
| Data | Atender armazenamento, leitura, escrita e recuperação de shards |
| Ingest | Processar os pipelines necessários antes da indexação |
| ML | Executar jobs e modelos, incluindo memória nativa além do heap |
| Coordenação | Receber operações, distribuí-las aos shards e reunir resultados; todos os nós podem coordenar |

Separar funções não é uma obrigação para o laboratório e não significa que cada função deva ter um servidor exclusivo. A decisão deve responder a um problema de carga, isolamento ou disponibilidade.

Um domínio de falha é um conjunto que pode ficar indisponível junto: um servidor físico, uma zona ou um armazenamento compartilhado. Réplicas em processos distintos dentro da mesma VM não protegem contra a falha dessa VM. Em produção, confira tanto a distribuição das cópias quanto a disponibilidade dos nós que participam das decisões do cluster.

## 11.4 Conceitos: Capacity Plan Elasticsearch

### 11.4.1 Entendendo a fórmula

Antes de calcular, separe três fatores que não significam a mesma coisa:

| Fator | Significado | Exemplo |
|---|---|---|
| Fator de indexação `F` | Tamanho dos shards primários dividido pelo volume bruto equivalente | `1,2`: 100 GB brutos resultam em 120 GB de primários |
| Fator de cópias `R` | Primário mais réplicas: `1 + number_of_replicas` | Uma réplica significa `R = 2` |
| Relação disco/RAM `Q` | GB de dados locais por GB de RAM | `Q = 32`: 32 GB de dados por 1 GB de RAM, como hipótese de teste |

`F` deve ser medido com uma amostra representativa: mappings, compressão, campos indexados e vetores podem aumentar ou reduzir o tamanho em relação à fonte. Não há um overhead universal de 10% ou 20% válido para toda base.

**Como medir o fator de indexação:** se uma amostra de 50 GB de documentos equivalentes ocupar 60 GB nos shards primários, então `F = 60 ÷ 50 = 1,2`. Com uma réplica, o armazenamento das cópias será aproximadamente 120 GB, mas `F` continuará sendo 1,2: a replicação será aplicada separadamente.

Meça após concluir a carga e observe como o tamanho se comporta. Índices ainda recebendo eventos, exclusões e merges podem apresentar variações. Use uma amostra com distribuição de campos e tamanhos semelhante à produção, e repita a medição se mudar o mapping ou acrescentar vetores.

Se há várias fontes com fatores diferentes, calcule cada uma separadamente e some os resultados. Uma média simples entre fatores pode distorcer a previsão quando os volumes das fontes são muito diferentes.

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

#### Comparando alterações nas premissas

Mantendo o disco útil de 1.400 GB por nó, podemos visualizar o efeito de cada mudança:

| Cenário | Volume local de cópias | Nós pelo critério de disco |
|---|---|---|
| Base: 500 GB/dia, 10 dias, `F = 1,2`, uma réplica | 12.000 GB | 9 |
| Retenção de 20 dias, demais parâmetros iguais | 24.000 GB | 18 |
| Ingestão de 600 GB/dia, demais parâmetros iguais | 14.400 GB | 11 |
| Duas réplicas, demais parâmetros da base iguais | 18.000 GB | 13 |

As contagens acima não incluem a reserva para perda de nó. Refaça também esse cenário quando alterar a previsão. Observe que retenção, crescimento e réplicas afetam o disco por caminhos diferentes: reduzir réplicas para compensar crescimento pode contrariar o requisito de disponibilidade.

**Crescimento previsto:** se esperamos 20% a mais de ingestão no horizonte planejado, usamos 600 GB/dia na conta. Isso é uma premissa de crescimento explícita, não um novo fator de indexação. Evite somar margens repetidas sem explicar a finalidade de cada uma.

### 11.4.4 Calcular a capacidade de armazenamento por nó

O espaço nominal do disco não é todo utilizável pelos índices. Considere sistema operacional, logs, outros serviços, translog, operações temporárias e a margem necessária para recuperação.

O Elasticsearch utiliza **disk watermarks** para controlar a alocação e, em situação crítica, proteger o cluster com bloqueios de escrita. Eles são proteções operacionais, não metas de ocupação. Confira os valores efetivos, inclusive os limites de espaço livre definidos por `max_headroom`, antes de planejar grandes discos. [Configurações de alocação e disco](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings).

Para manter a utilização planejada após a perda de um nó homogêneo:

```text
(N − 1) × S × U ≥ Volume das cópias
```

No exemplo, nove nós deixam oito após a falha: `8 × 1.400 = 11.200 GB`, abaixo dos 12.000 GB planejados. **Dez nós** atenderiam a esse critério simplificado. Perder uma zona inteira exige calcular a capacidade de todos os nós restantes, além de verificar distribuição e alocação.

#### Falha, recuperação e manutenção

Após uma falha, as cópias remanescentes precisam continuar respondendo enquanto o cluster recupera a redundância. Esse processo consome disco, rede e processamento. Ter espaço suficiente para receber os shards é necessário, mas também precisamos avaliar em quanto tempo a recuperação termina.

Uma atualização, como a do capítulo 10, também coloca temporariamente um nó fora de serviço. Planejar capacidade de reserva ajuda a manter ingestão e consultas durante a manutenção, sem depender de suspender todas as atividades.

Nosso cálculo com `N − 1` presume nós de igual capacidade e liberdade suficiente para redistribuir os dados. Na prática, tamanho e quantidade dos shards, camadas e restrições de alocação podem impedir uma distribuição ideal. Um total de espaço livre suficiente não garante que cada shard encontre um destino elegível.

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

#### Heap, cache e memória nativa

Para interpretar a RAM, separe três usos. O **heap Java** atende estruturas geridas pela JVM. O **cache de arquivos** do sistema operacional ajuda nas leituras. A **memória nativa** atende outros componentes, como processos de ML. Na VM, os demais serviços também precisam de espaço.

Uma ocupação alta de RAM no sistema operacional não significa automaticamente falta de memória: parte pode ser cache reutilizável. Já heap pressionado com coleta de lixo frequente, erros de alocação ou competição entre serviços precisa ser investigado. Compare métricas e logs em vez de decidir apenas pelo percentual mostrado em uma consulta.

#### Quantidade e tamanho dos shards

Retome o capítulo 4: primários dividem os dados; réplicas são cópias desses shards. Um índice com dois primários e uma réplica terá quatro cópias de shards quando todas estiverem alocadas. Aumentar os primários não duplica o volume lógico dos documentos, mas acrescenta estruturas e trabalho de gerenciamento.

A Elastic sugere, para muitos casos, shards na faixa de **10 a 50 GB** e menos de **200 milhões de documentos por shard**, como ponto de partida para testes. Isso não é um tamanho mínimo obrigatório: nossos índices pequenos de aula não precisam ser artificialmente ampliados. [Orientações para shards](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards).

Considere uma carga de 600 GB de primários por dia e um alvo didático de 40 GB por shard. A divisão indica cerca de 15 shards primários para aquele volume. Com uma réplica, serão 30 cópias. Se cada dia gerar esse conjunto e forem retidos dez dias, teremos aproximadamente 300 cópias de shards, antes de outros índices. É uma estimativa agregada; a estratégia real depende do rollover e da distribuição dos dados.

A política de ILM pode organizar o rollover dos índices novos. Alterar um template afeta os próximos índices; não reorganiza automaticamente os primários dos índices existentes. Planeje isso antes de acumular muitos índices diários pequenos.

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

**Escalar verticalmente** significa aumentar recursos de uma máquina, como RAM ou CPU. **Escalar horizontalmente** significa adicionar nós. A primeira opção mantém a quantidade de máquinas; a segunda pode ampliar a distribuição dos shards e das operações.

Nenhuma delas resolve todos os problemas. Um shard concentra parte do trabalho e não se divide automaticamente porque outro nó entrou. Mais RAM pode ajudar o cache, mas não corrige uma consulta que acessa dados desnecessários. Antes de ampliar, identifique qual recurso limita a carga e estime o efeito da mudança.

Na ingestão por Bulk, compare tamanhos de lote e concorrência gradualmente. Lotes maiores nem sempre são melhores; rejeições indicam que os clientes precisam controlar a pressão e tratar tentativas de reenvio. Faça esse teste fora do ambiente usado pelos alunos. [Ajustes de ingestão](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/indexing-speed).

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

#### Escolhendo camadas pelo uso dos dados

| Camada | Padrão de uso | O que entra no planejamento |
|---|---|---|
| Content | Catálogos e conteúdos cujo valor de consulta não depende apenas da idade | Consultas, atualização e disponibilidade contínuas |
| Hot | Ingestão e acesso frequentes aos dados recentes | Leitura e escrita, CPU e armazenamento rápido |
| Warm | Menos consultas e poucas atualizações | Volume acumulado e desempenho ainda exigido |
| Cold | Consultas ocasionais | Armazenamento local convencional ou searchable snapshots totalmente montados |
| Frozen | Consultas raras, com searchable snapshots parcialmente montados | Cache local, repositório remoto, rede e tempo de consulta |

Uma camada cold pode manter índices comuns com réplicas; mudar para ela não reduz automaticamente o número de bytes. Searchable snapshots exigem repositório, licença apropriada e planejamento específico. Frozen também não significa “dados inacessíveis”: eles continuam pesquisáveis, com um mecanismo diferente de acesso. [Funcionamento das camadas](https://www.elastic.co/docs/manage-data/lifecycle/data-tiers).

**Exemplo de retenção por camada:** mantendo 100 GB/dia, `F = 1` e duas cópias completas, podemos planejar sete dias em hot e mais 23 dias em warm. Hot armazenaria 1.400 GB; warm, 4.600 GB. O total continua sendo 6.000 GB para 30 dias, antes das folgas operacionais. A distribuição muda o perfil necessário em cada camada, não o volume total dessa hipótese.

Considere esses dias como períodos de permanência planejados. Ao implementar a política, confira como os limites de rollover e as idades das fases se traduzem em retenção efetiva. Mover dados para outra camada é diferente de apagá-los.

#### Snapshots no orçamento

O repositório de snapshots deve ter seu próprio planejamento: volume, retenção, alterações dos dados, frequência de execução e tempo de restauração. Não estime seu espaço simplesmente multiplicando o tamanho de todos os índices pelo número de snapshots: o reaproveitamento de segmentos e as mudanças ao longo do tempo afetam o consumo.

Meça o crescimento do repositório e teste a recuperação em um ambiente separado. O objetivo do backup inclui conseguir restaurar os dados no prazo necessário, não apenas concluir a criação de um snapshot. [Snapshot e recuperação](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore).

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

#### Interpretando as medições ao longo do tempo

Colete os mesmos indicadores em um momento tranquilo e durante a carga representativa. Um contador de rejeições é cumulativo durante a vida do processo; compare sua variação entre medições. Uma fila vazia no instante da consulta não comprova que nunca houve saturação.

Exemplo: se os primários de uma carga equivalente a 10 GB de fonte ocupam 8 GB, então `F = 0,8`. Para 100 GB/dia, dez dias e uma réplica, a previsão local passa a ser `100 × 10 × 0,8 × 2 = 1.600 GB`. É diferente dos 2.000 GB do cenário simplificado. Antes de adotar 0,8 para outra fonte, confira se os mappings e documentos são comparáveis.

Registre também os limites da medição: momento da coleta, versão, mapping, quantidade de documentos e existência de réplicas não alocadas. `store.size` menor do que o esperado pode refletir uma réplica ausente, e não economia obtida pelo dimensionamento.

### 11.6.2 Atividade

1. Registre primários, réplicas e espaço usado por `brasil-conflito`.
2. Confira onde suas cópias estão alocadas e se o índice está saudável.
3. Recalcule o cenário de 100 GB/dia com retenção de 30 dias, mantendo `F = 1` e uma réplica.
4. Compare com 10 dias e explique o efeito da retenção.
5. Liste o que ainda falta medir para recomendar hardware: ingestão de pico, consultas, concorrência, recuperação e uso de memória.

Com 30 dias, os primários somam **3.000 GB**, e as duas cópias somam **6.000 GB**. A retenção triplicou o volume; a quantidade de réplicas permaneceu igual. Não altere a retenção nem as réplicas dos índices reais para resolver esta atividade.

### 11.6.3 Validando com um teste de carga

Faça a validação em um ambiente separado, com hardware e configuração próximos dos pretendidos. A aula na VM ajuda a ler métricas, mas não substitui o teste do ambiente de produção.

1. Defina as metas: ingestão sustentada, pico, concorrência, latência e taxa de erro aceitáveis.
2. Prepare documentos e consultas representativos, incluindo campos, pipelines e tamanho das respostas.
3. Execute ingestão e consultas juntas, por tempo suficiente para observar merges, cache e variações de carga.
4. Aumente a carga em etapas e registre throughput, p95/p99, erros, filas e utilização de recursos.
5. Identifique o primeiro limite encontrado e altere uma variável por vez.
6. Em um teste planejado, confira se as metas continuam atendidas com um nó indisponível e durante a recuperação.

Uma taxa de ingestão alta obtida sem consultas e sem réplicas não deve ser usada como capacidade garantida do cenário completo. Da mesma forma, um teste curto pode terminar antes de aparecer o custo acumulado de merges.

O [Elastic Rally](https://esrally.readthedocs.io/en/stable/) é uma ferramenta para benchmarks do Elasticsearch. Usá-lo com uma carga representativa exige preparação; não é necessário instalá-lo ou gerar carga sobre a VM da turma para concluir este capítulo.

### 11.6.4 Registrando o plano final

| Item do plano | O que entregar |
|---|---|
| Premissas | Fontes, volume, crescimento, retenção e metas |
| Arquitetura | Funções, camadas, nós e domínios de falha |
| Armazenamento | Primários, réplicas, espaço útil e snapshots |
| Performance | Carga aplicada, throughput, latências e erros |
| Recuperação | Cenário de falha, capacidade restante e tempo medido |
| Custos | Recursos ativos, repositório, rede e margem de expansão |
| Revisão | Indicadores acompanhados e condições para reavaliar o plano |

Estime também o tempo disponível para reagir ao crescimento. Como aproximação, `folga até o limite planejado ÷ crescimento líquido diário` indica quantos dias restam. Use o crescimento **líquido**, considerando o que entra e o que sai pela retenção, e confira se o resultado permite ampliar a infraestrutura antes de atingir o limite.

## 11.7 Visão gráfica da tabela

Uma representação gráfica ajuda a comparar cenários, mas precisa manter as grandezas separadas. Use gráficos diferentes para volume, memória e desempenho; eles respondem a perguntas distintas. Para a tabela de 11.5.5:

- Eixo horizontal: relação disco/RAM `Q`.
- Eixo vertical: RAM total estimada em GB.
- Volume local fixo: 2.000 GB.

A curva de RAM é decrescente: `RAM = 2.000 ÷ Q`. Um gráfico que cresce por multiplicar o volume por `Q` representa uma premissa diferente e não deve orientar esse cálculo.

<details>
<summary>Referência visual para conferir a interpretação dos eixos</summary>

![Representação gráfica para comparação com a relação disco/RAM](https://github.com/user-attachments/assets/2f057275-694f-4cea-ac08-ace711d0f9d7)

Identifique a fórmula que gerou cada série antes de interpretar o gráfico. Compare-a com o volume fixo e a RAM estimada na tabela da aula; não associe uma curva a hot, warm ou frozen sem requisitos de acesso e armazenamento.

</details>

### 11.7.1 Gráficos úteis para acompanhar o plano

| Gráfico | O que verificar |
|---|---|
| Disco usado ao longo dos dias | Tendência, retenção efetiva e aproximação do limite planejado |
| Ingestão recebida e processada | Momentos em que o recebimento supera o processamento |
| p95 das consultas por nível de concorrência | Carga a partir da qual a meta deixa de ser atendida |
| CPU, heap e GC durante o teste | Correlação entre saturação e piora do serviço |
| Recuperação de shards ao longo do tempo | Duração e impacto da recomposição do cluster |

Em um ambiente com retenção constante e carga estável, o volume pode se aproximar de um patamar após preencher a janela de retenção. Se continuar crescendo, verifique aumento da ingestão, mudanças de tamanho, índices fora da política ou exclusões que ainda não ocorreram.

Ao apresentar um plano de capacidade, entregue o volume previsto, a arquitetura, as premissas de falha e os resultados dos testes. **O resultado das contas deve ser explicado, não apenas convertido em uma quantidade de máquinas.**
