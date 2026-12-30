# Persistent LSM-Tree Key-Value Storage Engine (Java)

> **Current Sequence:** **Step 4 of 4 (Optional / Queued)** — High value for pure Persistence/Database Platform loops (e.g., ServiceNow-style). Do **not** block Steps 1–3 on this repo when targeting Databricks-style AI + Data Platform roles. *(If needed later on a tight clock, a lean ~12 hr core build covering WAL + MemTable + SSTable + Bloom filter captures most interview value; the full concurrent compaction version takes ~35 hrs.)*

## 🎯 Main Goal & Master Roadmap

**Target Role:** AI Engineer roles close to Data Platforms (e.g., Databricks-style Lakehouse + GenAI teams).  
**Daily Pace:** ~2 hrs/day (~14 hrs/week). Steps 1–3 typically take **~105–125 hrs (~7.5–9 weeks, or ~10–11 weeks with rest days)**.

| Order | Track / Repo | Est. Time (2 hrs/day) | Role in Portfolio |
| :--- | :--- | :--- | :--- |
| **1st** | **AI Evaluation & Tracing** *(MLflow + Ragas + DeepEval)* | ~20–24 hrs (~10–12 days) | Closes the remaining AI stack gap on existing RAG/LangGraph work |
| **2nd** | **`declarative-spark-platform`** | ~36–42 hrs (~18–21 days) | Core Spark compute, DQ gates, tuning & distributed `rag_prep` |
| **3rd** | **`cdc-flink-iceberg-platform`** | ~48–60 hrs (~24–30 days) | Flagship live CDC → Iceberg → incremental RAG + MLflow eval bridge |
| **4th** | **`java-lsm-kv-engine`** *(⬅️ **This Repo — Optional**)* | ~35 hrs (~18 days) | Storage/persistence internals for DB-focused loops (ServiceNow-style) |

**When to Start Interviewing:**
* **After Steps 1 + 2 (~Week 5–6):** Apply to Applied AI / GenAI Engineer and data-heavy product roles.
* **After Step 3 (~Week 9):** Target top-choice Data + AI Platform roles (Databricks-style) with an end-to-end CDC-to-RAG + eval demo.
* **Step 4 (`java-lsm-kv-engine`):** Pull off the shelf when targeting persistence, database-kernel, or heavy JVM concurrency engineering rounds.

**Cross-Cutting Glue Skills (Weave Across Active AI + Data Repos):**
* **Permissioned Retrieval:** Propagate user/department ACL tags into chunk metadata (Unity Catalog-style filtering).
* **Model Context Protocol (MCP):** Wrap retrieval or Iceberg/SQL queries as clean MCP tools for LangGraph agents.
* **Production Cost & Rate-Limit Controls:** Track token usage, span latency, and retry/rate-limit handling.
* **Bilingual Stack:** Stay sharp in **Python + SQL** (LangChain, LangGraph, MLflow, evals, PySpark) alongside **Java/Scala** (Spark internals, Flink).

<details>
<summary><strong>Step 1 Prerequisite Checklist: AI Evaluation & Tracing (Primary AI Track)</strong></summary>

- [ ] **Retrieval metrics:** `Precision@K`, `Recall@K`, `MRR`, and `NDCG` on chunking/embedding outputs
- [ ] **Ragas:** Faithfulness, Answer Relevancy, Context Precision, and Context Recall
- [ ] **MLflow tracing & evals:** Instrument retriever with `@mlflow.trace(span_type="RETRIEVER")`, run `mlflow.genai.evaluate()` (`RetrievalRelevance`, `RetrievalSufficiency`, `RetrievalGroundedness`), build a custom judge (`make_judge()` / `@scorer`), and calibrate with `align()`
- [ ] **DeepEval (CI/CD):** Add `pytest`-style regression checks for prompt/chunk/model changes
- [ ] **LangGraph Agent evals:** Score tool selection, multi-step planning, and failure handling

</details>

---

## Why This Project?
A lightweight, persistent Key-Value storage engine built from scratch in Java based on the **Log-Structured Merge-Tree (LSM-Tree)** architecture—the same core design powering RocksDB, Apache Cassandra, and ScyllaDB. Built to master database persistence internals: sequential vs. random disk I/O, crash recovery, immutable file formats, read/write amplification trade-offs, and concurrent background compaction.

## Required Skills
* **Core Java:** OOP, Collections (`TreeMap`, `ConcurrentSkipListMap`), and Maven/Gradle.
* **Java File I/O:** Reading and writing raw bytes with `FileChannel`, `RandomAccessFile`, and `ByteBuffer`.
* **Concurrency Basics:** Thread safety using `ReentrantReadWriteLock` or `synchronized` blocks for background compaction.
* **Data Structures:** Sorted maps, binary search, and probabilistic structures (Bloom Filters).
* **Git & CLI:** Basic version control and running tests from the terminal.

## Architecture Overview
1. **Write Path:** `Client -> Write-Ahead Log (WAL) -> MemTable (in-memory sorted map)`
2. **Flush Path:** When `MemTable` exceeds threshold -> Flush to immutable `SSTable` on disk -> Truncate WAL.
3. **Read Path:** `MemTable -> Bloom Filters -> Sparse Index -> SSTables (newest to oldest)`
4. **Compaction:** Background thread merges overlapping SSTables, drops obsolete values/tombstones, and reclaims disk space.

## Tech Stack
* **Language:** Java 17+
* **Build Tool:** Maven / Gradle
* **Core APIs:** `java.nio.channels.FileChannel`, `ByteBuffer`, `ConcurrentSkipListMap`, `ReentrantReadWriteLock`
* **Testing:** JUnit 5

## Implementation Roadmap
- [ ] **Milestone 1: WAL & MemTable**
  - [ ] Implement `put(byte[] key, byte[] value)` and `get(byte[] key)`
  - [ ] Append-only Write-Ahead Log (WAL) with CRC32 checksums
  - [ ] Startup crash recovery by replaying the WAL
- [ ] **Milestone 2: SSTable Flushing**
  - [ ] Flush sorted `MemTable` entries to immutable disk files (`sstable_<id>.db`)
  - [ ] Implement binary encoding (key length, value length, key bytes, value bytes)
  - [ ] Multi-file read path (newest SSTable first)
- [ ] **Milestone 3: Read Optimizations & Deletes**
  - [ ] Tombstone markers for `delete(byte[] key)`
  - [ ] In-memory Sparse Index for binary-search-like disk seeks
  - [ ] Bloom Filter per SSTable to skip unnecessary disk reads
- [ ] **Milestone 4: Compaction & Concurrency**
  - [ ] Background compaction thread (Size-Tiered or Leveled)
  - [ ] Thread-safe reads/writes during flushes and compaction

## Getting Started
```bash
git clone https://github.com/<your-username>/java-lsm-kv-engine.git
cd java-lsm-kv-engine
mvn clean test
```

## Benchmarks (To Be Updated)
| Workload | Ops/Sec | P99 Latency (ms) | Observations |
| :--- | :--- | :--- | :--- |
| Sequential Writes (1M keys) | TBD | TBD | With WAL fsync enabled |
| Random Reads (100K keys) | TBD | TBD | Before vs. After Bloom Filter |
