# Plataforma de Data & AI (Data Foundation) — Estudo de Caso (Setor Financeiro)

> **Curso:** MBA Cloud Architecture  
> **Disciplina:** Estrutura de Dados e IA  
> **Cenário:** Empresa financeira tradicional com Oracle, SQL Server, SAP, Salesforce e dados semi/não estruturados (logs, áudios, vídeos, documentos).

---

## 1) Visão Geral e Premissas

**Objetivo:** implementar uma plataforma de dados em nuvem para ampliar a capacidade analítica e acelerar casos de uso de IA, com governança, segurança e custos sob controle.

**Premissas (ajustáveis):**
- **Compliance:** LGPD e, quando aplicável, PCI-DSS; trilhas de auditoria e retenção regulatória.  
- **Volume inicial:** ~20 TB históricos + ~2 TB/mês incremental (dados tabulares e não estruturados).  
- **SLA/latência:** 99,9% para camadas analíticas; **near-real-time** de 5–15 min para painéis críticos; inferência online <200 ms p95 quando aplicável.  
- **Perfis:** 150 analistas/engenheiros, 20 cientistas de dados, 10 squads de produto.  
- **Integrações:** SAP, Salesforce, Oracle, SQL Server, arquivos (CSV/JSON/TXT), logs, áudios, vídeos.  
- **Cloud alvo:** **AWS** (com equivalências multicloud na Seção 11).

---

## 2) Arquitetura de Referência — Componentes (AWS)

**Pilares e componentes:**
- **Ingestão & Orquestração:** *AWS DMS* (CDC para Oracle/SQL Server), *AWS Glue Jobs/Workflows*, *AWS Lambda* (pré-processamento), *Amazon Kinesis/MSK Serverless* (streaming), *Amazon EventBridge* (agenda/eventos), *AWS Step Functions* (fluxos).  
- **Lakehouse:** *Amazon S3* organizado por **Medalhão (Bronze/Silver/Gold)** usando **Parquet** e **Delta/Hudi/Iceberg**.  
- **Governança & Segurança:** *AWS Glue Data Catalog*, *AWS Lake Formation* (permissões por coluna/linha), *AWS KMS*, *AWS IAM/SSO*.  
- **Analytics & BI:** *Amazon Athena*, *Amazon Redshift Serverless*, *Amazon QuickSight*.  
- **MLOps & IA:** *Amazon SageMaker* (Studio, Processing, Training, Pipelines, Feature Store, Model Registry, Model Monitor).  
- **Observabilidade & FinOps:** *Amazon CloudWatch* (métricas/logs), *AWS Cost Explorer/Budgets*.

### 2.1 Diagrama — Master (End-to-end)

![Fluxo Ponta a Ponta](fluxo_ponta_a_ponta.svg)

### 2.2 Diagrama — Pipeline de Ingestão & Medalhão (L2)

![Pipeline de Ingestão](pipeline_de_ingestao.svg)

### 2.3 Diagrama — Visão Executiva (L1)

![Visão Executiva](visao_executiva.svg)

---

## 3) Fluxos de Carga (ETL/Ingestão)

### 3.1 Batch (Legados)
- **Extração:** Oracle/SQL Server via **DMS (CDC)** ou JDBC (Glue); SAP via conectores/ODP; Salesforce via APIs (bulk).  
- **Bronze:** S3 (raw), **Parquet/Delta**, particionado por data/source; versionamento/time travel.  
- **Silver:** limpeza, normalização, deduplicação; **PII** com hashing/tokenização; schema evolution.  
- **Gold:** data marts por domínio (Cliente, Conta, Transação), KPIs e contratos de dados.

### 3.2 Streaming / Near-Real-Time
- Eventos → **Kinesis/MSK Serverless** → **Lambda/Glue Streaming** → **S3 Bronze (Delta)**.  
- Agregações por janela → **Silver** → **Gold** → **Redshift/QuickSight** e **Feature Store** (para IA).

### 3.3 Não estruturados
- **Áudio:** S3 → **Transcribe** → **Comprehend**; metadados no **Glue**.  
- **Vídeo:** S3 + **Rekognition** (detecções/frames) → indexados para busca/analytics.  
- **Documentos:** **Textract** (OCR/ICR) → normalização → **Silver**.

### 3.4 Orquestração & Observabilidade
- **EventBridge** (gatilhos) + **Step Functions** (fluxos) + **Lambda** (tarefas leves).  
- **CloudWatch** (métricas/alarmes), DLQs (EventBridge/SQS).  
- **Data Quality**: **Deequ/Great Expectations** com “quarentena” (S3) para falhas.

---

## 4) Arquitetura Medalhão (Bronze/Silver/Gold)

- **Bronze (Raw):** dado no formato original, append-only, particionado, compressão, CDC/versionamento.  
- **Silver (Curado):** padronização de tipos, dedup, chaves de negócio, PII tratada; **qualidade garantida**.  
- **Gold (Consumo):** **produtos de dados** por domínio, SLAs/contratos, esquemas otimizados para BI/ML.

**Formato recomendado:** **Delta Lake** (ACID, merges/CDC, time travel) — alternativas: **Apache Hudi/Iceberg**.

---

## 5) Use Cases de Machine Learning (1.d)

### 5.1 Catálogo de use cases
| # | Use case | Objetivo de Negócio | Dados principais | Inferência | Latência alvo | Métricas |
|---|---|---|---|---|---|---|
| 1 | **Detecção de Fraude** | Reduzir chargeback e perdas | Transações, device, localização, histórico | Online + batch | 30–80 ms | AUC, FPR, custo evitado |
| 2 | **AML (Anti-Money Laundering)** | Cumprir Lei 9.613/COAF | Movimentações, grafos de relação, perfis | Near-real + batch | 1–5 min | Recall, yield de alertas |
| 3 | **Risco de Crédito (PD/LGD/EAD)** | Maximizar aprovação com risco controlado | Demografia, bureaus, comportamento | Online + batch | 80–200 ms | KS, Gini, PSI |
| 4 | **Churn/Propensão a Saída** | Retenção e LTV | CRM, uso de app, NPS | Batch + triggers | N/A | AUC, lift, redução churn |
| 5 | **Next Best Offer (NBO)** | Aumentar conversão | Histórico, contexto, canal | Online/near-real | 100–200 ms | CTR, CVR, uplift |
| 6 | **NLP em Call Center** | Reduzir TMA e elevar CSAT | Áudio→texto→NLP | Batch pós-chamada | 5–15 min | Sentimento, TMA, CSAT |
| 7 | **KYC/KYB Automático** | Onboarding mais rápido/seguro | Documentos/imagens | Near-real | 1–2 min | SLA, acurácia OCR |
| 8 | **Previsão de Caixa/Liquidez** | Apoio à tesouraria | Saldos/fluxos | Batch intradiário | 15–30 min | MAPE, RMSE |

### 5.2 Componentes de nuvem por use case (AWS)
- **Fraude:** S3, **SageMaker Feature Store**, **SageMaker Pipelines**, **Endpoints** (real-time), **Model Monitor**, **API Gateway + Lambda**, CloudWatch.  
- **AML:** S3 + (opcional) **Amazon Neptune** (grafos), **EMR/Glue** (ETL), **SageMaker** (IForest/Autoencoder/GNN), **SNS/SQS** (alertas), **QuickSight** (analista).  
- **Crédito:** **SageMaker Pipelines/Clarify** (bias & explainability), **Model Registry**, **Hosting** (p95 <200 ms).  
- **Churn:** **SageMaker Processing** (coortes), scoring batch em **Redshift**/**Gold**, ativação via **Amazon Pinpoint**/**Salesforce**.  
- **NBO:** **SageMaker** (FM/DeepFM) ou **Amazon Personalize**; cache **ElastiCache** (opcional).  
- **Call Center (NLP):** **Transcribe** → **Comprehend** → S3/Glue; consulta **Athena/Redshift**; PII redaction + **KMS**.  
- **KYC/KYB:** **Textract** (OCR), regras + modelo; **Step Functions**; **SQS** (revisão humana); **Lake Formation** (governança).  
- **Caixa/Liquidez:** **SageMaker** (DeepAR/Prophet/XGBoost) → **Gold/Redshift**; alarmes **CloudWatch** quando fora da banda.

### 5.3 Padrões transversais de MLOps
- **Feature Store** consistente (offline/online).  
- **SageMaker Pipelines + Model Registry + Model Monitor + Clarify**.  
- **Infra como código** (CloudFormation/SAM/Terraform).  
- **Observabilidade** (CloudWatch/X-Ray) e **A/B** quando aplicável.  
- **Privacidade**: tokenização/mascaramento PII, KMS, IAM; **Lake Formation** para RBAC fino.

---

## 6) DataOps e MLOps — Por que importam

**DataOps:** IaC; orquestração (EventBridge/Step Functions); qualidade (Great Expectations/Deequ) como gate; observabilidade de pipelines; schema evolution com contratos; esteiras de CI/CD de dados.  
**MLOps:** pipelines com aprovação; versionamento de dataset/feature/modelo; monitoramento de drift; **re-treino automatizado** por desvio de performance; **Clarify** para fairness/explainability; **governança** de uso de modelos.

---

## 7) FinOps — Estimativa Mensal (ordem de grandeza)

| Bloco | Estimativa (R$ / mês) | Observações |
|---|---:|---|
| **S3 (armazenamento + GET/PUT)** | 3.000–5.000 | Tierização (IA/Glacier), compressão |
| **Glue/EMR/Databricks** | 15.000–35.000 | ETL Spark, picos/job-time |
| **Athena (scan)** | 2.000–6.000 | Partições, Parquet/Delta |
| **Redshift Serverless** | 15.000–30.000 | WU elástico, pausa horária |
| **QuickSight** | 6.000–12.000 | SPICE, authors/readers |
| **SageMaker** | 8.000–15.000 | Train + Hosting + Monitor |
| **Total estimado** | **50.000–100.000** | Ajustar com volumes reais |

**Guardrails práticos:**  
- **Formato/partição:** Parquet/Delta, partições por `dt=YYYY-MM-DD`, compactação 128–512 MB.  
- **Catálogo único** (Glue) e **governança** (Lake Formation).  
- **Auto scale/auto stop** (Redshift, EMR, endpoints de inferência).  
- **SPICE/materializações** para reduzir scans.  
- **Budgets/alerts** por domínio/produto; **chargeback/showback**.  
- **Savings Plans/RI** para cargas previsíveis.

---

## 8) Boas Práticas (Guia)

1. **Security & Privacy by design:** KMS, IAM/SSO, Lake Formation (row/column-level), mascaramento/tokenização PII.  
2. **Data Quality como contrato:** testes automáticos (Great Expectations/Deequ), *quarantine* e *SLAs* de dados.  
3. **Padrões abertos:** Parquet + Delta/Hudi/Iceberg; evita lock-in e facilita auditoria (time travel).  
4. **Pipelines idempotentes e CDC:** *upserts* via `MERGE`, versionamento, *schema evolution*.  
5. **Observabilidade ponta a ponta:** métricas de frescor, completude, custo e uso; rastreabilidade/lineage.  
6. **Produtos de dados (Gold):** dono de domínio, SLOs, catálogo claro, *self-service* governado.  
7. **MLOps sério:** Feature Store, Registry, Monitor, Clarify; *shadow/A-B* antes de **go-live**.  
8. **FinOps contínuo:** budgets, SPICE, auto stop, materializações, tierização S3, *right-sizing* de endpoints.

---

## 9) Estratégia de Plataforma (IaaS vs PaaS/Serverless vs SaaS)

### 9.1 Tabela comparativa
| Critério | **Opção 1 — IaaS (faça tudo)** | **Opção 2 — PaaS/Serverless (provedor)** | **Opção 3 — SaaS Multicloud (Snowflake/Fabric/… )** |
|---|---|---|---|
| Time-to-value | Lento (instalar/operar) | Rápido (serviços prontos) | Muito rápido |
| Operação | Alta (patch/HA/scaling) | Moderada/baixa | Baixíssima |
| TCO | Alto por equipe/overhead | Bom custo/benefício | Pode escalar caro |
| Elasticidade | Manual, você orquestra | Nativa (auto scale) | Nativa (automática) |
| Governança/Sec | Flexível, trabalhosa | Nativa (LF/KMS/IAM) | Forte, modelo próprio |
| Integração legado | Por conta própria | DMS/ADF/Dataflow etc. | Boas opções tabulares |
| Não estruturados | Você integra | Nativo (Transcribe/Rekognition/Textract) | Varia |
| ML/AI nativo | Instala (Kubeflow/MLflow) | Completo (SageMaker/Vertex/AzureML) | Varia |
| Lock‑in | Baixo; manter é caro | Médio (serviços nativos) | Alto |
| Customização | Máxima | Boa | Limitada |
| Compliance | Depende de você | Controles prontos | Controles prontos |
| Habilidade | SRE/Data Platform forte | Eng. de dados + cloud | Analistas/engenheiros leves |
| Risco execução | Alto | Moderado/baixo | Baixo (lock-in/custos) |

**Decisão adotada (como arquiteto do projeto):** **Opção 2 — PaaS/Serverless** como base (lakehouse em S3 + Delta/Hudi/Iceberg; ingestão gerenciada; governança nativa; MLOps gerenciado), mantendo **SaaS pontual** quando gerar ROI claro (ex.: *Snowflake* para workload SQL elástico, *Databricks* para colaboração Spark).

**Motivações:** integração nativa com legados e não estruturados; segurança/compliance prontas; *time-to-value* curto para BI/ML; custo elástico; lock-in mitigado por formatos abertos e contratos de dados; operação simplificada para focar produto/valor.

---

## 10) Roadmap de Implementação

1. **Fase 0 — Fundações:** landing zone, VPC, IAM/SSO, KMS; Glue Catalog + Lake Formation; budgets e tags de custo.  
2. **Fase 1 — Ingestão Core:** DMS para Oracle/SQL Server; SAP/Salesforce; Bronze; qualidade inicial e *quarantine*.  
3. **Fase 2 — Silver & Gold:** padronização/PII/dedup; data marts por domínio; primeiros painéis no QuickSight.  
4. **Fase 3 — ML Pilotos:** churn e fraude; Feature Store; endpoints realtime; monitoramento de drift.  
5. **Fase 4 — Escala & Mesh:** produtos de dados por domínio, chargeback, catálogo self-service; otimizações FinOps.

---

## 11) Mapeamento Multicloud (equivalências rápidas)

| Capacidade | AWS | Azure | GCP | SaaS |
|---|---|---|---|---|
| Data Lake | S3 | ADLS Gen2 | GCS | — |
| ETL batch | Glue | ADF/Synapse | Dataflow/Dataproc | dbt Cloud |
| Streaming | Kinesis/MSK Serverless | Event Hubs/Stream Analytics | Pub/Sub/Dataflow | Confluent Cloud |
| Catálogo | Glue + Lake Formation | Purview | Data Catalog + Dataplex | Unity Catalog (DBX) |
| Warehouse | Redshift | Synapse | BigQuery | Snowflake/Fabric |
| BI | QuickSight | Power BI | Looker | Tableau |
| ML | SageMaker | Azure ML | Vertex AI | Databricks ML/Snowflake ML |
| Orquestração | EventBridge/Step Functions | Data Factory | Cloud Composer | Airflow Cloud/DBX Jobs |

---

## 12) Riscos & Mitigações

- **Custo crescente:** *budgets* + alerts, partições/caching, SPICE/materializações, pause/stop automáticos.  
- **Qualidade/lineage fracos:** Great Expectations/Deequ como gate, lineage e métricas obrigatórias.  
- **Lock-in:** formatos abertos (Parquet/Delta/Iceberg), modularidade, abstrações; *exit plan*.  
- **Segurança/Privacidade:** tokenização PII, criptografia KMS, RBAC (LF/IAM), *least privilege*, auditorias.  
- **Escalabilidade de times:** *enablement* e *guardrails* (templates, IaC, padrões de nome/partição).

---

## 13) Apêndice — Padrões de Nomenclatura e Particionamento

- **S3:** `s3://datalake-{ambiente}/{dominio}/{camada}/{tabela}/dt=YYYY-MM-DD/`  
- **Catálogo:** `dominio__camada__tabela` (tags: `PII=SIM|NAO`, `sensibilidade=ALTA|MEDIA|BAIXA`).  
- **Arquivos:** Parquet snappy, 128–512 MB; *small files compaction* diário; *retention policies* por camada.

---

**Autor:** Sandro (MBA Cloud Architecture) — Estratégia escolhida: **PaaS/Serverless** com *lakehouse* em S3 e MLOps gerenciado (SageMaker).

