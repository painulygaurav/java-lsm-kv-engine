# Mini LSM-Tree Storage Engine (Java)

A lightweight, persistent Key-Value storage engine built from scratch in Java based on the **Log-Structured Merge-Tree (LSM-Tree)** architecture—the same core design powering RocksDB, Apache Cassandra, and ScyllaDB.

## Why This Project?
Built to master database persistence internals: sequential vs. random disk I/O, crash recovery, immutable file formats, read/write amplification trade-offs, and concurrent background compaction.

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
git clone https://github.com/<your-username>/lsm-tree-storage-engine.git
cd lsm-tree-storage-engine
mvn clean test
```

## Benchmarks (To Be Updated)
| Workload | Ops/Sec | P99 Latency (ms) | Notes |
| :--- | :--- | :--- | :--- |
| Sequential Writes (1M keys) | TBD | TBD | With WAL fsync enabled |
| Random Reads (100K keys) | TBD | TBD | Before vs. After Bloom Filter |
