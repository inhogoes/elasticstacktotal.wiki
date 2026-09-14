## 2.1. Introdução ao Elasticsearch

Um sistema ou programa de computador atende aos critérios de utilização distribuída quando é estruturado como uma coleção de programas descentralizados. Essa característica mantém a integridade do compartilhamento de recursos computacionais em diferentes pontos, visando alcançar um objetivo comum. Nesse contexto, o Elasticsearch é um motor de busca e análise distribuído baseado no Apache Lucene — uma biblioteca desenvolvida em Java sob licença de código aberto. Ele é projetado para lidar com uma grande variedade de tipos de dados e formatos e é considerado o componente central do Elastic Stack, atuando como a espinha dorsal para armazenamento, pesquisa e análise de dados

**Funcionalidade Chave:**
- **Pesquisa e Análise de Dados:** \
O Elasticsearch permite realizar buscas complexas em diversas fontes de dados e oferece recursos analíticos poderosos em tempo real, essenciais para a integração de grandes volumes de dados.

- **Distribuído por Natureza:** \
Projetado para operar em um ambiente distribuído, o Elasticsearch oferece alta disponibilidade e capacidade de escalonamento horizontal. Esse escalonamento pode ser compreendido a partir da sua estrutura distribuída, que distribui o trabalho entre nós para acomodar o crescimento dos dados e das requisições. O ganho depende do dimensionamento, da distribuição dos shards e da carga; não é automático em qualquer cenário.
- **Mapping dinâmico:** \
Utiliza documentos JSON e mappings. O mapping dinâmico pode inferir tipos, mas o Elasticsearch não é “sem esquema”: mappings explícitos são recomendáveis para controlar campos como datas, números, `text` e `keyword`.

## 2.2. Arquitetura do Elasticsearch

A arquitetura do Elasticsearch é projetada para ser altamente escalável e resiliente. Vale lembrar que escalabilidade está diretamente relacionada à capacidade do sistema de lidar com o crescimento rápido de volume de dados. Vamos explorar os principais componentes que compõem um cluster do Elasticsearch, incluindo shards, réplicas e tipos de nodes.

![image](https://github.com/user-attachments/assets/5740b030-39db-4526-a615-339175a4629e)

Neste curso, um nó é um processo Elasticsearch. Vários processos podem executar no mesmo servidor; um cluster é o conjunto de nós associados, não um sinônimo de servidores físicos.

## **2.2.1. Cluster**
- **Definição:** Um cluster é uma coleção de um ou mais nodes (processos Elasticsearch) que juntos armazenam seus dados e fornecem recursos de indexação e pesquisa.
- **Identificação:** `cluster.name` é o nome configurado; `cluster_uuid` é o identificador do cluster. Nomes iguais não bastam para associar nós: descoberta, conectividade e segurança também precisam estar corretas.

## **2.2.2. Node**
- **Definição:** Um node é um processo Elasticsearch que faz parte do cluster e participa do armazenamento de dados, pesquisa, e outras operações essenciais.
- **Tipos de Nodes:**
  - **Master Node:** O nó eleito entre os elegíveis é responsável pela gestão do cluster, como a criação ou deleção de índices e a adição ou remoção de nodes.
  - **Data Node:** Armazena dados e executa operações relacionadas a dados, como pesquisas e agregações.
  - **Ingest Node:** Utilizado para pré-processamento de dados antes de serem indexados.
  - **Coordination Node:** Todo nó pode coordenar requisições. Um nó com `node.roles: []` exerce apenas essa função.

## **2.2.3. Índice**
- **Definição:** Um índice é uma coleção de documentos que têm características semelhantes. É identificado por um nome único.
- **Funcionalidade:** O índice é a unidade de armazenamento e pesquisa no Elasticsearch.

## **2.2.4. Shards e Réplicas**

**Exemplo visual: um índice com 1 shard primário e 1 réplica tem duas cópias, mesmo num cluster de três nós.**

| Nó | Cópia desse índice | Papel |
|---|---|---|
| node1 | P0 | Shard primário 0 |
| node2 | R0 | Réplica do shard 0 |
| node3 | Nenhuma neste exemplo | Pode atender outras tarefas ou armazenar outros shards |

Os nomes dos nós são ilustrativos: a alocação real pode variar. Primário e sua réplica não ficam no mesmo nó. A eleição de master é independente de qual nó armazena o primário.

- **Shard:**
  - **Definição:** Um shard é uma subdivisão de um índice. Cada índice pode ser dividido em múltiplos shards.
  - **Propósito:** Isso permite a distribuição de dados e a realização de operações de forma paralela em diferentes nodes, melhorando o desempenho e a escalabilidade.
- **Réplica:**
  - **Definição:** Cada shard pode ter zero ou mais cópias chamadas réplicas.
  - **Propósito:** Réplicas fornecem redundância de dados, o que aumenta a resiliência do sistema e permite consultas paralelas, melhorando a capacidade de leitura.

## **2.2.5. Balanceamento de Carga e Resiliência**
- **Distribuição Automática de Shards:** O Elasticsearch distribui automaticamente shards e réplicas pelos nodes do cluster, balanceando a carga e otimizando o uso de recursos.
- **Recuperação de Falhas:** Uma réplica ativa pode ser promovida após falha do primário, desde que o cluster mantenha as condições necessárias de funcionamento. Réplicas não substituem snapshots; três nós no mesmo host não protegem contra a perda desse host.

## **2.2.6. Escalabilidade e Desempenho**
- **Escalabilidade Horizontal:** Adicionar mais nodes ao cluster permite que o Elasticsearch redistribua automaticamente shards e réplicas, aumentando a capacidade e o desempenho.
- **Pesquisa Distribuída:** As consultas podem ser executadas em paralelo nos shards relevantes. O tempo de resposta depende da consulta, dos dados, da distribuição dos shards e dos recursos disponíveis.

## **2.2.7. Analogia de um Índice Elasticsearch e Banco de Dados Relacional**

![image](https://github.com/user-attachments/assets/0e22a8f0-733e-4c74-a9c7-e719ac79e0c9)

## **2.2.8 Explicações sobre a tabela**

- **Tabela vs Índice:** para a analogia introdutória, um índice reúne documentos, assim como uma tabela reúne linhas. Não há equivalência completa com bancos relacionais.
- **Tipos de mapping:** foram removidos. Em 9.5.3 não use a antiga relação “tabela = tipo”; `_doc` nas APIs não é um tipo de mapping configurável.
- **Linha vs Documento:** um documento contém campos e valores.
- **Coluna vs Campo:** um campo possui tipo definido ou inferido pelo mapping.

No modelo antigo existiam tipos de mapping dentro de um índice. Para o Elasticsearch 9.5.3, utilize a relação índice/documento/campo apresentada acima; tipos de mapping não fazem parte do modelo atual.

## **2.2.9. Instalação e Configuração do Elasticsearch**

**Topologia que será construída — todos os serviços abaixo executam na mesma VM:**

```mermaid
flowchart TB
    B["Navegador do aluno"] -->|"Acesso web"| K
    subgraph VM["Uma VM Linux - laboratório"]
        K["Kibana<br/>5601"] -->|"HTTPS - API"| N1
        N1["node1<br/>HTTP 9200 / transport 9300"] <-->|"Transport TLS"| N2["node2<br/>HTTP 9201 / transport 9301"]
        N2 <-->|"Transport TLS"| N3["node3<br/>HTTP 9203 / transport 9303"]
        N3 <-->|"Transport TLS"| N1
    end
```

Kibana conecta-se inicialmente ao endereço configurado pelo enrollment; node1 não precisa ser o master eleito. O acesso web começará conforme a seção 2.4 e ganhará HTTPS nas seções de certificados.

| Serviço | Diretório de trabalho | Heap do Elasticsearch |
|---|---|---|
| node1 | `/opt/elastic/elastic-instancia1` | 2 GB |
| node2 | `/opt/elastic/elastic-instancia2` | 2 GB |
| node3 | `/opt/elastic/elastic-instancia3` | 2 GB |
| Kibana | `/opt/elastic/kibana` | Processo separado; fora da soma de 6 GB |

Neste laboratório, node3 utiliza as portas 9203 e 9303. Mantenha esses números consistentes nas configurações e nos comandos de diagnóstico.

O objetivo do ambiente de configuração é rodar o Elasticsearch, ou "levantar uma aplicação", o que se refere ao processo de iniciar a aplicação para que ela esteja em funcionamento. Iremos colocar três instâncias no ar, simulando três nós. Embora estejamos utilizando apenas uma máquina, devemos entender o conceito como se estivéssemos trabalhando em máquinas diferentes. Não se preocupe, essa definição será consolidada aos poucos.

![image](https://github.com/user-attachments/assets/d4c35311-80d8-44e8-bf92-c6a963dc573c)

Durante a configuração do nosso cluster, uma etapa em especial merece atenção: a configuração da heap de memória. A heap é a área de memória que será utilizada para alocação dinâmica durante a execução do Elasticsearch. Nesta fase, configuraremos 2 GB de heap para cada um dos três nós, como nos arquivos `lab.options` abaixo.

O Elasticsearch pode dimensionar a heap automaticamente. Neste laboratório com vários processos na mesma VM, fixaremos 2 GB por nó (6 GB de heap no total). Não ultrapasse 50% da memória disponível ao conjunto de processos Elasticsearch e reserve espaço para memória nativa, cache, Kibana e sistema operacional. Isso não é uma regra para sempre usar exatamente metade da RAM. [JVM](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings).

Vamos então iniciar a configuração da nossa instancia. 

## **2.2.10 Ajustando o sistema operacional**

**Onde executar cada tipo de instrução:**

| Contexto | Identidade | Exemplos |
|---|---|---|
| Terminal Linux: preparação | root, ou `sudo -i` a partir de um usuário autorizado | Pacotes, usuário, limites do sistema |
| Terminal Linux: serviços | Usuário Linux `elastic` | Download, edição de configuração, início dos processos |
| API Elasticsearch | Usuário Elasticsearch `elastic` nesta aula | Senha solicitada pelo `curl -u elastic` |
| Navegador / Kibana | Login Elasticsearch | Enrollment, login e acesso ao Dev Tools |
| Console do Dev Tools | Sessão autenticada no Kibana | Requisições `GET`, `PUT` e corpos JSON |

O usuário Linux e o usuário do Elasticsearch são identidades distintas. Os blocos `yaml` e `text` indicam conteúdo de arquivo, não comandos para colar no shell.

Ao acessar seu ambiente Linux, você estará no terminal de trabalho. Note que estamos logados como o usuário root, com todos os privilégios necessários para manipulação do Sistema Operacional. 

Momento Linux:

O momento Linux foi criado para que você se familiarize com os conceitos relacionados ao Elasticsearch e ao ambiente em que ele será instalado. Esse exercício serve para que você acostume-se com o contexto de execução de comandos no terminal, ou seja, na nossa área de trabalho

Exemplo: 

Comando:  

```Comando
cat /etc/passwd

```

Lista as contas locais registradas em `/etc/passwd`; diretórios de identidade externos podem conter outras contas.

Comando: 
``` Comando
id elastic || useradd -U -d /opt/elastic -m -s /bin/bash elastic

```
criação do usuário elastic e diretório dentro da pasta: /opt/elastic. 

Comando: 
``` Comando
ls -la /opt/elastic 

```
Você verá que a pasta elastic já está disponível com os dados já disponíveis

![image](https://github.com/user-attachments/assets/3036d527-4ff5-4b4c-8303-fd54f8f2874c)

**Preparação:** os comandos administrativos são executados como root numa VM dedicada. Instale as ferramentas com `apt-get update` e `apt-get install -y wget curl ca-certificates tar unzip`. Não repita a criação do usuário se ele já existir. O usuário Linux `elastic` é diferente do usuário homônimo dentro do Elasticsearch.

## **2.2.11 Ajustando o Sistema Operacional**

| Passo          | Sintaxe do comando       | Resultado esperado    |
|----------------|--------------------------|-----------------------|
| 01             |id elastic &#124;&#124; useradd -U -d /opt/elastic -m -s /bin/bash elastic   | Criação do diretório <elastic> e usuário elastic dentro da pasta /opt/elastic              | 
| 02    | chown -R elastic:elastic /opt/elastic  | Mudar o permissionamento da pasta no sentido de quem é do e quem é o grupo dono da pasta.     |
| 03    | echo "elastic - nofile 65536" >> /etc/security/limits.conf    | Configurando limite de arquivos abertos para o usuário elastic.   |
| 04    | echo "vm.swappiness = 1" >> /etc/sysctl.conf   | Reduzindo a preferência por swap; este ajuste não desativa swap    |
| 05    | echo "vm.max_map_count = 1048576" >> /etc/sysctl.conf   | Aumentando o limite de áreas de memória mapeadas por processo   |
| 06    | sysctl -p    | Aplicando as configurações que foram realizadas.    |
| 07    | swapoff -a   | Desligando a swap.   |

**Passo: 01**
```bash
id elastic || useradd -U -d /opt/elastic -m -s /bin/bash elastic

```
**Passo: 02**
```bash
chown -R elastic:elastic /opt/elastic
```

**Passo: 03**
```bash
echo "elastic - nofile 65536" >> /etc/security/limits.conf

```

**Passo: 04**

```bash
echo "vm.swappiness = 1" >> /etc/sysctl.conf

```
**Passo: 05**
```bash
echo "vm.max_map_count = 1048576" >> /etc/sysctl.conf

```

**Passo: 06**
```bash
sysctl -p

```

**Passo: 07**
```bash
swapoff -a

```

Verifique `sysctl vm.max_map_count`: o recomendado é 1048576 ou maior. `vm.swappiness=1` não desliga swap; `swapoff -a` vale até reiniciar e exige memória suficiente. Não duplique configurações existentes em `/etc/sysctl.conf` ou `limits.conf`. [Configuração do sistema](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/important-system-configuration).

Acrescente o limite de threads e abra uma nova sessão do usuário elastic:

```bash
printf '%s\n' 'elastic - nproc 4096' > /etc/security/limits.d/elastic-threads.conf
su - elastic
ulimit -n
ulimit -u
```

Espere pelo menos 65535 arquivos e 4096 threads. Nos passos seguintes, `su - elastic` só é necessário se você ainda estiver no usuário administrativo.

**Antes do download**, confira também arquitetura e recursos:

```bash
uname -m
free -h
df -h /opt/elastic
```

Os artefatos abaixo exigem `x86_64`. Confirme que `/opt/elastic` é o diretório do usuário do laboratório e que os diretórios de instalação ainda não existem. Em outra arquitetura, não use esses mesmos pacotes.

## **2.2.12 Baixando o binário da instalação do Elasticsearch**

A Partir deste ponto é muito importante que fiquemos atentos quanto ao usuário que estar realizando todos os passos de configuração do elasticsearch. Estaremos utilizando o usuário < elastic >. Até aqui todos as configurações foram utilizadas com usuário < root > é só seguir os passos abaixo. 

| Passo       | Sintaxe do comando       | Resultado esperado      |
|----------------|----------------|----------------|
| 01   | su - elastic    | Mudando para o usuário elastic   |
| 02    | cd /opt/elastic && pwd | Define e confere o diretório de download. |
| 03    |wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.3-linux-x86_64.tar.gz   | Download da versão de trabalho do elasticsearch    |
| 04   | tar zxfv elasticsearch-9.5.3-linux-x86_64.tar.gz    | Descompactando o arquivo binário do elasticsearch    |
| 05    | mv elasticsearch-9.5.3 elastic-instancia1    |Renomeando o diretório elasticsearch-9.5.3 para elastic-instancia1  |
| 06   | ls elastic-instancia1/config    | Conferindo config; a autoconfiguração criará os certificados    |
| 07    | ls elastic-instancia1 | Conferir o diretório criado; não repetir o comando mv |

**Passo: 01**
```bash
su - elastic

```

**Passo: 02**
```bash
cd /opt/elastic
pwd

```
**Passo: 03**
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.3-linux-x86_64.tar.gz

```

**Verificação antes de extrair:** execute no mesmo diretório do download e prossiga apenas se aparecer `OK`.

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.3-linux-x86_64.tar.gz.sha512
sha512sum -c elasticsearch-9.5.3-linux-x86_64.tar.gz.sha512
```

**Passo: 04**
```bash
tar zxfv elasticsearch-9.5.3-linux-x86_64.tar.gz

```

**Passo: 05**
```bash
mv elasticsearch-9.5.3 elastic-instancia1

```

**Passo: 06**
```bash
ls elastic-instancia1/config

```

Após a execução do passo 06 nós teremos a seguinte estrutura: 
![image](https://github.com/user-attachments/assets/a00108dc-ae7a-4c30-8628-a7a80fc8c0fc)

## **2.2.13 Configurando o Elasticsearch em modo automático**

Neste ponto nos vamos editar o arquivo elasticsearch.yml (ou YAML) são arquivos de texto em formatos de serialização de dados. Esses dados são organizados podendo ser editados sempre que necessário. No caso do Elasticsearch arquivos com extensão yml são utilizado para configuração da nossa aplicação. 

![image](https://github.com/user-attachments/assets/3036d527-4ff5-4b4c-8303-fd54f8f2874c)

Estaremos utilizando o editor de texto ( vi  ) para realização das nossas alterações. 
Caso você tenha interesse você pode pesquisar nos seguintes sites:

https://www.linuxforce.com.br/comandos-linux/comandos-linux-comando-vi/ \
https://lief.if.ufrgs.br/pub/vi/comandos_vi.html

| Passo     | Sintaxe do comando      | Resultado esperado     |
|----------------|----------------|----------------|
| 01    | su - elastic    | Acessado usuário elastic.    |
| 02    | cd /opt/elastic/elastic-instancia1  |Acessando o diretório conforme linha de comando, o arquivo de edição será o elasticsearch.yml    |
| 03    | vi config/elasticsearch.yml    | Editando o arquivo elasticsearch.yml   |

**Passo:01**
```bash
su - elastic

```
**Passo:02**
```bash
cd /opt/elastic/elastic-instancia1

```
**Passo:03**
```bash
vi config/elasticsearch.yml

```
## **2.2.14 Detalhamento da alteração**

```yaml
cluster.name: cluster-tornis
node.name: node1
http.port: 9200
transport.port: 9300
```

![image](https://github.com/user-attachments/assets/cc7648b0-cd22-427c-ae99-d60adaa5bbe6)

Atenção: \
Utilize `cluster-tornis` em todos os nós ou substitua por outro nome em todos os exemplos. Cada nó deve ter um `node.name` diferente. Nome igual não garante associação: os próximos passos usam enrollment para estabelecer a confiança no cluster.

## **2.2.15 Ajustando a Memória Heap do Elasticsearch**

A memória Heap é uma área da memória onde os programas alocam espaço para armazenar dados dinâmicos, ou seja, dados que podem mudar de tamanho durante a execução. Ao contrário da memória Stack, que é usada para armazenar variáveis locais e segue uma estrutura de Last In, First Out (LIFO), a Heap permite uma alocação e desalocação de memória de forma mais flexível.

| Passo      | Sintaxe do comando       | Resultado esperado       |
|----------------|----------------|----------------|
| 01    | cd /opt/elastic/elastic-instancia1    | Acessando o diretório elastic-instancia1    |
| 02    | vi config/jvm.options.d/lab.options    | Criação do arquivo lab.options    |

**Passo:01**
```bash
cd /opt/elastic/elastic-instancia1    
```

**Passo:02**
```bash
vi config/jvm.options.d/lab.options    

```
O arquivo lab.options terá no seu conteúdo 2(duas) linhas, conforme detalhamento da alteração.

Detalhamento da alteração:
```text
-Xms2g
-Xmx2g

```
Nota: 
A heap da JVM desta instância será de 2 GB; o processo também consome memória fora da heap. O tamanho deverá ser igual para os dois parâmetros. 

## **2.2.16 Iniciando a instancia Elasticsearch**

Na primeira inicialização, acompanhe o processo em primeiro plano para visualizar a senha gerada e possíveis erros. Não execute uma segunda instância sobre o mesmo diretório.

| Passo | Sintaxe do comando | Resultado esperado |
|---|---|---|
| 01 | `cd /opt/elastic/elastic-instancia1` | Acessar o nó 1 |
| 02 | `./bin/elasticsearch -p pid` | Iniciar e acompanhar a saída |

```bash
cd /opt/elastic/elastic-instancia1
./bin/elasticsearch -p pid
```

Mantenha esse terminal aberto. Abra outro terminal como usuário Linux `elastic` para executar os próximos passos. `-p pid` grava o identificador do processo no arquivo `pid`; `-d` inicia em background e pode ser usado nos reinícios, depois de concluir a configuração inicial.

```bash
ss -ltnp
ps -ef | grep '[e]lasticsearch'
```

`ss` mostra sockets e portas; `ps` mostra processos. O PID é diferente do número da porta. Não inicie o mesmo nó novamente enquanto ele estiver em execução.

![image](https://github.com/user-attachments/assets/fc8d624b-5e8a-403e-9e6e-dca7e5d518b5)
![image](https://github.com/user-attachments/assets/3836eec0-ccf5-41f0-9bb5-e8b99d89daeb)

## **2.2.17 Visão Geral - Security Autoconfiguration Information**

A autoconfiguração se aplica à primeira inicialização de uma instalação elegível. Uma configuração de segurança prévia pode impedir esse fluxo. [Autoconfiguração oficial](https://www.elastic.co/docs/deploy-manage/security/self-auto-setup).

| Item | Configuração/arquivo | Significado |
|---|---|---|
| Segurança | `xpack.security.enabled: true` | Autenticação e autorização |
| Enrollment | `xpack.security.enrollment.enabled: true` | Permite gerar tokens |
| HTTPS | `xpack.security.http.ssl.enabled: true` | TLS na API HTTP |
| Certificado HTTP | `certs/http.p12` | Material gerado para a API |
| Transport TLS | `xpack.security.transport.ssl.enabled: true` | Proteção da comunicação entre nós |
| Verificação transport | `xpack.security.transport.ssl.verification_mode: certificate` | Verificação de certificado |
| Certificado transport | `certs/transport.p12` | Keystore/truststore da camada transport |
| CA HTTP | `config/certs/http_ca.crt` | CA para validar o servidor com curl |

Inspecione `config/elasticsearch.yml` e preserve as configurações geradas. Guarde a senha em local privado e use somente as credenciais geradas no seu ambiente.

`http.host: 0.0.0.0` permite escutar em todas as interfaces. Restrinja as portas do laboratório à rede autorizada. O curso usa três processos no mesmo host; acesso entre máquinas exige ajustes adicionais.

`cluster.initial_master_nodes` é usado apenas para formar um cluster novo; a seção 2.3.9 explica a configuração necessária para os reinícios. Os caminhos deste laboratório são de tar.gz. Instalações DEB/RPM têm caminhos e procedimentos próprios.

![image](https://github.com/user-attachments/assets/56f99dc7-33f2-44b2-8bb5-33494ac77989)
![image](https://github.com/user-attachments/assets/fc8d624b-5e8a-403e-9e6e-dca7e5d518b5)

## **2.2.18 Alterando a senha do usuário Elastic**

Nesse ponto da configuração do Elasticsearch, utilizaremos as referências do Autoconfiguration Information, uma vez que a autenticação e autorização foram habilitadas no momento da inicialização. Ou seja, o TLS, assim como as camadas de transporte e HTTP, foram devidamente habilitados e configurados. São elas:

|  Passo    | Descrição   | Sintaxe do comando: Elasticsearch para binário ( bin )   |
|------|------------|------------|
|   01   | Geração de senha para o superusuário integrado para o elastic    | Senha individual mostrada na primeira inicialização <br> Nota: senha gerada automaticamente no <br> momento da instalação   |
|      |            |            |
|   02   | Entrada de um novo nó tar.gz no cluster | `./bin/elasticsearch --enrollment-token "$ENROLLMENT_TOKEN"`; veja as seções 2.3.4 e 2.3.8. `elasticsearch-reconfigure-node` é específico de DEB/RPM. |
|        |            |            |
|   03   | Redefinição da senha de Superusuário interno    | ./bin/elasticsearch-reset-password -u elastic |
|        |            |            |
|   04   | Geração do token para instância do kibana    | ./bin/elasticsearch-create-enrollment-token -s kibana |
|        |            |            |
|   05   | Geração do token para os nó do Elasticsearch | ./bin/elasticsearch-create-enrollment-token -s node  |
|        |            |            |

## **2.2.19 Alterando senha do Elasticsearch**

A alteração da senha é opcional se você já registrou a senha individual gerada no primeiro início. Vamos demonstrar como redefini-la com a instância em execução. No exemplo abaixo estaremos executando o Passo 03

```shell
cd /opt/elastic/elastic-instancia1

```

```shell
./bin/elasticsearch-reset-password -u elastic -i 

```

This tool will reset the password of the [elastic] user.
You will be prompted to enter the password.
Please confirm that you would like to continue [y/N]y
informe uma senha individual forte (não reutilize as senhas das imagens)

Resultado esperado: 

![image](https://github.com/user-attachments/assets/86d7beef-9993-441c-834f-e0dc7955c92a) 

Conforme você irá perceber o elasticsearch emitiu mensagem “user sucessfully reset” indicando que a senha foi devidamente alterada. 
O que já é um indicativo de que a instância está no ar e rodando normalmente. 
Mas podemos verificar se o elasticsearch subiu e/ou está rodando na porta padrão que é a porta 9200. Também podemos realizar um teste de comunicação com a porta. 

``` bash
ss -lntp

```

![image](https://github.com/user-attachments/assets/8e99a5c3-ab27-4cff-9dc8-c88af1ee7281)

Também podemos verificar informações do node, na linha de comando digite: 

```bash
curl --fail --cacert /opt/elastic/elastic-instancia1/config/certs/http_ca.crt -u elastic https://localhost:9200/

```

Resultado esperado: `name` igual a `node1`, `cluster_name` igual a `cluster-tornis` e `version.number` igual a `9.5.3`. UUID, build, Lucene e demais metadados devem ser lidos na resposta real; não reutilize os valores da versão 8.

Paranbéns ! Nossa primeira instância está no ar.

Momento Linux !

![image](https://github.com/user-attachments/assets/934948e1-691f-4897-a44e-f21037351eaa)

Talvez você sem lembre que nós fizemos o download do arquivo binário do Elasticsearch elasticsearch-9.5.3-linux-x86_64.tar.gz. Conforme estrutura abaixo: 

![image](https://github.com/user-attachments/assets/a51398f9-6c55-49af-a27d-db2685f11e41)

Note que a instancia1 foi criada a partir do arquivo binário após ter sido descompactado, o mesmo foi renomeado com o propósito de identificar a instância de trabalho. 
Caso você tenha excluído o arquivo e/ou ainda não tenha executado o download você pode utilizar o seguinte comando: 

```bash
cd /opt/elastic
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.3-linux-x86_64.tar.gz
```

Valide novamente o checksum, conforme 2.2.12, antes de extrair um pacote baixado outra vez.

## **2.3 Instalando a Instância 2 do Elastisearch**

A primeira atividade de configuração do nosso laboratório será a configuração da Instância 2, utilizando os mesmos critérios de configuração da instância, com uma única diferença. O processo será exatamente o mesmo considerando as questões de empacotamento, e pequenas particularidades. Também vamos gerar um novo token para que a instância 2 possa ingressar no cluster. 

Para que o token possa ser gerado o pré-requisito é que a Instância 1 esteja no ar, ou seja, a instância 1 utilizada para a geração do token. 

Você pode verificar através do comando: 

```bash
ss -lntp
```

![image](https://github.com/user-attachments/assets/9ede163d-ac13-4c92-8bbb-bb16ab1fb6b4)

Vamos gerar um novo token para que a instância 2 possa ingressar no cluster. Para isso, vamos gerar o token na instância 1 conforme comandos abaixo:

```bash
su - elastic
```
```bash
cd /opt/elastic/elastic-instancia1
```

```bash
./bin/elasticsearch-create-enrollment-token -s node
```
Resultado Experado: Token 

| Token gerado pela Instância 1 para a Instância 2              |
|---------------------------------------------------------------|
| Token individual gerado pelo seu cluster. |

Importante: Guarde este token para ser utilizado na Instância 2. O token terá validade de 30 minutos, após este período será necessário gerar um outro token. 

Momento Linux !

![image](https://github.com/user-attachments/assets/6a61dbcb-a224-491d-8482-7f6202bffed1)

```bash
cd /opt/elastic
```
```bash
tar zxfv elasticsearch-9.5.3-linux-x86_64.tar.gz
```
``` bash
mv elasticsearch-9.5.3 elastic-instancia2
```

Resultado esperado: 

![image](https://github.com/user-attachments/assets/04aba73d-c7e4-432a-b223-4aa2d56f88d1)

Vamos agora ajustar os seguintes parâmetros do arquivo elasticsearch.yml na instância 2. Para isso siga o modelo abaixo:

## **2.3.1 Configurando a Instância 2 do Elastisearch**

Vamos agora ajustar os seguintes parâmetros do arquivo elasticsearch.yml na instância 2. Para isso siga o modelo abaixo:

## **2.3.2 Acessando o diretório elastic-instancia2**

```bash
cd /opt/elastic/elastic-instancia2
```

```bash
vi config/elasticsearch.yml
```

O nome do cluster deve ser o mesmo nome que foi utilizado para a instancia1 

![image](https://github.com/user-attachments/assets/1fcfbd2a-a7b3-407f-bb6f-b713da7cf4a3)

```bash
cd /opt/elastic/elastic-instancia2
```
```bash
vi config/elasticsearch.yml
```

```yaml
cluster.name: cluster-tornis
node.name: node2
http.port: 9201
transport.port: 9301
```

Outro ajuste que deverá ser feito é a troca de portas

![image](https://github.com/user-attachments/assets/372f6fc3-bcfc-45da-934c-09aca613ccfe)

Como estaremos utilizando o mesmo IP, as portas necessitam ser alteradas evitando conflitos no momento da execução.
Como você deve ter percebido também foi incluído o parâmetro de transport na porta 9301. 

## **2.3.3 Configurando Heap da Instância 2 do Elastisearch**

Crie o arquivo lab.options e adicione os valores de Xmx e Xms conforme exemplo abaixo: 

```bash
cd /opt/elastic/elastic-instancia2
```

```bash
vi config/jvm.options.d/lab.options
```

Insira os dados
```text
-Xms2g
-Xmx2g
```

Conforme já estudamos este parâmetro tem o objetivo de limitar o tamanho da instância. 

Salve o arquivo e vamos iniciar a nossa instância 2.

## **2.3.4 Iniciando a Instância 2 do Elastisearch**

Use o token gerado para este nó no passo anterior. Caso tenha expirado, gere outro com `./bin/elasticsearch-create-enrollment-token -s node` na instância 1. O token vale por 30 minutos. No terminal da instância 2, execute:

```bash
cd /opt/elastic/elastic-instancia2
read -r -s -p 'Cole o token do nó: ' ENROLLMENT_TOKEN
printf '\n'
./bin/elasticsearch -p pid -d --enrollment-token "$ENROLLMENT_TOKEN"
unset ENROLLMENT_TOKEN
```

Confira os logs da instância e a lista de nós antes de continuar. Nos reinícios, use `./bin/elasticsearch -p pid -d` sem fornecer novamente o token. Não copie o diretório `data` de outro nó.

## **2.3.5 Instalando a Instância 3 do Elastisearch**

Vamos gerar um novo token para que a instância 3 possa ingressar no cluster. Para isso, vamos gerar o token na instância 1 conforme comandos abaixo:

```bash
su - elastic
```

```bash
cd /opt/elastic/elastic-instancia1
```

```bash
./bin/elasticsearch-create-enrollment-token -s node
```
Resultado esperado: 

| Token gerado pela Instância 1 para a Instância 3              |
|---------------------------------------------------------------|
| Token individual gerado pelo seu cluster. |

Nota: Este token tem validade de 30 minutos

Salve o Token

```bash
cd /opt/elastic
```
```bash
tar zxfv elasticsearch-9.5.3-linux-x86_64.tar.gz
```

``` bash
mv elasticsearch-9.5.3 elastic-instancia3

```

## **2.3.6 Configurando a Instância 3 do Elastisearch**

Vamos agora ajustar os seguintes parâmetros do arquivo elasticsearch.yml na instância 3. Para isso siga o modelo abaixo:

```bash
cd /opt/elastic/elastic-instancia3
```

```bash
vi config/elasticsearch.yml
```

```yaml
cluster.name: cluster-tornis
node.name: node3
http.port: 9203
transport.port: 9303
```

![image](https://github.com/user-attachments/assets/5932b394-f4e3-435f-99c8-8371a032f875)

Alterando as portas: 

![image](https://github.com/user-attachments/assets/e8f77fd1-44f4-4f7c-903a-49df2206a548)

## **2.3.7 Configurando Heap da Instância 3 do Elastisearch**

Crie o arquivo lab.options e adicione os valores de Xmx e Xms conforme exemplo abaixo: 

```bash
cd /opt/elastic/elastic-instancia3
```
```bash
vi config/jvm.options.d/lab.options
```

Altere o arquivo
```text
-Xms2g
-Xmx2g
```
Salve o arquivo e vamos iniciar a nossa instância 3.

## **2.3.8 Iniciando a Instância 3 do Elastisearch**

Use o token gerado para este nó no passo anterior. Caso tenha expirado, gere outro com `./bin/elasticsearch-create-enrollment-token -s node` na instância 1. O token vale por 30 minutos. No terminal da instância 3, execute:

```bash
cd /opt/elastic/elastic-instancia3
read -r -s -p 'Cole o token do nó: ' ENROLLMENT_TOKEN
printf '\n'
./bin/elasticsearch -p pid -d --enrollment-token "$ENROLLMENT_TOKEN"
unset ENROLLMENT_TOKEN
```

Confira os logs da instância e a lista de nós antes de continuar. Nos reinícios, use `./bin/elasticsearch -p pid -d` sem fornecer novamente o token. Não copie o diretório `data` de outro nó.

## **2.3.9 Verificando se todos os nodes estão ativos e funcionas**

Em qualquer instancia execute o comando abaixo:

![image](https://github.com/user-attachments/assets/f09ac329-6951-4236-9096-570cf509b1f3)

```bash
curl --fail --cacert /opt/elastic/elastic-instancia1/config/certs/http_ca.crt -u elastic 'https://localhost:9200/_cat/nodes?v&h=name,node.role,master,version' 
```
Deverá ser exibido 3 linhas contendo as informações das 3 instancias configuradas 

Momento Linux !
![image](https://github.com/user-attachments/assets/d2f15bd0-f116-4c93-ab2d-6b1313b4d871)

**Verificação:** devem aparecer `node1`, `node2` e `node3`, todos em 9.5.3, com apenas um `*` em `master`. Confira também a saúde:

```bash
curl --fail --cacert /opt/elastic/elastic-instancia1/config/certs/http_ca.crt -u elastic 'https://localhost:9200/_cluster/health?pretty'
```

`number_of_nodes` deve ser 3. Investigue `yellow` (réplicas não alocadas) e `red` (primários indisponíveis).

**Antes de reiniciar:** nos três `elasticsearch.yml`, remova `cluster.initial_master_nodes` se presente e configure a descoberta abaixo, sem duplicar chaves nem alterar os certificados gerados:

```yaml
discovery.seed_hosts: ["127.0.0.1:9300", "127.0.0.1:9301", "127.0.0.1:9303"]
```

O bootstrap é exclusivo da formação inicial. [Formação do cluster](https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation/modules-discovery-bootstrap-cluster).

**Checkpoint antes do Kibana:**

| Verificação | Resultado esperado |
|---|---|
| `number_of_nodes` | 3 |
| Coluna `version` | 9.5.3 nos três nós |
| Coluna `master` | Um único `*` |
| `cluster.initial_master_nodes` | Removido após o bootstrap |
| `discovery.seed_hosts` | Portas de transporte 9300, 9301 e 9303 |

<details>
<summary>Prática complementar: encerrar e reiniciar um nó</summary>

Execute como usuário Linux `elastic`, para **um nó por vez**. Exemplo para node2:

```bash
cd /opt/elastic/elastic-instancia2
ES_PID=$(cat pid)
ps -p "$ES_PID" -o pid,args
```

Confira que o PID corresponde ao processo desta instância. Então:

```bash
kill -TERM "$ES_PID"
```

Aguarde a saída; confira com `ps -p "$ES_PID"`. Somente depois de o processo terminar, reinicie:

```bash
./bin/elasticsearch -p pid -d
```

Confira novamente a lista de nós e a saúde, aguardando a recuperação antes de testar outro nó. Para node1 em primeiro plano, `Ctrl+C` encerra o processo. Não reutilize tokens de enrollment nem apague `data` em reinícios.

</details>

Antes de darmos continuidade ao nosso laboratório. É necessário que tenhamos em mente que estamos trabalhando com uma rotina, que produz uma quantidade de informações consideráveis, neste contexto é importante que comecemos a nos familiarizar com os logs de sistema, pois eles nos ajudam a identificar cenários que, ora nos ajudam na solução de problemas, ora na continuidade da execução de atividades específicas. 

Considerando nossa última atividade que que era levantar nossas três instâncias, vamos dar uma aprimorada na nossa visão como analista de dados.

Com o usuário elastic digite o comando abaixo: 

Objetivo: Verificar se existem processos java que estão rodando 

```bash
ps aux | grep java
```
Resultado esperado: Número do PID do processo java para a Instância 1

![image](https://github.com/user-attachments/assets/5f822cb5-26b4-4b3f-89dc-9c178bd66d37)

Resultado esperado: Número do PID do processo java para Instância 2

![image](https://github.com/user-attachments/assets/d17d095f-bfe0-4feb-892c-6663a7a7ab93)

Resultado esperado: Número do PID do processo java para Instância 3

![image](https://github.com/user-attachments/assets/4859bae7-5262-4f03-a2a1-f0cedb6f01c4)

Momento linux: 

![image](https://github.com/user-attachments/assets/7b23f3cb-eddd-4245-a73b-c4932b20369a)

Agora que estamos familiarizados com as atividades de instalação e configuração via linha de comando, vamos dar início a instalação do kibana. nosso diretório de trabalho será o diretório:
/opt/elastic

![image](https://github.com/user-attachments/assets/579b7be8-6a15-4381-83ae-bd5110023332)

| Passo | Sintaxe do comando       | Resultado esperado |
|------ |--------------------------|--------------------|
| 01    |  su - elastic     | Acessando o usuário elastic |
| 02    |  cd /opt/elastic  | Acessando o diretório opt/elastic  |
| 03    |  wget https://artifacts.elastic.co/downloads/kibana/kibana-9.5.3-linux-x86_64.tar.gz  | Download do kibana via linha de comando |
| 04    |  tar zxfv kibana-9.5.3-linux-x86_64.tar.gz |descompactando kibana no diretório opt  |
| 05    |  mv kibana-9.5.3-linux-x86_64 kibana   | Renomeando o diretório extraído do Kibana |
| 06    |  cd kibana   | Acessando o diretório do kibana |

## **2.4 Instalando o Kibana**

Passo:01
```bash
su - elastic 

```
Passo:02 
```bash
cd /opt/elastic/
```

Passo:03 
```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-9.5.3-linux-x86_64.tar.gz 

```

Antes da extração, valide o pacote:

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-9.5.3-linux-x86_64.tar.gz.sha512
sha512sum -c kibana-9.5.3-linux-x86_64.tar.gz.sha512
```

Continue somente com `OK`.

Passo:04
```bash
tar zxfv kibana-9.5.3-linux-x86_64.tar.gz
```

Passo:05
```
mv kibana-9.5.3-linux-x86_64 kibana
```

Passo:06
```bash
cd kibana 
```

Já foi a referência para a extensão dos arquivos que estamos trabalhando, assim como no elastic o Kibana também trabalha com extensão "yml". 
O arquivo kibana.yml estará disponível dentro do config.

## **2.4.1 Configurando o Kibana**

```bash
vi /opt/elastic/kibana/config/kibana.yml
```

Adicione ou edite a seguinte linha para permitir conexões de qualquer endereço IP:

```yaml
server.host: "0.0.0.0"
```

**Acesso:** `0.0.0.0` é um endereço de escuta, não o endereço para abrir no navegador. Use o IP/DNS da VM e restrinja a porta 5601 à rede da turma. Para acesso remoto sem expor a porta, use `server.host: "127.0.0.1"` e um túnel `ssh -N -L 5601:127.0.0.1:5601 USUARIO@IP_DA_VM`. A configuração HTTPS do navegador será feita nas seções 2.4.11–2.4.13.

**Resultado esperado:**

![image](https://github.com/user-attachments/assets/af842a0d-5219-44f1-8983-381107d08a2c)

Além disso, será realizada uma alteração na estrutura de `logging` para:

- Manter o nível padrão `info`, ou substituir `debug` caso ele tenha sido configurado antes
- Definir o diretório onde os logs da aplicação serão registrados

---

## **2.4.2 Configurando o nível de log e sua saída**

O nível padrão é `info`. Para manter os logs no console e gravar JSON em arquivo, crie o diretório como usuário `elastic`:

```bash
mkdir -p /opt/elastic/kibana/logs
```

Adicione ao `kibana.yml`, sem duplicar outras definições de `logging`:

```yaml
logging:
  appenders:
    arquivo:
      type: file
      fileName: /opt/elastic/kibana/logs/kibana.log
      layout:
        type: json
  root:
    appenders: [default, arquivo]
    level: info
```

O appender `default` mantém a saída no terminal, útil durante o enrollment. [Logging do Kibana](https://www.elastic.co/docs/reference/kibana/configuration-reference/logging-settings).

![image](https://github.com/user-attachments/assets/d138ad6b-19d9-4668-b178-bf9f99e469cc)

## **2.4.3 Gerando o token para configuração do Kibana**
Vamos gerar um novo token para que a kibana possa conectar no cluster. Para isso, vamos gerar o token na instância 1 conforme comandos abaixo, não esqueça o kibana é uma aplicação client por isso a necessidade da geração do token.

O token de Kibana permite obter a configuração de conexão e confiança com o Elasticsearch. Não aponta obrigatoriamente para o master eleito. Não configure o superusuário `elastic` como identidade de serviço no `kibana.yml`; o enrollment configura a identidade apropriada.

**Não confunda as credenciais:**

| Informação | Origem | Onde usar |
|---|---|---|
| Token `-s node` | Elasticsearch | Primeiro ingresso de um novo nó |
| Token `-s kibana` | Elasticsearch | Configuração inicial do Kibana |
| Código de verificação | Console do processo Kibana | Confirmação na interface, quando solicitada |
| Senha do usuário `elastic` | Primeiro início ou reset-password | Login humano e chamadas de API da aula |

O código curto de verificação do Kibana não é um segundo token de enrollment.

| Passo | Sintaxe do comando       | Resultado esperado |
|------ |--------------------------|--------------------|
| 01    |  su - elastic     | Acessando o usuário elastic |
| 02    |  cd /opt/elastic/elastic-instancia1  | Acessando o diretório da instância 1  |
| 03    |  ./bin/elasticsearch-create-enrollment-token -s kibana  | Gerando o token do kibana a partir da instância 1|

Passo:01 
```bash
su - elastic     

```
Passo:02
```bash
 cd /opt/elastic/elastic-instancia1
```

Passo:03
```
 ./bin/elasticsearch-create-enrollment-token -s kibana
```

Momento Linux !

![image](https://github.com/user-attachments/assets/e2744ef9-3a60-4d99-8917-f5c90604b5ed)

Você percebeu a única diferença na geração do token ? A diferença é que não estamos gerando o token para o << node >> mas sim para o kibana. 

Resultado esperado: 

| Token gerado pela Instância 1 para o kibana              |
|---------------------------------------------------------------------------------------|
| Token individual gerado pelo seu cluster. |

Nota: Este token tem validade de 30 minutos

```bash
su - elastic
```

```bash
cd /opt/elastic/elastic-instancia1
```

```bash
./bin/elasticsearch-create-enrollment-token -s kibana
```

Guarde o token gerado pois iremos utiliza-lo em breve! 

Agora você deve voltar para o diretório do kibana.

## **2.4.4 Iniciando o Kibana**

```bash
su - elastic
```

```bash
cd /opt/elastic/kibana
```

```bash
./bin/kibana
```

Se tudo der certo ! Uffa.. Tenho certeza que dará certo.  Seguiu todos os passos ... Então vai dar certo. O kibana vai emitir a seguinte mensagem: 

![image](https://github.com/user-attachments/assets/91afeaf3-10dd-4d66-87b0-d50d682a7b86)

Observação: No console o Kibana exibirá uma url. Abra seu navegador e acessa a url informada conforme exemplo abaixo: 
![](https://github.com/tornis/elastic-observability/blob/main/kibana_token.png)

## **2.4.5 Inserindo token no Kibana**

A seguinte tela é exibida. Informe o token fornecido pelo elasticsearch para o ingresso do kibana conforme exemplo e depois clique no botão "Configure Elastic". Se o Kibana solicitar um código de verificação, use o código exibido no terminal em que ele foi iniciado.

![](https://github.com/tornis/elastic-observability/blob/main/kibana_token2.png)

Observação: o código de verificação de seis dígitos é diferente do token de enrollment. Consulte o terminal do Kibana para obtê-lo, se solicitado.  

**Após o enrollment:** entre no Kibana com o usuário `elastic` e a senha definida na seção 2.2.19. Antes de iniciar em background, encerre a instância em primeiro plano com `Ctrl+C` e espere a saída; não execute dois Kibanas na mesma porta.

## **2.4.6 Iniciando o Kibana em background**

Inicializar o Kibana em background significa iniciar o processo do Kibana como um processo que continua a ser executado no sistema, mesmo que você saia do terminal ou do ambiente onde ele foi iniciado. Neste roteiro, `nohup` e o redirecionamento de saída permitem manter o Kibana após fechar a sessão. Isso não configura inicialização automática após reboot nem recuperação automática de falhas.

```bash
su - elastic
```

```bash
cd /opt/elastic/kibana
```

```bash
nohup ./bin/kibana > /opt/elastic/kibana/logs/console.log 2>&1 &
echo $! > /opt/elastic/kibana/kibana.pid
```

## **2.4.7 Parando o Kibana**

Se estiver em primeiro plano, use `Ctrl+C`. Se iniciou pelo procedimento anterior em background, confira o PID e envie SIGTERM ao processo correspondente:

```bash
cd /opt/elastic/kibana
KIBANA_PID=$(cat kibana.pid)
ps -p "$KIBANA_PID" -o pid,args
```

Confirme que é o Kibana deste laboratório, então execute:

```bash
kill -TERM "$KIBANA_PID"
```

Aguarde a saída e confirme que a porta 5601 foi liberada. Evite `kill -9` como procedimento normal. Os certificados HTTPS serão gerados na seção 2.4.13; não referencie arquivos que ainda não existem.

## **2.4.8 Reiniciar o Kibana**

Encerre o processo conforme a seção anterior, aguarde a saída e inicie novamente:

```bash
cd /opt/elastic/kibana
nohup ./bin/kibana > /opt/elastic/kibana/logs/console.log 2>&1 &
echo $! > /opt/elastic/kibana/kibana.pid
```

Este laboratório usa tar.gz e gerenciamento manual. Um serviço systemd somente poderá ser utilizado se uma unidade tiver sido criada separadamente.

## **2.4.9 Verificar a Configuração**

Antes de configurar os certificados das seções 2.4.11–2.4.13, acesse `http://IP_DA_VM:5601` somente pela rede controlada da turma ou pelo túnel SSH. Depois de gerar e configurar os certificados, reinicie e utilize HTTPS com um nome/IP incluído no certificado.

Para o certificado de laboratório ser confiável, instale apenas o certificado público da CA no armazenamento de confiança do cliente e confira o nome acessado. Não distribua a chave privada da CA nem simplesmente ignore avisos. TLS entre Kibana e Elasticsearch e TLS entre navegador e Kibana são conexões diferentes.

### **2.4.10 Ferramentas de Linha de Comando do Elasticsearch**

O Elasticsearch oferece várias ferramentas de linha de comando que auxiliam na gestão, manutenção e interação com o cluster. Aqui estão alguns dos principais scripts de linha de comando e suas respectivas funções:

_Observação: os utilitários disponíveis ficam em `$ES_HOME/bin`, onde `$ES_HOME` representa o diretório da instalação, por exemplo `/opt/elastic/elastic-instancia1`. Alguns utilitários são específicos de versões ou tipos de instalação. Confira os arquivos disponíveis no diretório `bin` e a documentação de cada ferramenta antes de utilizá-la._ 

### **2.4.11 Configurando Certificados no Kibana**

**Visão das conexões ao concluir o laboratório de HTTPS:**

```mermaid
flowchart TB
    B["Navegador"] -->|"HTTPS 5601"| K["Kibana"]
    K -->|"HTTPS 9200"| E["Elasticsearch<br/>node1"]
    E <-->|"Transport TLS<br/>9300 / 9301 / 9303"| N["Outros nós"]
    C1["CA do laboratório<br/>config/ca/ca.crt"] -.->|"Confiança no cliente web"| B
    C2["CA HTTP do Elasticsearch<br/>http_ca.crt"] -.->|"Confiança via enrollment"| K
```

Há certificados e relações de confiança diferentes em cada enlace. A CA criada para o navegador não substitui os certificados da camada de transporte entre nós.

Para configurar o Kibana com certificados autoassinados, você precisa gerar os certificados usando as ferramentas fornecidas pelo Elasticsearch e, em seguida, configurar o Kibana para usá-los. Abaixo está um guia passo a passo sobre como realizar esse processo.

**Pré-Requisitos**
Como administrador, instale o Unzip se ainda não tiver sido instalado na preparação:

```shell
   sudo -i 
```

```shell
   apt install unzip
```

### **2.4.12 Gerar Certificados Autoassinados**

O Elasticsearch fornece uma ferramenta chamada `elasticsearch-certutil` para gerar certificados. Você usará esta ferramenta para criar uma CA autoassinada e, em seguida, um certificado de servidor Kibana assinado por essa CA.

a. Abra o terminal no servidor onde o Elasticsearch está instalado.
b. Execute o seguinte comando para gerar uma chave de CA e seu certificado:

```shell
   su - elastic 
```
```shell
   bash
```
```shell
   cd /opt/elastic/elastic-instancia1
```
```shell
   ./bin/elasticsearch-certutil ca --days 365 --pem --out /opt/elastic/kibana/config/ca.zip
```
```shell
   cd /opt/elastic/kibana/config
```
```shell
   unzip ca.zip

```
   O arquivo `/opt/elastic/kibana/config/ca.zip` contém `ca/ca.crt` e `ca/ca.key`. A chave privada da CA deve ficar restrita ao instrutor; compartilhe apenas `ca.crt` quando necessário.

**Laboratório de CA:** a CA desta seção assina o certificado web do Kibana. Ela não substitui a CA HTTP já gerada pelo Elasticsearch nem deve sobrescrever a confiança configurada pelo enrollment.

### **2.4.13 Gerar certificado do Kibana**

```shell
   cd /opt/elastic/elastic-instancia1
```

**Nome do servidor:** o exemplo usa `localhost` e `127.0.0.1`, adequado ao acesso por túnel SSH. Para abrir por IP/DNS da VM, inclua os valores reais em `--ip` e `--dns` antes de emitir o certificado. Exemplo: `--dns localhost,kibana.exemplo --ip 127.0.0.1,192.0.2.10`, substituindo os valores ilustrativos.

```shell
   ./bin/elasticsearch-certutil cert --ca-key /opt/elastic/kibana/config/ca/ca.key --ca-cert /opt/elastic/kibana/config/ca/ca.crt --dns localhost --ip 127.0.0.1 --days 365 --pem --name kibana --out /opt/elastic/kibana/config/kibana.zip
```

```shell  
 cd /opt/elastic/kibana/config

```

```shell
   unzip kibana.zip
```
O ZIP é gravado em `/opt/elastic/kibana/config/kibana.zip`; a extração cria `kibana/kibana.crt` e `kibana/kibana.key` dentro de `config`.

Após gerar os certificados, você precisa configurar o Kibana para utilizá-los. Faça isso editando o arquivo de configuração `kibana.yml`.

Depois de extrair, restrinja os arquivos e adicione as configurações abaixo ao `kibana.yml`:

```bash
chmod 700 /opt/elastic/kibana/config/ca /opt/elastic/kibana/config/kibana
chmod 600 /opt/elastic/kibana/config/ca/ca.key /opt/elastic/kibana/config/kibana/kibana.key
chmod 600 /opt/elastic/kibana/config/ca.zip /opt/elastic/kibana/config/kibana.zip
```

```yaml
server.ssl.enabled: true
server.ssl.certificate: /opt/elastic/kibana/config/kibana/kibana.crt
server.ssl.key: /opt/elastic/kibana/config/kibana/kibana.key
```

Reinicie conforme 2.4.7–2.4.8. No servidor, valide com `curl --cacert /opt/elastic/kibana/config/ca/ca.crt -I https://localhost:5601`. A resposta HTTP pode redirecionar para login; não deve haver falha de validação TLS. [Configurar HTTPS](https://www.elastic.co/docs/deploy-manage/security/set-up-basic-security-plus-https).

#### a. `elasticsearch`

- **Descrição**: Este é o comando principal para iniciar uma instância do Elasticsearch. Quando executado sem parâmetros, ele inicia o servidor Elasticsearch com a configuração padrão.
- **Função**: Iniciar o servidor Elasticsearch.

#### b. `elasticsearch-keystore`

- **Descrição**: Ferramenta utilizada para gerenciar o keystore do Elasticsearch, um arquivo seguro onde são armazenadas configurações sensíveis, como senhas.
- **Função**: Adicionar, listar ou remover entradas no keystore.

#### c. `elasticsearch-node`

- **Descrição**: Utilitário para gerenciar aspectos específicos de nós do Elasticsearch. Possui operações específicas de recuperação e mudança de função de nós, normalmente com o nó parado; não substitui as APIs rotineiras de alocação.
- **Função**: Gerenciar operações em nível de nó no cluster Elasticsearch.

#### d. `elasticsearch-plugin`

- **Descrição**: Comando usado para gerenciar plugins do Elasticsearch. Permite instalar, remover e listar plugins.
- **Função**: Instalar, remover e listar plugins no Elasticsearch.

#### e. `elasticsearch-setup-passwords`

- **Descrição**: Ferramenta depreciada desde 8.0. Para esta aula, utilize `elasticsearch-reset-password`. Depreciação significa que seu uso é desencorajado em favor da alternativa indicada. [Referência oficial](https://www.elastic.co/docs/reference/elasticsearch/command-line-tools/setup-passwords).
- **Função**: Configurar senhas de usuários internos de forma interativa ou automática.

#### f. `elasticsearch-shard`

- **Descrição**: Ferramenta de linha de comando para ajudar na recuperação de shards. Remove dados corrompidos em cenários específicos de recuperação e pode causar perda de dados. Não é ferramenta de alocação rotineira e não será executada nesta aula.
- **Função**: Auxiliar na recuperação e reparo de shards.

#### g. `elasticsearch-sql-cli`

- **Descrição**: Interface de linha de comando que permite a execução de consultas SQL no Elasticsearch, facilitando a interação com os dados de forma mais familiar para quem está acostumado com SQL.
- **Função**: Executar consultas SQL no Elasticsearch.

#### h. `elasticsearch-certutil`

- **Descrição**: Ferramenta para facilitar a criação e gestão de certificados SSL/TLS para o Elasticsearch, ajudando na configuração de comunicação segura entre os nós do cluster.
- **Função**: Gerar e gerenciar certificados SSL/TLS para o cluster.

#### i. `elasticsearch-migrate`

- **Descrição**: Não utilize esse nome como ferramenta genérica de migração entre versões. Para atualizar o cluster, siga o [guia oficial de upgrade](https://www.elastic.co/docs/deploy-manage/upgrade); este comando não faz parte do laboratório.
- **Função**: Não usar como procedimento de atualização 8.x → 9.x; consultar o guia de upgrade.

#### 1. `elasticsearch-reset-password`

- **Descrição**: Uma ferramenta introduzida em versões mais recentes do Elasticsearch que permite redefinir as senhas de usuários internos do Elasticsearch. É particularmente útil em situações onde a senha de um usuário é perdida ou precisa ser alterada por razões de segurança.
- **Função**: Redefinir senhas de usuários internos de forma interativa ou automática, oferecendo um método direto para atualizar credenciais sem necessitar acessar o sistema de gerenciamento de usuários completo.

Essas ferramentas de linha de comando são essenciais para a administração e operação eficaz de clusters Elasticsearch, proporcionando uma variedade de funcionalidades para gerenciamento, segurança, manutenção e interação com os dados. 

### 2.6 - API _CAT - Visualizando o Monitoramento e Saúde do Cluster

**Onde executar:** as chamadas `GET` desta seção são para **Kibana → Dev Tools → Console**. Não cole essas linhas diretamente no Bash. As APIs CAT priorizam leitura humana; para automação, prefira as APIs estruturadas correspondentes. [APIs CAT](https://www.elastic.co/docs/api/doc/elasticsearch/group/endpoint-cat).

| Estado | Interpretação | Próximo passo |
|---|---|---|
| 🟢 `green` | Primários e réplicas alocados | Conferir também ingestão, busca e acesso ao Kibana |
| 🟡 `yellow` | Todos os primários alocados, mas falta alguma réplica | Investigar alocação; não equivale automaticamente a perda de dados |
| 🔴 `red` | Pelo menos um primário não alocado | Investigar indisponibilidade dos dados afetados |

A cor descreve alocação de shards, não a integridade de todas as funcionalidades do ambiente.

A API _CAT do Elasticsearch é uma API concisa voltada para a monitorização e obtenção de informações sobre o estado do cluster Elasticsearch de maneira legível para humanos. Ela fornece uma visão geral rápida do desempenho, saúde e estatísticas do cluster, facilitando a identificação de problemas e o monitoramento do estado geral do sistema.

Aqui estão as funções da API _CAT do Elasticsearch apresentadas em formato de tabela, incluindo uma breve descrição e o exemplo de chamada para cada função:

| Função                | Descrição                                                                                   | Exemplo de Chamada           |
|-----------------------|---------------------------------------------------------------------------------------------|------------------------------|
| `/_cat/health`        | Fornece uma visão instantânea da saúde do cluster.                                          | `GET /_cat/health?v`         |
| `/_cat/nodes`         | Exibe informações básicas sobre os nós do cluster.                                          | `GET /_cat/nodes?v`          |
| `/_cat/indices`       | Lista todos os índices no cluster e fornece informações detalhadas sobre cada um.           | `GET /_cat/indices?v`        |
| `/_cat/shards`        | Apresenta informações detalhadas sobre os shards de cada índice.                            | `GET /_cat/shards?v`         |
| `/_cat/master`        | Mostra informações sobre o nó mestre do cluster.                                            | `GET /_cat/master?v`         |
| `/_cat/allocation`    | Fornece informações sobre a alocação de disco de cada nó.                                   | `GET /_cat/allocation?v`     |
| `/_cat/count`         | Retorna uma contagem de documentos em um ou mais índices.                                   | `GET /_cat/count/index_name?v`|
| `/_cat/recovery`      | Exibe informações sobre o processo de recuperação de dados nos índices.                     | `GET /_cat/recovery?v`       |
| `/_cat/aliases`       | Lista todos os aliases de índice e para quais índices eles apontam.                         | `GET /_cat/aliases?v`        |
| `/_cat/thread_pool`   | Fornece detalhes sobre os thread pools em cada nó.                                          | `GET /_cat/thread_pool?v`    |

Cada uma dessas funções da API _CAT oferece uma maneira eficiente de monitorar e gerenciar o Elasticsearch, proporcionando insights rápidos sobre diversos aspectos do cluster.

**Teste funcional curto — indexar e recuperar um documento:**

Execute no Console. Use o nome abaixo somente se ele ainda não existir; se já existir, escolha outro nome e mantenha-o nas quatro chamadas. O exercício não apaga dados.

```http
PUT treinamento-aula02-validacao
{
  "settings": { "number_of_shards": 1, "number_of_replicas": 1 },
  "mappings": {
    "properties": {
      "mensagem": { "type": "text" },
      "curso": { "type": "keyword" }
    }
  }
}

PUT treinamento-aula02-validacao/_doc/1?refresh=wait_for
{
  "mensagem": "Primeiro documento da turma",
  "curso": "elastic-stack-total"
}

GET treinamento-aula02-validacao/_search
{
  "query": { "match": { "mensagem": "primeiro documento" } }
}

GET _cat/shards/treinamento-aula02-validacao?v
```

**Resultado esperado:** a pesquisa encontra `_id: 1`; a listagem mostra o primário e a réplica desse índice em nós distintos. `refresh=wait_for` aguarda a visibilidade na pesquisa. Esse teste complementa a saúde do cluster: verifica escrita e leitura. [Refresh](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search).

**Diagnóstico rápido:**

| Sintoma | Verificar primeiro |
|---|---|
| `Connection refused` | Processo ativo, endereço e porta |
| HTTP 401 | Credenciais do Elasticsearch, não a senha Linux |
| Erro de certificado | CA utilizada e nome/IP presente no certificado |
| Nó ausente | Logs da instância, nome do cluster e portas de transporte |
| Token rejeitado | Tipo do token, prazo e conectividade ao nó que o gerou |
| Kibana indisponível | `logs/console.log`, `logs/kibana.log` e conexão com Elasticsearch |
| Processo terminou inesperadamente | Memória disponível e logs do sistema/serviço |

Para investigar um shard não alocado, use `GET _cluster/allocation/explain`. Se não houver shards não alocados, a chamada sem corpo pode retornar erro por não ter uma alocação pendente a explicar.
