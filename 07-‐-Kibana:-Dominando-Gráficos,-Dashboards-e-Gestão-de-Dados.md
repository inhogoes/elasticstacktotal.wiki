## 7.1 - Introdução

Vamos transformar dados em visualizações e organizar o acesso a essas análises. Elasticsearch e Kibana já devem estar funcionando conforme os capítulos anteriores; neste capítulo, trabalharemos principalmente no navegador.

| Etapa | O que vamos fazer | Resultado |
|---|---|---|
| Preparação | Conferir o ambiente e os arquivos | Dados e recursos identificados |
| Importação | Definir mapping e processamento dos CSVs | Dois índices preparados para análise |
| Discover | Explorar documentos e configurar data views | Campos, filtros e formatos compreendidos |
| Lens, Maps e Dashboard | Construir e combinar visualizações | Painel de eventos no Brasil |
| Canvas | Conhecer workpads e sua disponibilidade | Comparação com a apresentação em Dashboard |
| Graph | Explorar coocorrências | Relações entre categorias e localidades |
| Segurança | Configurar Space, role e usuário | Acesso de leitura com escopo definido |

Use a conta administradora do laboratório durante a preparação. Na seção de segurança, criaremos uma conta com permissões restritas para testar o resultado.

Os blocos `http` são executados em **Dev Tools → Console**. Os blocos JSON dos editores de upload são colados nos campos indicados da interface, sem uma linha de requisição HTTP. As buscas KQL são digitadas na barra de pesquisa do Discover ou do Dashboard.

### 7.1.1 Conferindo versão e disponibilidade

No Console:

```http
GET /

GET /_cluster/health

GET /_license
```

Confira a versão `9.5.3`, a disponibilidade das primárias e o tipo/status da licença. No menu de ajuda do Kibana, abra **About Kibana** para conferir também a versão da interface.

| Recurso | Condição para a prática |
|---|---|
| Upload de CSV, Discover, Lens, Maps e Dashboards | Permissões de criação e acesso aos dados |
| Spaces, usuários e roles | Recursos de segurança disponíveis na licença Basic |
| Graph e restrições por documento/campo | Licença que inclua esses recursos ou trial ativo |
| Canvas | Aplicação disponível em ambientes atualizados que já possuam workpads; não é uma etapa obrigatória da instalação nova |

As capturas ilustram as ferramentas e preservam exemplos do treinamento. Algumas são de interfaces anteriores: os nomes de índices, campos e opções a executar são os descritos neste roteiro. A posição dos menus também depende da solução e do Space selecionados. Use a **busca global do Kibana** para localizar os aplicativos.

## 7.2 - Boas-vindas ao Kibana

![Tela do Kibana — exemplo visual 1](https://github.com/user-attachments/assets/432396d7-36ae-494b-9060-e64aaace41ba)

O Kibana permite consultar os dados do Elasticsearch, criar análises e administrar recursos da Stack. Antes de começar, diferencie os objetos que utilizaremos:

| Objeto | O que representa |
|---|---|
| Índice | Armazena os documentos no Elasticsearch |
| Mapping | Define como os campos são tratados e indexados |
| Data view | Referência do Kibana a um ou mais índices, com campo de tempo e configurações de apresentação |
| Visualização | Representação dos dados, como uma métrica, barras ou mapa |
| Dashboard | Conjunto de painéis, filtros e controles |
| Space | Organização de objetos e funcionalidades do Kibana, com acesso definido pelas roles |

Excluir um data view não exclui o índice, mas pode quebrar visualizações que o referenciam. Da mesma forma, criar um data view não cria nem carrega documentos.

## 7.3 - Lens

Lens é o editor visual que usaremos para criar métricas e gráficos. Podemos arrastar campos, escolher uma função de agregação e ajustar a apresentação.

| Escolha | Pergunta respondida |
|---|---|
| Count of records | Quantos documentos correspondem aos filtros? |
| Sum | Qual é o total dos valores de um campo? |
| Average | Qual é a média dos valores presentes? |
| Unique count | Quantos valores distintos existem? A contagem pode ser aproximada |
| Top values | Quais categorias aparecem no ranking? |
| Date histogram | Como os registros se distribuem ao longo do tempo? |

A sugestão automática é um ponto de partida. Confira sempre o campo, a agregação, os filtros e o intervalo de datas. Um gráfico temporal descreve os registros disponíveis; ele não realiza previsão automaticamente.

## 7.4 - Maps

Maps apresenta camadas geográficas e permite relacionar localização, volume e outras métricas. Para representar coordenadas do Elasticsearch, utilizaremos um campo `geo_point`.

Duas colunas numéricas chamadas `LATITUDE` e `LONGITUDE` não se tornam automaticamente um ponto geográfico. Na importação, criaremos `geo_location` e manteremos `LOCATION` como o nome textual da localidade.

O mapa-base padrão utiliza o Elastic Maps Service. Se o fundo do mapa não carregar, confira o acesso da rede a esse serviço antes de concluir que os documentos estão incorretos.

## 7.5 - Canvas

Canvas trabalha com **workpads**, compostos por páginas, textos, imagens e elementos ligados aos dados. Ele possui linguagem de expressões e fontes como Elasticsearch SQL.

**Na instalação nova deste treinamento, o Canvas pode não aparecer.** A documentação atual limita sua disponibilidade a instalações atualizadas com workpads existentes. Na seção 7.11, a turma fará a composição visual em Dashboard; o roteiro de Canvas fica disponível para quem já possui esse recurso. Ativar o trial não resolve essa condição. [Disponibilidade do Canvas](https://www.elastic.co/docs/explore-analyze/visualize/canvas).

## 7.6 - Dashboards e preparação dos dados

Um Dashboard reúne visualizações, texto, mapas e controles. Os filtros permitem analisar um subconjunto dos documentos, e os painéis podem compartilhar o mesmo intervalo de tempo.

### 7.6.1 Baixando o dataset de veículos

Baixe o [arquivo brazil_car_price.zip](https://github.com/tornis/elastic-machine-learning/blob/main/brazil_car_price.zip) e extraia-o **no computador em que está aberto o navegador**. No GitHub, utilize a opção de download do arquivo.

![Tela do Kibana — exemplo visual 2](https://github.com/user-attachments/assets/686aa81a-1ce9-4033-9e17-476e8b236a5e)

O ZIP contém dois CSVs. Para o roteiro principal, selecione apenas `fipe_2022.csv`:

| Arquivo | Registros | Período de referência |
|---|---:|---|
| `fipe_2022.csv` | 290.275 | Meses de 2022 |
| `fipe_cars.csv` | 599.007 | 2021, 2022 e janeiro de 2023 |

Não importe os dois no mesmo índice: o arquivo maior já inclui os registros de 2022. O upload recebe o **CSV extraído**, não o ZIP.

A [página do dataset no Kaggle](https://www.kaggle.com/datasets/vagnerbessa/average-car-prices-bazil) fornece o contexto da fonte.

![Tela do Kibana — exemplo visual 3](https://github.com/user-attachments/assets/6dba789f-ba9a-488c-b8db-c9c4972c5f6e)

### 7.6.2 Layout do arquivo

| Campo do CSV | Significado | Tipo usado no laboratório |
|---|---|---|
| `year_of_reference` | Ano da referência do preço | `integer` |
| `month_of_reference` | Mês por extenso, em inglês | `keyword` |
| `fipe_code` | Código FIPE | `keyword` |
| `authentication` | Código de autenticação presente na fonte | `keyword` |
| `brand` | Marca | `keyword` |
| `model` | Descrição do modelo | `text` e subcampo `keyword` |
| `fuel` | Combustível | `keyword` |
| `gear` | Transmissão | `keyword` |
| `engine_size` | Cilindrada indicada na fonte | `float` |
| `year_model` | Ano do modelo | `integer` |
| `avg_price_brl` | Preço de referência em reais | `scaled_float` |
| `age_years` | Idade calculada pela fonte com base em 2023 | `integer` |

Criaremos ainda `data_referencia`, usando o primeiro dia do mês de referência, para permitir filtros temporais.

### 7.6.3 Como interpretar o dataset

Cada linha é uma observação de preço de referência de um veículo/modelo em determinado mês. **Não representa uma venda**, uma pessoa ou um veículo físico identificado. Contar linhas por marca não mede participação de mercado.

O código FIPE isolado também não identifica uma observação mensal: ele pode reaparecer em outros anos de modelo e períodos de referência.

| Verificação sobre o CSV completo de 2022 | Valor |
|---|---:|
| Observações | 290.275 |
| Menor preço | R$ 1.831,00 |
| Maior preço | R$ 8.600.000,00 |
| Média de `avg_price_brl` | R$ 122.087,21 |
| Mediana de `avg_price_brl` | R$ 46.836,00 |

Esses resultados se referem ao arquivo indicado, sem filtros. O preview do upload pode analisar apenas uma amostra, portanto suas estatísticas não precisam coincidir com as do arquivo inteiro. A média das observações também não é ponderada por vendas.

Podemos comparar preços por marca, combustível, câmbio e ano do modelo. Para estudar evolução mensal, compare o mesmo conjunto de modelos ao longo do tempo; mudanças na composição dos registros podem alterar a média. A base não possui coordenadas nem uma coluna de região para uma análise geográfica de preços.

## 7.7 - Importação, data views e Discover

### 7.7.1 Abrindo o upload de arquivos

Na busca global, abra **Integrations**, procure **Upload a file** e abra a ferramenta. Esse é o caminho utilizado para a importação; não é necessário criar um job de Machine Learning.

![Tela do Kibana — exemplo visual 4](https://github.com/user-attachments/assets/ad832ebe-6153-49e2-a543-210516bd3ca0)

As capturas mostram também o acesso pelo Data Visualizer, presente em versões e navegações anteriores:

![Tela do Kibana — exemplo visual 5](https://github.com/user-attachments/assets/f949f3ba-f363-4760-afb1-5e51ec1a3df9)

![Tela do Kibana — exemplo visual 6](https://github.com/user-attachments/assets/95b388f5-efdf-4d8a-87e4-79d71a1aa316)

Na tela de upload da 9.5.3:

1. Selecione **New index** e informe `fipe-2022`.
2. Escolha somente `fipe_2022.csv`.
3. Aguarde a análise. Confira separador vírgula, cabeçalho e os 12 nomes de campos da tabela anterior.
4. Use **Preview**, **File contents** e **Field statistics** para examinar a amostra.

![Tela do Kibana — exemplo visual 7](https://github.com/user-attachments/assets/e95ae893-ed24-47f3-a6dd-25b86fa63e7d)

![Tela do Kibana — exemplo visual 8](https://github.com/user-attachments/assets/267d26d3-74a0-4b40-a05f-4edb5623cced)

![Tela do Kibana — exemplo visual 9](https://github.com/user-attachments/assets/924b7731-06f1-4bd1-b457-f7bd257d2db1)

![Tela do Kibana — exemplo visual 10](https://github.com/user-attachments/assets/63cb5b79-7377-4802-a6a6-f4ba9188f14a)

Se os campos aparecerem em uma única coluna ou com nomes incorretos, ajuste as opções de análise antes de importar. Não avance com separador ou cabeçalho mal identificados.

O upload é adequado à exploração inicial. Para cargas recorrentes, utilize um fluxo de ingestão como os estudados no capítulo 6. [Upload de arquivos](https://www.elastic.co/docs/manage-data/ingest/upload-data-files).

### 7.7.2 Configurando o índice antes da importação

![Tela do Kibana — exemplo visual 11](https://github.com/user-attachments/assets/6b701998-c6bd-492b-8572-6195abfd6a59)

Expanda **Advanced options**. Na 9.5.3, o mapping editável fica nessa seção; a aba **Mappings** dentro do arquivo mostra o mapping individual em modo de leitura. O pipeline é editado na aba **Pipeline** do arquivo.

Configure primeiro o mapping e depois o pipeline, pois alterações na análise ou nos tipos podem recalcular o processamento sugerido.

![Tela do Kibana — exemplo visual 12](https://github.com/user-attachments/assets/13f31292-fbb1-48a1-badd-40a4e072bf7f)

Em **Advanced options → Mappings**, substitua o conteúdo por:

```json
{
  "properties": {
    "year_of_reference": { "type": "integer" },
    "month_of_reference": { "type": "keyword" },
    "fipe_code": { "type": "keyword" },
    "authentication": { "type": "keyword" },
    "brand": { "type": "keyword" },
    "model": {
      "type": "text",
      "fields": { "keyword": { "type": "keyword" } }
    },
    "fuel": { "type": "keyword" },
    "gear": { "type": "keyword" },
    "engine_size": { "type": "float" },
    "year_model": { "type": "integer" },
    "avg_price_brl": { "type": "scaled_float", "scaling_factor": 100 },
    "age_years": { "type": "integer" },
    "data_referencia": { "type": "date" }
  }
}
```

Esse editor recebe o objeto com `properties`, sem um bloco externo chamado `mappings`. Em **Index settings**, utilize:

```json
{
  "number_of_shards": 1,
  "number_of_replicas": 1
}
```

Desative **Create data view** neste upload: criaremos o data view manualmente para escolher o campo de tempo.

### 7.7.3 Pipeline de importação dos veículos

Na aba **Pipeline** do arquivo, substitua o conteúdo por:

```json
{
  "description": "Importa o CSV fipe_2022 do treinamento",
  "processors": [
    {
      "csv": {
        "field": "message",
        "target_fields": [
          "year_of_reference", "month_of_reference", "fipe_code",
          "authentication", "brand", "model", "fuel", "gear",
          "engine_size", "year_model", "avg_price_brl", "age_years"
        ],
        "trim": true
      }
    },
    { "convert": { "field": "year_of_reference", "type": "integer" } },
    { "convert": { "field": "year_model", "type": "integer" } },
    { "convert": { "field": "age_years", "type": "integer" } },
    { "convert": { "field": "engine_size", "type": "float" } },
    { "convert": { "field": "avg_price_brl", "type": "double" } },
    {
      "set": {
        "field": "referencia_texto",
        "value": "01-{{{month_of_reference}}}-{{{year_of_reference}}}"
      }
    },
    {
      "date": {
        "field": "referencia_texto",
        "target_field": "data_referencia",
        "formats": ["dd-MMMM-yyyy"],
        "locale": "en",
        "timezone": "UTC"
      }
    },
    { "remove": { "field": ["message", "referencia_texto"] } }
  ]
}
```

O upload envia cada registro CSV no campo `message`. O processor `csv` separa suas colunas; os demais convertem números e compõem a data mensal. `locale: en` é necessário porque os meses estão em inglês.

Confira no preview que a primeira linha de dados tem `brand: Acura`, `year_model: 1995`, `avg_price_brl: 43779` e referência em janeiro de 2022. O cabeçalho não deve aparecer como documento.

### 7.7.4 Importando e verificando

Clique em **Import**, mantenha a página aberta e aguarde a conclusão. Confira o número importado e a ausência de falhas. Para o arquivo `fipe_2022.csv`, espere **290.275 documentos**.

![Tela do Kibana — exemplo visual 13](https://github.com/user-attachments/assets/f4d5923f-14c1-4fe6-85dc-6eb87f1d2463)

No Console, verifique o resultado completo, independentemente da amostra da interface:

```http
GET /fipe-2022/_count

GET /fipe-2022/_mapping

GET /fipe-2022/_search
{
  "size": 0,
  "aggs": {
    "precos": { "stats": { "field": "avg_price_brl" } },
    "primeira_referencia": { "min": { "field": "data_referencia" } },
    "ultima_referencia": { "max": { "field": "data_referencia" } }
  }
}
```

Não reenvie o arquivo ao mesmo índice para tentar corrigir uma divergência de contagem: uma nova carga pode duplicar as observações. Leia os erros da importação e confira se selecionou o CSV correto antes de refazer a carga em um índice vazio.

### 7.7.5 Index Management e configuração de coleta

Em **Index Management**, localize `fipe-2022` e confira saúde, mapping e settings. O gerenciamento de índices trata dos dados armazenados; o gerenciamento de data views trata de como esses dados são acessados no Kibana.

Algumas telas do Data Visualizer oferecem uma configuração de Filebeat como referência para uma coleta contínua:

![Tela do Kibana — exemplo visual 14](https://github.com/user-attachments/assets/526c6e40-e537-48c6-b3da-3ff206d70d43)

Essa configuração não é necessária nesta importação. Os documentos já foram enviados pelo navegador; não reinicie os Beats nem refaça o capítulo 6 para concluir este exercício.

### 7.7.6 Criando o data view

Localize **Data Views** pela busca global e selecione **Create data view**.

![Tela do Kibana — exemplo visual 15](https://github.com/user-attachments/assets/a22eac69-df8a-4d4b-b8f2-af3dfa826d1f)

![Tela do Kibana — exemplo visual 16](https://github.com/user-attachments/assets/784a98b3-af08-448c-8af3-fcb677b0bc4c)

Preencha:

| Opção | Valor |
|---|---|
| Name | `FIPE 2022` |
| Index pattern | `fipe-2022` |
| Timestamp field | `data_referencia` |

![Tela do Kibana — exemplo visual 17](https://github.com/user-attachments/assets/8197760a-ff1b-43eb-a3c5-a23c487343ba)

Salve e confira os campos disponíveis:

![Tela do Kibana — exemplo visual 18](https://github.com/user-attachments/assets/35f1f8aa-3a7d-4b9e-b7db-9b2ea2a00363)

`_id`, `_index`, `_source` e `_score` são metadados; `keyword`, `text` e `date` são tipos. Eles não devem ser confundidos com colunas do CSV.

### 7.7.7 Explorando no Discover

Abra **Discover**, selecione `FIPE 2022` e use o modo de pesquisa **KQL**. Defina um intervalo absoluto de **2022-01-01 a 2023-01-01**. Os dados históricos não aparecem no filtro padrão dos últimos 15 minutos.

![Tela do Kibana — exemplo visual 20](https://github.com/user-attachments/assets/582f8bb5-6daa-4ae5-a58e-7d2377303ec4)

![Tela do Kibana — exemplo visual 21](https://github.com/user-attachments/assets/6a18f277-16c7-44d8-b152-5323d82f92f1)

Adicione as colunas `brand`, `model`, `year_model`, `fuel`, `gear`, `avg_price_brl` e `data_referencia`.

![Tela do Kibana — exemplo visual 22](https://github.com/user-attachments/assets/f539e3d2-7378-4210-a84d-ee0197107a4c)

Experimente uma busca de cada vez:

```text
brand : "Fiat"
```

```text
brand : "Toyota" and gear : "automatic"
```

```text
avg_price_brl >= 100000 and year_model >= 2020
```

Expanda um documento e compare os campos com o JSON. Depois, remova a consulta e os filtros para recuperar o conjunto completo.

### 7.7.8 Formatos, rótulos e links

No data view `FIPE 2022`, abra o campo desejado e edite sua apresentação. Essas opções alteram a exibição, sem mudar o valor armazenado no Elasticsearch.

| Campo | Configuração proposta |
|---|---|
| `avg_price_brl` | Custom label: `Preço de referência (R$)`; formato numérico com duas casas decimais |
| `year_model` | Custom label: `Ano do modelo`; formato `0`, sem separador de milhar |
| `brand` | Custom label: `Marca`; descrição sobre a marca informada na fonte |

No formato numérico, o padrão `0,0.00` define agrupamento e duas casas decimais; os separadores exibidos dependem do locale configurado no Kibana.

![Tela do Kibana — exemplo visual 25](https://github.com/user-attachments/assets/ea8d12a0-0bb3-4956-b43b-1a28b84d011f)

![Tela do Kibana — exemplo visual 26](https://github.com/user-attachments/assets/dd6f89cf-56d6-431b-b248-59f7fe7ffa51)

![Tela do Kibana — exemplo visual 27](https://github.com/user-attachments/assets/86708d88-22b0-46e0-a547-cec2bcba0199)

Para experimentar um link, edite `brand`, selecione o formato **Url**, tipo **Link**, e utilize:

```text
https://en.wikipedia.org/w/index.php?search={{value}}
```

O valor da marca será usado como termo de pesquisa. Esse link externo serve para praticar o formatter; não é uma consulta oficial à FIPE.

![Tela do Kibana — exemplo visual 19](https://github.com/user-attachments/assets/fb04f88d-2a6d-40f9-bfe9-6618cda7f7f1)

### 7.7.9 Idade de referência e cores

O campo `age_years` do arquivo foi calculado como `2023 - year_model`. Ele não representa a idade em cada mês de 2022 nem a idade atual. Para comparar com o ano da referência, crie um **runtime field** no data view:

1. Em `FIPE 2022`, selecione **Add field**.
2. Nome: `idade_referencia`; tipo: **Long**.
3. Habilite a definição por script e utilize:

```painless
if (doc['year_of_reference'].size() != 0 && doc['year_model'].size() != 0) {
  long idade = doc['year_of_reference'].value - doc['year_model'].value;
  emit(idade < 0 ? 0L : idade);
}
```

4. Confira o preview e salve. Para modelos do ano seguinte à referência, adotamos zero neste exercício.
5. No campo calculado, escolha o formato **Color** e configure intervalos sem sobreposição:

| Valores | Cor | Interpretação didática |
|---|---|---|
| 0 a 10 | Verde | Até dez anos em relação à referência |
| 11 a 20 | Amarelo | Entre onze e vinte anos |
| 21 a 100 | Vermelho | Mais de vinte anos |

![Tela do Kibana — exemplo visual 23](https://github.com/user-attachments/assets/9ada8298-5549-4947-a6e2-56cdbf316206)

Adicione `idade_referencia` às colunas do Discover e observe a apresentação:

![Tela do Kibana — exemplo visual 24](https://github.com/user-attachments/assets/cdbdde28-c5c6-425e-b4ce-606122e82edb)

A cor é apenas uma convenção visual do exercício; não define aceitação de seguro. Runtime fields são calculados na consulta e podem aumentar seu custo. A formatação do data view também não obriga todos os gráficos Lens a utilizar as mesmas cores. [Formatadores de campos](https://www.elastic.co/docs/explore-analyze/find-and-organize/data-views/field-formatters).

## 7.8 - Laboratório: preparando os dados de eventos no Brasil

Utilizaremos agora outro dataset para praticar mapas, métricas, distribuição temporal e relações entre categorias. O arquivo do treinamento reúne registros de violência política e protestos no Brasil entre **2018-01-01 e 2023-01-20**.

![Tela do Kibana — exemplo visual 28](https://github.com/user-attachments/assets/2c80d897-426a-43b3-9850-93de7cf097bb)

### 7.8.1 Download e estrutura

Baixe [brazil_conflict.zip](https://github.com/tornis/datasets/raw/refs/heads/master/brazil_conflict.zip) e extraia **Brazil Political Violence and Protests Dataset.csv** no computador do navegador.

| Campo | Uso na análise |
|---|---|
| `EVENT_DATE` | Data textual original, com mês em inglês |
| `EVENT_TYPE`, `SUB_EVENT_TYPE` | Classificações do evento |
| `ACTOR1`, `ACTOR2` | Atores descritos no registro; `ACTOR2` pode estar ausente |
| `COUNTRY`, `LOCATION` | País e localidade |
| `LATITUDE`, `LONGITUDE` | Coordenadas da localização atribuída ao evento |
| `SOURCE_SCALE` | Escala da fonte |
| `NOTES` | Descrição do registro |
| `FATALITIES` | Fatalidades registradas |

O CSV possui **62.861 registros**, com soma de **28.736** em `FATALITIES`. Esses números descrevem a cópia usada no treinamento; não são uma estimativa de todos os eventos ou mortes ocorridos no país.

O arquivo não contém uma coluna de estado nem um identificador único de evento. Não deduza o estado apenas do nome de uma cidade sem uma referência geográfica adicional.

### 7.8.2 Analisando o CSV

Abra novamente **Integrations → Upload a file**. Escolha **New index**, informe `brasil-conflito` e selecione o CSV extraído.

![Tela do Kibana — exemplo visual 29](https://github.com/user-attachments/assets/dcb1fdbd-aece-4f22-9d47-c4f53f98174e)

![Tela do Kibana — exemplo visual 30](https://github.com/user-attachments/assets/8c890846-307d-4a66-8b39-e5b6e9650a8b)

![Tela do Kibana — exemplo visual 31](https://github.com/user-attachments/assets/ff20e36a-8ce8-4236-adfe-23db1f15f367)

Confira os 12 campos, separador vírgula e cabeçalho. O campo `NOTES` pode conter vírgulas dentro de aspas; ele deve continuar sendo uma única coluna.

![Tela do Kibana — exemplo visual 32](https://github.com/user-attachments/assets/670cf3d1-93aa-42f0-86a6-b9ecfe35c90a)

O nome `brasil-conflito` será usado em todos os exercícios seguintes, mesmo quando uma captura apresentar outro nome.

### 7.8.3 Definindo o mapping

Antes de importar, abra **Advanced options → Mappings** e utilize:

```json
{
  "properties": {
    "EVENT_DATE": { "type": "keyword" },
    "DATA_EVENTO": { "type": "date" },
    "EVENT_TYPE": { "type": "keyword" },
    "SUB_EVENT_TYPE": { "type": "keyword" },
    "ACTOR1": { "type": "keyword" },
    "ACTOR2": { "type": "keyword" },
    "COUNTRY": { "type": "keyword" },
    "LOCATION": { "type": "keyword" },
    "LATITUDE": { "type": "double" },
    "LONGITUDE": { "type": "double" },
    "geo_location": { "type": "geo_point" },
    "SOURCE_SCALE": { "type": "keyword" },
    "NOTES": { "type": "text" },
    "FATALITIES": { "type": "integer" }
  }
}
```

Em **Index settings**, mantenha uma primária e uma réplica, como na importação anterior. Desative **Create data view** para criá-lo manualmente após a carga.

![Tela do Kibana — exemplo visual 33](https://github.com/user-attachments/assets/1cd69c99-553e-41a9-a319-2048fd7115ea)

![Tela do Kibana — exemplo visual 34](https://github.com/user-attachments/assets/0b19d6b6-191d-4b79-a55d-9ea70c5bc234)

`LOCATION` é texto categórico; `geo_location` será um ponto. Nomes de campos diferenciam maiúsculas de minúsculas.

### 7.8.4 Interpretando data e coordenadas

Na aba **Pipeline** do arquivo, utilize este conteúdo completo:

```json
{
  "description": "Importa eventos do Brasil com data e coordenadas",
  "processors": [
    {
      "csv": {
        "field": "message",
        "target_fields": [
          "EVENT_DATE", "EVENT_TYPE", "SUB_EVENT_TYPE", "ACTOR1",
          "ACTOR2", "COUNTRY", "LOCATION", "LATITUDE", "LONGITUDE",
          "SOURCE_SCALE", "NOTES", "FATALITIES"
        ],
        "trim": true
      }
    },
    { "convert": { "field": "LATITUDE", "type": "double" } },
    { "convert": { "field": "LONGITUDE", "type": "double" } },
    { "convert": { "field": "FATALITIES", "type": "integer" } },
    {
      "date": {
        "field": "EVENT_DATE",
        "target_field": "DATA_EVENTO",
        "formats": ["dd-MMMM-yyyy"],
        "locale": "en",
        "timezone": "UTC"
      }
    },
    {
      "script": {
        "source": "ctx.geo_location = ['lat': ctx.LATITUDE, 'lon': ctx.LONGITUDE];"
      }
    },
    { "remove": { "field": "message" } }
  ]
}
```

![Tela do Kibana — exemplo visual 35](https://github.com/user-attachments/assets/c88a6a32-7c9d-4414-9e55-1c1f2d2ef52e)

![Tela do Kibana — exemplo visual 38](https://github.com/user-attachments/assets/79418a1d-841f-4e87-81cd-618f578d7ff2)

O campo `DATA_EVENTO` representa o dia registrado, normalizado à meia-noite UTC; a fonte não informa um horário exato. O objeto `{ "lat": ..., "lon": ... }` evita ambiguidade na ordem das coordenadas.

Não adicione outro gerador automático de ponto ou data sobre esse pipeline. Confira no preview o primeiro evento, em Teresina: data de **2018-01-01**, latitude **-5.089**, longitude **-42.802** e `FATALITIES` igual a **0**.

### 7.8.5 Importando e criando o data view

Clique em **Import** e aguarde. Prossiga quando a carga terminar sem falhas.

![Tela do Kibana — exemplo visual 36](https://github.com/user-attachments/assets/8c20f7cc-2ab6-4257-911b-0877ed2cd1a7)

![Tela do Kibana — exemplo visual 39](https://github.com/user-attachments/assets/2ebbb1d4-6f51-4584-a7cf-6499581f2a8e)

![Tela do Kibana — exemplo visual 37](https://github.com/user-attachments/assets/fb934a5d-9ccc-4f13-8285-a8b950e26b02)

Em **Data Views → Create data view**, configure:

| Opção | Valor |
|---|---|
| Name | `Brasil - Conflitos` |
| Index pattern | `brasil-conflito` |
| Timestamp field | `DATA_EVENTO` |

![Tela do Kibana — exemplo visual 40](https://github.com/user-attachments/assets/7e3f250a-df1b-4940-889b-1efcb6d52a4b)

Abra Discover com esse data view e selecione **2018-01-01 a 2023-01-21**. Para trabalhar com as datas exatamente como normalizadas no exercício, em **Advanced Settings** do Space defina `dateFormat:tz` como `UTC`. Isso afeta a exibição nesse Space, sem alterar as datas armazenadas.

![Tela do Kibana — exemplo visual 41](https://github.com/user-attachments/assets/b327dc3e-5348-48ea-818c-f0337d158dc1)

### 7.8.6 Validando antes de construir os gráficos

Em **Index Management**, confira `brasil-conflito`:

![Tela do Kibana — exemplo visual 42](https://github.com/user-attachments/assets/85daea6d-65b8-4efb-9b17-34da3e1c0feb)

No Console:

```http
GET /brasil-conflito/_count

GET /brasil-conflito/_field_caps?fields=DATA_EVENTO,geo_location,EVENT_TYPE,LOCATION,FATALITIES

GET /brasil-conflito/_search
{
  "size": 0,
  "aggs": {
    "fatalidades": { "sum": { "field": "FATALITIES" } },
    "primeiro_evento": { "min": { "field": "DATA_EVENTO" } },
    "ultimo_evento": { "max": { "field": "DATA_EVENTO" } },
    "por_tipo": { "terms": { "field": "EVENT_TYPE", "size": 10 } }
  }
}
```

| Verificação | Resultado esperado, sem filtros |
|---|---|
| `_count` | 62.861 |
| Soma de `FATALITIES` | 28.736 |
| Primeiro e último dia | 2018-01-01 e 2023-01-20 |
| `DATA_EVENTO` | `date` |
| `geo_location` | `geo_point` |
| `EVENT_TYPE` e `LOCATION` | `keyword`, agregáveis |
| `FATALITIES` | Campo numérico, agregável |

O termo **Field statistics** refere-se às estatísticas dos campos e dos documentos analisados, não ao armazenamento em disco do cluster.

![Tela do Kibana — exemplo visual 43](https://github.com/user-attachments/assets/7dcb41a4-f7ef-4829-877e-eb3bbcb00383)

Se o tipo estiver errado, corrija a importação antes de criar os painéis. Um formatter no data view não converte um campo `text` em `keyword` nem uma string em `geo_point`.

## 7.9 - Construção do Dashboard

### 7.9.1 Criando a estrutura

1. Localize **Dashboards** pela busca global e selecione **Create dashboard**.
2. Defina o período **2018-01-01 a 2023-01-21**.
3. Salve como **Análise de Eventos de Protestos e Conflitos**.
4. Ative **Store time with dashboard**, para que o painel reabra no período histórico.

![Tela do Kibana — exemplo visual 44](https://github.com/user-attachments/assets/419af2f5-626f-44b1-ad1d-1cac0ad371ad)

### 7.9.2 Conhecendo as ações

| Ação | Uso |
|---|---|
| Create visualization / criação de visualização | Abrir Lens para um novo gráfico |
| Add from library | Adicionar um objeto já salvo, como uma visualização ou sessão do Discover |
| Controls | Incluir seletores que filtram os painéis |
| Edit | Alterar conteúdo, tamanho e posição dos painéis |
| Save | Persistir as mudanças do Dashboard |

![Tela do Kibana — exemplo visual 45](https://github.com/user-attachments/assets/af0e60eb-bbe4-47a8-b954-0d59b2c5194f)

Um painel salvo diretamente no Dashboard pode ser local a ele. Um painel salvo na biblioteca pode ser reutilizado; nesse caso, uma alteração no objeto compartilhado pode aparecer em outros dashboards. Antes de modificar uma cópia, confira se ela ainda está vinculada à biblioteca. [Criação de dashboards](https://www.elastic.co/docs/explore-analyze/dashboards/create-dashboard).

### 7.9.3 Abrindo o Lens

No Dashboard em edição, crie uma visualização Lens e selecione o data view `Brasil - Conflitos`.

![Tela do Kibana — exemplo visual 46](https://github.com/user-attachments/assets/c7e22871-889f-474f-82e9-df7459c6e998)

Nos exercícios seguintes, use os campos com os nomes definidos no mapping. Como `EVENT_TYPE` já é `keyword`, não procure `EVENT_TYPE.keyword`.

## 7.10 - Métricas, distribuição e mapa

Uma métrica resume uma medida; ela se torna um KPI quando está ligada a um objetivo e a uma forma de avaliar desempenho. Aqui, construiremos indicadores descritivos do dataset.

![Tela do Kibana — exemplo visual 47](https://github.com/user-attachments/assets/5ee15983-59c4-4075-a0bf-01917b68df1c)

### 7.10.1 Total de ocorrências

1. Em Lens, escolha o tipo **Metric**.
2. Na dimensão principal, selecione **Count of records**.
3. Use o rótulo **Total de ocorrências**.
4. Deixe a contagem sem abreviação e sem casas decimais para facilitar a conferência.
5. Salve e retorne ao Dashboard.

![Tela do Kibana — exemplo visual 48](https://github.com/user-attachments/assets/5147f904-13ce-4752-851e-1e1207178417)

![Tela do Kibana — exemplo visual 49](https://github.com/user-attachments/assets/c5648006-ff74-4c35-a522-be15e3caa311)

![Tela do Kibana — exemplo visual 50](https://github.com/user-attachments/assets/beb9110c-f8b4-4ae5-9d99-def802d01b7b)

![Tela do Kibana — exemplo visual 51](https://github.com/user-attachments/assets/42266eb4-5f25-4009-8225-77a99d45cd90)

![Tela do Kibana — exemplo visual 52](https://github.com/user-attachments/assets/b8798f03-717a-4588-b352-cff15ae5ee8b)

Sem filtros, o valor esperado é **62.861**. Não use a soma de `FATALITIES` para contar eventos: um evento pode ter zero, uma ou várias fatalidades.

![Tela do Kibana — exemplo visual 53](https://github.com/user-attachments/assets/5f1b3672-0e74-4094-ac73-c684af208075)

### 7.10.2 Total de fatalidades

Duplique o painel pelo seu menu ou crie outra visualização Metric. Se estiver vinculado à biblioteca, salve a nova visualização como outro objeto antes de alterar a métrica, para preservar o primeiro painel.

![Tela do Kibana — exemplo visual 54](https://github.com/user-attachments/assets/50f9a3a0-3b37-4b43-b62e-9b750bf22178)

![Tela do Kibana — exemplo visual 55](https://github.com/user-attachments/assets/0e472100-99ca-4d73-9fcd-4e375feb2785)

As capturas podem mostrar **Legacy Metric**. Neste roteiro, utilize **Metric no Lens**. Não é necessário mudar para um editor legado.

![Tela do Kibana — exemplo visual 56](https://github.com/user-attachments/assets/22454c52-dc57-425e-a04b-396cd1a78bb5)

Edite a dimensão principal e escolha **Sum** sobre `FATALITIES`. Se preferir, remova a dimensão anterior e adicione essa configuração:

![Tela do Kibana — exemplo visual 57](https://github.com/user-attachments/assets/4e7af347-88c4-421e-9a79-d4f8c90dba2f)

![Tela do Kibana — exemplo visual 58](https://github.com/user-attachments/assets/ffab1cd0-b358-47ec-b7f9-0938b5c65719)

![Tela do Kibana — exemplo visual 59](https://github.com/user-attachments/assets/1ca92a37-8776-44e2-8200-7fc4c8166086)

Nomeie o painel **Total de fatalidades registradas**. Sem filtros, espere **28.736**.

![Tela do Kibana — exemplo visual 60](https://github.com/user-attachments/assets/03c97f11-6f4e-45d6-a565-f79048361fe9)

Use cores e tamanhos que facilitem a leitura. A cor de uma métrica não deve ser interpretada como nível de risco sem uma regra de negócio definida.

![Tela do Kibana — exemplo visual 61](https://github.com/user-attachments/assets/d99cfbd9-e0bb-462d-a95c-a3e703c35a50)

### 7.10.3 Métrica complementar

Crie uma terceira Metric com **Average** de `FATALITIES`, duas casas decimais e o rótulo **Fatalidades por evento**. O resultado completo é aproximadamente **0,46**.

A dimensão secundária, quando disponível na configuração da Metric, permite exibir outra medida no mesmo painel. Para a prática principal, o painel separado deixa explícito o cálculo e evita confundir subtítulo estático com valor calculado.

![Tela do Kibana — exemplo visual 62](https://github.com/user-attachments/assets/1d8c84bf-3e1f-493e-8e12-0ed9372d59f7)

![Tela do Kibana — exemplo visual 63](https://github.com/user-attachments/assets/fc5856e8-df28-4fc5-8cf5-4023374ace3a)

**Exercício:** aplique `FATALITIES > 0` na barra KQL. Observe quais indicadores mudam e explique por que a média deixa de representar todos os eventos. Remova o filtro ao terminar.

### 7.10.4 Tipos de evento em gráfico de rosca

Crie uma visualização **Donut** com:

| Configuração | Valor |
|---|---|
| Métrica | Count of records |
| Divisão das fatias | Top values de `EVENT_TYPE` |
| Quantidade de categorias | 6 ou mais |
| Rótulo | Ocorrências por tipo de evento |

![Tela do Kibana — exemplo visual 64](https://github.com/user-attachments/assets/3fa5c422-ccdb-455f-b121-d67e64375273)

![Tela do Kibana — exemplo visual 65](https://github.com/user-attachments/assets/b4bcf11a-2fec-4bf5-849e-8d1b7069721e)

Confira os totais sem filtros:

| Tipo | Registros |
|---|---:|
| Battles | 20.392 |
| Protests | 20.210 |
| Violence against civilians | 15.898 |
| Riots | 3.472 |
| Strategic developments | 2.316 |
| Explosions/Remote violence | 573 |

Se configurar menos categorias, o gráfico pode mostrar apenas as principais e uma categoria residual. Isso não significa que os outros documentos foram excluídos do índice.

![Tela do Kibana — exemplo visual 66](https://github.com/user-attachments/assets/49389b69-5dbb-47ff-afd5-20d0f5ad1ca7)

### 7.10.5 Evolução temporal e ranking de localidades

Adicione estes dois painéis pelo Lens:

| Painel | Eixo/categoria | Métrica | Ajuste |
|---|---|---|---|
| Ocorrências por mês | Date histogram de `DATA_EVENTO` | Count of records | Intervalo mensal, em gráfico de linha |
| Localidades com mais registros | Top values de `LOCATION` | Count of records | Dez categorias, ordem decrescente, barras horizontais |

Janeiro de 2023 está incompleto, pois o arquivo termina no dia 20. Não interprete uma queda nesse mês como redução comprovada dos eventos.

Um ranking por contagem responde onde há mais registros no arquivo. Para ordenar por fatalidades, altere a métrica e a ordenação para **Sum de `FATALITIES`** e renomeie o painel.

### 7.10.6 Criando o mapa

1. Abra **Maps** e selecione **Create map**.
2. Em **Add layer**, escolha **Documents** do Elasticsearch.
3. Selecione `Brasil - Conflitos` e o campo `geo_location`.
4. Configure os tooltips com `LOCATION`, `DATA_EVENTO`, `EVENT_TYPE` e `FATALITIES`.
5. Ajuste o período para o mesmo intervalo histórico e aproxime a visão do Brasil.
6. Escolha uma cor de marcador e salve como **Mapa de eventos no Brasil**.
7. Retorne ao Dashboard e use **Add from library** para incluí-lo.

Uma camada de documentos possui limites de exibição. Se a interface informar que existem mais resultados que o limite, aplique filtros ou use uma camada agregada, como **Clusters and grids**, para representar o conjunto maior. O número de pontos desenhados não substitui o `_count`.

As coordenadas representam a localização atribuída pela fonte, que pode ter precisão variável. Pontos sobrepostos também podem esconder vários eventos no mesmo local. [Maps](https://www.elastic.co/docs/explore-analyze/visualize/maps).

### 7.10.7 Detalhando os eventos com mais fatalidades

No Discover, selecione o data view dos conflitos e adicione `DATA_EVENTO`, `EVENT_TYPE`, `SUB_EVENT_TYPE`, `ACTOR1`, `ACTOR2`, `LOCATION` e `FATALITIES`. Ordene `FATALITIES` de forma decrescente e salve a sessão como **Eventos por fatalidades**.

Adicione essa sessão pelo **Add from library** do Dashboard. Ela oferece acesso aos registros detalhados; a quantidade de linhas visíveis depende do tamanho do painel e da paginação.

Para conferir exatamente os dez primeiros registros, use o Console:

```http
GET /brasil-conflito/_search
{
  "size": 10,
  "_source": ["DATA_EVENTO", "EVENT_TYPE", "SUB_EVENT_TYPE", "ACTOR1", "ACTOR2", "LOCATION", "FATALITIES"],
  "sort": [
    { "FATALITIES": "desc" },
    { "DATA_EVENTO": "asc" }
  ]
}
```

No arquivo completo, o primeiro registro desse ranking é de **Altamira**, em **2019-07-29**, com **58** fatalidades registradas. O ranking utiliza essa medida específica; não classifica todas as dimensões de gravidade de um evento.

### 7.10.8 Controles e validação do Dashboard

Em modo de edição, abra **Controls → Add control** e crie uma **Options list** para `EVENT_TYPE`. Adicione outra para `LOCATION`, utilizando o mesmo data view.

Selecione `Protests`: a métrica de ocorrências deve apresentar **20.210**, desde que o período esteja completo e não haja outros filtros. Limpe a seleção para retornar a **62.861**.

Os controles podem ser encadeados, fazendo o primeiro restringir as opções do seguinte. Confira também a barra KQL, filtros fixados, filtros locais dos painéis e intervalos personalizados se os totais divergirem.

Salve as alterações e reabra o Dashboard para conferir o período armazenado e os painéis.

![Tela do Kibana — exemplo visual 67](https://github.com/user-attachments/assets/f16210c4-aeb9-4c55-b4c4-6de2e41e7828)

## 7.11 - Canvas e apresentação visual

### 7.11.1 Atividade no ambiente novo: apresentação em Dashboard

Na instalação nova da 9.5.3, use o Dashboard construído para organizar uma apresentação:

1. Adicione um painel de texto com o título **Eventos no Brasil — 2018 a janeiro de 2023**.
2. Inclua uma breve descrição da fonte, do recorte e do significado das métricas.
3. Posicione os indicadores no topo, o gráfico temporal e a distribuição por tipo na linha seguinte, e o mapa junto da tabela de detalhes.
4. Utilize os controles para demonstrar uma pergunta específica e depois limpe-os.
5. Salve o Dashboard com o período histórico e entre no modo de visualização/apresentação disponível na interface.

Essa atividade pratica composição, narrativa e interação com os dados sem depender do Canvas.

### 7.11.2 Workpads em ambientes que já possuem Canvas

O roteiro a seguir se aplica quando Canvas já está disponível no ambiente atualizado. Se o aplicativo não aparecer na busca global, continue na seção 7.12; isso não indica falha na instalação do laboratório.

<details>
<summary>Abrir a prática de Canvas e suas referências visuais</summary>

#### Workpads e templates

Um workpad possui páginas e elementos posicionados livremente. Os templates oferecem exemplos de composição, mas seus dados demonstrativos precisam ser substituídos pelos dados da análise.

![Tela do Kibana — exemplo visual 68](https://github.com/user-attachments/assets/63d6f33b-e5f8-494a-af9c-4c91232358c2)

![Tela do Kibana — exemplo visual 69](https://github.com/user-attachments/assets/01679013-a44e-4079-a9f1-cd9d856abbf9)

#### Criando a página e o texto

Em Canvas, selecione **Create workpad**, defina o nome **Eventos no Brasil** e ajuste as dimensões da página.

![Tela do Kibana — exemplo visual 70](https://github.com/user-attachments/assets/6545d793-a3ef-4f39-817c-c0bd3bc4286c)

![Tela do Kibana — exemplo visual 71](https://github.com/user-attachments/assets/9cec3df1-c9d4-47dc-89f1-4f1b67953e84)

Adicione um elemento Markdown e edite seu conteúdo com título, período e objetivo da apresentação.

![Tela do Kibana — exemplo visual 72](https://github.com/user-attachments/assets/02961aba-8bf9-4f05-9d21-0b36561e20a3)

![Tela do Kibana — exemplo visual 73](https://github.com/user-attachments/assets/59179be2-a53c-46b0-ba9e-9a93cbe1fe34)

Confira o resultado na página:

![Tela do Kibana — exemplo visual 74](https://github.com/user-attachments/assets/06dbd2ab-88cd-4193-8aec-a3f0fb69f950)

![Tela do Kibana — exemplo visual 75](https://github.com/user-attachments/assets/de918972-5049-4d63-aad5-90b9b9f2b501)

#### Conectando um gráfico ao Elasticsearch SQL

Adicione um gráfico de linha. Em sua fonte de dados, substitua **Demo data** por **Elasticsearch SQL**.

![Tela do Kibana — exemplo visual 76](https://github.com/user-attachments/assets/7fb95953-e854-47cb-81cf-1080258eb89e)

![Tela do Kibana — exemplo visual 77](https://github.com/user-attachments/assets/55b6bdbb-723d-47ce-abe5-aa0885346dbc)

![Tela do Kibana — exemplo visual 78](https://github.com/user-attachments/assets/9fb6a893-75df-4fc8-8437-e68f75698e70)

Use esta consulta no editor SQL do elemento:

```sql
SELECT HISTOGRAM(DATA_EVENTO, INTERVAL 1 MONTH) AS MES,
       COUNT(*) AS TOTAL
FROM "brasil-conflito"
GROUP BY MES
ORDER BY MES
```

Na configuração de dimensões, associe `MES` ao eixo X e `TOTAL` ao eixo Y. São cerca de 61 grupos mensais, evitando consultar centenas de milhares de linhas para desenhar uma série agregada.

![Tela do Kibana — exemplo visual 79](https://github.com/user-attachments/assets/4c15a665-577b-4781-a9bd-d160d99bb5f9)

![Tela do Kibana — exemplo visual 80](https://github.com/user-attachments/assets/cf5a19d9-77b8-4511-a978-176d379dbbdb)

Não confunda **Elasticsearch SQL** com **ES|QL**. A fonte `essql` do Canvas utiliza SQL, com `SELECT ... FROM ...`.

#### Estilo do gráfico e dos elementos

| Grupo de opções | O que ajustar |
|---|---|
| X-Axis e Y-Axis | Visibilidade, rótulos e apresentação dos eixos |
| Chart Style | Linhas, áreas, pontos e cores suportadas pelo elemento |
| Text Settings | Apresentação de textos |
| Default Style | Padrões oferecidos pelo editor |
| Element Style | Apresentação do elemento selecionado |

As opções variam com o tipo de elemento; uma configuração disponível em texto pode não existir no gráfico.

![Tela do Kibana — exemplo visual 81](https://github.com/user-attachments/assets/c65b6dc5-cdf5-4382-a443-1f8790c0b2c1)

![Tela do Kibana — exemplo visual 82](https://github.com/user-attachments/assets/e292a7f3-a779-4fd9-9502-b5f51d227d54)

![Tela do Kibana — exemplo visual 83](https://github.com/user-attachments/assets/01df3ce7-8a38-4e3e-84ba-e77f0905017e)

![Tela do Kibana — exemplo visual 84](https://github.com/user-attachments/assets/eded2972-c2a0-4193-ae39-89f8e561df12)

![Tela do Kibana — exemplo visual 85](https://github.com/user-attachments/assets/8e5f86a9-9508-4189-8ab4-fc226d135cc8)

#### Gráfico de pizza e Expression Editor

Para representar as cinco localidades com mais registros, utilize:

```sql
SELECT LOCATION, COUNT(*) AS TOTAL
FROM "brasil-conflito"
GROUP BY LOCATION
ORDER BY TOTAL DESC
LIMIT 5
```

Associe `LOCATION` à categoria e `TOTAL` ao tamanho da fatia. Esse gráfico representa apenas as cinco localidades selecionadas, não a distribuição de todos os registros por localidade.

![Tela do Kibana — exemplo visual 86](https://github.com/user-attachments/assets/1fc5a960-b1f5-433c-8a45-1f9f7e4766ac)

No **Expression Editor**, observe a sequência que obtém os dados, configura as dimensões e renderiza o elemento. Um filtro de tempo do Dashboard não é automaticamente o filtro do workpad; confira os controles e o contexto de cada apresentação.

![Tela do Kibana — exemplo visual 87](https://github.com/user-attachments/assets/de674660-6fda-4e35-b6c1-ab2b3a469d41)

Salve o workpad e confira se todos os elementos usam a fonte real, em vez dos dados de demonstração.

</details>

## 7.12 - Graph e licença

Graph explora **coocorrências de termos em documentos**. Um vértice representa um valor de campo; uma conexão representa uma relação encontrada nos documentos analisados. É útil para investigar categorias, localidades e atores que aparecem juntos.

O recurso usa amostragem e pode selecionar conexões pela significância dos termos. O peso de uma aresta não é uma correlação estatística nem uma distância física. O desenho usa um layout de forças para organizar os vértices. [Funcionamento do Graph](https://www.elastic.co/docs/explore-analyze/visualize/graph).

### 7.12.1 Conferindo ou ativando o trial

Consulte **License Management**. Se a licença ativa já incluir Graph e segurança por documento/campo, prossiga sem iniciar outro trial.

Se o laboratório estiver em Basic e o instrutor optar pelo trial, use **Start trial** e confirme os termos apresentados. O trial autogerenciado normalmente dura 30 dias e sua elegibilidade depende do histórico do cluster. Para consultar sem ativar:

```http
GET /_license

GET /_license/trial_status
```

![Tela do Kibana — exemplo visual 88](https://github.com/user-attachments/assets/d51e7ab2-1928-46b1-9a45-09fee2fca7e9)

Se o trial não estiver disponível, conclua Lens, Maps e Dashboards e a parte Basic de segurança. Graph e a extensão de DLS/FLS precisam ser demonstrados em um ambiente com a licença adequada. [Licenciamento da Stack](https://www.elastic.co/subscriptions).

## 7.13 - Criando o primeiro Graph

### 7.13.1 Fonte e campos

Abra **Graph** pela busca global, crie um workspace e escolha o data view `Brasil - Conflitos`.

![Tela do Kibana — exemplo visual 89](https://github.com/user-attachments/assets/006a5b81-488e-4102-97e0-5596fe56cf01)

![Tela do Kibana — exemplo visual 90](https://github.com/user-attachments/assets/c1590ec7-fd55-4df8-8eb2-4184309092b8)

![Tela do Kibana — exemplo visual 91](https://github.com/user-attachments/assets/a1c6ed3b-6788-4bcb-9fa7-594e26192bf3)

Adicione `EVENT_TYPE`, `SUB_EVENT_TYPE` e `LOCATION`. Esses campos foram mapeados como `keyword` para representar categorias completas. Não utilize `FATALITIES` como substituto da soma de fatalidades: Graph não é o painel de métricas desse campo.

![Tela do Kibana — exemplo visual 92](https://github.com/user-attachments/assets/9a4fdada-c467-4b17-af91-c00ebacfa40e)

Confira as cores atribuídas a cada campo e mantenha um número pequeno de termos por expansão, como cinco.

![Tela do Kibana — exemplo visual 93](https://github.com/user-attachments/assets/abb14f9d-53f6-41fb-8689-6c47cca20c87)

### 7.13.2 Pesquisa inicial

Na barra de pesquisa do Graph, use a sintaxe Lucene/query string:

```text
LOCATION:"Manaus"
```

Execute a busca e observe quais tipos e subtipos aparecem ligados à localidade. Se houver filtro temporal disponível no workspace, utilize o período completo do dataset.

![Tela do Kibana — exemplo visual 94](https://github.com/user-attachments/assets/31650e23-3c46-48fa-89bd-0d32d72df5c7)

![Tela do Kibana — exemplo visual 95](https://github.com/user-attachments/assets/363f936e-8073-43a6-b102-72e00384f569)

![Tela do Kibana — exemplo visual 96](https://github.com/user-attachments/assets/6f3ed222-65b4-4e55-92ac-1a6145225dc0)

Clique em um vértice e em uma conexão para examinar seus detalhes. A posição visual do vértice não representa uma coordenada do mapa, e os dados não precisam formar uma árvore.

## 7.14 - Expandindo e interpretando as relações

Selecione um vértice e utilize **Expand Selection** para buscar outros valores relacionados. A ação de adicionar links entre termos existentes procura conexões entre os vértices já exibidos.

![Tela do Kibana — exemplo visual 97](https://github.com/user-attachments/assets/03c4c252-cb7f-428a-a55a-1d2821da1e32)

Inclua ou habilite `SUB_EVENT_TYPE` e explore um termo como `Attack`. Observe as localidades que aparecem relacionadas nos documentos selecionados.

![Tela do Kibana — exemplo visual 98](https://github.com/user-attachments/assets/5348ac6d-b281-4c74-b178-020d2feb4a40)

Uma ligação entre um tipo e uma localidade significa que há documentos que sustentam essa associação no escopo analisado. Ela não comprova influência, causalidade nem deslocamento entre cidades.

### 7.14.1 Quando aparecem poucas conexões

1. Confira a consulta, o período e os campos selecionados.
2. Em **Settings → Advanced settings** do Graph, examine a opção de significância e os limites de documentos/termos.
3. Para uma comparação didática, desative temporariamente a seleção por significância e refaça a pesquisa. Compare o resultado com a configuração original.
4. Retorne à configuração inicial após a comparação e salve o workspace.

Alterar amostra, frequência mínima ou significância muda o que é exibido. Ausência de uma aresta não comprova ausência de registros na base. Para verificar a origem, retorne ao Discover e filtre os valores envolvidos. [Limitações e ajustes do Graph](https://www.elastic.co/docs/explore-analyze/visualize/graph/graph-troubleshooting).

## 7.15 - Segurança, Spaces, roles e usuários

Vamos criar um acesso de leitura ao painel. Primeiro organizaremos o Space e seus objetos; depois definiremos os privilégios e testaremos com outra conta.

| Camada | O que controla |
|---|---|
| Space | Organização e visibilidade de objetos e funcionalidades no Kibana |
| Privilégios do Kibana na role | Ações permitidas em aplicativos de um Space |
| Privilégios de índices | Operações permitidas nos dados do Elasticsearch |
| DLS | Quais documentos podem ser lidos, quando licenciado |
| FLS | Quais campos podem ser lidos, quando licenciado |

Ocultar Dev Tools ou remover uma coluna do Discover não protege os dados por si só. A proteção é aplicada pelas permissões do Elasticsearch e do Kibana.

### 7.15.1 Criando o Space

Como administrador, abra **Spaces → Create a space**:

| Opção | Valor |
|---|---|
| Name | `GO - Análise de eventos` |
| Identificador | `grupo-go` |
| Description | `Laboratório de leitura e controle de acesso` |

Se houver seleção de solução, escolha uma visualização que mantenha disponíveis os recursos analíticos do laboratório. Salve o Space antes de criar a role, para poder selecioná-lo explicitamente.

![Tela do Kibana — exemplo visual 104](https://github.com/user-attachments/assets/4d3dda1d-966b-4f01-bc93-f9481910e8bd)

O nome GO é apenas a identificação do exercício. O CSV não possui uma coluna de estado; na extensão DLS, restringiremos a localidade **Goiania**, sem afirmar que isso representa todos os eventos de Goiás.

### 7.15.2 Copiando os objetos necessários

No Space original, abra **Saved Objects**, localize o Dashboard **Análise de Eventos de Protestos e Conflitos** e utilize **Copy to spaces**.

![Tela do Kibana — exemplo visual 105](https://github.com/user-attachments/assets/440f60b9-4601-44a3-b3f1-d0688ff08f50)

Selecione `GO - Análise de eventos` e inclua os objetos relacionados, como data view, mapa, sessão do Discover e visualizações salvas na biblioteca. Resolva eventuais conflitos sem sobrescrever objetos alheios ao laboratório.

![Tela do Kibana — exemplo visual 106](https://github.com/user-attachments/assets/0da761a6-f1d4-4b13-a793-bbd8130f36f5)

Entre no Space de destino e confira o Dashboard como administrador. Em **Advanced Settings** desse Space, configure também `dateFormat:tz` como `UTC` e mantenha o período histórico completo no painel. A cópia de saved objects não copia os documentos nem todas as configurações do Space: ambos os Spaces continuam acessando `brasil-conflito`. [Saved objects](https://www.elastic.co/docs/explore-analyze/find-and-organize/saved-objects).

### 7.15.3 Criando a role de leitura

Abra **Roles → Create role** e use o nome `grupo-go`.

![Tela do Kibana — exemplo visual 99](https://github.com/user-attachments/assets/cc593cc2-de1a-4de6-be55-da85d6db4b6f)

Configure:

| Área | Configuração |
|---|---|
| Cluster privileges | Nenhum privilégio administrativo |
| Index privileges — Indices | `brasil-conflito` |
| Index privileges — Privileges | `read` e `view_index_metadata` |
| Kibana — Spaces | Somente `GO - Análise de eventos` |
| Kibana — Customize by feature | Dashboard: `Read`; Discover: `Read`; Maps: `Read` para acessar o mapa |
| Demais funcionalidades | Sem concessão adicional |

![Tela do Kibana — exemplo visual 100](https://github.com/user-attachments/assets/6b21cef3-076c-4f6b-9acb-7fc4040fac4e)

![Tela do Kibana — exemplo visual 107](https://github.com/user-attachments/assets/8c462e82-f1f2-4c15-bedb-3d6483f15f7c)

Salve a role. Não selecione **All Spaces**, não use `*` no nome do índice e não atribua `superuser` à conta de teste. As permissões de várias roles se somam; uma role restritiva não cancela o acesso concedido por outra. [Gerenciamento de roles](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/kibana-role-management).

### 7.15.4 Criando e testando o usuário

Abra **Users → Create user**, crie `user-go`, defina uma senha própria do laboratório e atribua **somente a role `grupo-go`**.

As listas de roles e usuários podem oferecer filtros para ocultar itens reservados. Isso facilita a navegação, mas não altera as permissões desses itens.

![Tela do Kibana — exemplo visual 102](https://github.com/user-attachments/assets/0cdc8046-54dc-4926-8943-e0429c754036)

![Tela do Kibana — exemplo visual 103](https://github.com/user-attachments/assets/90f36d99-11c6-4a51-94ef-607f3b657007)

Abra uma janela privativa e entre com `user-go`, mantendo a sessão administradora separada.

![Tela do Kibana — exemplo visual 108](https://github.com/user-attachments/assets/ce381887-b7b7-49b8-b261-d1b5da100904)

Confira se o usuário consegue visualizar o Dashboard e usar os filtros, mas não editar o painel nem administrar a Stack. Ele não deve acessar os índices de FIPE ou dos capítulos anteriores.

Com apenas a role Basic acima, o usuário lê **todos os documentos de `brasil-conflito`**. A restrição por cidade será aplicada somente na próxima etapa, se houver licença.

### 7.15.5 Extensão com DLS e FLS

Com licença compatível ou trial ativo, edite a **mesma entrada de índice** da role `grupo-go`.

Em **Grant read privileges to specific documents**, insira apenas esta consulta, sem um bloco externo `query`:

```json
{
  "term": {
    "LOCATION": "Goiania"
  }
}
```

Na segurança de campos, mantenha os campos permitidos como `*` e adicione **`NOTES`** aos campos negados. Mantenha `DATA_EVENTO`, `LOCATION`, `geo_location`, categorias e métricas disponíveis para os painéis.

![Tela do Kibana — exemplo visual 101](https://github.com/user-attachments/assets/85584aec-6dc8-41fa-afb7-ab802bcf58cd)

Não crie uma segunda entrada que conceda leitura irrestrita ao mesmo índice: essa concessão pode anular a restrição pretendida. DLS e FLS são recursos para acesso de leitura; esta role não deve publicar ou atualizar documentos.

Salve, saia e entre novamente na sessão de `user-go`. Limpe filtros e selecione todo o período histórico.

| Teste | Resultado esperado |
|---|---|
| Total de ocorrências | 327 registros de `Goiania`, no arquivo original |
| Localidades acessíveis | Somente `Goiania` |
| Campo `NOTES` | Conteúdo não retornado ao usuário |
| Consulta por `LOCATION : "Manaus"` | Nenhum resultado |
| Índice `fipe-2022` | Sem autorização de leitura |
| Alterar ou salvar o Dashboard | Sem permissão de edição |

Um data view copiado pode manter metadados de um campo oculto; a presença do nome na lista não significa que seu conteúdo foi autorizado. Confira o documento retornado e as permissões efetivas.

Se o usuário enxergar mais dados que o previsto, revise **todas** as roles atribuídas e todas as entradas que concedem acesso ao índice. Quando o trial expirar, não suponha que o laboratório com DLS/FLS continuará funcionando como antes; verifique a licença e o acesso.

## 7.16 - Conferência final

| Situação | O que verificar |
|---|---|
| Discover ou Dashboard vazio | Data view, período histórico, consulta e filtros |
| Campo não aparece em Top values | Mapping e capacidade de agregação; use o campo `keyword` correto |
| Data aparece no dia anterior | Fuso de exibição; o laboratório normaliza o dia em UTC |
| Mapa sem dados | Mapping `geo_point`, coordenadas, período e limites da camada |
| Mapa sem fundo | Acesso ao Elastic Maps Service |
| Contagem maior que a esperada | CSV selecionado e possível importação repetida |
| Canvas ausente | Condição de disponibilidade em instalações sem workpads existentes |
| Graph indisponível | Licença, permissões e visibilidade no Space |
| Usuário vê dados além do esperado | União de roles e concessões sobre o mesmo índice |
| Painel copiado com erro | Objetos relacionados e data view presentes no Space de destino |

Ao concluir, você deve conseguir explicar de onde vem cada número do Dashboard, quais filtros o alteram, como conferir o resultado no Elasticsearch e por que a conta de leitura vê um conjunto diferente de dados quando DLS está ativo.
