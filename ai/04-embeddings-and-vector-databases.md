# 🧲 04. Embeddings & Vector Databases

> **Aligned with [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)** — **Part 1** teaches dense & sparse embeddings, similarity metrics, Matryoshka representations, ANN indexing internals (**HNSW**, **IVFFlat**, **PQ**), and vector databases (**pgvector**, **Qdrant**, **Pinecone**, **Chroma**). **Part 2** tests your understanding with 10 interview questions.

---

## 📑 Table of Contents

- [Part 1: Learn the Topic](#-part-1-learn-the-topic)
  - [1. What Are Embeddings? (Dense vs Sparse Representations)](#1-what-are-embeddings-dense-vs-sparse-representations)
  - [2. Similarity Metrics (Cosine, Dot Product, Euclidean L2)](#2-similarity-metrics-cosine-dot-product-euclidean-l2)
  - [3. Matryoshka Embeddings (MRL) & Asymmetric Search](#3-matryoshka-embeddings-mrl--asymmetric-search)
  - [4. Vector Indexing Algorithms (Flat, IVFFlat, HNSW, PQ)](#4-vector-indexing-algorithms-flat-ivfflat-hnsw-pq)
  - [5. Vector Database Landscape & Metadata Filtering](#5-vector-database-landscape--metadata-filtering)
- [Part 2: Interview & Practice Questions (Q01–Q10)](#-part-2-interview--practice-questions-q01q10)

---

# 📖 Part 1: Learn the Topic

## 1. What Are Embeddings? (Dense vs Sparse Representations)

An **embedding** maps unstructured data (text, images, audio) into a fixed-length numerical vector $\mathbf{v} \in \mathbb{R}^d$ (typically $d = 384, 768, 1536,$ or $3072$) where **semantic similarity corresponds to geometric proximity**.

- **Dense Embeddings** (e.g., `text-embedding-3-small`, `BAAI/bge-large-en-v1.5`, `voyage-3`): Every dimension is a continuous float. Captures synonyms and conceptual meaning (*"car crash"* $\approx$ *"automobile accident"*), even with zero exact word overlap.
- **Sparse Embeddings** (**BM25**, **SPLADE**): High-dimensional vectors where almost all entries are `0`, matching exact tokens, rare SKUs (`ERR_504_PG`), product IDs, and acronyms where dense models often blur details.

#### Example: Generating Embeddings & Computing Cosine Similarity in Python
```python
import numpy as np
from openai import OpenAI

client = OpenAI()

def embed(texts: list[str]) -> np.ndarray:
    res = client.embeddings.create(model="text-embedding-3-small", input=texts)
    return np.array([item.embedding for item in res.data], dtype=np.float32)

vecs = embed(["Resetting PostgreSQL password", "Postgres user credential recovery", "Banana bread recipe"])
# OpenAI embeddings are unit-normalized (norm = 1), so dot product == cosine similarity
print("Sim(0,1):", float(np.dot(vecs[0], vecs[1])))  # High (~0.75+)
print("Sim(0,2):", float(np.dot(vecs[0], vecs[2])))  # Low (~0.10)
```

---

## 2. Similarity Metrics (Cosine, Dot Product, Euclidean L2)

| Metric | Formula | When to Use |
| :--- | :--- | :--- |
| **Cosine Similarity** | $\frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|}$ | Default for text embeddings; measures angle regardless of vector magnitude |
| **Dot Product (Inner Product)** | $\mathbf{a} \cdot \mathbf{b}$ | Fastest in SIMD/CPU! Identical ranking to Cosine when vectors are **unit-normalized** ($\|\mathbf{v}\|=1$) |
| **Euclidean Distance ($L_2$)** | $\|\mathbf{a} - \mathbf{b}\|_2$ | When vector magnitude carries meaning; monotonic with Cosine for unit-normalized vectors |

---

## 3. Matryoshka Embeddings (MRL) & Asymmetric Search

1. **Matryoshka Representation Learning (MRL)**:
   - Modern models (`text-embedding-3-small/large`, `nomic-embed-text-v1.5`) pack the most important semantic information into the **earlier dimensions**.
   - You can slice a 3072-dim vector down to 512 or 256 dims (`dimensions=512` + re-normalize) for **6x smaller RAM/storage** and faster ANN search with only ~1%–3% recall drop!
2. **Asymmetric Query vs Document Prefixes**:
   - Search queries are short (*"refund policy"*) while indexed chunks are long paragraphs. Models like `BGE` or `E5` require prefixes (`"query: ..."` vs `"passage: ..."`) or `input_type="search_query"` vs `"search_document"` (Cohere/Voyage) for optimal retrieval.

---

## 4. Vector Indexing Algorithms (Flat, IVFFlat, HNSW, PQ)

Comparing a query vector against 10 million stored vectors exhaustively (**Exact / Flat Search**, $O(N \cdot d)$) is too slow. Vector DBs use **Approximate Nearest Neighbor (ANN)** indexes trading tiny recall loss for millisecond latency:

| Index Type | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Flat (Exact)** | Brute-force scan of every vector | 100% recall, zero index build time | $O(N)$ latency; unusable past ~100K vectors |
| **IVFFlat (Inverted File)** | Clusters vectors via $k$-means into $C$ Voronoi cells (`lists`); searches only `probes` nearest cells | Low RAM usage, fast build | Needs representative data before training clusters; lower recall on skewed data |
| **HNSW (Hierarchical Navigable Small World)** | Multi-layer proximity graph: sparse express layers at top, dense local layer at bottom | Industry standard: **95%–99% recall at $<10\text{ms}$**; supports incremental inserts | **High RAM footprint** (stores graph edges + vectors in memory) |
| **Product Quantization (PQ) / Binary Quantization** | Compresses float32 sub-vectors into compact 1-byte codes or 1-bit flags | Cuts RAM by **4x–32x** | Lower raw recall $\rightarrow$ pair with **oversampling + full-precision rescoring** |

---

## 5. Vector Database Landscape & Metadata Filtering

| Database | Strengths | Typical Fit |
| :--- | :--- | :--- |
| **pgvector / pgvectorscale** | Lives inside existing **PostgreSQL**; ACID transactions, JOINs, SQL `WHERE` filters, HNSW & DiskANN | Most startups & production apps already on Postgres ($<10\text{M}$–$50\text{M}$ vectors) |
| **Qdrant** | Rust-based, ultra-fast filtered HNSW (payload indexes), native sparse+dense hybrid, binary quantization | Dedicated high-QPS semantic + metadata filtering workloads |
| **Pinecone** | Fully managed serverless scaling, namespaces for multi-tenancy | Zero-ops managed SaaS teams |
| **Chroma** | Lightweight Python/JS developer ergonomics, embedded local mode | Local prototyping, unit tests, small apps |
| **Milvus / Weaviate** | Distributed horizontal sharding, billion-scale clusters | Enterprise billion-vector deployments |

**Pre-Filtering vs Post-Filtering Trap**:
- **Post-filtering** runs ANN top-10 first, then applies `WHERE tenant_id = 'acme'`. If only 1% of chunks belong to `acme`, you might return **0 results**!
- **Pre-filtering** (bitmap/inverted payload index inside HNSW, as in Qdrant / pgvector iterative scans) evaluates the filter *during* graph traversal so top-$k$ always returns $k$ valid matches.

#### Example: PostgreSQL `pgvector` HNSW Schema & Hybrid Filter Query
```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE doc_chunks (
  id BIGSERIAL PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  content TEXT NOT NULL,
  embedding VECTOR(1536) NOT NULL
);

-- HNSW index using cosine distance operator (<=>)
CREATE INDEX idx_chunks_embedding_hnsw
  ON doc_chunks USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

CREATE INDEX idx_chunks_tenant ON doc_chunks (tenant_id);

-- Query top 5 nearest chunks for a specific tenant
SELECT id, content, 1 - (embedding <=> $1::vector) AS similarity
FROM doc_chunks
WHERE tenant_id = $2
ORDER BY embedding <=> $1::vector
LIMIT 5;
```

---

# 🎯 Part 2: Interview & Practice Questions (Q01–Q10)

### Q01. Why can't you mix embeddings from two different models (or dimensions) in the same vector index?

#### Answer:
Each embedding model learns its own independent latent coordinate space during training. Vector `[0.12, -0.44, ...]` from OpenAI `text-embedding-3-small` has zero geometric alignment with `BAAI/bge-large` or `Cohere embed-v3`. Always track `embedding_model` and `embedding_dim` metadata per index/column, and plan a **zero-downtime blue-green re-indexing pipeline** whenever upgrading embedding models.

---

### Q02. Explain the difference between Dense Vectors and Sparse Vectors (BM25/SPLADE), and why production search needs both.

#### Answer:
Dense vectors excel at **semantic paraphrases** (*"car insurance"* matching *"auto coverage"*) but struggle with exact rare tokens like error codes (`ORA-00942`), SKU numbers (`SKU-9941X`), or proper nouns. Sparse vectors (BM25 / SPLADE) excel at exact lexical matches and keyword weighting. Combining both in **Hybrid Search** solves both failure modes.

---

### Q03. Explain how HNSW works intuitively and what `m` and `ef_construction` / `ef_search` tune.

#### Answer:
**HNSW** builds a skip-list-like hierarchy of proximity graphs. Search starts at the sparse top layer to jump rapidly across the vector space into the right neighborhood, then descends into denser lower layers for fine-grained greedy routing.
- **`m`**: Max bidirectional edges per node (higher `m` = better recall on dense data, higher RAM & build time; typical `16`–`32`).
- **`ef_construction`**: Candidate list size during index build (higher = better graph quality, slower indexing).
- **`ef_search`**: Candidate beam width at query time (tune dynamically to trade latency for higher recall).

---

### Q04. What is the Post-Filtering problem in Vector Databases and how do modern engines solve it?

#### Answer:
If a vector index grabs the global top-10 nearest neighbors and *then* filters `WHERE user_id = 42`, most or all of the 10 neighbors may belong to other users, leaving 0–1 results. **Fixes**:
1. **Inline / Pre-filtering inside HNSW** (Qdrant payload-aware HNSW, pgvector 0.8+ `hnsw.iterative_scan = strict_order`).
2. **Partitioning / Namespacing** per `tenant_id` (Pinecone namespaces, Postgres partial indexes/partitions) when tenant count is bounded.

---

### Q05. Why is unit-normalizing vectors important when using Dot Product (`inner_product`), and what happens with Matryoshka truncation?

#### Answer:
Dot product ($\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta$) depends on vector length. When vectors are normalized to unit length ($\|\mathbf{v}\|=1$), dot product equals cosine similarity while saving the square-root division at query time. When you slice a **Matryoshka embedding** from 1536 down to 512 dimensions, its norm is no longer `1.0`, so you **must re-normalize (`v / np.linalg.norm(v)`)** before storing!

---

### Q06. When should you pick `pgvector` over a dedicated vector database like Qdrant or Pinecone?

#### Answer:
Choose **`pgvector`** when your application already runs on PostgreSQL and stores under ~10M–50M vectors: you get ACID consistency between document rows and vectors, rich SQL joins/permissions, zero extra infrastructure to manage, and single-query hybrid search (`pgvector` + `tsvector` full-text search). Move to **Qdrant/Milvus/Pinecone** when you need multi-billion-vector horizontal sharding, sub-5ms ultra-high QPS, or native binary quantization + distributed multi-region replication.

---

### Q07. How does Binary Quantization reduce vector database RAM costs by 32x without destroying accuracy?

#### Answer:
Each 32-bit float dimension (`> 0` $\rightarrow$ `1`, `<= 0` $\rightarrow$ `0`) is compressed into a **single bit** (32x compression; a 1536-dim vector shrinks from 6,144 bytes to 192 bytes). Search compares vectors via ultra-fast CPU `XOR + POPCNT` Hamming distance to fetch an **oversampled candidate set** (e.g., top 100), then **rescores** those 100 candidates using original FP16/FP32 vectors loaded from disk (NVMe SSD) to restore ~95%+ recall.

---

### Q08. Compare `IVFFlat` vs `HNSW` in `pgvector`. Why does `IVFFlat` fail if built on an empty table?

#### Answer:
`IVFFlat` runs $k$-means clustering over existing rows to partition the vector space into `lists` Voronoi cells. Building an `IVFFlat` index on an empty or tiny table produces broken centroids; as new topics arrive later, recall collapses until you run `REINDEX`. `HNSW` builds a navigable graph incrementally without global clustering, handling streaming inserts cleanly without needing data upfront.

---

### Q09. How would you handle multi-tenant vector isolation for 50,000 SaaS customers?

#### Answer:
Never create 50,000 separate database tables or collections (destroys memory, file descriptors, and planner caches). Instead:
- Store vectors in a shared indexed collection/table with a `tenant_id` column/payload index.
- Use **filtered HNSW** (`tenant_id` payload index in Qdrant / `pgvector` + Row-Level Security or partitioned tables by tenant hash buckets / Pinecone namespaces) to guarantee strict data isolation at query time.

---

### Q10. Write a Python function that truncates a Matryoshka embedding to 512 dims and normalizes it safely.

#### Answer:
```python
import numpy as np

def truncate_and_normalize(embedding: list[float], target_dim: int = 512) -> list[float]:
    vec = np.asarray(embedding[:target_dim], dtype=np.float32)
    norm = np.linalg.norm(vec)
    if norm == 0:
        raise ValueError("Cannot normalize zero-norm vector")
    return (vec / norm).tolist()
```
