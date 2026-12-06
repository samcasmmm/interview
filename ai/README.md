# 🤖 AI Engineer Mastery Roadmap (`roadmap.sh/ai-engineer`)

Comprehensive, structured study and interview preparation curriculum aligned with **[roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)**. Every guide follows a two-part format: **Part 1 (Learn the Topic)** with clear concepts, diagrams, and runnable Python/TypeScript examples, followed by **Part 2 (Interview & Practice Questions)** with 10 production-focused Q&As.

---

## 📚 Curriculum & Study Guides (8 Modules · 80 Questions)

| # | Roadmap Module | Learn + Practice Guide | Key Topics Covered | Questions |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **Foundations & LLM Core Mechanics** | [01-ai-engineering-foundations-and-llms.md](file:///e:/code/study/prep-month/interview/ai/01-ai-engineering-foundations-and-llms.md) | AI Engineer vs ML Engineer, Prefill vs Decode, BPE Tokenization, Context Windows, KV Cache, `temperature`/`top_p`/`top_k`, TTFT/TPOT/TPS, SFT/RLHF/DPO | **10** |
| **02** | **Pre-Trained Models, APIs & Open Source** | [02-pretrained-models-apis-and-open-source.md](file:///e:/code/study/prep-month/interview/ai/02-pretrained-models-apis-and-open-source.md) | OpenAI/Anthropic/Gemini/Groq, Model Routing, SSE Streaming & Retries, Structured Outputs (Pydantic/Zod), Hugging Face (`transformers`, `safetensors`), Ollama, vLLM PagedAttention, Quantization | **10** |
| **03** | **Prompt & Context Engineering** | [03-prompt-and-context-engineering.md](file:///e:/code/study/prep-month/interview/ai/03-prompt-and-context-engineering.md) | System/Developer/User/Tool Roles, XML Delimiters, Zero/Few-Shot, CoT, Self-Consistency, ReAct, Context Budgeting, Compaction, Prefix Caching, Context Rot/Poisoning | **10** |
| **04** | **Embeddings & Vector Databases** | [04-embeddings-and-vector-databases.md](file:///e:/code/study/prep-month/interview/ai/04-embeddings-and-vector-databases.md) | Dense vs Sparse (BM25/SPLADE), Cosine/Dot/L2, Matryoshka (MRL), Flat vs IVFFlat vs HNSW vs Binary Quantization, `pgvector`, Qdrant, Pinecone, Chroma, Pre- vs Post-Filtering | **10** |
| **05** | **Retrieval-Augmented Generation (RAG)** | [05-retrieval-augmented-generation-rag.md](file:///e:/code/study/prep-month/interview/ai/05-retrieval-augmented-generation-rag.md) | Naive vs Advanced RAG, Layout Parsing, Chunking & Contextual Retrieval, Query Rewriting/HyDE, Hybrid Search + RRF, Cross-Encoder Reranking, Citations, RAGAS | **10** |
| **06** | **AI Agents, Tool Calling & MCP** | [06-ai-agents-tools-and-mcp.md](file:///e:/code/study/prep-month/interview/ai/06-ai-agents-tools-and-mcp.md) | Workflows vs Autonomous Agents, Tool Calling & Validation, ReAct/Planner-Executor/Reflection, Agent Memory, **MCP (Model Context Protocol)**, LangGraph/CrewAI/AutoGen | **10** |
| **07** | **Multimodal AI & Fine-Tuning** | [07-multimodal-and-fine-tuning.md](file:///e:/code/study/prep-month/interview/ai/07-multimodal-and-fine-tuning.md) | Vision-Language Models (VLMs), OCR/PDFs, Audio STT/TTS & Realtime Voice, Prompt vs RAG vs Fine-Tuning, LoRA/QLoRA, DPO, Distillation, Dataset Hygiene | **10** |
| **08** | **Evaluation, Observability & Safety** | [08-evaluation-observability-and-safety.md](file:///e:/code/study/prep-month/interview/ai/08-evaluation-observability-and-safety.md) | Deterministic Evals, LLM-as-a-Judge & Bias Mitigation, Tracing (Langfuse/LangSmith/Helicone), Semantic Caching, OWASP LLM Top 10, Prompt Injection, PII Redaction, Sandboxes & Harness Engineering | **10** |

---

## 🗺️ Recommended Study Order (`roadmap.sh/ai-engineer` Flow)

```text
01 Foundations & LLMs ──▶ 02 APIs & Open-Source ──▶ 03 Prompt & Context Engineering
         │
         ▼
04 Embeddings & Vector DBs ──▶ 05 Production RAG ──▶ 06 AI Agents & MCP
         │
         ▼
07 Multimodal & Fine-Tuning ──▶ 08 Evaluation, Observability, Safety & Harnessing
```
