# Metadata-Driven Spark Ingestion & Optimization Platform

> **Current Sequence:** **Step 2 of 4** — Active build right after closing the Step 1 AI Evaluation gap.

## 🎯 Main Goal & Master Roadmap

**Target Role:** AI Engineer roles close to Data Platforms (e.g., Databricks-style Lakehouse + GenAI teams).  
**Daily Pace:** ~2 hrs/day (~14 hrs/week). Steps 1–3 typically take **~105–125 hrs (~7.5–9 weeks, or ~10–11 weeks with rest days)**.

| Order | Track / Repo | Est. Time (2 hrs/day) | Role in Portfolio |
| :--- | :--- | :--- | :--- |
| **1st** | **AI Evaluation & Tracing** *(MLflow + Ragas + DeepEval)* | ~20–24 hrs (~10–12 days) | Closes the remaining AI stack gap on existing RAG/LangGraph work |
| **2nd** | **`declarative-spark-platform`** *(⬅️ **This Repo**)* | ~36–42 hrs (~18–21 days) | Core Spark compute, DQ gates, tuning & distributed `rag_prep` |
| **3rd** | **`cdc-flink-iceberg-platform`** | ~48–60 hrs (~24–30 days) | Flagship live CDC → Iceberg → incremental RAG + MLflow eval bridge |
| **4th** | **`java-lsm-kv-engine`** *(Optional / Queued)* | ~35 hrs (~18 days) | Storage/persistence internals for DB-focused loops (ServiceNow-style) |

**When to Start Interviewing:**
* **After Steps 1 + 2 (~Week 5–6):** Apply to Applied AI / GenAI Engineer and data-heavy product roles.
* **After Step 3 (~Week 9):** Target top-choice Data + AI Platform roles (Databricks-style) with an end-to-end CDC-to-RAG + eval demo.
* **Step 4 (`java-lsm-kv-engine`):** Keep queued unless also interviewing for pure persistence/storage engineering teams.

**Cross-Cutting Glue Skills (Weave Across All Repos):**
* **Permissioned Retrieval:** Propagate user/department ACL tags into chunk metadata (Unity Catalog-style filtering).
* **Model Context Protocol (MCP):** Wrap retrieval or Iceberg/SQL queries as clean MCP tools for LangGraph agents.
* **Production Cost & Rate-Limit Controls:** Track token usage, span latency, and retry/rate-limit handling.
* **Bilingual Stack:** Stay sharp in **Python + SQL** (LangChain, LangGraph, MLflow, evals, PySpark) alongside **Java/Scala** (Spark internals, Flink).

<details>
<summary><strong>Step 1 Prerequisite Checklist: AI Evaluation & Tracing (Before Milestone 1)</strong></summary>

- [ ] **Retrieval metrics:** `Precision@K`, `Recall@K`, `MRR`, and `NDCG` on chunking/embedding outputs
- [ ] **Ragas:** Faithfulness, Answer Relevancy, Context Precision, and Context Recall
- [ ] **MLflow tracing & evals:** Instrument retriever with `@mlflow.trace(span_type="RETRIEVER")`, run `mlflow.genai.evaluate()` (`RetrievalRelevance`, `RetrievalSufficiency`, `RetrievalGroundedness`), build a custom judge (`make_judge()` / `@scorer`), and calibrate with `align()`
- [ ] **DeepEval (CI/CD):** Add `pytest`-style regression checks for prompt/chunk/model changes
- [ ] **LangGraph Agent evals:** Score tool selection, multi-step planning, and failure handling

</details>

---

## Why This Project?
Demonstrates platform-as-a-product engineering, deep Spark/JVM performance tuning, and how distributed batch compute feeds trustworthy, cost-efficient AI workloads: solving data skew, shuffle explosion, GC pauses, the small-files problem, and incremental RAG preprocessing.

## Required Skills
* **Scala or Java:** Writing clean, modular code and parsing YAML/JSON configs (Jackson or SnakeYAML).
* **Apache Spark DataFrame API:** Reading/writing Parquet/JSON, transformations (`select`, `filter`, `join`, `groupBy`), and lazy evaluation.
* **Spark Execution Internals:** Understanding Driver vs. Executors, Jobs, Stages, Tasks, shuffles, and reading the Spark UI.
* **SQL & Data Modeling:** Joins, aggregations, null handling, and columnar file formats (Parquet).
* **RAG Prep Fundamentals:** Content hashing (delta detection), metadata/ACL tagging, and noisy-extract filtering.
* **Build Tools & CLI:** Running local Spark jobs via SBT or Maven.

## Architecture Overview
* **Standard Ingestion Mode:** `pipeline.yaml -> Config Parser & Validator -> Spark Engine (DQ Checks + Skew/File Optimization) -> Target Parquet/Lakehouse + Audit/Lineage Log`
* **RAG Prep Mode:** `Raw Docs -> Extract Cleaning -> Content Hashing (Delta Check) + ACL Tagging -> Clean Metadata-Rich Parquet (Ready for Embedding)`

## Tech Stack
* **Language:** Scala 2.13 / Java
* **Compute Engine:** Apache Spark 3.5.x LTS (e.g., `3.5.10`) or Spark 4.3.x *(pin **Scala 2.13** up front—Spark 4.x drops Scala 2.12)*
* **Config Parsing:** Jackson / SnakeYAML
* **Build Tool:** SBT / Maven

## Implementation Roadmap
- [ ] **Milestone 1: Declarative Pipeline Runner**
  - [ ] Define `pipeline.yaml` schema (source, target, schema contract, DQ rules)
  - [ ] Build generic Spark runner that executes pipelines without custom code per dataset
  - [ ] Fail-fast schema validation and null/uniqueness quality gates
- [ ] **Milestone 2: Synthetic Pain-Point Generator**
  - [ ] Generate a 5–10GB heavily skewed dataset (80% of records on a single join key)
  - [ ] Generate a "small files" dataset (10,000+ tiny Parquet/JSON files)
- [ ] **Milestone 3: Performance Tuning & Optimization**
  - [ ] Implement automated key salting / Adaptive Query Execution (AQE) skew join tuning
  - [ ] Implement dynamic output coalescing to target optimal file sizes (128MB–256MB)
  - [ ] Write execution metrics (row counts, rejected rows, duration) to an audit table
- [ ] **Milestone 4: Spark UI Benchmarking**
  - [ ] Capture Spark UI DAGs, stage timelines, shuffle read/write, and GC time before and after optimizations
- [ ] **Milestone 5: Distributed RAG Prep Extension (`mode: rag_prep`)** *(~4–6 extra hrs)*
  - [ ] Compute content hashes per document/chunk for incremental delta detection (skip unchanged records)
  - [ ] Filter corrupted, duplicate, or empty text extracts before embedding
  - [ ] Propagate ACL/department metadata tags into output Parquet tables ready for vector indexing

## Example Pipeline Configs (`pipeline.yaml`)

**Standard Ingestion:**
```yaml
pipeline_name: orders_daily_ingestion
source:
  format: parquet
  path: data/raw/orders/
target:
  format: parquet
  path: data/curated/orders/
  target_file_size_mb: 128
quality_checks:
  not_null: [order_id, customer_id]
  unique: [order_id]
optimizations:
  handle_skew: true
  skew_join_key: customer_id
```

**RAG Prep Mode:**
```yaml
pipeline_name: knowledge_docs_rag_prep
mode: rag_prep
source:
  format: json
  path: data/raw/docs/
target:
  format: parquet
  path: data/curated/rag_chunks_ready/
rag_prep:
  hash_column: content_hash
  incremental_delta: true
  drop_empty_or_corrupt: true
  propagate_metadata: [doc_id, department_acl, updated_at]
```

## Getting Started
```bash
git clone https://github.com/<your-username>/declarative-spark-platform.git
cd declarative-spark-platform

# Run locally with Spark UI available at http://localhost:4040
sbt "run --config configs/orders_pipeline.yaml"
```

## Optimization Benchmarks (To Be Updated)
| Scenario | Baseline Runtime | Optimized Runtime | Shuffle Read/Write | Output File Count |
| :--- | :--- | :--- | :--- | :--- |
| 10GB Skewed Join | TBD | TBD | TBD | TBD |
| 10,000 Small Files Ingestion | TBD | TBD | TBD | TBD |
| RAG Prep Delta Run (10% changed docs) | TBD | TBD | TBD | TBD |
