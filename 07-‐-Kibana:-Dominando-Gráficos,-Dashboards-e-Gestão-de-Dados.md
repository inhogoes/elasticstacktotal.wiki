## 7.1  Introdução

Nosso objetivo é que iniciemos nossas atividades de análise. Nesse contexto estaremos trabalhando com o Kibana. Segue abaixo a relação das principais etapas que precisam ser concluídas para o desenvolvimento do nosso laboratório. 

| **Etapa**                        | **Atividade**                                 | **Descrição**                                                                                                                                                       |
|-----------------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Configuração do Elasticsearch** | Instalação e inicialização                   | Certifique-se de que o Elasticsearch está instalado e em execução.                                                                                               |
|                                   | Índices configurados                         | Garanta que os índices necessários já foram criados no Elasticsearch.                                                                                            |
|                                   | Autenticação e permissões                    | Configure usuários e permissões, caso esteja usando o recurso de segurança do Elasticsearch.                                                                     |
| **Instalação do Kibana**          | Download e instalação                        | Baixe a versão do Kibana compatível com o Elasticsearch e instale-a.                                                                                             |
|                                   | Configuração do `kibana.yml`                 | Configure o arquivo de configuração para conectar o Kibana ao Elasticsearch:                                                                                     |
|                                   |                                               | - Endereço do host do Elasticsearch.                                                                                                                             |
|                                   |                                               | - Credenciais (caso necessário).                                                                                                                                 |
|                                   |                                               | - Parâmetros de segurança (se SSL/TLS estiver habilitado).                                                                                                       |
| **Conexão com o Elasticsearch**   | Testar conexão                               | Certifique-se de que o Kibana consegue se conectar ao Elasticsearch.                                                                                             |
|                                   | Verificar acesso ao painel                   | Teste a conexão acessando o Kibana pelo navegador e verificando se o painel principal é carregado.                                                               |
| **Importação ou criação de dados**| Envio de dados                               | Caso ainda não tenha dados no Elasticsearch, envie-os utilizando APIs, ferramentas de ingestão ou outros métodos.                                               |
|                                   | Criação de índices                           | No Kibana, configure os padrões de índice (index patterns) para vincular os dados ao painel de visualização.                                                     |
| **Configuração de segurança**     | Controle de acesso baseado em funções (RBAC) | Ative o controle de acesso baseado em funções para gerenciar quem pode visualizar e modificar informações no Kibana.                                             |
|                                   | Criptografia e autenticação                  | Habilite criptografia e autenticação para proteger suas conexões.                                                                                                |
| **Personalização do Kibana**      | Exploração de recursos                       | Explore os recursos de dashboards, visualizações e ferramentas como Canvas, Lens, e Elastic Maps.                                                                |
|                                   | Criação de painéis                           | Crie os painéis de controle que atendam às suas necessidades.                                                                                                    |

Devemos partir do princípio das relações entre o kibana e os índices que serão analisados, podendo ser apenas um ou quantos índices estiverem relacionados com a atividade de análise. 

## 7.2 Boas vindas do kibana

![image](https://github.com/user-attachments/assets/432396d7-36ae-494b-9060-e64aaace41ba)


O **Kibana** é uma ferramenta essencial no Elastic Stack, projetada para visualização e análise de dados armazenados no Elasticsearch. Ele oferece uma interface intuitiva que facilita a criação de gráficos e dashboards interativos, permitindo que usuários de diferentes níveis técnicos extraiam insights visuais a partir de grandes volumes de dados.

As principais características do Kibana incluem a capacidade de criar gráficos em tempo real, personalizar dashboards para diferentes necessidades, e utilizar diversas ferramentas de visualização, como o **Lens**, **Maps**, **Canvas**, e os próprios **Dashboards**.


## 7.3 Lens

O **Kibana Lens** é uma ferramenta de visualização altamente intuitiva, projetada para que usuários possam criar gráficos de maneira rápida e flexível. A interface drag-and-drop (arrastar e soltar) facilita a construção de visualizações de dados complexas sem a necessidade de conhecimento profundo de consulta ou de linguagens específicas.

- **Drag-and-drop**: Com uma interface simples, o Lens permite arrastar campos e imediatamente visualizar gráficos dinâmicos.
- **Sugestões automáticas**: À medida que você adiciona campos, o Lens sugere automaticamente a melhor visualização com base nos dados.
- **Flexibilidade**: Você pode alternar facilmente entre diferentes tipos de gráficos, como barras, linhas e gráficos de área, sem precisar reconfigurar a consulta de dados.

O Lens é ideal para usuários que precisam criar gráficos rapidamente sem precisar escrever consultas complexas, mas também é robusto o suficiente para aqueles que desejam fazer análises mais detalhadas.

## 7.4 Maps

O **Kibana Maps** permite a visualização de dados geoespaciais, tornando-o uma ferramenta poderosa para explorar informações que incluem coordenadas geográficas. Ele é ideal para monitoramento de ativos, análise de dados espaciais e acompanhamento de eventos em locais específicos.

- **Visualização de dados geoespaciais**: É possível criar mapas interativos que mostram dados baseados em localização geográfica.
- **Suporte para diferentes fontes de dados**: O Maps permite que você trabalhe com dados do Elasticsearch, além de integrar dados externos através de fontes de dados públicas.
- **Filtros dinâmicos**: Com a capacidade de aplicar filtros em tempo real, é possível focar em áreas geográficas específicas e visualizar tendências ou eventos em determinadas regiões.

O Kibana Maps é extremamente útil para empresas que monitoram dados distribuídos geograficamente, como redes de distribuição de produtos, segurança pública ou operações logísticas.

## 7.5 Canvas

O **Kibana Canvas** é uma ferramenta visual avançada que permite criar apresentações ricas e interativas, utilizando dados em tempo real do Elasticsearch. Ele é ideal para a criação de **dashboards personalizados e infográficos** com um alto grau de flexibilidade e personalização gráfica.

- **Design interativo**: Com o Canvas, você pode criar apresentações visuais detalhadas e integradas diretamente aos seus dados, personalizando completamente a aparência e o layout.
- **Interatividade em tempo real**: As apresentações criadas no Canvas podem ser alimentadas por dados dinâmicos do Elasticsearch, permitindo que o conteúdo seja atualizado em tempo real.
- **Linguagem de expressões do Canvas**: Para usuários mais avançados, o Canvas permite a construção de visualizações com base em uma linguagem de expressões que oferece maior controle e personalização das visualizações.

O Canvas é ideal para criar relatórios e painéis executivos com alto impacto visual, combinando dados e design gráfico em um só lugar.

## 7.6 Dashboards

Os **Dashboards** no Kibana são uma das suas funcionalidades mais poderosas, permitindo que você combine várias visualizações (gráficos, mapas, tabelas) em um único painel interativo. Eles são utilizados para monitorar dados em tempo real e fornecer insights rápidos para diferentes públicos.

- **Agregação de visualizações**: Você pode combinar gráficos criados com Lens, Maps e outros elementos em um único painel.
- **Interatividade**: Dashboards no Kibana são interativos, permitindo que os usuários apliquem filtros dinâmicos e explorem os dados em diferentes perspectivas.
- **Compartilhamento**: Os dashboards podem ser facilmente compartilhados com outros usuários ou exportados, facilitando a colaboração e a análise de dados em equipe.

## 7.6.1 Iniciando laboratório: 

Para a execução da nossa atividades estaremos trabalhando com o DATASE < brazil_car_price.zip >. Essa fonte de dados contém dados referente os preços médios de carros no Brasil, extraído da Tabela FIPE, estaremos trabalhando com uma fonte de 2022. Base nacional com os preços de veículos novos e usados. Incluindo informações do tipo: 

- marca;
- modelo;
- ano do modelo;
- preço médio em reais (BRL);  

https://github.com/tornis/elastic-machine-learning/blob/main/brazil_car_price.zip

![image](https://github.com/user-attachments/assets/686aa81a-1ce9-4033-9e17-476e8b236a5e)

Este conjunto de dados também podem ser encontrado kaggle, oferecendo informações sobre o preço médio de carros vendidos no Brasil. 

https://www.kaggle.com/datasets/vagnerbessa/average-car-prices-bazil/code

![image](https://github.com/user-attachments/assets/6dba789f-ba9a-488c-b8db-c9c4972c5f6e)

## 7.6.2 Layout do arquivo de trabalho. 

- Descrição Geral 

O dataset contém informações sobre veículos no Brasil, com dados estruturados em várias categorias que auxiliam na análise de preços médios de carros. Ele é útil para estudos de mercado, avaliação de veículos usados e novos, e análise de tendências de preços no setor automobilístico

| **Coluna**       | **Descrição**                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------|
| **Marca**         | Nome da fabricante do veículo (ex.: Fiat, Volkswagen, Chevrolet).                            |
| **Modelo**        | Descrição do modelo do carro (ex.: Gol, Uno, Corolla).                                        |
| **Ano**           | Ano do modelo do veículo (ex.: 2020, 2022).                                                  |
| **Combustível**   | Tipo de combustível utilizado (ex.: Gasolina, Diesel, Etanol).                                |
| **Câmbio**        | Tipo de transmissão (ex.: Manual, Automático).                                               |
| **Preço Médio**   | Valor médio de mercado do veículo no ano correspondente.                                      |
| **Código FIPE**   | Código único para cada combinação de marca, modelo e ano, usado para consultas na Tabela FIPE. |

- Suas possíveis aplicações podem ser:

- Estudos de Mercado: Análise de tendências de preços de veículos por ano, marca ou modelo.
- Avaliação de Veículos: Determinar o valor médio de um veículo específico para compra, venda ou seguro.
- Previsões e Modelagens: Usado em modelos de machine learning para prever preços com base em características como ano, combustível e marca.
- Consultas e Referências: Ferramenta essencial para concessionárias, seguradoras e consumidores finais.

## 7.6.3. Estrutura e Utilidade do Dataset

Organização e Clareza: O dataset parece bem estruturado, com colunas claras e intuitivas, o que facilita a análise e a exploração dos dados.
Abrangência: Com informações como marca, modelo, ano, combustível e câmbio, é possível realizar análises ricas sobre o mercado automotivo brasileiro.
Relevância: A presença do código FIPE, um identificador único, permite o cruzamento com outras bases de dados ou verificações mais precisas.

## 7.6.3.1. Possibilidades de Análises Estatísticas

- Tendência de Preços por Ano:
- Identificar a desvalorização média de veículos conforme o ano do modelo.
- Verificar a diferença de preço entre carros novos e usados.
- Comparação por Combustível:
- Analisar a diferença de preço entre carros que utilizam gasolina, diesel, etanol ou outras opções.
- Identificar quais combustíveis estão associados aos veículos de maior ou menor valor médio.

## 7.6.3.2 Impacto do Tipo de Câmbio:

- Comparar preços entre veículos com transmissão manual e automática.
- Avaliar a evolução do mercado em termos de preferência por câmbios automáticos.
- Marcas e Modelos Mais Valorizados:
- Determinar quais marcas e modelos possuem o maior preço médio. 
- Identificar padrões de desvalorização entre diferentes fabricantes.

## 7.6.3.3 Possíveis Insights de Mercado
 Preferências do Mercado: A distribuição de dados entre marcas e modelos pode indicar quais fabricantes dominam o mercado.

- Segmentação por Preço:

- Classificar veículos em categorias (popular, intermediário, premium) com base no preço médio.
- Efeito da Idade do Veículo: Identificar os anos mais comuns em que veículos desvalorizam significativamente.

## 7.6.3.4 Limitações e Validações Necessárias

- Verificação de Dados Faltantes ou Inconsistentes:
- Checar se há valores ausentes ou anômalos, como preços muito baixos ou excessivamente altos.

Atualidade dos Dados:

Verificar se os preços médios estão atualizados ou se representam apenas um ano específico.

## 7.6.3.5. Análises Avançadas

Com técnicas analíticas mais elaboradas, podemos:

- Predizer Preços: Usar modelos de Machine Learning para prever preços de veículos com base nos atributos disponíveis.
- Agrupamento por Similaridade: Criar clusters de veículos com características semelhantes para entender padrões no mercado.
- Comparações Regionais (se disponível): Associar os dados com regiões para analisar variações geográficas nos preços.

Apenas para que tenhamos uma visão geral das análises possíveis, abaixo está a tabela contendo informações referente as principais análises do nosso DATASET. 

| **Métrica**         | **Valor (R$)**      | **Descrição**                                                                                 |
|---------------------|---------------------|---------------------------------------------------------------------------------------------|
| count               | 10.746 registros   | Número total de registros avaliados no dataset.                                             |
| mean                | R$ 105.837,56      | Média aritmética do preço médio dos veículos no dataset.                                    |
| std                 | R$ 75.463,12       | Desvio padrão, representando a dispersão dos preços médios em relação à média.              |
| min                 | R$ 25.000,00       | Menor preço médio encontrado no dataset.                                                   |
| 25%                 | R$ 60.000,00       | Valor que delimita os 25% dos veículos mais baratos (primeiro quartil).                     |
| 50% (mediana)       | R$ 85.000,00       | Valor central que separa os 50% inferiores dos 50% superiores dos preços (mediana).         |
| 75%                 | R$ 130.000,00      | Valor que delimita os 25% dos veículos mais caros (terceiro quartil).                       |
| max                 | R$ 550.000,00      | Maior preço médio encontrado no dataset.                                                   |


## 7.7 Importação e dados com a criação de índice

## 7.7.1 Machine Learing

Na opção de menu do kibana selecione Machine Learning 

![image](https://github.com/user-attachments/assets/ad832ebe-6153-49e2-a543-210516bd3ca0)

## 7.7.2 Data Visualizer

Na página Machine Learning  temos acesso ao Data Visualizer

A ferramenta Machine Learning Data Visualizer ajuda você a entender seus dados, analisando as métricas e os campos em um arquivo de log ou em um índice Elastisearch existente.

## 7.7.3 Select file

- Selecione a opção "Select file"

![image](https://github.com/user-attachments/assets/f949f3ba-f363-4760-afb1-5e51ec1a3df9)

- Select or drag and drop

-  Utilize o "Select or drag and drop a file" para iniciarmos a importação dos dados


![image](https://github.com/user-attachments/assets/95b388f5-efdf-4d8a-87e4-79d71a1aa316)

## 7.7.5 Tela de Data Visualizer

![image](https://github.com/user-attachments/assets/e95ae893-ed24-47f3-a6dd-25b86fa63e7d)

## 7.7.6  Sumário de importação 

![image](https://github.com/user-attachments/assets/267d26d3-74a0-4b40-a05f-4edb5623cced)

Importante ressaltar o fato de que o processo de importação realizou preliminarmente uma análise descritiva. 

![image](https://github.com/user-attachments/assets/924b7731-06f1-4bd1-b457-f7bd257d2db1)

 - Breve descrição: 

A estatística descritiva tem como objetivo coletar, organizar, resumir e apresentar dados de forma clara e objetiva, utilizando tabelas, gráficos e medidas numéricas como média, mediana, desvio padrão, percentis e amplitude. Seu objetivo é descrever as principais características de um conjunto de dados, permitindo uma compreensão inicial dos padrões e tendências presentes, sem fazer inferências ou previsões sobre uma população maior. É amplamente utilizada como etapa preliminar em análises mais complexas.

- Outras análises 

![image](https://github.com/user-attachments/assets/63cb5b79-7377-4802-a6a6-f4ba9188f14a)

## 7.7.8 Importando dados -  Dataset

![image](https://github.com/user-attachments/assets/6b701998-c6bd-492b-8572-6195abfd6a59)

## 7.7.9  Opção Advanced

Se dermos uma olhada na opção "Advanced" serão apresentada algumas opções tais como: 

- Definição do meu Index settings para o índice; 
- Mapeamento onde já foram identificados os tipos de campos, sugerindo o mapeamento; 
- Construção do pipeline para carga do arquivo. 

![image](https://github.com/user-attachments/assets/13f31292-fbb1-48a1-badd-40a4e072bf7f)

## 7.7.10  Fluxo de importação 

Para nosso laboratório deverão ser importados, um total de 600.000 registros aproximadamente

![image](https://github.com/user-attachments/assets/f4d5923f-14c1-4fe6-85dc-6eb87f1d2463)

## 7.7.11  Descrição

- Index Management

O Index Management no Elasticsearch é a funcionalidade responsável por gerenciar os índices de dados armazenados no cluster. Ele engloba a criação, configuração, manutenção e exclusão de índices. As principais ações incluem:

Criação de índices: Definir o mapeamento, número de shards e réplicas.
Rotação de índices: Configurar políticas para a criação de novos índices, garantindo que os dados antigos sejam arquivados ou excluídos.
Políticas de ciclo de vida (ILM): Automatizar a transição de dados entre fases (hot, warm, cold, delete) para otimizar custos e desempenho.
Monitoramento e otimização: Analisar a saúde dos índices, alocação de shards e utilização de recursos.

- Data View Management

O Data View Management (anteriormente conhecido como Index Patterns no Kibana) é utilizado para criar e gerenciar as visualizações de dados disponíveis na interface do Kibana. Ele atua como uma camada lógica sobre os índices físicos, permitindo:

Definir padrões de índices: Agrupar múltiplos índices usando expressões como logs-* para unificar a análise.
Campos e mapeamentos: Personalizar quais campos são exibidos e suas características, como tipos de dados ou scripts personalizados.
Interação com ferramentas do Kibana: Data views são essenciais para dashboards, visualizações e ferramentas analíticas como Lens, Discover e Visualize.

- Create Filebeat Configuration

O Filebeat é um agente leve que coleta e envia logs para o Elasticsearch ou Logstash. A configuração do Filebeat envolve:

Configuração de inputs:

Identificar os arquivos de log ou streams que o Filebeat deve monitorar.
Exemplos incluem logs de sistemas, servidores web (Apache/Nginx), ou aplicações customizadas.
Configuração de módulos:

Ativar módulos predefinidos para simplificar a coleta de logs específicos, como Apache, MySQL, ou Redis.
Processamento de logs:

Aplicar processadores para filtrar, enriquecer ou transformar os logs antes de enviá-los, como adicionar campos customizados ou remover dados sensíveis.
Saída (output):

Definir o destino dos logs, como Elasticsearch, Logstash ou outro endpoint.

## 7.7.12 Filebeat Configuration

- Vamos dar uma olhada no Filebeat configuration

![image](https://github.com/user-attachments/assets/526c6e40-e537-48c6-b3da-3ff206d70d43)

## 7.7.13 Criação dos Painéis

Estaremos a partir deste ponto criando nossos painéis a partir dos dados que foram importados, faremos algumas descobertas, estaremos utilizado o Discovery. Para que possamos executar nossa atividades será necessário a criação do nosso Data View. O Data View é o que faz o link entre o kibana e ao índice ou aos índices, para que possamos construir nossas análises através do Data View. 

## 7.7.14 Data View

Siga o fluxo:

![image](https://github.com/user-attachments/assets/a22eac69-df8a-4d4b-b8f2-af3dfa826d1f)

## 7.7.14.1 Criando Data View

Selecione a opção : Create Data View

![image](https://github.com/user-attachments/assets/784a98b3-af08-448c-8af3-fcb677b0bc4c)
 
## 7.7.14.2  Tela de criação do Data View

Na criação do Nosso Data View será necessário que façamos a identificação do Data View e o seu Index pattern

![image](https://github.com/user-attachments/assets/8197760a-ff1b-43eb-a3c5-a23c487343ba)

## 7.7.14.3 Leitura do Mapping 

Assim que salvo o arquivo o kibana fará uma leitura do Mapping do Data View

![image](https://github.com/user-attachments/assets/35f1f8aa-3a7d-4b9e-b7db-9b2ea2a00363)

Apenas para que você se familiarize com os atributos, segue a tabela com a tradução. 

| **Campo**              | **Tradução**              |
|-------------------------|---------------------------|
| _id                    | Identificação única       |
| _index                 | Índice                   |
| _score                 | Relevância (pontuação)   |
| _source                | Fonte (dados originais)  |
| authentication         | Autenticação             |
| keyword                | Palavra-chave            |
| avg_price_brl          | Preço médio (BRL)        |
| brand                  | Marca                    |
| engine_size            | Tamanho do motor         |
| fipe_code              | Código FIPE             |
| fuel                   | Combustível              |
| gear                   | Transmissão (câmbio)     |
| model                  | Modelo                   |
| text                   | Texto                    |
| month_of_reference     | Mês de referência        |
| year_model             | Ano do modelo            |
| year_of_reference      | Ano de referência        |

## 7.7.14.4 Ajustes no Data View

- Vamos criar o seguinte cenário: 

A partir de um field mapeado e identificado no meu Data View, gostaria de ao selecionar uma opção como por exemplo "brand" , gostaria que o kibana apontasse para a referência da origem dos dados, como por exemplo uma página externa. Isso só é possível através do tratamento do campo. Vamos criar um link de acesso externo, criando a relação do campo com uma página externa. 

Como estaremos visualizado os dados no Discovery o link criou a relação com a página externa. 

![image](https://github.com/user-attachments/assets/fb04f88d-2a6d-40f9-bfe9-6618cda7f7f1)

## 7.7.14.5 Visualizando dados no Discover

- No menu principal selecione a opção Discovery. 

![image](https://github.com/user-attachments/assets/582f8bb5-6daa-4ae5-a58e-7d2377303ec4)

Estaremos acessando a nossa referência do Data View. 

![image](https://github.com/user-attachments/assets/6a18f277-16c7-44d8-b152-5323d82f92f1)

Vamos dar uma olhada na estrutura de colunas que foram utilizadas para visualização dos dados no Discovery


![image](https://github.com/user-attachments/assets/f539e3d2-7378-4210-a84d-ee0197107a4c)

Nota: Ao selecionar a opção de brand você será direcionado para o site da referência pois ele se transformou em um link conforme nossas configurações. 

## 7.7.14.6 Editando Data Viewer(year_model) 

Partindo do pressuposto que já entendemos como editar os atributos, ou seja, nossas colunas do Data Viewer, Vamos editar o campo: year_model 

Analisemos o seguinte cenário.

Sabemos que na nossa fonte de dados existem veículos com mais de 30(trinta) anos. Vamos dar uma olhada na nossa tabela: 
| **Sinalizador**       | **Faixa Etária do Veículo** | **Referência (anos de uso)** | **Descrição**             | **Aptidão para Seguro**       |
|-----------------------|-----------------------------|-----------------------------|--------------------------|-------------------------------|
| 🟢 (Verde)            | Veículos com até 10 anos    | 0 - 10                     | Veículos relativamente novos | Apto                          |
| 🟡 (Amarelo)          | Veículos entre 10 e 20 anos | 10 - 20                    | Veículos usados moderadamente | Apto com restrição            |
| 🔴 (Vermelho)         | Veículos acima de 20 anos   | > 20                       | Veículos antigos ou clássicos | Seguro especial          |

Para nosso laboratório estaremos utilizado o Set format tipo: Color

- "Set your preferred format for displaying the value"
Este parâmetro permite escolher como os valores de um campo específico serão exibidos no Discover, Visualizations, Dashboards, e outras partes do Kibana.
Exemplos de formatações:

- Numérica: Milhares separados por vírgulas ou pontos, ou formatação decimal com número fixo de casas.
Moeda: Exibir valores com símbolos monetários (e.g., $100.00).
Data/Hora: Ajustar o formato de timestamps.
Color: Alterar a cor do valor com base em condições específicas.

- "Changing the format can affect the value and prevent highlighting in discover"

Alterar o formato pode modificar a representação dos dados, mas isso é apenas visual; o valor bruto no Elasticsearch permanece o mesmo.
Problemas com destaque (highlighting):
O Discover aplica realce (highlighting) aos termos correspondentes em consultas de busca.
Quando um campo é formatado, o valor exibido pode não corresponder ao valor bruto armazenado, o que pode desabilitar o destaque de trechos na interface.

- "Format: (Color)"
O formato "Color" é usado para aplicar cores a valores com base em condições definidas pelo usuário.

Exemplo de uso:
Você pode configurar que valores acima de um limite (e.g., 1000) sejam exibidos em vermelho, valores médios em amarelo, e baixos em verde.
Como configurar:

No painel de definição do campo no Kibana:
Selecione "Color" como formato.

Configure intervalos ou condições para aplicar cores específicas. Benefícios do Formato de Cor. Destaque visual: Ajuda a identificar valores críticos rapidamente, como altos custos ou temperaturas extremas. Análise mais eficiente: Simplifica a detecção de padrões e anomalias nos dados.

![image](https://github.com/user-attachments/assets/9ada8298-5549-4947-a6e2-56cdbf316206)

Vamos dar uma olhada no Discovery para ver a aplicação das nossas alterações: 

![image](https://github.com/user-attachments/assets/cdbdde28-c5c6-425e-b4ce-606122e82edb)

Sobre as principais implementações de Set Custom Label, Set Custom Description e Set Format no Kibana para atributos do Data View

![image](https://github.com/user-attachments/assets/ea8d12a0-0bb3-4956-b43b-1a28b84d011f)

O Kibana oferece opções de personalização de campos no Data View, permitindo que você ajuste a apresentação e usabilidade dos dados para melhor análise e interpretação. Vamos detalhar as possibilidades de cada configuração com exemplos

## 7.7.14.7 Set Custom Label

Define um rótulo personalizado para os campos exibidos nas visualizações do Kibana, substituindo o nome original do campo.

Possibilidades:
Renomear campos técnicos: Torna os nomes de campos mais amigáveis para os usuários.
Contextualizar campos: Adiciona mais clareza sobre o propósito do dado.

![image](https://github.com/user-attachments/assets/dd6f89cf-56d6-431b-b248-59f7fe7ffa51)

## 7.7.14.8. Set Custom Description

Adiciona uma descrição informativa para os campos, que aparece como uma dica para os usuários ao interagir com o campo no Discover ou ao criar visualizações.

![image](https://github.com/user-attachments/assets/86708d88-22b0-46e0-a547-cec2bcba0199)

Controla como os valores de um campo são exibidos no Kibana. Alterar o formato pode destacar, simplificar ou contextualizar os dados apresentados.

Possibilidades:

Aplicar formatos numéricos: Definir casas decimais, moeda, porcentagem, etc.
Adicionar cores: Destaque visual para valores críticos.
Formatar datas e horários: Ajustar a exibição de timestamps.

Possibilidades:
Documentar campos: Explica o uso ou a origem dos dados.
Facilitar entendimento para novos usuários: Indica como o campo deve ser interpretado.

## 7.8 Laboratório : Criando Gráficos no Lens

Antes de iniciarmos nossas atividades, vamos dar uma olhada no repositório de onde estaremos buscando dados para nossos laboratórios a Kaggle

Referência: https://www.kaggle.com/

O Kaggle é uma plataforma online voltada para cientistas de dados e entusiastas de machine learning. Ele oferece ferramentas e recursos para aprender, praticar e competir em projetos de análise e modelagem de dados. Alguns dos principais recursos incluem:

Competições: Desafios de machine learning com prêmios, onde os participantes resolvem problemas reais usando conjuntos de dados fornecidos.
Kernels: Ambientes de notebooks baseados em Python ou R, executados na nuvem, para explorar e analisar dados diretamente na plataforma.
Datasets: Repositório com milhares de conjuntos de dados públicos gratuitos, cobrindo diversas áreas como saúde, finanças e esportes.
Comunidade: Fóruns, tutoriais e uma rede global de cientistas de dados para troca de conhecimentos e boas práticas.
Aprendizado: Cursos introdutórios gratuitos sobre ciência de dados, aprendizado de máquina e Python.
É amplamente utilizado para aprendizado, networking e solução de problemas reais no campo da ciência de dados

![image](https://github.com/user-attachments/assets/2c80d897-426a-43b3-9850-93de7cf097bb)


Neste laboratório, vamos criar gráficos no Kibana utilizando o **Lens** e um dataset real. O dataset que utilizaremos é sobre **conflitos no Brasil**, e vamos mostrar como importá-lo no Kibana e usá-lo para criar visualizações.

Vamos dar uma olhada na estruturação dos dados: 

O Brazil Conflict Tracker (2018-2023) é um conjunto de dados disponível no Kaggle que documenta eventos de conflitos no Brasil entre 1º de janeiro de 2018 e 20 de janeiro de 2023. Compilado por Justin2028, o dataset utiliza informações do Armed Conflict Location & Event Data Project (ACLED), uma organização especializada em dados desagregados de conflitos e mapeamento de crises. 
KAGGLE

-Principais características do dataset:

Período Abrangido: 1º de janeiro de 2018 a 20 de janeiro de 2023.

Fontes de Dados: Dados oficiais do ACLED, que coleta informações de conflitos a partir de fontes locais, regionais, nacionais e internacionais.

Conteúdo: Inclui eventos violentos e não violentos, como protestos, confrontos e outras formas de conflito.

Variáveis Incluídas:

- Data do Evento (EVENT_DATE): Data específica do ocorrido.
- Tipo de Evento (EVENT_TYPE): Classificação geral do conflito.
- Subtipo de Evento (SUB_EVENT_TYPE): Detalhamento específico do tipo de conflito.
- Ator 1 (ACTOR1): Principal participante envolvido.
- Ator 2 (ACTOR2): Outro participante associado ao evento.
- Localização (LOCATION): Local exato do evento.
- Latitude e Longitude: Coordenadas geográficas do local.
- Número de Fatalidades (FATALITIES): Total de mortes reportadas no evento.

Este dataset é valioso para análises de segurança pública, estudos de ciência política e pesquisas sobre a dinâmica de conflitos no Brasil. A inspiração para sua criação veio após a invasão ao Congresso Nacional em 8 de janeiro de 2023, destacando a importância de monitorar e analisar eventos de conflito no país

## 7.8.1 Download do dataset

Primeiro, precisamos baixar o dataset que será usado para criar os gráficos. Siga os passos abaixo:

## 7.8.1.1 Acesse o link para download do dataset:

 **Dataset:** [Conflitos no Brasil](https://github.com/tornis/datasets/raw/refs/heads/master/brazil_conflict.zip).

## 7.8.1.2 Download: brazil_conflict.zip

Baixe o arquivo **brazil_conflict.zip** e descompacte o conteúdo para obter o arquivo CSV que será importado para o Kibana.

## 7.8.1.3  Importar o dataset no Kibana usando o Data Visualizer

O Kibana possui uma ferramenta chamada **Data Visualizer**, que facilita a importação de arquivos CSV para análise. Vamos utilizá-la para importar o dataset que baixamos. Siga os passos abaixo:

## 7.8.1.4. **Acesse o Kibana**:
   - No painel do Kibana, acesse o menu lateral esquerdo e clique em **Machine Learning**.

![image](https://github.com/user-attachments/assets/dcb1fdbd-aece-4f22-9d47-c4f53f98174e)

Vamos dar uma olhada na terminologia de Machine Learning (ML)

Machine Learning (ML) é um ramo da inteligência artificial que utiliza algoritmos e modelos matemáticos para que sistemas possam aprender padrões e tomar decisões a partir de dados, sem serem explicitamente programados para isso. Ele capacita máquinas a melhorar seu desempenho em tarefas específicas à medida que recebem mais dados, dividindo-se em categorias principais como aprendizado supervisionado (quando os dados possuem rótulos), não supervisionado (sem rótulos) e por reforço (baseado em interações e recompensas). ML é amplamente utilizado em aplicações como reconhecimento de imagem, previsão de tendências, processamento de linguagem natural e sistemas de recomendação.

## 7.8.1.5 **Abrir o Data Visualizer**:

   - Dentro da seção de **Machine Learning**, clique em **File** em Data Visualizer.

![image](https://github.com/user-attachments/assets/8c890846-307d-4a66-8b39-e5b6e9650a8b)

   - Selecione a opção **Importar dados de um arquivo**.

![image](https://github.com/user-attachments/assets/ff20e36a-8ce8-4236-adfe-23db1f15f367)

   - Clique no botão **** e selecione o arquivo **Brazil Political Violence and Protests Dataset.csv** que foi extraído do arquivo zip.


## 7.8.1.6 **Visualizar os dados**:

   - Após o upload, o Data Visualizer irá analisar o CSV e mostrar uma prévia dos dados. Verifique se os dados foram carregados corretamente. Você verá as colunas do CSV como `ACTOR1`, `ACTOR2`, `COUNTRY`, `EVENT_DATE`,`FATALITIES`, etc.
   - O Kibana detecta automaticamente os tipos de dados para cada coluna, como datas, números e strings.

![image](https://github.com/user-attachments/assets/670cf3d1-93aa-42f0-86a6-b9ecfe35c90a)

Importante: 

Para nosso laboratório estaremos dando tratamento para atributos específicos, são elas: 

- Latitude;
- Longitude; 
- EVENT_DATE

Selecione a opção de importação dos dados: 

![image](https://github.com/user-attachments/assets/1cd69c99-553e-41a9-a319-2048fd7115ea)

Será necessário que façamos algumas alterações para que não haja conflitos em relação ao nome das variáveis/atributos

![image](https://github.com/user-attachments/assets/0b19d6b6-191d-4b79-a55d-9ea70c5bc234)


Uma outra alteração necessária será a inclusão do bloco "EVENT_DATE" para formatação de processor da data no momento da importação dos dados. 

![image](https://github.com/user-attachments/assets/c88a6a32-7c9d-4414-9e55-1c1f2d2ef52e)

Durante a importação dos dados teremos acesso a barra de progressão da instalação 

![image](https://github.com/user-attachments/assets/8c20f7cc-2ab6-4257-911b-0877ed2cd1a7)


Nota: Os ajustes necessários para visualização do Timestamp será demonstrado em durante o curso.

O importante é que tenhamos uma visão Geral da nossa base após a importação dos dados: 

![image](https://github.com/user-attachments/assets/fb934a5d-9ccc-4f13-8285-a8b950e26b02)


# ⚠️ **Nota Importante**

> **Por favor, leia com atenção:**

📌 **Pontos-chave:**

1. Os ajustes necessários para visualização do Timestamp serão apresentados durante o curso
2. Sobre o DataView, é possível que o mesmo seja excluindo sem interferir na estrutura de Índices que já foram criados

🔗 **Recursos adicionais:**
- [Documentação Oficial: Criação de índices](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-create-index.html)
- [Guia de Configuração: DataView](https://www.elastic.co/guide/en/kibana/current/data-views.html)


## 7.8.1.7. **Configurar o índice**:

   - Selecione a aba **Advanced** e escolha o nome do índice no campo **Index name**. Por exemplo, insira **brasil-eventos** como o nome do índice.
   - Verifique as configurações automáticas de mapeamento que o Kibana sugeriu. Vamos ajustar o mapeamento e Ingest Pipeline conforme a figura abaixo substituindo o nome "location" para geo_location e altere o type dos campos ACTOR1 e ACTOR2 no mapeamento para "Keyword", também acrescente o DATA_EVENTO no mapeamento e acrescente no Pipeline de ingestão o processor date para converter o campo EVENT_DATE para data como o Target DATA_EVENTO conforme exmplo da figura abaixo.

![image](https://github.com/user-attachments/assets/79418a1d-841f-4e87-81cd-618f578d7ff2)

## 7.8.1.8. **Iniciar a importação**:

   - Clique em **Importar** para começar a importação dos dados. O Kibana criará um índice no Elasticsearch e carregará os dados nele.
   - Se tudo correr bem, você verá a seguinte tela de sucesso:

![image](https://github.com/user-attachments/assets/2ebbb1d4-6f51-4584-a7cf-6499581f2a8e)


Visão geral do Create data view

![image](https://github.com/user-attachments/assets/7e3f250a-df1b-4940-889b-1efcb6d52a4b)

Caso a importação tenha ocorrido com sucesso podemos verificar os dados de importação através do Discovery

![image](https://github.com/user-attachments/assets/b327dc3e-5348-48ea-818c-f0337d158dc1)

Nota: É possível excluir o ( DataView )  para a criação de um outro ( DataView ) de forma individualizada, ou seja, a exclusão do DataView não impacta o Índice. 

## 7.8.1.9 **Verificar o índice**:

   - Após a importação, vá até o **Managemento>Index Management** no Kibana e verifique se o índice **brasil-eventos** foi criado.
   - Você pode navegar pelos dados para confirmar que as colunas e registros estão corretamente mapeados.

![image](https://github.com/user-attachments/assets/85daea6d-65b8-4efb-9b17-34da3e1c0feb)

## 7.8.1.10. File stats

No Elasticsearch, _file_stats ou "File Stats" refere-se a uma funcionalidade que fornece estatísticas sobre o uso do armazenamento em disco por parte do Elasticsearch. Ele é usado para monitorar como os arquivos e índices estão ocupando o armazenamento nos nós do cluster. 

![image](https://github.com/user-attachments/assets/7dcb41a4-f7ef-4829-877e-eb3bbcb00383)

| **Estatística**    | **Valor** | **Explicação**                                                                                   |
|---------------------|-----------|-----------------------------------------------------------------------------------------------|
| Mínimo (min)        | 1991      | Representa o menor valor do conjunto, indicando o início do intervalo.                        |
| Mediana (median)    | 2006      | Valor central da distribuição, com metade dos dados abaixo e metade acima.                   |
| Máximo (max)        | 2021      | Representa o maior valor do conjunto, indicando o fim do intervalo.                           |
| Intervalo (Range)   | 30        | Diferença entre o valor máximo e mínimo, mostrando a amplitude da variação (2021 - 1991).     |
| Observação          | -         | A mediana está mais próxima do máximo, sugerindo uma possível assimetria na distribuição.     |

## Os valores fornecidos representam uma distribuição numérica que descreve os dados dos Top 10, com as seguintes estatísticas:

Mínimo (min): 6586
Este é o menor valor do conjunto, indicando o ponto mais baixo entre os dados dos Top 10. Ele mostra que, mesmo no nível mais baixo do ranking, o valor é significativo.

Mediana (median): 50.494
A mediana indica o valor central, significando que metade dos valores do Top 10 estão abaixo de 50.494 e metade acima. Como ela está distante do valor mínimo, sugere que a maioria dos dados está concentrada em níveis intermediários.

Máximo (max): 1.678.001
O maior valor na distribuição reflete uma disparidade significativa em relação ao restante dos dados, mostrando que o Top 1 é consideravelmente mais elevado.

Análise da Distribuição:
Intervalo (Range):

Range = max − min = 1.678.001 − 6.586 = 1.671.415

O intervalo amplo indica alta variabilidade entre os valores do Top 10.

Assimetria na Distribuição:
A mediana (50.494) está muito mais próxima do valor mínimo (6.586) do que do máximo (1.678.001). Isso sugere uma distribuição altamente assimétrica, com uma grande concentração de valores em faixas mais baixas ou intermediárias e um ou dois valores extremos (outliers) puxando o máximo para cima.

Interpretação para os Top 10:

Os dados apresentam uma grande disparidade entre os primeiros colocados e os últimos, com valores do topo muito mais elevados em comparação com os demais.
Pode ser indicativo de um efeito de concentração, onde os maiores valores são dominantes (por exemplo, um ou dois elementos superam significativamente os outros).

## 7.9 Construção de Dashboards

Os Dashboards no Kibana são ferramentas interativas que permitem visualizar e monitorar dados armazenados no Elasticsearch de forma gráfica e intuitiva. Eles são compostos por uma coleção de visualizações, como gráficos, tabelas, mapas e métricas, organizadas em uma única interface. Os Dashboards são usados para:

- Explorar Dados: Identificar tendências, padrões e anomalias nos dados em tempo real.
- Monitorar Sistemas: Criar painéis para acompanhar métricas de desempenho, logs ou eventos específicos.
- Personalização: Podem ser configurados para atender a diferentes necessidades de negócios, com filtros, intervalos de tempo e visualizações ajustáveis.
- Compartilhamento: Dashboards podem ser compartilhados com equipes ou integrados a outras ferramentas.


## 7.9.1 Criando Dashboard

![image](https://github.com/user-attachments/assets/419af2f5-626f-44b1-ad1d-1cac0ad371ad)

## 7.9.2 Criando Dashboard vazio

## 7.9.2.1 Opções do Kibana Dashboards:

Create Visualization (Criar Visualização):

- Permite criar novas visualizações de dados a partir de índices no Elasticsearch.
- Você pode escolher o tipo de gráfico (barra, linha, pizza, tabelas, mapas, etc.) e configurar como os dados serão agregados e exibidos.
- Essas visualizações podem ser salvas para uso posterior em Dashboards ou como análises independentes.
- Add Panel (Adicionar Painel):

## 7.9.2.2 Adiciona um novo painel ao Dashboard.

- O painel pode ser uma nova visualização criada no momento ou um painel existente.
- Os painéis são as peças que compõem o Dashboard, permitindo agrupar diferentes tipos de visualizações em uma única interface.

## 7.9.2.3 Add from Library (Adicionar da Biblioteca):

- Insere uma visualização já existente, previamente salva na biblioteca do Kibana.
- É uma maneira rápida de reutilizar visualizações sem precisar recriá-las.
- Ideal para manter consistência e poupar tempo ao construir Dashboards.

## 7.9.2.4 Controls (Controles):

- Adiciona elementos interativos, como filtros e menus suspensos, ao Dashboard.
Permite que os usuários ajustem dinamicamente os dados exibidos nos painéis (ex.: selecionar intervalos de tempo, aplicar filtros de campos específicos, etc.).
- Torna o Dashboard mais dinâmico e focado nas necessidades do usuário final.

Essas opções tornam os Dashboards do Kibana altamente personalizáveis, permitindo que você combine visualizações, reutilize componentes e forneça interatividade para uma análise de dados eficiente.


![image](https://github.com/user-attachments/assets/af0e60eb-bbe4-47a8-b954-0d59b2c5194f)

## 7.9.2.5 Tela principais do Lens

![image](https://github.com/user-attachments/assets/c7e22871-889f-474f-82e9-df7459c6e998)


## 7.10 Nossa primeira KPI

Uma KPI (Key Performance Indicator) é um indicador-chave de desempenho utilizado para medir o progresso em relação a objetivos estratégicos. Ele é uma métrica específica, quantificável e relevante, que ajuda a monitorar o desempenho de uma atividade, processo ou organização, permitindo identificar se as metas estão sendo atingidas. Exemplos incluem taxa de conversão, receita mensal ou número de clientes atendidos.

Para que tenhamos uma visão real sobre os dados do nosso laboratório. Vamos fazer algumas considerações. 

- Nosso objetivo é ter uma visão Geoespacial de Eventos no Brasil ( Estaremos utilizando marcadores em vermelho ) .

![image](https://github.com/user-attachments/assets/5ee15983-59c4-4075-a0bf-01917b68df1c)

## 7.10.1 Análise Geoespacial

A presente análise utiliza dados de eventos violentos e políticos ocorridos no Brasil, conforme registrados no conjunto de dados "Brazil Political Violence and Protests Dataset". A análise foi focada nos seguintes aspectos:

a) - Distribuição Geoespacial dos Eventos 

Foi gerado um mapa de dispersão com a latitude e longitude fornecidas no conjunto de dados. Cada ponto vermelho no mapa representa um evento registrado, indicando a localização geográfica exata onde ocorreu.

b) Foco nos Eventos Violentos

- Batalhas (Battles): Conflitos armados entre grupos.
- Violência contra civis (Violence against civilians): Ataques diretos a civis.
- Explosões/Violência remota (Explosions/Remote violence): Eventos com uso de explosivos ou violência à distância.

Essas categorias foram escolhidas por representarem os tipos mais severos de violência dentro do conjunto de dados.

c) Identificação dos Top 10 Eventos mais violentos

Os 10 eventos com maior número de fatalidades foram destacados, mostrando:

- Data do Evento
- Tipo e Subtipo do Evento
- Atores envolvidos (Ex: grupos armados, gangues, policiais, civis)
- Localização (com coordenadas geográficas)
- Número de Fatalidades

Esses eventos fornecem uma visão crítica sobre os incidentes mais graves ocorridos no período analisado.

d)  Objetivo da Análise

O objetivo desta análise foi identificar e visualizar a distribuição espacial e a intensidade dos eventos violentos no Brasil. Esse tipo de estudo pode ser útil para:

- Compreender padrões de violência em diferentes regiões.
- Identificar áreas mais afetadas por conflitos e violência.
- Auxiliar na formulação de políticas públicas e estratégias de segurança.

É muito importante que tenhamos em mente que manipular dados está associando diretamente a nossa capacidade de interpretação dos antes, mesmo antes que eles sejam produzidos, pois informações são produzidas a partir da nossa necessidade. 

|   Ref. | DATA       | TIPO             | SUB TIPO   | ATOR1                       | ATOR2                        | LOCAL                       |   FATALIDADES |
|-------:|:-----------|:-----------------|:-----------|:----------------------------|:-----------------------------|:----------------------------|--------------:|
|      1 | 29/07/2019 | Batalhas         | C. Armado  | CCA: Class A Comando        | CV: Red Comando              | Altamira                    |            58 |
|      2 | 02/05/2018 | Violência contra | Ataque     | Unidentified Gangue and/or  | Civis (Brazil)               | Belem                       |            46 |
|        |            | Civis            |            | Police Milícia              |                              |                             |               |
|      3 | 27/05/2019 | Batalhas         | C. Armado  | Pure FDN: Pure Família do   | FDN: Família do Norte        | Manaus                      |            40 |
|        |            |                  |            | Norte                       |                              |                             |               |
|      4 | 06/05/2021 | Batalhas         | C. Armado  | Forças Policiais of Brazil  | CV: Red Comando              | Rio de Janeiro - North Zone |            29 |
|        |            |                  |            | (2019-2022) Civil Police    |                              |                             |               |
|      5 | 31/10/2021 | Batalhas         | C. Armado  | Forças Militares of Brazil  | Unidentified Gangue (Brazil) | Varginha                    |            26 |
|        |            |                  |            | (2019-2022) Military Police |                              |                             |               |
|      6 | 24/05/2022 | Batalhas         | C. Armado  | CV: Red Comando             | Forças Militares of Brazil   | Rio de Janeiro - North Zone |            26 |
|        |            |                  |            |                             | (2019-2022) Military Police  |                             |               |
|      7 | 10/04/2018 | Batalhas         | C. Armado  | Forças Militares of Brazil  | Unidentified Gangue and/or   | Santa Izabel do Para        |            22 |
|        |            |                  |            | (2016-2018) Military Police | Police Milícia               |                             |               |
|      8 | 21/07/2022 | Batalhas         | C. Armado  | CV: Red Comando             | Forças Militares of Brazil   | Rio de Janeiro - North Zone |            19 |
|        |            |                  |            |                             | (2019-2022) Military Police  |                             |               |
|      9 | 01/05/2018 | Violência contra | Ataque     | Unidentified Gangue and/or  | Civis (Brazil)               | Belem                       |            17 |
|        |            | Civis            |            | Police Milícia              |                              |                             |               |
|     10 | 30/10/2019 | Batalhas         | C. Armado  | Forças Militares of Brazil  | FDN: Família do Norte        | Manaus                      |            17 |
|        |            |                  |            | (2019-2022) Military Police |                              |                             |               |
            
## 7.10.2 kPI-01: Valor

- Quantidade de conflitos no período de análise: 

Uma das particularidades do kibana está relacionada com a sua capacidade de dinamicamente interpretar os movimentos que são executados durante a produção das informações de análise. No kibana estaremos montando nossos gráficos a partir de um "drag and drop" (Arrastar e soltar) uma vez que estamos utilizando interface gráfica para construção dos nossos painéis. 

![image](https://github.com/user-attachments/assets/5147f904-13ce-4752-851e-1e1207178417)

Importante: Quando você arrasta um determinado tipo de campo através do lens, principalmente do tipo data, ele tem uma tendência a realização de uma predição, considerando a apresentação dos dados com base em um determinado período. 


![image](https://github.com/user-attachments/assets/c5648006-ff74-4c35-a522-be15e3caa311)

Para nossa primeira KPI estaremos utilizando a opção de "Cards", ou seja, contando o número de ocorrências. 

![image](https://github.com/user-attachments/assets/beb9110c-f8b4-4ae5-9d99-def802d01b7b)

Identificando a métrica: 

![image](https://github.com/user-attachments/assets/42266eb4-5f25-4009-8225-77a99d45cd90)

Funções de métricas do Kibana

![image](https://github.com/user-attachments/assets/b8798f03-717a-4588-b352-cff15ae5ee8b)

| **Função**           | **Descrição**                                                                 | **Exemplo de Aplicação**                                | **Aplicação**                       |
|-----------------------|------------------------------------------------------------------------------|--------------------------------------------------------|-------------------------------------|
| **Average (Média)**   | Calcula o valor médio de um campo numérico.                                  | Média de fatalidades por evento.                       | Análise de tendências gerais.       |
| **Count (Contagem)**  | Retorna o total de documentos no índice.                                     | Total de ocorrências: **62.861 registros**.            | Volume geral de dados.              |
| **Last Value**        | Retorna o valor mais recente em um campo.                                    | Última data registrada em eventos.                     | Monitoramento em tempo real.        |
| **Maximum (Máximo)**  | Retorna o maior valor encontrado em um campo.                                | Máximo de fatalidades em um evento: **58 fatalidades**.| Identificação de picos extremos.    |
| **Median (Mediana)**  | Identifica o valor central dos dados ordenados.                              | Mediana das fatalidades por evento.                    | Reduz impacto de outliers.          |
| **Minimum (Mínimo)**  | Retorna o menor valor encontrado em um campo.                                | Mínimo de fatalidades: **0 fatalidades**.              | Valores inferiores observados.      |
| **Percentile**        | Calcula o valor abaixo de uma porcentagem específica dos dados.              | Percentil 95 das fatalidades.                          | Distribuições superiores/inferiores.|
| **Percentile Rank**   | Mostra a porcentagem de dados abaixo de um valor específico.                 | Percentual de eventos com até 10 fatalidades.          | Classificação de valores.           |
| **Standard Deviation**| Mede a dispersão dos valores em relação à média.                             | Desvio padrão das fatalidades.                         | Variabilidade dos dados.            |
| **Sum (Soma)**        | Retorna a soma total de valores numéricos.                                   | Soma total das fatalidades: **28.736 fatalidades**.    | Valores acumulados.                 |
| **Unique Count**      | Calcula o número de valores distintos em um campo.                           | Localidades únicas onde ocorreram eventos.             | Identificação de valores únicos.    |
| **Buckets** *(Avançado)*| Agrupa métricas em buckets (agregações), como por hora, localização, etc.   | Total de fatalidades por **tipo de evento**.           | Análises segmentadas.               |
| **Scripts (Avançado)**| Permite criar cálculos personalizados usando scripts (Painless).             | Criar métrica: fatalidades / total de eventos.         | Métricas derivadas.                 |
| **Campos Derivados** *(Avançado)* | Criação de campos calculados para novas métricas.                 | Campo "Fatalidades por Hora" usando data e soma.       | Personalização e cálculos avançados.|

Advanced 

Através do Advanced é possível que a grandeza da análise possa ser normatizada. Vamos dar uma olhada nas suas principais funcionalidades: 

Opções Avançadas

Além das métricas básicas, o Kibana oferece funcionalidades mais avançadas, como:

- Buckets (Agrupamentos): Métricas podem ser aplicadas em bucket aggregations (ex: agregações por hora, localização ou tipos de eventos).
- Scripts Personalizados: É possível usar Painless Scripts para criar métricas calculadas.
- Exemplo: Criar uma métrica de "Fatalidades por Evento" dividindo fatalidades pela contagem de ocorrências.
- Análises Baseadas em Campos Derivados: Permite a criação de campos calculados para métricas mais específicas.

## 7.10.3 Salvando KPI - Total de Ocorrências. 

![image](https://github.com/user-attachments/assets/5f1b3672-0e74-4094-ac73-c684af208075)


## 7.10.4 Duplicando nossa KPI

![image](https://github.com/user-attachments/assets/50f9a3a0-3b37-4b43-b62e-9b750bf22178)

## 7.10.5 Editando Leans

![image](https://github.com/user-attachments/assets/0e472100-99ca-4d73-9fcd-4e375feb2785)

7.10.5.1 Trocando de Legancy Metric para Métrica

No Kibana, o painel Legacy Metric é uma visualização que oferece uma forma simplificada de exibir métricas numéricas em painéis (dashboards). Ele é frequentemente usado para destacar valores principais ou KPIs em um formato visual limpo e fácil de interpretar.

Opções principais do Legacy Metric no Kibana
Field (Campo):

Permite selecionar o campo do índice que será usado para calcular a métrica. Esse campo deve conter valores numéricos (por exemplo, contagens, médias ou somas).
Aggregation (Agregação):

Define como o valor será calculado. Algumas das agregações mais comuns incluem:

- Count: Conta o número de documentos no índice.
- Sum: Soma os valores do campo selecionado.
- Average: Calcula a média dos valores no campo selecionado.
- Max/Min: Obtém o valor máximo ou mínimo do campo.
- Unique Count: Conta o número de valores únicos.

Filters (Filtros):

Permite aplicar filtros específicos para restringir quais documentos serão considerados no cálculo da métrica. Isso pode ser útil para comparar valores ou focar em subconjuntos de dados.

Color rules (Regras de cor):

Configura as condições para alterar a cor da métrica com base no valor. Por exemplo, valores acima de um determinado limite podem ser destacados em verde, enquanto valores abaixo podem ser destacados em vermelho.
Font size (Tamanho da fonte):

Ajusta o tamanho do texto exibido para a métrica, permitindo personalização para destacar valores mais importantes.
Custom labels (Rótulos personalizados):

Define um rótulo descritivo para a métrica, ajudando na identificação rápida do que o valor representa.
Time filter (Filtro de tempo):

Restringe os dados exibidos a um intervalo de tempo específico, respeitando o filtro global do painel.
O Legacy Metric é útil quando você quer exibir informações de forma simples, como o total de eventos, a média de latência ou qualquer outra métrica agregada que seja fácil de entender. Contudo, ele está sendo gradualmente substituído por recursos mais modernos, como o Lens, que oferece mais flexibilidade e opções visuais

![image](https://github.com/user-attachments/assets/22454c52-dc57-425e-a04b-396cd1a78bb5)

## 7.10.6 Deletando Primary Metric

![image](https://github.com/user-attachments/assets/4e7af347-88c4-421e-9a79-d4f8c90dba2f)

Assim que excluída nossa métrica termos acesso a página de "Drop some fields here to start" para executarmos a mesma função de "Drag and Drop"

![image](https://github.com/user-attachments/assets/ffab1cd0-b358-47ec-b7f9-0938b5c65719)

Executaremos a mesma operação de "Arrastar e soltar" 

![image](https://github.com/user-attachments/assets/1ca92a37-8776-44e2-8200-7fc4c8166086)

## 7.10.7 Total de Fatalidades

![image](https://github.com/user-attachments/assets/03c97f11-6f4e-45d6-a565-f79048361fe9)

## 7.10.8 Editando o Card alterando a aparência - KPI02

![image](https://github.com/user-attachments/assets/d99cfbd9-e0bb-462d-a95c-a3e703c35a50)

## 7.10.9 Incluindo sub valor da métrica

Lembrando que todo o processo de alteração do componente passa pela seguintes fases:

![image](https://github.com/user-attachments/assets/1d8c84bf-3e1f-493e-8e12-0ed9372d59f7)

Nota:

A criação de um subtítulo ( Sub-valor da métrica )  do "Card" será apresentando durante a aula. 

Veja como fica a criação do sub valor da métrica

![image](https://github.com/user-attachments/assets/fc5856e8-df28-4fc5-8cf5-4023374ace3a)

## 7.10 Criando nova Visualização 

![image](https://github.com/user-attachments/assets/3fa5c422-ccdb-455f-b121-d67e64375273)

Considerando o fato de que estamos lidando com categoria. Nós podemos trabalhar com um visão de donuts. Uma visão de circunferência 

![image](https://github.com/user-attachments/assets/b4bcf11a-2fec-4bf5-849e-8d1b7069721e)

Após salvamos nosso painel teremos essa visão: 

![image](https://github.com/user-attachments/assets/49389b69-5dbb-47ff-afd5-20d0f5ad1ca7)

Ao final da aulas teremos produzido o seguinte Painel

![image](https://github.com/user-attachments/assets/f16210c4-aeb9-4c55-b4c4-6de2e41e7828)

## 7.11 CANVAS

O Canvas no Kibana é uma ferramenta poderosa que permite criar painéis visuais personalizados e altamente interativos, com base em dados dinâmicos. Ele é ideal para apresentações, relatórios detalhados e visualizações em tempo real.

## 7.11.1 O que é o Canvas no Kibana?

O Canvas é um espaço de trabalho livre onde você pode criar layouts personalizados utilizando gráficos, texto, imagens e dados dinâmicos diretamente do Elasticsearch. Diferente dos Dashboards tradicionais do Kibana, o Canvas oferece maior flexibilidade de design, permitindo resultados visualmente mais impactantes

- Principais Características do Canvas

Liberdade de Design:

Permite posicionar elementos visualmente em qualquer lugar da área de trabalho (arrastar e soltar).
Mais flexível do que os painéis fixos do Dashboard.

Dados Dinâmicos:

Os elementos no Canvas são conectados ao Elasticsearch e podem exibir dados em tempo real.
Elementos Suportados:

## 7.11.2 Gráficos: Linhas, barras, pie charts, tabelas.

- Texto: Pode ser estático ou dinâmico usando expressões.
- Imagens: Logos, ícones e elementos gráficos.
- Formas: Retângulos, círculos e outros elementos visuais.

Expressões Poderosas:

O Canvas utiliza o "Canvas Expression Language", permitindo consultas e formatação avançada dos dados.
Exemplos: Filtrar dados, calcular valores agregados, ajustar formatação e estilo dos resultados.
Estilização Personalizada:

Controle completo sobre fontes, cores, bordas e estilo geral do painel.

Quando Usar o Canvas?

Apresentações Interativas:
Criar relatórios visuais que se destacam em reuniões ou apresentações.

Painéis Dinâmicos:

Exibir dados em tempo real com layouts personalizados.

Relatórios de Marketing e Vendas:
Criar visualizações de KPIs com design otimizado.

Monitoração Detalhada:

Apresentar dados complexos de forma simplificada e esteticamente agradável.

Principais Funcionalidades

Elementos:
Adicione gráficos, texto, imagens e formas.

## 7.11.3 Workpads

Cada "Canvas" é chamado de workpad, onde você organiza os elementos.
Pode conter várias páginas.

Dados Dinâmicos:
Use consultas Elasticsearch (ES|QL ou JSON) ou agregações para extrair dados.

Estilização:
Ajuste tamanhos, cores, fontes, sombras, etc.

Interatividade:
Utilize filtros para permitir interação com os dados diretamente no painel.

Nosso laboratório tem como objetivo produzir uma visão gráfica com aspecto de infográficos. 

- My Workpads

![image](https://github.com/user-attachments/assets/63d6f33b-e5f8-494a-af9c-4c91232358c2)

- Templates

![image](https://github.com/user-attachments/assets/01679013-a44e-4079-a9f1-cd9d856abbf9)

## 7.11.4 Criando Workpad

1 ) Selecione a opção "Create Workpad"

Você terá acesso a área de trabalho do My Canvas Workpad

![image](https://github.com/user-attachments/assets/6545d793-a3ef-4f39-817c-c0bd3bc4286c)

2 ) Altere o Name em Workspad Settings 

Inclua em Name o seguinte valor: 

![image](https://github.com/user-attachments/assets/9cec3df1-c9d4-47dc-89f1-4f1b67953e84)

3 ) Inclusão de Texto 

Conforme seleção selecione a opção conforme opção de seleção 

![image](https://github.com/user-attachments/assets/02961aba-8bf9-4f05-9d21-0b36561e20a3)

4 ) Editando área de texto do Markdown content

![image](https://github.com/user-attachments/assets/59179be2-a53c-46b0-ba9e-9a93cbe1fe34)

5 ) Resultado das configurações. 

Após termos realizado as configurações podemos verificar o resultado da nossa págin. 

![image](https://github.com/user-attachments/assets/06dbd2ab-88cd-4193-8aec-a3f0fb69f950)


Resultado: 

![image](https://github.com/user-attachments/assets/de918972-5049-4d63-aad5-90b9b9f2b501)

Nota:
Para voltar a tela de edição do Workpad digite ( Alt + F ) 

6 ) Inserindo Gráfico de linha: 

![image](https://github.com/user-attachments/assets/7fb95953-e854-47cb-81cf-1080258eb89e)

7 ) Acessando os elementos do Data

![image](https://github.com/user-attachments/assets/55b6bdbb-723d-47ce-abe5-aa0885346dbc)

Nota: Estaremos utilizando o Elasticsearch SQL 

8 ) Criando Query: Learn ES SQL query syntax

O Elasticsearch permite que façamos Query's através do ELasticsearch SQL. Segue abaixo a descrição do nosso Select. 

![image](https://github.com/user-attachments/assets/9fb6a893-75df-4fc8-8437-e68f75698e70)

```Query

SELECT DATA_EVENTO, count(*) AS TOTAL FROM "brasil-conflito"
group by DATA_EVENTO

```
Preview do Nosso Select: 

![image](https://github.com/user-attachments/assets/4c15a665-577b-4781-a9bd-d160d99bb5f9)

9 ) Salvando o Gráfico: 

Após você salvar o gráfico, a área de transferência do Gráfico não estará mais disponível da área de trabalho. Não se preocupe ! A partir do menu de Dimensions & Measures os eixos serão devidamente configurados. 

Resultado esperado: 

![image](https://github.com/user-attachments/assets/cf5a19d9-77b8-4511-a978-176d379dbbdb)

10 ) Configuração dos elementos do Gráficos

Resumo dos Elementos de Configuração do Canvas no Kibana:

10.1. X-Axis e Y-Axis (Eixos X e Y):

![image](https://github.com/user-attachments/assets/c65b6dc5-cdf5-4382-a443-1f8790c0b2c1)

Configuração dos eixos em gráficos:

X-Axis:
- Define a métrica ou categoria para o eixo horizontal.

Opções de configuração incluem:
- Rotulação: Define como os valores são exibidos no eixo.
- Escala: Escolher entre linear, logarítmica ou personalizada.
- Intervalo: Ajustar o espaçamento entre os rótulos.

Y-Axis:
- Define a métrica ou valor numérico para o eixo vertical.

- Opções de configuração incluem:
- Unidades: Define a unidade dos valores (ex.: porcentagem, números absolutos).
- Escala: Configurações semelhantes ao eixo X.
- Título: Permite adicionar ou ocultar títulos aos eixos.

10.2. Chart Style (Estilo do Gráfico):

![image](https://github.com/user-attachments/assets/e292a7f3-a779-4fd9-9502-b5f51d227d54)

Personaliza o estilo visual do gráfico:
- Cores: Define cores primárias e de destaque para séries de dados.
- Borda e Fundo: Permite ajustar as cores e larguras das bordas.
- Transparência: Configura o nível de opacidade dos elementos do gráfico.
- Tamanho da fonte: Ajusta a escala das legendas e rótulos no gráfico.


10.3. Text Settings (Configurações de Texto):

![image](https://github.com/user-attachments/assets/01df3ce7-8a38-4e3e-84ba-e77f0905017e)

Opções para customizar textos em elementos:
Fonte: Escolha de tipos de fontes e estilos (negrito, itálico).

- Tamanho: Ajusta o tamanho do texto.
- Alinhamento: Define o posicionamento (centralizado, à esquerda, à direita).
- Cores do texto: Define a cor das legendas, títulos ou outros textos no gráfico.

10.4. Default Style (Estilo Padrão):

![image](https://github.com/user-attachments/assets/eded2972-c2a0-4193-ae39-89f8e561df12)

- Configuração de estilos aplicados a todos os gráficos ou elementos no Workpad:
- Fundo e Bordas: Define padrões de fundo e bordas para novos gráficos.
- Tamanho da fonte e Cores: Define padrões para textos e visualizações.
- Espaçamento e Layout: Controla margens e espaçamento padrão entre elementos.

10.5. Element Style (Estilo do Elemento):

![image](https://github.com/user-attachments/assets/8e5f86a9-9508-4189-8ab4-fc226d135cc8)

- Estilos específicos aplicados ao elemento selecionado:
- Borda: Personaliza a largura, estilo (sólido, pontilhado) e cor.
- Sombra: Permite adicionar ou remover sombras nos elementos.
- Posicionamento: Ajusta margens, alinhamento e dimensões específicas do elemento.
- Transparência: Configura o nível de opacidade para cada elemento.

10.6 . Inserindo gráfico de Pizza no nosso Canvas

Opção: 01

```Query
SELECT LOCATION, count(*) AS TOTAL FROM "brasil-conflito"
GROUP BY LOCATION LIMIT 10
```

Opção: 02
```Query

SELECT LOCATION, count(*) AS TOTAL FROM "brasil-conflito"
GROUP BY LOCATION
ORDER BY TOTAL DESC
LIMIT 5

```
Após a formatação do nosso gráfico de Pizza, o mesmo deve ter uma visão aproximada como essa: 

![image](https://github.com/user-attachments/assets/1fc5a960-b1f5-433c-8a45-1f9f7e4766ac)

Nota: 
Uma informação importante sobre o processo de construção do Canvas é o fato de que tudo que você configura para o Canvas, está disponível no Expression Editor. Podeno ser inclusive alterado a medida que você vai aprimorando a visualização do seu Canvas

![image](https://github.com/user-attachments/assets/de674660-6fda-4e35-b6c1-ab2b3a469d41)

## 7.12 Implementando Graph

Para implementação do Graph utilizando o Kibana. Precisamos entender seu principal conceito.

O Graph no Kibana é uma funcionalidade avançada que permite a análise de conexões e relações entre dados armazenados no Elasticsearch. É especialmente útil em cenários de Analytics, onde identificar padrões, conexões e influências entre os dados pode gerar insights valiosos.

Principais Características do Graph no Kibana:
- Análise Baseada em Relações:

O Graph permite visualizar como diferentes campos de documentos no Elasticsearch estão relacionados.

Ele usa métricas como frequência e coocorrência para determinar e exibir conexões significativas entre os dados.

- Visualização Interativa:

Cria grafos que mostram nós (elementos de dados) e arestas (conexões) entre eles.
A interface é altamente interativa, permitindo explorar conexões, ajustar filtros e expandir relações diretamente no gráfico.

- Casos de Uso em Analytics:

Detecção de Fraudes: Identificar conexões entre transações, usuários e dispositivos.
Recomendações: Explorar relações entre produtos ou conteúdos para sistemas de recomendação.
Análise de Redes Sociais: Mapear influências e conexões entre pessoas ou organizações.
Análise de Logística: Identificar relacionamentos entre rotas, fornecedores e entregas.

- Integração com Elasticsearch:

Baseia-se em consultas no Elasticsearch para encontrar conexões. Campos analisados (como IDs, categorias ou palavras-chave) são configurados para determinar como os dados serão conectados.

- Configuração de Relevância:

Permite ajustar o peso das conexões com base na importância de campos ou na frequência de termos.
Usa algoritmos como TF/IDF (Term Frequency-Inverse Document Frequency) para priorizar as relações mais significativas.

- Facilidade de Uso:

Configuração simples para definir quais campos ou índices serão analisados.
Filtros dinâmicos para refinar os resultados do gráfico.

- Exportação e Integração:

Os grafos gerados podem ser exportados ou integrados a Dashboards para análise contínua junto com outras visualizações.

- Vantagens para Analytics:

Simplifica a identificação de padrões complexos que não seriam facilmente detectáveis em tabelas ou gráficos tradicionais.

Ajuda a tomar decisões baseadas em conexões reais e dados tangíveis.
Aumenta a eficiência ao reduzir a necessidade de consultas manuais para identificar relacionamentos.
O Graph no Kibana é uma poderosa ferramenta para análises baseadas em relações, proporcionando uma visão clara de como os elementos nos dados estão conectados, o que é essencial em diversos cenários de Analytics.

## 7.12.1 Ativando a licença Trial

Vamos considerar o fato de que no nosso laboratório, não tenhamos ativado a opção de Graph no kibana. A nossa licença terá um período de acesso liberado para 30 ( trinta ) dias. 

Você deverá seguir os seguintes passos: 

1 ) Em Management do menu selecione a opção: Stack Management
2 ) Em Stack selecione a opção:  License Management
3 ) Em Start a 30-Day trial selecione: Start trial
4 ) Em Start your free 30-day trial selecione:  Start my trial  

![image](https://github.com/user-attachments/assets/d51e7ab2-1928-46b1-9a45-09fee2fca7e9)

## 7.13 - Iniciando com Graph

O objetivo do Graph é montar uma visão de relacionamento de dados, através de proporcionalidade entre as variáveis que estou analisando
 
![image](https://github.com/user-attachments/assets/006a5b81-488e-4102-97e0-5596fe56cf01)

## 7.13.1 Criando nosso primeiro gráfico

Selecione a opção Select data source

![image](https://github.com/user-attachments/assets/c1590ec7-fd55-4df8-8eb2-4184309092b8)

Nosso Data Source é o : Brasil-conflito

![image](https://github.com/user-attachments/assets/a1c6ed3b-6788-4bcb-9fa7-594e26192bf3)

Para nossa análise estaremos analisando as seguintes variáveis:

- EVENT_TYPE
- FATALITIES
- LOCATION

![image](https://github.com/user-attachments/assets/9a4fdada-c467-4b17-af91-c00ebacfa40e)

Configurando as variáveis para estabelecer os critérios das nossas relações entre as variáveis de análise

![image](https://github.com/user-attachments/assets/abb14f9d-53f6-41fb-8689-6c47cca20c87)

Gerando nosso Gráfico: 

![image](https://github.com/user-attachments/assets/31650e23-3c46-48fa-89bd-0d32d72df5c7)

Gráfico das relações: Variáveis de análise 

Descrição Geral: 

Estão sendo relacionadas três variáveis: EVENT_TYPE, FATALITIES, LOCATION. Para interpretação da nossa árvore binária, temos que fazer a relação com a legenda das cores durante a inclusão dos campos, ou seja, Temos o nó das fatalidades, o nó  da localização e o nó do Evento. 

No nosso exemplo podemos ver uma quantidade de relações entre a Cidade de Manaus por exemplo e o desenvolvimento estratégico

Visão primária dos dados

![image](https://github.com/user-attachments/assets/363f936e-8073-43a6-b102-72e00384f569)

Vamos olhar do ponto de vista de interpretação dos dados e de todas as informações possíveis: 

![image](https://github.com/user-attachments/assets/6f3ed222-65b4-4e55-92ac-1a6145225dc0)

## 7.14 Expandindo as correlações

O Graph permite que todas as relações possam ser expandidas a partir de um determinado nó. Para isso precisamos apenas acrescentar essa perspectiva de relação através da opção "Expand Selection"

Vamos dar uma olhada a partir das perspectivas de buscar relações considerando violências graves contra civis

![image](https://github.com/user-attachments/assets/03c4c252-cb7f-428a-a55a-1d2821da1e32)


7.14.1 Acrescentando um SUB_EVENT_TYPE

Para o nosso laboratório você pode selecionar quaisquer nós, buscando correlação. No nosso caso a partir do SUB_EVENT_TYPE ,  foi selecionada a cidade de Pacaraima, a fim de verificar quais a relações com a Violência a Civis que estejam que tenham produzidas informações a partir da relação de violência com Manaus. 

![image](https://github.com/user-attachments/assets/5348ac6d-b281-4c74-b178-020d2feb4a40)

Podemos concluir que os gráficos de relação contribui de forma significativa para compreender comportamentos que normalmente não são possíveis a partir de uma simples pesquisa. O Graph utiliza um conceito conhecido como Distância Euclidiana.

- Distância Euclidiana

A distância euclidiana é uma métrica fundamental na geometria, usada para medir a distância mais curta (linha reta) entre dois pontos em um espaço cartesiano. É amplamente utilizada em diversas áreas, como estatística, aprendizado de máquina, ciência de dados e física.

Aplicações Práticas:

Ciência de Dados e Aprendizado de Máquina:

- K-Means Clustering: Usada para medir a proximidade entre pontos (amostras) e centros de cluster.
- K-Nearest Neighbors (KNN): Avalia a similaridade entre pontos para classificação ou regressão.
- Redução de Dimensionalidade: Avaliação de distâncias no espaço original ou transformado.
- Estatística e Análise Multivariada:

- Medidas de Similaridade: Determina quão semelhantes ou diferentes são dois vetores de atributos.
- Análise de Componentes Principais (PCA): Mede distâncias para agrupar dados em componentes principais.
- Visão Computacional e Processamento de Imagens:

- Determina similaridade entre pixels ou características de imagens.
- Usada em algoritmos de correspondência de padrões, como reconhecimento facial.
- Robótica e Planejamento de Trajetória:

Calculo de caminhos mais curtos entre dois pontos em um espaço físico.

Física e Engenharia:

- Mede deslocamentos em sistemas físicos.
- Utilizada em modelagem de sistemas baseados em coordenadas.

Análise Geoespacial:

- Mede distâncias entre pontos geográficos em coordenadas cartesianas (aproximando a superfície da Terra como plana em pequenas áreas).

## 7.15 Definição dos Níveis de Segurança - Kibana

Como foi habilitada a versão trial, temos acesso as configurações de segurança habilitada que nos permitira configurar colunas e filtros específicos para um determinado usuário. 

Passos para Incluir um Usuário no Kibana em uma Nova Space
A seguir, apresento o guia passo a passo para configurar uma nova Space, criar um usuário e atribuir as permissões necessárias no Kibana.

1. Criar uma Role para a Nova Space

1.1 Acesse o Kibana com um usuário administrador
1.2 No menu principal, vá para Management, Roles
1.3 Clique em Create role
1.4 Preencha as informações para configurar as permissões

Role name: Insira um nome para o papel (ex.: "grupo-go").

Kibana:

Na seção Spaces, selecione a Space que será criada nos passos seguintes ou marque "All Spaces" se ainda não tiver criado.
Configure as permissões específicas para essa Space (ex.: leitura, escrita, gerenciamento).

Elasticsearch Indices:
Adicione os índices que o papel poderá acessar.
Defina permissões como leitura, escrita ou gerenciamento, conforme necessário.
Salve o papel ao concluir.

2. Criar uma Nova Space
2.1 No menu principal do Kibana, vá para Management > Spaces
2.2 Clique em Create a space

Configure as informações da Space:
Name: Nome da Space (ex.: "grupo-go").

- Description (opcional): Insira uma descrição breve.
- Initials: Informe uma abreviação que será exibida no ícone.
- Color: Escolha uma cor que represente a Space.
- Features: Ative ou desative funcionalidades específicas, como Dashboards, Discover, Visualize, etc.

Clique em Save para salvar a Space.

3. Criar um Novo Usuário
3.1 No menu principal, vá para Management > Users
3.2 Clique em Create user
3.3 Preencha os detalhes do novo usuário:

- Username: Defina o identificador único do usuário
- Password: Insira uma senha segura
- Full Name (opcional): Insira o nome completo
- Email (opcional): Adicione o endereço de e-mail
- Clique em Create para salvar o usuário

4. Atribuir a Role ao Usuário
4.1 Retorne a Management > Users.
4.2 Localize o usuário criado e clique no nome dele
4.3 Em Roles, atribua o papel configurado no passo 1
4.4 Salve as alterações

5. Testar o Acesso do Usuário
5.1 Faça login com o novo usuário para verificar a configuração
5.2 Certifique-se de que ele tem acesso apenas à Space criada e às permissões definidas no papel
5.3 Teste o uso de Dashboards, Discover ou outras funcionalidades habilitadas


## 7.15.1 Criando uma ( Role ) 

Para criação da nossa Role, vamos seguir os seguintes passos: 

- Selecione Stack Managemet; 
- Selecione Roles; 
- Selecione Create Role.

Nesta fase do processo estaremos definindo o que o usuário poderá acessar dentro do Kibana e dentro do Elasticsearch. O Elasticsearch implementa um mecanismo de segurança já conhecido. Na versão Basic o Elasticsearch está apto a visualizar apenas o índice. A versão Enterprise permite que sejam implementados níveis de segurança a partir da coluna e a partir de filtros definidos que especifica o que o usuário pode visualizar ou não. Estaremos criando uma Role (grupo), estaremos associando usuário a este determinado grupo, esse grupo terá a permissão de visualizar determinados tipos de dados. determinadas colunas e determinados índice. 

![image](https://github.com/user-attachments/assets/cc593cc2-de1a-4de6-be55-da85d6db4b6f)

## 7.15.2 Iniciando nossas configurações: 

![image](https://github.com/user-attachments/assets/6b21cef3-076c-4f6b-9acb-7fc4040fac4e)

## 7.15.3 Concedendo privilégios para campos específicos

Por padrão o kibana libera a visualização de todos os campos. Dessa forma estaremos configurando o Denied Fields, ou seja, estaremos determinando quais os campo deverão ser restritos aos usuários. Neste caso estaremos construindo uma função de pesquisa para que sejam retornado apenas dados específico


![image](https://github.com/user-attachments/assets/85584aec-6dc8-41fa-afb7-ab802bcf58cd)

Nota: 

Na página principal de Create role podemos omitir a visualização das Roles reservadas. 


![image](https://github.com/user-attachments/assets/0cdc8046-54dc-4926-8943-e0429c754036)

Nota:

Assim como na tela de Roles (Grupo) também existe a possibilidade de omitir os usuários reservados


![image](https://github.com/user-attachments/assets/90f36d99-11c6-4a51-94ef-607f3b657007)


## 7.15.4 Criando Spaces 

Estaremos criando uma Space que vai limitar o acesso do usuário a determinadas funções do Kibana. Nosso caso nosso usuário estará tendo acesso ao Painel e o Discovery. 

 
![image](https://github.com/user-attachments/assets/4d3dda1d-966b-4f01-bc93-f9481910e8bd)

## 7.15.5 Ajuste do Space

Para que a Space do usuário user-go tenha acesso ao Data View, será necessário que façamos as seguintes configurações: 

- Selecione Saved Objects na opção de menu do Kibana;
- Teremos acesso a lista de Objetos, para nosso propósito estaremos utilizando [Menu Painel] Análise de Eventos de Protestos e Conflitos; 
- Nas opções de configuração do Objeto selecione Copy to spaces; 

![image](https://github.com/user-attachments/assets/440f60b9-4601-44a3-b3f1-d0688ff08f50)

 A partir deste ponto precisaremos apenas fazer a referência para do Select spaces 

![image](https://github.com/user-attachments/assets/0da761a6-f1d4-4b13-a793-bbd8130f36f5)


## 7.15.6 Privilégios da Space GO dentro do Kibana 

Como Configurar os Privilégios de uma Space no Kibana
Configurar os privilégios de uma Space no Kibana envolve definir as permissões que diferentes papéis de usuários terão dentro dessa Space. Isso garante que o acesso seja controlado de acordo com as necessidades de segurança e funcionalidade.

1. Acesse a Configuração de Spaces
No menu principal do Kibana, vá para Management > Spaces.
Clique na Space que você deseja configurar ou crie uma nova Space clicando em Create a space.

2. Configuração Geral da Space
Ao criar ou editar uma Space, você pode ajustar:

Features:

Ative ou desative recursos específicos como Dashboards, Visualize, Discover, Dev Tools, entre outros.
Exemplo: Você pode desativar o acesso a "Dev Tools" para evitar que usuários acessem a API de Elasticsearch diretamente.

Description e Avatar (opcional):
Personalize a Space para facilitar sua identificação.
Clique em Save para salvar as configurações gerais da Space.

3. Definir Privilégios de Acesso

Acesse Management > Roles.

Clique em Create role ou edite um papel existente.

Na seção Kibana, configure os privilégios para a Space:

- Spaces:

Selecione a Space para a qual deseja configurar os privilégios.
Escolha entre as seguintes opções de permissões:

- All: Acesso total a todos os recursos da Space.
- Read: Apenas acesso de leitura.
- Custom: Configure permissões específicas.
- Features (ao selecionar Custom):

Defina o nível de acesso para cada funcionalidade habilitada na Space:

Exemplo: Permitir leitura de Dashboards e Visualize, mas restringir o Discover.

- Global Permissions (opcional):

Permita ou restrinja o acesso do papel a outras Spaces ou funcionalidades globais do Kibana.
Salve o papel ao finalizar a configuração.

4. Atribuir a Role ao Usuário
4.1 Vá para Management > Users.
4.2 Localize o usuário e clique no nome dele.
4.3 Adicione o papel que contém os privilégios configurados para a Space.
4.4 Salve as alterações.

5. Testar os Privilégios
5.1 Faça login com um usuário que tenha o papel configurado.
5.2 Verifique se ele consegue acessar apenas a Space e os recursos para os quais possui permissão.
5.3 Tente acessar funcionalidades ou dados fora do escopo das permissões configuradas, garantindo que o acesso seja negado.


![image](https://github.com/user-attachments/assets/8c462e82-f1f2-4c15-bedb-3d6483f15f7c)


Acessando Kibana: user-go

![image](https://github.com/user-attachments/assets/ce381887-b7b7-49b8-b261-d1b5da100904)

