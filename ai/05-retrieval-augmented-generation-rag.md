# 📚 05. Retrieval-Augmented Generation (RAG) Systems

> **Aligned with [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)** — **Part 1** teaches end-to-end RAG architecture: ingestion, chunking strategies, Contextual Retrieval, Hybrid Search + Reciprocal Rank Fusion (RRF), Query Rewriting/HyDE, Cross-Encoder Reranking, Grounding & Citations, and RAGAS evaluation. **Part 2** tests your mastery with 10 interview questions.

---

## 📑 Table of Contents

- [Part 1: Learn the Topic](#-part-1-learn-the-topic)
  - [1. Why RAG? (Naive RAG vs Advanced Production RAG)](#1-why-rag-naive-rag-vs-advanced-production-rag)
  - [2. Document Ingestion & Layout-Aware Parsing](#2-document-ingestion--layout-aware-parsing)
  - [3. Chunking Strategies & Contextual Retrieval](#3-chunking-strategies--contextual-retrieval)
  - [4. Query Transformation (Multi-Query, HyDE, Step-Back)](#4-query-transformation-multi-query-hyde-step-back)
  - [5. Hybrid Search & Reciprocal Rank Fusion (RRF)](#5-hybrid-search--reciprocal-rank-fusion-rrf)
  - [6. Two-Stage Retrieval: Bi-Encoder + Cross-Encoder Reranking](#6-two-stage-retrieval-bi-encoder--cross-encoder-reranking)
  - [7. Grounded Generation, Citations & RAG Evaluation (RAGAS)](#7-grounded-generation-citations--rag-evaluation-ragas)
- [Part 2: Interview & Practice Questions (Q01–Q10)](#-part-2-interview--practice-questions-q01q10)

---

# 📖 Part 1: Learn the Topic

## 1. Why RAG? (Naive RAG vs Advanced Production RAG)

LLMs lack knowledge of private company data, real-time updates, and per-user permissions—and they hallucinate when uncertain. **RAG** retrieves relevant external evidence at query time and injects it into the LLM prompt.

```text
Naive RAG (breaks in production):
  PDF -> Fixed 500-char split -> Dense Embed -> Top-5 Cosine -> Stuff into Prompt

Advanced Production RAG:
  Docs -> Layout Parser (Markdown/Tables) -> Hierarchical/Contextual Chunks
       -> Dense + BM25 Index
  User Query -> Query Rewrite / Metadata Filter Extraction
       -> Hybrid Search (Top 50 Dense + Top 50 BM25) -> RRF Fusion
       -> Cross-Encoder Reranker (Top 5) -> Grounded LLM w/ Inline Citations
```

---

## 2. Document Ingestion & Layout-Aware Parsing

**"Garbage in, garbage out."** Most RAG failures originate in broken PDF extraction (jumbled multi-column layouts, flattened financial tables, missing headers).
- Use layout-aware parsers (**Docling**, **Unstructured**, **LlamaParse**, **PyMuPDF4LLM**) or **Vision-Language Models (VLMs)** to convert complex PDFs/charts into clean **Markdown** preserving `# Headings` and `| Table | Rows |`.
- Always attach rich **metadata** (`doc_id`, `title`, `section`, `created_at`, `acl_roles`) to every chunk for permission filtering and citations.

---

## 3. Chunking Strategies & Contextual Retrieval

| Strategy | How It Works | Best For |
| :--- | :--- | :--- |
| **Fixed-Size + Overlap** | Split every ~500 tokens with ~50–100 token overlap | Fast baseline on homogeneous plain text |
| **Recursive / Structure-Aware** | Split along `# Markdown headers`, `\n\n`, `. ` boundaries | Docs, wikis, code (AST-aware splitting via Tree-sitter) |
| **Parent-Child (Small-to-Big)** | Embed small 200-token child chunks for sharp retrieval, but return the full 1000-token parent section to the LLM | Technical manuals where an answer needs surrounding context |
| **Contextual Retrieval** | Prepend a short LLM-generated context prefix to each chunk before embedding (e.g., *"From Acme Q3 2025 SEC filing, Revenue section: ..."*) | Eliminates pronoun ambiguity (*"It grew 14%"* without company/year name) |

---

## 4. Query Transformation (Multi-Query, HyDE, Step-Back)

User queries are often short, ambiguous, or phrased differently from formal documentation:
- **Query Rewriting / Contextualization**: Rewrite follow-up chat turns (*"What about its pricing?"* $\rightarrow$ *"What is Enterprise Tier pricing for Acme Cloud?"*) using conversation history before searching.
- **Multi-Query Expansion**: Generate 3–4 search phrasing variations, run retrieval in parallel, and merge results.
- **HyDE (Hypothetical Document Embeddings)**: Ask a fast LLM to draft a *hypothetical answer* paragraph first, then embed that hypothetical answer (which lives closer to real document phrasing in vector space than a short question).
- **Self-Query / Filter Extraction**: Extract structured filters (`year=2025`, `dept="legal"`) from natural language before hitting the vector DB.

---

## 5. Hybrid Search & Reciprocal Rank Fusion (RRF)

Dense semantic scores (e.g., `0.82` cosine) and BM25 lexical scores (e.g., `18.4`) live on incompatible scales. **Reciprocal Rank Fusion (RRF)** merges ranked lists using **rank position** alone—no brittle score normalization required:

$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)} \quad (k = 60 \text{ typically})$$

#### Example: Reciprocal Rank Fusion (RRF) in Python
```python
def reciprocal_rank_fusion(ranked_lists: list[list[str]], k: int = 60) -> list[tuple[str, float]]:
    scores: dict[str, float] = {}
    for results in ranked_lists:
        for rank, doc_id in enumerate(results, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda x: x[1], reverse=True)

dense_hits = ["doc_a", "doc_b", "doc_c"]
bm25_hits  = ["doc_c", "doc_d", "doc_a"]
print(reciprocal_rank_fusion([dense_hits, bm25_hits]))
# doc_a and doc_c rank highest because both lists surface them!
```

---

## 6. Two-Stage Retrieval: Bi-Encoder + Cross-Encoder Reranking

1. **Stage 1 — Bi-Encoder (Fast Recall, Top 50–100)**:
   - Encodes query and documents **independently** into vectors so documents can be pre-indexed in HNSW ($<10\text{ms}$).
2. **Stage 2 — Cross-Encoder Reranker (High Precision, Top 5)**:
   - Feeds `(query, candidate_doc)` **together** through a Transformer (`Cohere Rerank`, `BAAI/bge-reranker-v2-m3`) so full cross-attention scores exact relevance.
   - Too slow for 1M docs, but scanning 50 candidates takes ~50–150ms and routinely boosts RAG precision by **15%–30%**.

---

## 7. Grounded Generation, Citations & RAG Evaluation (RAGAS)

To verify your RAG pipeline scientifically (rather than "vibe checking"), measure **Retrieval** and **Generation** separately using **RAGAS** / **DeepEval** metrics:

| Metric | Layer Measured | What It Checks |
| :--- | :--- | :--- |
| **Context Precision** | Retrieval | Are the ground-truth relevant chunks ranked near the top of retrieved results? |
| **Context Recall** | Retrieval | Did retrieval surface *all* pieces of evidence needed to answer the question? |
| **Faithfulness (Groundedness)** | Generation | Is every claim in the generated answer strictly supported by the retrieved context (0 hallucinations)? |
| **Answer Relevance** | Generation | Did the answer actually address the user's question concisely without evasion? |

---

# 🎯 Part 2: Interview & Practice Questions (Q01–Q10)

### Q01. Why does Naive RAG struggle with queries containing exact error codes or product SKUs, and how do you fix it?

#### Answer:
Dense embedding models compress text into semantic concepts, often mapping `ERR_4091_AUTH` and `ERR_4092_AUTH` to nearly identical vectors. **Fix**: Implement **Hybrid Search** combining dense vector search (for semantic intent) with sparse/lexical **BM25** (`tsvector` in Postgres or sparse vectors in Qdrant), merged via **Reciprocal Rank Fusion (RRF)** and optionally refined by a Cross-Encoder reranker.

---

### Q02. Explain the difference between a Bi-Encoder and a Cross-Encoder Reranker.

#### Answer:
- **Bi-Encoder**: Encodes query $q$ and document $d$ separately ($E(q), E(d)$). Because $E(d)$ is precomputed offline, search takes milliseconds via ANN, at the cost of losing token-by-token interaction between query and document.
- **Cross-Encoder**: Concatenates `[CLS] q [SEP] d [SEP]` and runs full self-attention across both simultaneously, producing a far more accurate relevance score—at $O(N)$ inference cost per candidate, making it ideal as a **Stage-2 reranker** over the top 30–100 candidates.

---

### Q03. What is Parent-Child (Small-to-Big) Chunking and what problem does it solve?

#### Answer:
Large 1,500-token chunks dilute embedding vectors across multiple sub-topics (lowering retrieval recall), while tiny 150-token chunks match sharply but strip away surrounding context needed by the LLM to answer accurately. **Parent-Child chunking** embeds small 150–250 token child chunks for retrieval precision, stores each child's `parent_id`, and passes the full 1,000–1,500 token parent block (deduplicated) into the LLM prompt.

---

### Q04. How do you enforce Document-Level Access Control (ACL / Permissions) in an enterprise RAG system?

#### Answer:
Never filter permissions *after* the LLM generates an answer—or via post-filtering that leaks existence or yields 0 hits. Attach authorized group/user IDs (`allowed_principals: ["role:eng", "user:42"]`) as indexed metadata on every vector chunk and enforce an **inline pre-filter** (`WHERE allowed_principals && $user_principals`) inside the vector DB query *before* returning any chunks to the LLM.

---

### Q05. How does Anthropic's Contextual Retrieval work and why does it cut retrieval failures?

#### Answer:
Individual chunks taken out of a 50-page PDF lose context (e.g., *"Revenue rose 12% in Q2"* doesn't mention *which company* or *what year*). During ingestion, **Contextual Retrieval** prompts a fast LLM (with the full document prefix-cached!) to prepend a 1–2 sentence situating header to each chunk before generating dense embeddings and BM25 tokens—dramatically improving both semantic and lexical retrieval accuracy.

---

### Q06. When should you use GraphRAG instead of standard Vector RAG?

#### Answer:
Vector RAG excels at localized fact lookup (*"What is the PTO rollover limit?"*). It fails on **multi-hop relational queries** (*"Which suppliers share board members with companies sanctioned in 2025?"*) or **global corpus summarization** (*"What are the top 5 recurring themes across 10,000 support tickets?"*). **GraphRAG** extracts an entity-relationship knowledge graph + community summaries so traversal follows multi-hop edges and global themes accurately.

---

### Q07. How do you debug a RAG system that gives wrong answers: is Retrieval broken or Generation broken?

#### Answer:
Evaluate the pipeline **in two isolated stages**:
1. Check **Context Recall / Hit Rate@K** against a golden Q&A set: if the correct source chunk isn't in the top-$k$ retrieved docs, **Retrieval is broken** (fix parsing, chunking, hybrid weights, or reranking).
2. If the correct chunk *is* in the prompt yet the answer is wrong or hallucinated, **Generation is broken** (fix system prompt grounding, lost-in-the-middle ordering, temperature, or upgrade the generator model).

---

### Q08. What is Query Contextualization in conversational multi-turn RAG?

#### Answer:
If Turn 1 is *"How does Stripe handle idempotency?"* and Turn 2 is *"How long are the keys stored?"*, embedding `"How long are the keys stored?"` directly retrieves SSH/API key docs instead of Stripe idempotency docs. **Query Contextualization** uses a fast LLM with recent chat history to rewrite Turn 2 into a standalone search query (*"How long does Stripe store idempotency keys?"*) before querying the index.

---

### Q09. How do you design verifiable Inline Citations in a RAG UI without hallucinated links?

#### Answer:
Assign short deterministic integer IDs (`[1]`, `[2]`, `[3]`) to each retrieved chunk in the prompt (instead of asking the LLM to reproduce long raw URLs, which LLMs frequently mutate). Instruct the LLM to cite claims using `[1]`/`[2]`, then parse those brackets in application code and map them deterministically back to the real source URL, page number, and snippet stored in server memory.

---

### Q10. What is Agentic RAG and when is it worth the extra latency?

#### Answer:
Standard RAG runs one fixed `retrieve -> generate` pass. **Agentic RAG** gives the LLM retrieval tools (`search_docs`, `query_sql`, `read_full_document`) inside a loop so it can inspect retrieved snippets, realize a critical detail is missing, reformulate a refined query, or combine SQL + document search. Use it for complex research/analytics queries where 3–8 seconds of extra latency is acceptable for much higher completeness.
