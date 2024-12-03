### Introdução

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

Tela de boas vindas do kibana

![image](https://github.com/user-attachments/assets/432396d7-36ae-494b-9060-e64aaace41ba)


O **Kibana** é uma ferramenta essencial no Elastic Stack, projetada para visualização e análise de dados armazenados no Elasticsearch. Ele oferece uma interface intuitiva que facilita a criação de gráficos e dashboards interativos, permitindo que usuários de diferentes níveis técnicos extraiam insights visuais a partir de grandes volumes de dados.

As principais características do Kibana incluem a capacidade de criar gráficos em tempo real, personalizar dashboards para diferentes necessidades, e utilizar diversas ferramentas de visualização, como o **Lens**, **Maps**, **Canvas**, e os próprios **Dashboards**.


#### 7.1 Lens

O **Kibana Lens** é uma ferramenta de visualização altamente intuitiva, projetada para que usuários possam criar gráficos de maneira rápida e flexível. A interface drag-and-drop (arrastar e soltar) facilita a construção de visualizações de dados complexas sem a necessidade de conhecimento profundo de consulta ou de linguagens específicas.

- **Drag-and-drop**: Com uma interface simples, o Lens permite arrastar campos e imediatamente visualizar gráficos dinâmicos.
- **Sugestões automáticas**: À medida que você adiciona campos, o Lens sugere automaticamente a melhor visualização com base nos dados.
- **Flexibilidade**: Você pode alternar facilmente entre diferentes tipos de gráficos, como barras, linhas e gráficos de área, sem precisar reconfigurar a consulta de dados.

O Lens é ideal para usuários que precisam criar gráficos rapidamente sem precisar escrever consultas complexas, mas também é robusto o suficiente para aqueles que desejam fazer análises mais detalhadas.

#### 7.2 Maps

O **Kibana Maps** permite a visualização de dados geoespaciais, tornando-o uma ferramenta poderosa para explorar informações que incluem coordenadas geográficas. Ele é ideal para monitoramento de ativos, análise de dados espaciais e acompanhamento de eventos em locais específicos.

- **Visualização de dados geoespaciais**: É possível criar mapas interativos que mostram dados baseados em localização geográfica.
- **Suporte para diferentes fontes de dados**: O Maps permite que você trabalhe com dados do Elasticsearch, além de integrar dados externos através de fontes de dados públicas.
- **Filtros dinâmicos**: Com a capacidade de aplicar filtros em tempo real, é possível focar em áreas geográficas específicas e visualizar tendências ou eventos em determinadas regiões.

O Kibana Maps é extremamente útil para empresas que monitoram dados distribuídos geograficamente, como redes de distribuição de produtos, segurança pública ou operações logísticas.

#### 7.3 Canvas

O **Kibana Canvas** é uma ferramenta visual avançada que permite criar apresentações ricas e interativas, utilizando dados em tempo real do Elasticsearch. Ele é ideal para a criação de **dashboards personalizados e infográficos** com um alto grau de flexibilidade e personalização gráfica.

- **Design interativo**: Com o Canvas, você pode criar apresentações visuais detalhadas e integradas diretamente aos seus dados, personalizando completamente a aparência e o layout.
- **Interatividade em tempo real**: As apresentações criadas no Canvas podem ser alimentadas por dados dinâmicos do Elasticsearch, permitindo que o conteúdo seja atualizado em tempo real.
- **Linguagem de expressões do Canvas**: Para usuários mais avançados, o Canvas permite a construção de visualizações com base em uma linguagem de expressões que oferece maior controle e personalização das visualizações.

O Canvas é ideal para criar relatórios e painéis executivos com alto impacto visual, combinando dados e design gráfico em um só lugar.

#### 7.4 Dashboards

Os **Dashboards** no Kibana são uma das suas funcionalidades mais poderosas, permitindo que você combine várias visualizações (gráficos, mapas, tabelas) em um único painel interativo. Eles são utilizados para monitorar dados em tempo real e fornecer insights rápidos para diferentes públicos.

- **Agregação de visualizações**: Você pode combinar gráficos criados com Lens, Maps e outros elementos em um único painel.
- **Interatividade**: Dashboards no Kibana são interativos, permitindo que os usuários apliquem filtros dinâmicos e explorem os dados em diferentes perspectivas.
- **Compartilhamento**: Os dashboards podem ser facilmente compartilhados com outros usuários ou exportados, facilitando a colaboração e a análise de dados em equipe.

### Iniciando laboratório: 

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


### 7.5 Laboratório : Criando Gráficos no Lens

Neste laboratório, vamos criar gráficos no Kibana utilizando o **Lens** e um dataset real. O dataset que utilizaremos é sobre **conflitos no Brasil**, e vamos mostrar como importá-lo no Kibana e usá-lo para criar visualizações.

#### 7.5.1 Download do dataset

Primeiro, precisamos baixar o dataset que será usado para criar os gráficos. Siga os passos abaixo:

1. Acesse o link para download do dataset:
   - **Dataset:** [Conflitos no Brasil](https://github.com/tornis/datasets/raw/refs/heads/master/brazil_conflict.zip).

2. Baixe o arquivo **brazil_conflict.zip** e descompacte o conteúdo para obter o arquivo CSV que será importado para o Kibana.

#### 7.5.2 Importar o dataset no Kibana usando o Data Visualizer

O Kibana possui uma ferramenta chamada **Data Visualizer**, que facilita a importação de arquivos CSV para análise. Vamos utilizá-la para importar o dataset que baixamos. Siga os passos abaixo:

1. **Acesse o Kibana**:
   - No painel do Kibana, acesse o menu lateral esquerdo e clique em **Machine Learning**.
![image](https://github.com/user-attachments/assets/f51f7197-0cdd-476c-859c-d8fd6317dc5a)

2. **Abrir o Data Visualizer**:
   - Dentro da seção de **Machine Learning**, clique em **File** em Data Visualizer.
![image](https://github.com/user-attachments/assets/d85e945f-755a-4158-9aef-ceda16a1951e)
   - Selecione a opção **Importar dados de um arquivo**.
![image](https://github.com/user-attachments/assets/5469871f-3dda-488d-9965-105c80e96dd1)
   - Clique no botão **** e selecione o arquivo **Brazil Political Violence and Protests Dataset.csv** que foi extraído do arquivo zip.

3. **Visualizar os dados**:
   - Após o upload, o Data Visualizer irá analisar o CSV e mostrar uma prévia dos dados. Verifique se os dados foram carregados corretamente. Você verá as colunas do CSV como `ACTOR1`, `ACTOR2`, `COUNTRY`, `EVENT_DATE`,`FATALITIES`, etc.
   - O Kibana detecta automaticamente os tipos de dados para cada coluna, como datas, números e strings.
![image](https://github.com/user-attachments/assets/745fd8b7-0c5f-4102-bda7-98c67875a03c)

4. **Configurar o índice**:
   - Selecione a aba **Advanced** e escolha o nome do índice no campo **Index name**. Por exemplo, insira **brasil-eventos** como o nome do índice.
   - Verifique as configurações automáticas de mapeamento que o Kibana sugeriu. Vamos ajustar o mapeamento e Ingest Pipeline conforme a figura abaixo substituindo o nome "location" para geo_location e altere o type dos campos ACTOR1 e ACTOR2 no mapeamento para "Keyword", também acrescente o DATA_EVENTO no mapeamento e acrescente no Pipeline de ingestão o processor date para converter o campo EVENT_DATE para data como o Target DATA_EVENTO conforme exmplo da figura abaixo.
![image](https://github.com/user-attachments/assets/79418a1d-841f-4e87-81cd-618f578d7ff2)

6. **Iniciar a importação**:
   - Clique em **Importar** para começar a importação dos dados. O Kibana criará um índice no Elasticsearch e carregará os dados nele.
   - Se tudo correr bem, você verá a seguinte tela de sucesso:
![image](https://github.com/user-attachments/assets/2ebbb1d4-6f51-4584-a7cf-6499581f2a8e)

7. **Verificar o índice**:
   - Após a importação, vá até o **Managemento>Index Management** no Kibana e verifique se o índice **brasil-eventos** foi criado.
   - Você pode navegar pelos dados para confirmar que as colunas e registros estão corretamente mapeados.
![image](https://github.com/user-attachments/assets/85daea6d-65b8-4efb-9b17-34da3e1c0feb)

#### 7.5.3 Próximos Passos

Agora que o dataset foi importado com sucesso para o Elasticsearch, você está pronto para configurar o Data View para permitir a criação de Dashboards e Gráficos no Lens. No próximo laboratório, vamos explorar como configurar um **Data View** para permitir a análise dos conflitos no Brasil ao longo do tempo.