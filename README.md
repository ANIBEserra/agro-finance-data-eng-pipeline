Proposed Project Structure
```
gcp-b3-data-pipeline/
├── .github/
│   └── workflows/
│       ├── terraform-deploy.yml             # CI/CD para automação da Infraestrutura
│       └── app-deploy.yml                   # CI/CD para build de containers e funções
├── .venv/                                   # Ambiente virtual Python (Ignorado no Git)
├── data/                                    # Dados locais simulados (Ignorado no Git)
│   ├── 01_raw/
│   ├── 02_silver/
│   └── 03_gold/
├── docs/
│   └── architecture.svg                     # Diagrama de arquitetura oficial do projeto
├── notebooks/
│   ├── 01_eda_commodities.ipynb             # Análise exploratória de dados (EDA) para commodities
│   ├── 02_eda_api_extraction.ipynb          # Análise exploratória e chamadas de API
│   └── 03_silver_transformation.ipynb       # Prototipagem da camada Silver
├── sql/                                     # Transformações analíticas dentro do Data Warehouse
│   └── gold_layer.sql                       # Queries SQL para modelagem Star Schema / Snowflake
├── src/
│   ├── ingestion/                           # Extrator (Cloud Run Function)
│   │   ├── main.py                          # Script Python para consumo da API B3
│   │   └── requirements.txt                 # Dependências (requests, google-cloud-storage)
│   └── transformation/                      # Processador (Cloud Run Container)
│       ├── Dockerfile                       # Imagem do ambiente de processamento
│       ├── transform.py                     # Script em Polars/DuckDB para Silver
│       └── requirements.txt                 # Dependências (polars, duckdb, google-cloud-bigquery)
├── terraform/                               # Infraestrutura como Código (IaC)
│   ├── main.tf                              # Configuração do Provider GCP e Backend
│   ├── variables.tf                         # Variáveis globais (project_id, region, etc.)
│   ├── terraform.tfvars.example             # Exemplo de preenchimento das variáveis
│   ├── outputs.tf                           # Outputs dos recursos criados
│   ├── storage.tf                           # Bucket GCS (Raw Layer)
│   ├── bigquery.tf                          # Datasets e Tabelas no BigQuery (Silver e Gold)
│   ├── functions.tf                         # Provisionamento da Cloud Run Function
│   ├── cloud_run.tf                         # Provisionamento do Cloud Run (ETL)
│   ├── workflows.tf                         # Cloud Workflows e Cloud Scheduler
│   └── iam.tf                               # Service Accounts e Permissões de Segurança
├── .gitignore                               # Exclusão de .tfstate, credenciais, venv, data/ e notebooks temporários
└── README.md                                # Documentação completa do projeto

```

## 🛡️ Governança de Dados (DAMA-DMBOK Framework)

Este projeto foi desenhado sob as diretrizes do **DAMA-DMBOK**, garantindo rastreabilidade, imutabilidade, segurança e auditoria automatizada em todas as etapas da Arquitetura Medalhão.

### 📌 Matriz de Governança por Camada


| Camada Medalhão | Pilar DAMA | Prática de Governança | Implementação Técnica no GCP |
| :--- | :--- | :--- | :--- |
| **Raw (Landing)** | **Segurança** | Access Control & Least Privilege | IAM Roles dedicadas via Terraform e bucket totalmente privado sem acesso humano direto |
| **Raw (Landing)** | **Retenção & Custódia** | Imutabilidade de Arquivo (WORM) | `retention_policy` no GCS para impedir gravação destrutiva ou alteração acidental |
| **Raw (Landing)** | **Metadados** | Operational & Technical Lineage | Encapsulamento de envelope `_metadata` (UTC extraction timestamp, source, `record_count`) |
| **Raw (Landing)** | **Ciclo de Vida** | Lifecycle Management | Regras de transição automática do GCS para armazenamento frio (Nearline/Coldline) |
| **Raw (Landing)** | **Qualidade** | Isolation & Handling | Tratamento de falhas de API com desvio de payloads corrompidos para subdiretório `/quarantine` |
| **Silver** | **Qualidade & Conformidade**| Schema Enforcement & Cleaning | Tipagem rigorosa com Polars/DuckDB, sanitização de nulos e conversão explícita de tipos de dados |
| **Silver** | **Linhagem (Lineage)** | Technical Traceability | Injeção obrigatória das colunas auditáveis `_ingested_at` e `_source_file` em cada tabela |
| **Gold** | **Governança de Negócio** | Data Catalog & Business Rules | Modelagem em Star Schema no BigQuery, regras de agregação padronizadas e documentação no catálogo |
---

### 📦 Padrão do Envelope de Metadados (Camada Raw)

Cada arquivo bruto gravado no Data Lake segue o padrão de **Envelope de Ingestão**, separando os dados de controle técnico dos dados de negócio originais:

```json
{
  "_metadata": {
    "extracted_at_utc": "2026-08-31T14:22:36Z",
    "source_system": "API_BACEN_SGS",
    "indicator_code": 11,
    "indicator_name": "selic",
    "classification": "PUBLIC",
    "record_count": 500,
    "pipeline_version": "1.0.0"
  },
  "payload": [
    {
      "data": "02/01/2024",
      "valor": "0.043739"
    }
  ]
}