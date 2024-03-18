### 6.1 - Fundamentos da Ingestão de Dados no Elasticsearch 

A ingestão de dados é um aspecto crucial do uso do Elasticsearch, permitindo que você colete, enriqueça, transforme e indexe seus dados de várias fontes. Várias ferramentas podem ser usadas para esse fim, cada uma com suas particularidades: Ingest Pipelines, Beats, Elastic Agent e Logstash.

#### Ingest Pipelines

<img src="https://cdn.vidyard.com/thumbnails/owVvu8_KQD1sOy2Z-D2KLw/b3192101fc5b4e186425f3.jpg" alt="drawing" width="800"/>

O Ingest Pipeline é um recurso do Elasticsearch que permite definir uma série de processadores que transformam, enriquecem ou manipulam dados antes de serem indexados. Esses pipelines são executados no momento da indexação, diretamente no nó do Elasticsearch, proporcionando uma maneira conveniente e eficiente de pré-processar os dados.

- **Funcionalidades**: Pode incluir a remoção de campos desnecessários, conversão de formatos de data, extração de partes de strings, entre outras transformações.
- **Aplicabilidade**: Ideal para transformações leves e quando não se necessita de um processamento externo complexo.

#### Beats

<img src="https://www.elastic.co/guide/en/beats/libbeat/current/images/beats-platform.png" alt="drawing" width="600"/>

Beats são agentes leves de envio de dados que são instalados nas máquinas para coletar dados e enviá-los diretamente para o Elasticsearch ou para o Logstash para processamento adicional. Existem vários Beats para diferentes propósitos, como Filebeat para logs, Metricbeat para métricas, Packetbeat para tráfego de rede, etc.

- **Funcionalidades**: Cada Beat é projetado para uma fonte de dados específica, coletando dados e metadados relevantes.
- **Aplicabilidade**: Útil quando você deseja coletar dados diretamente das fontes sem transformações complexas.

#### Elastic Agent

<img src="https://miro.medium.com/v2/resize:fit:2000/1*jlpgBjXK8Yr3pu44J6u2eQ.png" alt="drawing" width="600"/>

O Elastic Agent é uma ferramenta mais recente e unificada para observabilidade e segurança, podendo gerenciar vários Beats e integrar-se com o Fleet para gerenciamento centralizado. O Elastic Agent simplifica a coleta, transformação e envio de dados para o cluster do Elasticsearch.

- **Funcionalidades**: Oferece uma maneira unificada de implantar e gerenciar a coleta de dados em sua infraestrutura, podendo substituir o uso de múltiplos Beats.
- **Aplicabilidade**: Ideal para cenários onde é necessário uma solução de ingestão e gestão mais holística e integrada.

#### Logstash

<img src="https://www.elastic.co/guide/en/logstash/current/static/images/basic_logstash_pipeline.png" alt="drawing" width="600"/>

Logstash é uma ferramenta robusta de ingestão de dados que pode coletar, transformar e enviar dados para o Elasticsearch. Diferentemente dos Beats, o Logstash oferece uma ampla variedade de plugins de entrada, filtros e saídas, permitindo processamentos mais complexos e transformações de dados.

- **Funcionalidades**: Pode filtrar, analisar e transformar dados de diversas formas, com uma vasta gama de plugins disponíveis.
- **Aplicabilidade**: Recomendado para situações em que é necessário um processamento de dados mais complexo ou quando se trabalha com uma variedade mais ampla de fontes de dados.

#### Relacionamento entre as Ferramentas

- **Beats e Elastic Agent**: Direcionados para a coleta rápida e eficiente de dados de várias fontes, com o Elastic Agent oferecendo uma abordagem mais unificada e gerenciável.
- **Logstash e Ingest Pipelines**: Enquanto o Logstash é adequado para processamentos mais pesados e complexos, os Ingest Pipelines oferecem uma solução mais leve e direta dentro do próprio Elasticsearch.
- **Integração**: Todos esses componentes podem ser combinados de várias maneiras, dependendo dos requisitos específicos de ingestão, processamento e análise de dados.

Possíveis arquiteturas: 

<img src="https://www.elastic.co/guide/en/logstash/current/static/images/deploy1.png" alt="drawing" width="600"/>

<img src="https://www.golinuxcloud.com/wp-content/uploads/2020/01/ELK_Stack_component.jpg" alt="drawing" width="600"/>

### 6.2 - Laboratório 1 - Instalando e Configurando o Filebeat e Metricbeat

Neste laboratório, você aprenderá a instalar, configurar e utilizar o Filebeat e o Metricbeat no Linux Ubuntu, incluindo a configuração para a coleta de logs do sistema e logs do Tomcat, além de métricas do sistema. Também cobriremos o uso do Keystore para proteger informações sensíveis como senhas.

#### Instalação dos Beats

1. **Instale o Filebeat:**

   ```bash
   curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.12.1-amd64.deb
   sudo dpkg -i filebeat-8.12.1-amd64.deb
   ```

2. **Instale o Metricbeat:**

   ```bash
   curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-8.12.1-amd64.deb
   sudo dpkg -i metricbeat-8.12.1-amd64.deb
   ```

#### Configuração dos Beats

1. **Crie e configure o Keystore para o Filebeat:**

   ```bash
   sudo filebeat keystore create
   sudo filebeat keystore add ES_PASSWORD
   ```

2. **Crie e configure o Keystore para o Metricbeat:**

   ```bash
   sudo metricbeat keystore create
   sudo metricbeat keystore add ES_PASSWORD
   ```

3. **Configure o Filebeat para coletar logs do sistema e logs do Tomcat:**

   - Habilite o módulo system:

     ```bash
     sudo filebeat modules enable system
     ```
   - Habilite a coleta do módulo conforme exemplo aaixo: 
     ```yaml
     vi /etc/filebeat/modules.d/system.yml
     - module: system
     # Syslog
       syslog:
         enabled: true
       auth:
         enabled: true
     ```

   - Baixe um arquivo de log do Tomcat para teste:

     ```bash
     wget https://raw.githubusercontent.com/tornis/esstackenterprise/master/cap04-ingestao/tomcat.log
     ```

   - Configure o Filebeat para ler o log do Tomcat com suporte a multiline:

     Edite `/etc/filebeat/filebeat.yml`:

     ```yaml
     filebeat.inputs:
     - type: filestream
       paths:
         - /tmp/tomcat.log
       multiline.pattern: '^[[:space:]]+(at|\.{3})[[:space:]]+\b|^Caused by:'
       multiline.negate: false
       multiline.match: after

     setup.kibana:
       host: "https://localhost:5601"
       ssl.verification_mode: "none"
     
     output.elasticsearch:
       hosts: ["localhost:9200","localhost:9201","localhost:9202"]
       preset: balanced
       protocol: "https"
       username: "elastic"
       password: "${ES_PASSWORD}"
       ssl.verification_mode: "none"
     ```

4. **Configure o Metricbeat para coletar métricas do sistema:**

   - Habilite o módulo system:

     ```bash
     sudo metricbeat modules enable system
     ```

   - Atualize a configuração em `/etc/metricbeat/metricbeat.yml`:

     ```yaml
     setup.kibana:
       host: "https://localhost:5601"
       ssl.verification_mode: "none"

     output.elasticsearch:
       hosts: ["localhost:9200","localhost:9201","localhost:9202"]
       preset: balanced
       protocol: "https"
       username: "elastic"
       password: "${ES_PASSWORD}"
       ssl.verification_mode: "none"
     ```

#### Testando e Executando

1. **Teste as configurações e a conectividade:**

   - Filebeat:

     ```bash
     sudo filebeat test config
     sudo filebeat test output
     ```

   - Metricbeat:

     ```bash
     sudo metricbeat test config
     sudo metricbeat test modules
     sudo metricbeat test output
     ```

2. **Execute o setup inicial para carregar dashboards Kibana, index templates e ingest pipelines:**

   - Filebeat:

     ```bash
     sudo filebeat setup
     ```

   - Metricbeat:

     ```bash
     sudo metricbeat setup
     ```

3. **Inicie os serviços:**

   ```bash
   sudo systemctl start filebeat
   sudo systemctl start metricbeat
   ```

Após completar esses passos, você terá o Filebeat configurado para coletar logs do sistema e do Tomcat, utilizando o recurso de multiline para logs do Tomcat, e o Metricbeat configurado para coletar métricas do sistema. Ambos os serviços estão seguramente configurados para comunicar com o Elasticsearch, usando senhas armazenadas no Keystore.


### 6.3 - Laboratório 2 - Instalando e Configurando o Elastic Agent e o Fleet Server

Neste laboratório, você aprenderá a instalar e configurar o Elastic Agent e o Fleet Server no Linux Ubuntu. O Elastic Agent é uma ferramenta unificada para coleta de dados que pode ser gerenciada centralmente pelo Kibana usando o Fleet. Vamos configurar o Elastic Agent para coletar logs e métricas do sistema. Para isso siga os passos abaixo: 

1. **Configurando o Fleet Server**

Inicialmente acesse o menu e vá para o Menu>Stack Management>Fleet.

<img src="https://github.com/tornis/elasticstacktotal/blob/images/1.png" alt="drawing" width="200"/>

Agora clique em no botão **Add Fleet Server** 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/2.png" alt="drawing" width="600"/>

Preencha os campos conforme modelo abaixo. Não esqueça que o endereço ip deve estar acessível pelos agentes e com o https no endereço ok? 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/3.png" alt="drawing" width="600"/>

Após definido o endereço ip, o Fleet irá instalar a Policy conforme figura abaixo: 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/4.png" alt="drawing" width="600"/>

Agora ele fornece um passo a passo de como instar o Elastic Agent para que o o Fleet Server fique disponível. Siga os passo abaixo: 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/5.png" alt="drawing" width="600"/>

Durante a instalação o Elastic Agent irá perguntar se ele será um serviço do Linux e nesse caso digite "Y" para conforme que Sim: 

Após instalação o Elastic Agent irá estabelecer a conexão com o Elasticsearch e validar as configurações. A tela abaixo deverá ser apresentada confirmado que o Elatic Agent e o Fleet Server está configurado e funcional: 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/6.png" alt="drawing" width="600"/>

Após feito a confirmação podemos voltar a tela do Fleet no qual podemos constatar que o Elastic Agent está ativo e configurado com a policy Fleet Server. 

<img src="https://github.com/tornis/elasticstacktotal/blob/images/7.png" alt="drawing" width="800"/>


