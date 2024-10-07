### Introdução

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
