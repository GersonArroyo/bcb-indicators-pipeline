
# Pipeline de Indicadores Econômicos do Brasil
Este projeto implementa uma pipeline de dados para coletar séries temporais públicas do Banco Central do Brasil, armazenar os dados brutos em JSON e carregar uma tabela final no PostgreSQL.

O foco do projeto é demonstrar um fluxo de engenharia de dados com:
* Apache Airflow como orquestrador
* DockerOperator para execução das etapas em containers
* PostgreSQL como banco de destino
* pgAdmin para inspeção dos dados
* carga idempotente com `UPSERT`
* resiliência na extração HTTP com retry, backoff e timeouts
* testes automatizados com pytest e CI via GitHub Actions

Fonte dos dados:
* [Data.gov.br - SGS/BCData](https://dados.gov.br/dados/conjuntos-dados/27790-sgs)
* API SGS/BCB: `https://api.bcb.gov.br/dados/serie/bcdata.sgs.{codigo}/dados?formato=json`

Exemplo de endpoint:
```text
https://api.bcb.gov.br/dados/serie/bcdata.sgs.432/dados?formato=json&dataInicial=07/08/2016&dataFinal=07/08/2026
```

## Objetivo
Criar uma pipeline diária que coleta, valida, normaliza e armazena indicadores econômicos públicos do Banco Central.

O projeto não tem objetivo de fazer análise econômica avançada. O foco está na construção da pipeline, organização dos dados e persistência histórica em banco relacional.

## Indicadores utilizados
As séries utilizadas estão configuradas em `config_bcb/series.json`.

Atualmente o projeto coleta:
* Meta Selic definida pelo Copom
* Taxa Selic
* Dólar americano venda
* IPCA

Cada série possui:
* código SGS
* nome do indicador
* frequência
* unidade de medida

A DAG roda diariamente.
As séries diárias são buscadas com uma janela móvel de 10 dias.
As séries mensais são buscadas com uma janela maior de 120 dias.

Essa estratégia reduz o risco de perda de dados em caso de atraso, indisponibilidade temporária ou correção posterior da fonte.

## Arquitetura
O Apache Airflow é usado apenas como camada de orquestração.

As etapas de extração e carga são executadas em containers próprios por meio do `DockerOperator`. Dessa forma, a lógica do pipeline fica separada do ambiente interno do Airflow.

Fluxo geral:
```text
Airflow DAG
    ↓
DockerOperator: fetch_bcb_series
    ↓
Arquivos JSON brutos
    ↓
DockerOperator: load_postgres
    ↓
Validação + normalização + UPSERT
    ↓
PostgreSQL
```

## Estrutura principal
```text
dags/            DAG do Airflow
scripts/         scripts de extração, validação e carga
config_bcb/      configuração das séries SGS utilizadas
sql/             script de criação da tabela final
data/            arquivos JSON brutos gerados pela pipeline
pgadmin-data/    configuração inicial do pgAdmin
```

## Tabela final
**Schema**: `public`

**Tabela**: `bcb_indicators`

**Campos**:
```text
id               identificador sequencial
series_code      código SGS da série
series_name      nome do indicador
reference_date   data de referência do indicador
indicator_value  valor do indicador
ingestion_date   data/hora de carga no banco
```

A tabela usa a combinação abaixo como chave única:
```text
series_code + reference_date
```

Essa regra evita duplicidade de registros quando a DAG é executada novamente para uma mesma janela de datas.

A carga usa `ON CONFLICT DO UPDATE`, permitindo atualizar registros existentes sem duplicar linhas.

## Pré-requisitos
Antes de executar o projeto, é necessário ter instalado:
- Docker
- Docker Compose
Este projeto foi pensado para rodar em ambiente containerizado. Não é necessário criar ambiente virtual Python local para executar a pipeline.

## Configuração do ambiente

1. Crie um arquivo `.env` a partir do `.env.example`:

```bash
cp .env.example .env
chmod 600 .env
```

2. Gere uma chave Fernet:

```bash
docker run --rm apache/airflow:3.2.2 python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

3. Gere uma chave secreta para o API Server:

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

4. Preencha as respectivas variáveis no arquivo `.env`:

- `FERNET_KEY`: chave utilizada para proteger informações sensíveis no banco de metadados do Airflow.
- `AIRFLOW_API_SECRET_KEY`: chave utilizada para assinar tokens relacionados ao acesso aos logs do Airflow.

### Segurança das credenciais

- Gere chaves exclusivas para cada ambiente.
- Nunca inclua credenciais reais em arquivos versionados.
- Não compartilhe as chaves geradas.
- Mantenha o arquivo `.env` protegido pelo `.gitignore`.
- Não substitua uma Fernet Key existente sem realizar o procedimento adequado de rotação, pois isso pode impedir a descriptografia dos dados armazenados.

## Ambiente de desenvolvimento

Para desenvolver e testar alterações no projeto, recomenda-se utilizar Python 3.12.

Instale as dependências de desenvolvimento:

```bash
python -m pip install -r requirements-dev.txt
```

### Verificação de segredos com pre-commit

O projeto utiliza Gitleaks para detectar possíveis credenciais nas alterações preparadas para commit.

É necessário ter o Gitleaks instalado e disponível no PATH, em uma versão compatível com o comando `gitleaks protect --staged`.

Instale o hook local:

```bash
pre-commit install
```

Para executar a verificação manualmente:

```bash
pre-commit run
```

Caso uma credencial seja detectada, o commit será bloqueado até que o problema seja corrigido.

O GitHub Actions também realiza verificações de segurança, complementando a proteção local.

## Criação da tabela no PostgreSQL
A tabela `bcb_indicators` é criada automaticamente na primeira inicialização do banco `postgres_bcb`.
O script `sql/create_economic_indicators.sql` é montado no container PostgreSQL em:
`/docker-entrypoint-initdb.d/01_create_economic_indicators.sql`

## Build da imagem do pipeline
A imagem `bcb-pipeline` contém os scripts e dependências usados pelas tasks executadas via `DockerOperator`.
A DAG espera que a imagem `bcb-pipeline:2.0` exista localmente antes da execução.
```bash
docker build -t bcb-pipeline:2.0 .
```

## Subindo o ambiente
```bash
docker compose up -d
```
Após subir os containers, acesse o Airflow pela porta configurada no `docker-compose.yaml`. Este Compose foi adaptado a partir do modelo oficial do Airflow.

O pgAdmin também estará disponível na porta configurada no `docker-compose.yaml`.

## Executando a DAG
1. Acessar o Airflow: 
[Link_Airflow](http://localhost:8081)
2. Faça login com as credenciais locais:
usuário: `airflow`
senha: `airflow`
3. Na lista de DAGs, procure por: `projeto-bcb`
4. Ative a DAG, se ela estiver pausada.
5. Clique em Trigger DAG para executar manualmente.
6. Acompanhe as tasks:
`fetch_bcb_series`
`load_postgres`
As duas devem finalizar com status `Success`.

A task `fetch_bcb_series` coleta os dados da API do Banco Central e salva os arquivos JSON brutos.

A task `load_postgres` valida os arquivos, normaliza os registros e realiza o UPSERT no PostgreSQL.

## Verificando os dados
Acesse o PostgreSQL:
```bash
docker compose exec postgres_bcb psql -U bcb -d bcb
```

Consulte a quantidade de registros:
```sql
SELECT COUNT(*) FROM bcb_indicators;
```

Resumo por série:
```sql
SELECT
    series_code,
    series_name,
    COUNT(*) AS total_registros,
    MIN(reference_date) AS primeira_data,
    MAX(reference_date) AS ultima_data
FROM bcb_indicators
GROUP BY series_code, series_name
ORDER BY series_code;
```

## Idempotência
A pipeline foi construída para permitir reexecução segura.

Se a task de carga for executada novamente para a mesma data, os registros não são duplicados. O PostgreSQL aplica a regra de unicidade por `series_code` e `reference_date`, e o comando `ON CONFLICT DO UPDATE` atualiza os registros existentes quando necessário.

## Confiabilidade e tolerância a falhas

A etapa de extração HTTP utiliza uma sessão `requests` configurada com política de retry para falhas transitórias.

A implementação inclui:

- retry para erros HTTP temporários
- backoff entre novas tentativas
- timeouts separados para conexão e leitura
- propagação de exceções para que falhas sejam corretamente identificadas pelo Airflow

A carga no PostgreSQL também é idempotente por meio de `UPSERT`, permitindo reexecuções seguras sem duplicação de registros.

## Testes e CI
Os testes automatizados são desenvolvidos com `pytest` e estão organizados na pasta `tests/`.

A suíte cobre diferentes partes da pipeline, incluindo:

- validação dos dados
- comportamento da extração HTTP
- política de retry
- propagação de erros
- persistência e validação dos registros no PostgreSQL

O projeto também possui integração contínua com GitHub Actions.

A suíte de testes é executada automaticamente em pull requests direcionadas para a branch `master`.

## Status atual do projeto
Atualmente, a pipeline possui:

* coleta automatizada de séries da API SGS/BCB
* armazenamento dos dados brutos em JSON
* validação de estrutura e conteúdo dos arquivos
* normalização de datas e valores
* carga no PostgreSQL
* carga idempotente com `UPSERT`
* validação dos registros persistidos
* retry com backoff para falhas HTTP transitórias
* timeouts de conexão e leitura
* propagação de erros para o Airflow
* testes automatizados com `pytest`
* integração contínua com GitHub Actions
* execução das etapas em containers via `DockerOperator`
* orquestração com Apache Airflow
