# 10 — Migração e atualização de versão do Elastic Stack

## 10.1 Introdução

Neste laboratório vamos atualizar o Elasticsearch e o Kibana de **9.5.3 para 9.5.4**, preservando os dados, certificados e configurações utilizados nas aulas. A 9.5.4 é a versão mais recente confirmada em **1º de outubro de 2026** no [anúncio oficial da Elastic](https://www.elastic.co/blog/elastic-stack-9-5-4-released).

Uma atualização envolve mais do que trocar arquivos: precisamos preparar a recuperação, manter o cluster disponível durante a troca dos nós e validar o funcionamento das aplicações ao final.

| Tipo de atualização | Exemplo | O que observar |
|---|---|---|
| Patch | 9.5.3 → 9.5.4 | Correções; consultar notas da versão e problemas conhecidos. É a prática desta aula. |
| Minor | 9.4 → 9.5 | Recursos e mudanças de comportamento; conferir compatibilidade e depreciações. |
| Major | 8 → 9 | Seguir o caminho de versões suportado, usar o Upgrade Assistant e tratar índices incompatíveis. Este roteiro não substitui essa preparação. |

Consulte as [notas do Elasticsearch](https://www.elastic.co/docs/release-notes/elasticsearch), as [notas do Kibana](https://www.elastic.co/docs/release-notes/kibana) e os problemas conhecidos antes da execução. Não substitua a versão deste roteiro por outra sem revisar a compatibilidade.

## 10.2 Planejando a atualização

A sequência será: **verificações → backup → Elasticsearch, um nó por vez → Kibana → validação**. Não reinstalaremos o ambiente do capítulo 2.

| Componente | Diretório atual | Porta HTTPS |
|---|---|---|
| node1 | `/opt/elastic/elastic-instancia1` | 9200 |
| node2 | `/opt/elastic/elastic-instancia2` | 9201 |
| node3 | `/opt/elastic/elastic-instancia3` | 9203 |
| Kibana | `/opt/elastic/kibana` | 5601 |

Em produção, a ordem dos nós depende das funções: primeiro os nós de dados, respeitando as camadas frozen, cold, warm, hot e content; depois os demais nós sem função de master; por último os nós dedicados a master. Neste laboratório os três nós mantêm as funções padrão. Atualizaremos os dois que não são o master eleito e deixaremos o master eleito por último. Se a eleição mudar, confira novamente a ordem antes de parar o próximo nó.

> Versões diferentes podem coexistir durante uma atualização suportada. Esse estado deve ser temporário: conclua a atualização dos três nós.

### 10.2.1 Conferindo o ambiente

No **Dev Tools → Console**, execute:

```http
GET /_cat/nodes?v&h=name,ip,http_address,version,node.role,master
GET /_cluster/health
GET /_cat/indices?v&h=health,index,docs.count,store.size&s=index
GET /_nodes/settings?flat_settings=true&filter_path=nodes.*.name,nodes.*.settings.path.*,nodes.*.settings.node.roles
GET /_cluster/settings?include_defaults=false&flat_settings=true
```

Registre o nó marcado com `*` na coluna `master`, as contagens dos índices usados nas aulas e qualquer configuração de alocação já existente. O cluster deve ter **três nós, estado green e nenhum shard em recuperação** antes da prática. Se estiver yellow ou red, resolva a causa antes de atualizar.

Confirme os caminhos de dados e logs. Os comandos a seguir pressupõem os caminhos padrão de cada instalação: `elastic-instanciaN/data` e `elastic-instanciaN/logs`. Se você definiu caminhos externos, mantenha esses mesmos caminhos na configuração nova. Não deixe a nova versão iniciar com uma pasta de dados vazia.

<details>
<summary>Referência visual: consulta dos nós do cluster</summary>

![Consulta dos nós no laboratório original](https://github.com/user-attachments/assets/488f21f3-5184-4c53-b622-609a596b5527)

A imagem ilustra a consulta; os nomes e versões a validar são os apresentados nos comandos desta aula.

</details>

### 10.2.2 Preparando o terminal

Execute os comandos Linux como o usuário **elastic**. Se estiver como root, entre na conta com:

```bash
su - elastic
```

Mantenha a mesma sessão de terminal durante o laboratório:

```bash
export VERSAO_ORIGEM=9.5.3
export VERSAO_DESTINO=9.5.4
export ES_URL=https://localhost:9200
export ES_CA=/opt/elastic/elastic-instancia1/config/certs/http_ca.crt

es() {
  curl --fail-with-body --silent --show-error \
    --cacert "$ES_CA" -u elastic \
    -H 'Content-Type: application/json' "$@"
}

es "$ES_URL/"
df -h /opt/elastic
```

A função `es` solicita a senha do usuário `elastic` a cada chamada. Ela permite continuar usando a API enquanto o Kibana estiver parado. Não use `-k` para ignorar a validação dos certificados.

Reserve espaço para os novos binários e para o snapshot. Pause os produtores de dados que estiverem ativos, como pipelines da aula 6, para facilitar a comparação das contagens antes e depois. Não interrompa processos indiscriminadamente.

## 10.3 Backup e recuperação

O **snapshot é o backup suportado dos dados do Elasticsearch**. Copiar a pasta `data` não produz um backup consistente do cluster. O snapshot também não inclui os arquivos locais de configuração: precisamos guardar ambos.

### 10.3.1 Salvando as configurações

```bash
umask 077
export BACKUP=/opt/elastic/backups/aula10-$(date +%Y%m%d-%H%M%S)
mkdir -p "$BACKUP"

tar -czf "$BACKUP/configuracoes.tgz" -C /opt/elastic \
  elastic-instancia1/config elastic-instancia2/config \
  elastic-instancia3/config kibana/config

es "$ES_URL/_cat/nodes?v&h=name,version,master" > "$BACKUP/nodes-antes.txt"
es "$ES_URL/_cat/indices?v&h=index,docs.count&s=index" > "$BACKUP/indices-antes.txt"
es "$ES_URL/_cluster/settings?flat_settings=true" > "$BACKUP/cluster-settings-antes.json"
```

O arquivo contém configurações, certificados e keystores; mantenha acesso restrito. Preserve também scripts e configurações externas que você tenha criado. O backup deve ser copiado para armazenamento fora da VM para proteger contra perda da máquina.

### 10.3.2 Preparando o repositório de snapshots

Se já houver um repositório válido, use-o e vá para a criação do snapshot. Confira:

```bash
es "$ES_URL/_snapshot"
```

Para o laboratório em uma única VM, criaremos um repositório compartilhado pelos três processos:

```bash
mkdir -p /opt/elastic/snapshots/aula10
```

Edite o `config/elasticsearch.yml` de **cada uma das três instâncias atuais** e acrescente, sem duplicar uma definição existente:

```yaml
path.repo: ["/opt/elastic/snapshots"]
```

Essa configuração exige reinício. Reinicie **um nó por vez, ainda na 9.5.3**, conferindo que ele retornou e que o cluster ficou green antes de reiniciar outro. Use o PID da respectiva instância e confira sua identidade antes de enviar o sinal:

```bash
cd /opt/elastic/elastic-instancia1
PID=$(cat pid)
ps -p "$PID" -o pid,user,args
```

Confirmado que o processo pertence à instância correta:

```bash
kill -TERM "$PID"
while kill -0 "$PID" 2>/dev/null; do sleep 1; done
./bin/elasticsearch -p pid -d
```

Para os nós 2 e 3, altere o diretório para `elastic-instancia2` e `elastic-instancia3`. Enquanto o node1 estiver parado, use `ES_URL=https://localhost:9201`; depois de seu retorno, volte para `ES_URL=https://localhost:9200`.

```bash
es "$ES_URL/_cluster/health?wait_for_status=green&wait_for_nodes=3&wait_for_no_relocating_shards=true&wait_for_no_initializing_shards=true&timeout=120s"
es "$ES_URL/_cat/nodes?v&h=name,version,master"
```

Só prossiga quando `timed_out` for `false`, houver três nós e o estado for green. Se a parada demorar, investigue os logs; não force com `kill -9`.

> Em máquinas separadas, esse repositório exige um sistema de arquivos realmente compartilhado e montado no mesmo caminho em todos os nós de dados e master. Três pastas locais com o mesmo nome não atendem a esse requisito.

Registre e verifique o repositório:

```bash
es -X PUT "$ES_URL/_snapshot/aula10-repo" --data-binary @- <<'JSON'
{
  "type": "fs",
  "settings": {
    "location": "/opt/elastic/snapshots/aula10",
    "compress": true
  }
}
JSON

es -X POST "$ES_URL/_snapshot/aula10-repo/_verify"
```

A verificação deve retornar os três nós. Não prossiga se houver erro de acesso ou de configuração do repositório.

### 10.3.3 Criando o snapshot anterior à atualização

Finalize as alterações em dashboards e pare o Kibana para evitar novas gravações durante a preparação:

```bash
KIBANA_PID=$(cat /opt/elastic/kibana/kibana.pid)
ps -p "$KIBANA_PID" -o pid,user,args
```

Depois de confirmar que é o processo do Kibana:

```bash
kill -TERM "$KIBANA_PID"
while kill -0 "$KIBANA_PID" 2>/dev/null; do sleep 1; done
```

Se o arquivo PID não existir, identifique o processo pelo caminho da instalação antes de pará-lo. Não use um `pkill node` genérico.

```bash
export SNAPSHOT=pre-upgrade-9-5-3-$(date +%Y%m%d-%H%M%S)
es -X PUT "$ES_URL/_snapshot/aula10-repo/$SNAPSHOT?wait_for_completion=true" --data-binary @- <<'JSON'
{
  "include_global_state": true
}
JSON

es "$ES_URL/_snapshot/aula10-repo/$SNAPSHOT"
```

Sem restringir índices ou feature states, esse snapshot inclui os índices disponíveis e os estados de funcionalidades, como segurança e Kibana. Confira **`state: SUCCESS`**, nenhum shard com falha e os feature states retornados. Não use um snapshot parcial como ponto de recuperação desta prática.

Guarde o nome do snapshot junto do backup. A opção `include_global_state` inclui estado persistente do cluster; não inclui os arquivos YAML nem substitui o backup de configuração.

## 10.4 Baixando e preparando os binários

Baixe Elasticsearch e Kibana na **mesma versão** e confira os checksums antes de extrair:

```bash
mkdir -p /opt/elastic/downloads
cd /opt/elastic/downloads

for PRODUTO in elasticsearch kibana; do
  ARQUIVO="$PRODUTO-$VERSAO_DESTINO-linux-x86_64.tar.gz"
  BASE="https://artifacts.elastic.co/downloads/$PRODUTO"
  curl -fSLO "$BASE/$ARQUIVO"
  curl -fSLO "$BASE/$ARQUIVO.sha512"
  sha512sum -c "$ARQUIVO.sha512" || break
done
```

Os dois arquivos devem retornar **OK**. Se o download ou a verificação falhar, pare e corrija antes de continuar.

Extraia uma instalação nova para cada nó, sem sobrescrever os diretórios atuais:

```bash
for N in 1 2 3; do
  NOVO="/opt/elastic/elastic-instancia$N-$VERSAO_DESTINO"
  if [ -e "$NOVO" ]; then
    printf 'Diretório já existe: %s\n' "$NOVO"
    break
  fi
  mkdir -p "$NOVO"
  tar -xzf "/opt/elastic/downloads/elasticsearch-$VERSAO_DESTINO-linux-x86_64.tar.gz" \
    --strip-components=1 -C "$NOVO"
done

cd /opt/elastic
if [ ! -e "kibana-$VERSAO_DESTINO" ]; then
  tar -xzf "downloads/kibana-$VERSAO_DESTINO-linux-x86_64.tar.gz"
else
  printf 'O diretório do Kibana de destino já existe; confira antes de continuar.\n'
fi
```

Se os diretórios de destino já existirem, não extraia sobre eles: confira o trabalho já realizado. O Kibana será extraído como `/opt/elastic/kibana-9.5.4`.

<details>
<summary>Referência visual: organização dos arquivos no terminal</summary>

![Arquivos de instalação no laboratório original](https://github.com/user-attachments/assets/8a163dab-b7d3-4432-b917-8a6077a1afae)

Use os arquivos 9.5.4 e os caminhos definidos acima; a imagem original exemplifica a organização dos binários.

</details>

### 10.4.1 Preservando a configuração de cada nó

Para cada instância, mantenha sua própria configuração. Não copie a configuração do node1 sobre os outros nós:

```bash
for N in 1 2 3; do
  ANTIGO="/opt/elastic/elastic-instancia$N"
  NOVO="$ANTIGO-$VERSAO_DESTINO"
  cp -a "$ANTIGO/config/elasticsearch.yml" "$NOVO/config/"
  cp -a "$ANTIGO/config/elasticsearch.keystore" "$NOVO/config/"
  cp -a "$ANTIGO/config/certs" "$NOVO/config/"
  cp -a "$ANTIGO/config/jvm.options.d/." "$NOVO/config/jvm.options.d/"
done
```

Os certificados e keystores preservam a configuração TLS. Mantenha os arquivos padrão `jvm.options` e `log4j2.properties` fornecidos pela versão nova; incorpore separadamente eventuais personalizações de logging. Se você criou outros arquivos referenciados pela configuração, preserve-os também.

Edite o `elasticsearch.yml` de **cada instalação nova**, ajustando `N` à instância:

```yaml
path.data: /opt/elastic/elastic-instancia1/data
path.logs: /opt/elastic/elastic-instancia1/logs
```

Nos nós 2 e 3, use respectivamente `elastic-instancia2` e `elastic-instancia3`. Modifique definições existentes em vez de duplicá-las. Esses caminhos reutilizam os dados no local original; **não copie nem mova a pasta `data`**. Se o ambiente usar caminhos externos, preserve-os.

Mantenha `cluster.name`, `node.name`, portas, discovery e segurança. A configuração **`cluster.initial_master_nodes` não deve ser reintroduzida**: o cluster já foi formado.

Confira plugins adicionais na instalação antiga:

```bash
/opt/elastic/elastic-instancia1/bin/elasticsearch-plugin list
/opt/elastic/elastic-instancia2/bin/elasticsearch-plugin list
/opt/elastic/elastic-instancia3/bin/elasticsearch-plugin list
```

Se houver plugins, instale as versões compatíveis com 9.5.4 nas respectivas instalações novas antes de iniciar. Não copie `plugins`, `modules` ou `bin` da instalação anterior. Os recursos nativos utilizados nas aulas não exigem esse tipo de cópia.

## 10.5 Atualizando o Elasticsearch

### 10.5.1 Preparação do cluster

Ative o modo de atualização de Machine Learning, utilizado no capítulo 9:

```bash
es -X POST "$ES_URL/_ml/set_upgrade_mode?enabled=true"
```

Antes de parar **cada nó**, limite temporariamente a alocação a primários e faça flush:

```bash
es -X PUT "$ES_URL/_cluster/settings" --data-binary @- <<'JSON'
{
  "persistent": {
    "cluster.routing.allocation.enable": "primaries"
  }
}
JSON

es -X POST "$ES_URL/_flush"
es "$ES_URL/_cat/nodes?v&h=name,version,master"
```

Este procedimento pressupõe que não existia uma restrição de alocação anterior, inclusive no nível `transient`. Se você registrou alguma em 10.2.1, avalie e preserve o valor original; uma configuração transient pode prevalecer sobre a persistent.

### 10.5.2 Parando e substituindo um nó

Escolha um nó que não seja o master eleito. O exemplo usa a **instância 2**; substitua `N` conforme a ordem identificada:

```bash
export N=2
export ANTIGO="/opt/elastic/elastic-instancia$N"
export NOVO="$ANTIGO-$VERSAO_DESTINO"
PID=$(cat "$ANTIGO/pid")
ps -p "$PID" -o pid,user,args
```

Confirme a instância antes de continuar:

```bash
kill -TERM "$PID"
while kill -0 "$PID" 2>/dev/null; do sleep 1; done

cd "$NOVO"
./bin/elasticsearch -p pid -d
```

Não execute o binário antigo e o novo simultaneamente usando os mesmos dados. O novo PID ficará em `$NOVO/pid`. Confira o retorno do nó pela API e acompanhe os logs no caminho definido em `path.logs`:

```bash
es "$ES_URL/_cat/nodes?v&h=name,version,master"
es "$ES_URL/_cat/recovery?v&active_only=true"
```

Ao atualizar o node1, use `ES_URL=https://localhost:9201` enquanto ele estiver indisponível. Volte à porta 9200 depois que ele retornar.

### 10.5.3 Restaurando a alocação e aguardando a recuperação

Se não existia valor personalizado antes do laboratório, remova a restrição:

```bash
es -X PUT "$ES_URL/_cluster/settings" --data-binary @- <<'JSON'
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
JSON

es "$ES_URL/_cluster/health?wait_for_status=green&wait_for_nodes=3&wait_for_no_relocating_shards=true&wait_for_no_initializing_shards=true&timeout=120s"
es "$ES_URL/_cat/nodes?v&h=name,version,master"
```

Se havia um valor personalizado, restaure esse valor. Aguarde três nós, `timed_out: false` e conclusão da recuperação antes de repetir **10.5.1 a 10.5.3** no próximo nó. Mantenha o modo de atualização de ML habilitado até concluir os três.

Durante versões mistas, algumas réplicas podem permanecer sem alocação por incompatibilidade entre o primário novo e um nó antigo. Nesse caso, confira a explicação antes de decidir prosseguir com os nós restantes; não reduza réplicas nem apague índices para obter green:

```bash
es -X POST "$ES_URL/_cluster/allocation/explain" --data-binary '{}'
```

Um erro de inicialização, nó ausente ou primário não alocado exige investigação antes da próxima parada. Não deixe dois nós indisponíveis simultaneamente.

Ao final, os três nós devem estar em **9.5.4** e o cluster green:

```bash
es "$ES_URL/_cat/nodes?v&h=name,version,master"
es "$ES_URL/_cluster/health"
es -X POST "$ES_URL/_ml/set_upgrade_mode?enabled=false"
```

## 10.6 Atualizando o Kibana

Atualize o Kibana somente depois de concluir o Elasticsearch. O processo antigo deve continuar parado. Não execute instâncias de versões diferentes de Kibana simultaneamente durante a migração.

### 10.6.1 Preservando configurações e dados locais

```bash
export KIBANA_NOVO="/opt/elastic/kibana-$VERSAO_DESTINO"
cp -a /opt/elastic/kibana/config/kibana.yml "$KIBANA_NOVO/config/"

if [ -f /opt/elastic/kibana/config/kibana.keystore ]; then
  cp -a /opt/elastic/kibana/config/kibana.keystore "$KIBANA_NOVO/config/"
fi

for PASTA in ca certs; do
  if [ -d "/opt/elastic/kibana/config/$PASTA" ]; then
    cp -a "/opt/elastic/kibana/config/$PASTA" "$KIBANA_NOVO/config/"
  fi
done

mkdir -p "$KIBANA_NOVO/logs"
```

Preserve também qualquer certificado armazenado em outro caminho. No **novo** `config/kibana.yml`, mantenha a conexão com Elasticsearch, credenciais de serviço, TLS e chaves de criptografia. Acrescente ou ajuste:

```yaml
path.data: /opt/elastic/kibana/data
server.payloadTimeout: 300000
elasticsearch.requestTimeout: 300000
```

Se `path.data` já apontava para outro diretório, preserve o caminho real. A reutilização do diretório mantém os dados locais e a identidade da instância. Os dashboards, data views e demais objetos salvos ficam no Elasticsearch e serão migrados pelo Kibana; não estão guardados apenas nessa pasta.

Mantenha as chaves `xpack.security.encryptionKey`, `xpack.encryptedSavedObjects.encryptionKey` e `xpack.reporting.encryptionKey` caso tenham sido configuradas. Não gere chaves novas durante a atualização. Confira plugins adicionais com `bin/kibana-plugin list` na instalação antiga e reinstale versões compatíveis na nova.

### 10.6.2 Iniciando a nova versão

```bash
cd "$KIBANA_NOVO"
nohup ./bin/kibana > "$KIBANA_NOVO/logs/console.log" 2>&1 &
echo $! > "$KIBANA_NOVO/kibana.pid"
tail -f "$KIBANA_NOVO/logs/console.log"
```

Use `Ctrl+C` para sair do acompanhamento; isso não para o Kibana iniciado por `nohup`. Aguarde a conclusão das migrações e a mensagem de disponibilidade.

```bash
curl --cacert /opt/elastic/kibana/config/ca/ca.crt -I https://localhost:5601
```

O **HTTP 302 para `/login` é esperado** quando não há sessão autenticada. Abra `https://IP_DA_VM:5601`, entre com seu usuário e confira a versão. Não use HTTP nessa porta configurada com TLS.

Se houver erro de migração, confira os logs e a saúde do cluster. Não apague índices `.kibana*` ou `.security*` como tentativa de correção.

### 10.6.3 Diretórios utilizados após a atualização

| Instância | Binários e configuração ativos | Dados preservados |
|---|---|---|
| node1 | `/opt/elastic/elastic-instancia1-9.5.4` | `/opt/elastic/elastic-instancia1/data` |
| node2 | `/opt/elastic/elastic-instancia2-9.5.4` | `/opt/elastic/elastic-instancia2/data` |
| node3 | `/opt/elastic/elastic-instancia3-9.5.4` | `/opt/elastic/elastic-instancia3/data` |
| Kibana | `/opt/elastic/kibana-9.5.4` | `/opt/elastic/kibana/data` |

Nas próximas inicializações, use os **novos diretórios e seus arquivos PID**. Não inicie novamente os binários 9.5.3 sobre esses dados. Os diretórios anteriores continuam necessários porque contêm os dados e caminhos de certificados reutilizados; não os exclua.

Um link simbólico pode simplificar caminhos operacionais, mas não reverte migrações de dados. Neste laboratório, os caminhos explícitos da tabela tornam visível qual versão está em execução.

## 10.7 Validando o resultado

No Dev Tools do Kibana atualizado:

```http
GET /
GET /_cat/nodes?v&h=name,version,master
GET /_cluster/health
GET /_cat/indices?v&h=health,index,docs.count&s=index
GET /_cluster/settings?include_defaults=false&flat_settings=true
GET /_ml/info
```

| Verificação | Resultado esperado |
|---|---|
| Versões | Três nós Elasticsearch e Kibana em 9.5.4. |
| Saúde | Green, três nós e nenhum primário não alocado. |
| Dados | Índices e contagens coerentes com o registro inicial; considerar ingestão e exclusões por ILM. |
| Kibana | Login, Discover, data views, visualizações e dashboards das aulas funcionando. |
| Machine Learning | Modo de atualização desabilitado; conferir e retomar somente os jobs e datafeeds que precisam continuar ativos. |
| Ingestão | Retomar produtores pausados e confirmar novos eventos sem erros TLS ou de autenticação. |

Abra um dashboard criado no capítulo 7, confira a pesquisa no Discover e valide os exercícios de ILM e ML. Se usar Stack Monitoring, confira também a coleta de métricas e a versão exibida: dados antigos no Monitoring podem indicar atraso ou falha na coleta, e não falha na atualização.

<details>
<summary>Referência visual: Stack Monitoring</summary>

![Exemplo de acompanhamento do ambiente no Stack Monitoring](https://github.com/user-attachments/assets/8af5458f-a073-4a3e-823c-b9e0f5d64c95)

A aparência pode variar na versão atual. Confira os dados da sua instância e o horário da última coleta.

</details>

Logstash, Beats e Elastic Agent não são atualizados automaticamente pela troca dos binários de Elasticsearch e Kibana. Planeje suas atualizações e verifique a [compatibilidade dos produtos](https://www.elastic.co/support/matrix); no Fleet, a atualização dos agentes segue seu próprio procedimento. Não reutilize este roteiro de nós Elasticsearch para esses componentes.

## 10.8 Se for necessário recuperar o ambiente

**Downgrade do Elasticsearch não é suportado.** Trocar o binário ou o link simbólico de volta para 9.5.3 não constitui rollback seguro depois que a nova versão utilizou os dados.

A recuperação exige um ambiente separado, na versão compatível com o snapshot anterior, restauração do snapshot e das configurações locais, seguindo a documentação. Para retornar ao cenário anterior desta prática, prepare um cluster 9.5.3 com armazenamento vazio e restaure o snapshot criado na 9.5.3, incluindo os feature states necessários. A restauração do estado de segurança exige atenção às credenciais de acesso, e a do Kibana aos seus objetos e chaves de criptografia.

Não restaure sobre o laboratório ativo sem um plano de recuperação. Um snapshot criado em uma versão nova não pode ser restaurado em uma versão anterior, e a compatibilidade da versão de criação dos índices também precisa ser verificada.

### Referências

- [Atualização do Elasticsearch](https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster/elasticsearch)
- [Atualização do Kibana](https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster/kibana)
- [Repositório em sistema de arquivos compartilhado](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/shared-file-system-repository)
- [Snapshot e restauração](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore)
