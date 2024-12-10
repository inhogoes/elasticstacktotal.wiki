## 10.1 Introdução 


| **Alterações Principais**                                                      | **Versão 8.12**                                                                                      | **Versão 8.15**                                                                                      |
|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **Atualizações de Core**                                                       | Integração com Apache Lucene 9.9 para maior desempenho.                                              | Implementação de vetores de bits, aceleração SIMD e quantização int4 para busca vetorial.            |
| **Novos Recursos**                                                             | Melhorias no ES|QL, incluindo funcionalidades para consulta e edição direta no Dashboard.                       | Introdução do tipo de campo `semantic_text` para buscas semânticas e geração de embeddings.          |
| **Correções de Bugs**                                                          | Solução de problemas em agregações, autenticação, autorização e estabilidade geral.                  | Resolução de falhas relacionadas a agregações, ES|QL e outros componentes.                            |

## 10.2 Previsão das alterações 8.16

| **Melhorias**                                | **Descrição**                                                                                                                      |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Better Binary Quantization (BBQ)**         | Introdução de uma técnica avançada de quantização vetorial que oferece até 32 vezes mais compressão sem comprometer a precisão.     |
| **Inference API**                            | Disponibilidade geral do Inference API, permitindo acesso robusto a modelos de IA para buscas semânticas e recursos de inteligência. |
| **Reciprocal Rank Fusion (RRF)**             | Implementação para uso em produção, permitindo a combinação de métodos de busca para resultados mais precisos e relevantes.        |
| **Melhorias no Kibana Discover**             | Adaptação dinâmica de tabelas de dados no Discover com base no tipo de informação analisada, facilitando a exploração de dados.    |

## 10.3 Tabela de comparação da versão do Kibana

| **Categoria**          | **Kibana 8.3.3**                                                                                          | **Kibana 8.12.1**                                                                                       |
|-------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Correções de Bugs**   | - Ajuste no z-index do cabeçalho do painel de dashboard para evitar sobreposição de elementos.            | - Correção de variáveis de contexto não sendo passadas para os parâmetros de ação em alertas.           |
|                         | - Filtragem de visualizações experimentais quando as configurações de laboratório estão desativadas.     | - Resolução de problemas de cache que afetavam a atualização de informações no dashboard.               |
| **Segurança**           | - Nenhuma alteração significativa reportada.                                                            | - Atualização de segurança para corrigir vulnerabilidades potenciais.                                   |
| **Funcionalidades**     | - Melhorias no ES|QL, permitindo edição direta de consultas no Dashboard.                              | - Adição do parâmetro `defer_validation: true` em transformações para evitar erros no índice de destino.|
| **Fleet**               | - Permissão para ações em massa de agentes sem restrições específicas de licença.                       | - Correção na exibição de rótulos de categoria na página de visão geral da Integração.                  |
|                         |                                                                                                          | - Prevenção da exclusão de políticas de agentes com agentes inativos a partir da interface do usuário.  |


## 10.4 Baixando o binário da instalação kibana

![image](https://github.com/user-attachments/assets/f357d40b-46de-4f5b-aa19-54b609d6941a)

A Partir deste ponto é muito importante que fiquemos atentos quanto ao usuário que estará realizando todos os passos de configuração do elasticsearch. Estaremos utilizando o usuário < elastic >. Até aqui todos as configurações foram utilizadas com usuário < root > é só seguir os passos abaixo. 

| **Passo**    | **Sintaxe do Comando**                                                                      | **Resultado Esperado**                          |
|--------------|---------------------------------------------------------------------------------------------|------------------------------------------------|
| 01           | `su – elastic`                                                                             | Mudança para o usuário `elastic`.              |
| 02           | `pwd`                                                                                      | Mostra o diretório atual.                      |
| 03           | `wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.15.1-linux-x86_64.tar.gz` | Download da versão 8.15.1 do Elasticsearch.    |
| 04           | `wget https://artifacts.elastic.co/downloads/kibana/kibana-8.12.1-linux-x86_64.tar.gz`      | Download da versão 8.12 do Kibana.             |
| 05           | `wget https://artifacts.elastic.co/downloads/kibana/kibana-8.15.1-linux-x86_64.tar.gz`      | Download da versão 8.15 do Kibana.             |

Nosso laboratório está sendo executado a partir da perspectiva de trabalho do diretório /opt/elastic. 

![image](https://github.com/user-attachments/assets/8a163dab-b7d3-4432-b917-8a6077a1afae)

## 10.5 Preparando o laboratório

Antes de executarmos os passos da laboratório, vamos dar uma olhada na nossa infra estrutura. Demos ter em mente que o domínio da nossa infra estrutura é fundamental para o controle das atividades que estão sendo realizadas. Dessa forma teremos certeza de ao executarmos um comando, estamos cientes da sua aplicabilidade. 

## 10.5.1 Memória: 

O Elasticsearch trabalha com os arquivos de configuração de onde são retiradas instruções que viabilizam a sua execução. Vamos dar uma olhada no contexto do arquivo elasticsearcy.yml 

Diretório: /elastic-instancia1/config $ cat elasticsearch.yml

É muito importante que, para o processo de migração, sejam utilizadas as configurações de cada instância. Conforme já foi demonstrado, a estrutura de diretórios dos arquivos de "config" e "data" foi copiada para a nova versão, com o objetivo de manter a integridade das configurações iniciais.

Esse tema tem o propósito de esclarecer que durante o um período de tempo eu posso conviver com duas versões do elasticsearch ao mesmo tempo. Dessa forma existe a possibilidade de escalonamento do elasticsearch até que o processo de migração seja concluído. 


![image](https://github.com/user-attachments/assets/bf938faf-e60d-476d-a714-cb3884d16d97)

Já adquirimos o conhecimento necessário para fazermos as diversas verificações a respeito da saúde do nosso cluster.  Um fato muito importante é que no processo de migração, nós não conseguimos restaurar snapshot de sistemas de versões diferentes.  Vejamos o seguinte cenário.

Importante: 

A exemplo do filbeat, um snapshot que foi feito na versão 7.17 eu consigo restaurar na versão 7.15. Pois ele não representa um backup de sistema. 
O shapshot do índice de sistema que envolve arquivos como .security, o .kibana, esses arquivos irão falhar. Eles existem que as versões sejam compatíveis. 

Se fizermos um upgrade dos binários no mesmo cluster e subir, automaticamente são atualizados os índices. Nesse caso consigo realizar backup de sistema, os índices de negócio eu consigo restaurar em versões diferentes. Nesse contexto, no nosso laboratório vamos fazer uma atualização do nosso binário para vermos como funciona. 


![image](https://github.com/user-attachments/assets/488f21f3-5184-4c53-b622-609a596b5527)

Na seção 02 item  2.3.9 Verificando se todos os nodes estão ativos e funcionas, aprendemos como verificar se nossas instâncias estão no ar. 

[Verificando se todos os nodes estão ativos e funcionais](https://github.com/tornis/elasticstacktotal/wiki/02-%E2%80%90-Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Elastic-Stack#239-verificando-se-todos-os-nodes-est%C3%A3o-ativos-e-funcionas)

```bash
cat elasticsearch.yml 
``` 

**Passo: 01**
```bash
su – elastic

```
**Passo: 02**
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.15.1-linux-x86_64.tar.gz

```

**Passo: 03**
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/kibana-8.12.1-linux-x86_64.tar.gz
```

## 10.5.2 Tabela de resumo
                                                          |
| **Número do Passo** | **Comando**                                                                                          | **Explicação do Comando**                                                                                                                                          |
|----------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Passo 04**         | `tar zxfv elasticsearch-8.15.1-linux-x86_64.tar.gz`                                                | Descompacta o arquivo `elasticsearch-8.15.1-linux-x86_64.tar.gz` no diretório `/opt/elastic`.                                                                     |
| **Passo 05**         | `mv elasticsearch-8.15.1 elastic-instancia1.8.15`                                                  | Renomeia o diretório descompactado para `elastic-instancia1.8.15`.                                                                                                |
| **Passo 06**         | `cd elastic-instancia1`                                                                            | Entra no diretório da instância `elastic-instancia1`, necessário para gerenciar a instância.                                                                       |
| **Passo 07**         | `ps aux | grep instancia1`<br>`ss -nltp | grep 9200`                                              | Verifica se a instância está ativa, listando os processos relacionados e verificando se a porta `9200` está em uso.                                               |
| **Passo 08**         | `ss -lntp | grep 9200`                                                                             | Confirma se a porta `9200` está em uso pela instância do Elasticsearch.                                                                                           |
| **Passo 09**         | `ps aux | grep instancia1`                                                                         | Recupera o número do processo (PID) associado à instância `elastic-instancia1`.                                                                                   |
| **Passo 10**         | `cp -ra data ../elastic-instancia1.8.15`                                                           | Faz uma cópia da pasta `data` para o novo diretório `elastic-instancia1.8.15`.                                                                                    |
| **Passo 11**         | `cp -ra config ../elastic-instancia1.8.15`                                                         | Copia a pasta `config` para o diretório `elastic-instancia1.8.15`.                                                                                                |
| **Passo 12**         | `cd /elastic-instancia1.8.15`                                                                      | Navega para o diretório `elastic-instancia1.8.15`, onde a instância será iniciada.                                                                                 |
| **Passo 13**         | `./bin/elasticsearch -p pid -d`                                                                    | Inicia a instância do Elasticsearch no modo daemon (`-d`) e salva o PID em um arquivo.                                                                             |
| **Passo 14**         | `curl -u elastic -K -X GET 'https://localhost:9200/_cat/nodes'`                                    | Verifica se a instância está ativa, retornando informações sobre os nós configurados no cluster.                                                                   |


**Passo: 04**

Descompactar o arquivo elasticsearch-8.15.1-linux-x86_64.tar.gz no diretório: /opt/elastic

```bash
tar zxfv elasticsearch-8.15.1-linux-x86_64.tar.gz

```

**Passo: 05
```bash
mv elasticsearch-8.15.1 elastic-instancia1.8.15
```

**Passo: 06
```bash
cd elastic-instancia1

```
Para que possamos parar a instancia1 vamos precisar que estejamos dentro do diretório da instancia1

** Passo: 07 **
Também podemos verificar se a instancia1 está no ar

```bash
ps aux | grep instancia1
ss -nltp | grep 9200

```
Nota: Se houver informações a respeito da porta, temos que matar o processo com o número do pid

```bash 
pkill -9 pid < número do processo >

```

-- Pare a instancia 1

```bash
pkill -F pid

```
** Passo: 08 ** 
Verificando se a instância está no ar

```
ss -lntp | grep 9200
```

** Passo: 09 **
Resgatando o número do pid da instancia1. 

```
ps aux | grep instancia1
```

** Passo: 10 **

Nessa fase do processo estaremos gerando um cópia de duas pastas, são elas: data e config. Nossa proposta é mover todas as configurações de elastic-instancia1 para a elastic-instancia1.8.15 

![image](https://github.com/user-attachments/assets/445deedf-41b6-4728-ad18-fd1b21fb34b3)

```bash
cp -ra data ../elastic-instancia1.8.15

```
** Passo: 11** 
-- Copiando a pasta config

```bash
cp -ra config ../elastic-instancia1.8.15
``` 

** Passo: 12**

```
cd /elastic-instancia1.8.15
```

** Passo: 13**
Levantando a Instância

```bash
./bin/elasticsearch -p pid -d
```

** Passo 14 **
Verificando se a instância está no ar

```bash
curl -u elastic -K -X GET 'https://localhost:9200/_cat/nodes'
```

⚠️ ALERTA IMPORTANTE ⚠️

Todos os passos descritos neste documento deverão ser repetidos também para a Instância 2 e para a Instância 3, garantindo que ambas sejam atualizadas corretamente até a finalização do processo de atualização do Kibana.

Certifique-se de substituir os nomes dos diretórios e configurações conforme necessário para cada instância, mantendo a integridade do ambiente Elasticsearch durante a execução das atualizações.

Tabela de equivalência

É muito importante que para o processo de migração, utilizamos as configurações de cada instancia. Conforme já foi demonstrados a estrutura de diretório dos arquivos de "config" e "data" foram copiados para a nova versão com o objetivo de manter a integridade das configurações iniciais. 

![image](https://github.com/user-attachments/assets/c5e98f73-d89c-4531-9e6f-4acf78977aba)

## 10.6 Atualizando Kibana

- Download do kibana

*** Passo 01 ***
```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-8.15.1-linux-x86_64.tar.gz

```

*** Passo 02 ***
- Descompactando o kibana

```bash
tar zxfv kibana-8.1.15

```

*** Passo 03 ***
- Parando o kibana através do processo node

Para identificar o processo do kibana basta utilizar o comando $ ps aux | grep node. A sintaxe do comando que identifica o node está disponível no diretório bin conforme descrição abaixo: 

./bin/ ..node/bin/node .bin/ ..src/cli/dist

![image](https://github.com/user-attachments/assets/c6c8c2e7-8f7a-4012-a8be-4eaa2438d881)

```bash
ps aux | grep node 
```

*** Passo 04 ***

Ex: kill -9 << número >> do processo 

```bash
kil -9 4203
```

*** Passo 05 ***
Movendo o kibana para kibana-8.12

```
mv kibana kibana-8.12
```

*** Passo 06 *** 
Criando um link simbólico 
Um link simbólico (ou symlink) é um tipo especial de arquivo que aponta para outro arquivo ou diretório. Ele funciona como um "atalho" que redireciona para o local original do recurso referenciado.

```bash
ln -s kibana-8.15.1 kibana

```
## 10.6.1 Os benefícios de um link simbólico de forma reduzida são:

- Flexibilidade: Facilita alternar entre arquivos ou configurações sem mover ou copiar dados.
- Organização: Permite gerenciar diretórios e arquivos de forma modular.
- Facilidade de Atualização: Simplifica mudanças em versões ou configurações, apontando para novos locais.
- Eficiência: Evita duplicação de arquivos, economizando espaço.
- Manutenção Simples: Torna alterações e rollback rápidos e seguros.

*** Passo 07 ***
Copiando arquivos config

```bash
cp -ra ../kibana-8.12/config

```

*** Passo 08 ***
Copiando diretório data

```bash
cp -ra ../kibana-8.12/data

```

## 10.6.2 Tabela de inicialização para todas as instâncias: 

| **Instância**     | **Diretório**                             | **Comando de Inicialização**                          |
|--------------------|-------------------------------------------|------------------------------------------------------|
| Instância 1        | `/opt/elastic/elastic-instancia1.8.15/`   | `./bin/elasticsearch -p pid -d`                      |
| Instância 2        | `/opt/elastic/elastic-instancia2.8.15/`   | `./bin/elasticsearch -p pid -d`                      |
| Instância 3        | `/opt/elastic/elastic-instacia3.8.15/`    | `./bin/elasticsearch -p pid -d`                      |
| Kibana             | `/opt/elastic/kibana/`                   | `./bin/kibana &`                                     |

*** Passo 09 **
```bash
./bin/elasticsearch -p pid -d
```

*** Passo 10 ***
```bash
./bin/elasticsearch -p pid -d
```

*** Passo 11 ***
```bash
./bin/elasticsearch -p pid -d
```

## 10.6.3 Correção do Stack Monitoring

A correção do Stack Monitoring será abordada durante a execução do laboratório

![image](https://github.com/user-attachments/assets/8af5458f-a073-4a3e-823c-b9e0f5d64c95)







