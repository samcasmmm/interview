# 🧠 01. AI Engineering Foundations & LLM Core Mechanics

> **Aligned with [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)** — **Part 1** teaches the core concepts, architecture, tokenization, context windows, and inference controls. **Part 2** tests your mastery with targeted interview questions and answers.

---

## 📑 Table of Contents

- [Part 1: Learn the Topic](#-part-1-learn-the-topic)
  - [1. What Is an AI Engineer? (vs ML Engineer & AI Researcher)](#1-what-is-an-ai-engineer-vs-ml-engineer--ai-researcher)
  - [2. How LLMs Work at Inference Time](#2-how-llms-work-at-inference-time)
  - [3. Tokenization, Vocabulary & Cost/Context Math](#3-tokenization-vocabulary--costcontext-math)
  - [4. Context Windows & KV Cache Mechanics](#4-context-windows--kv-cache-mechanics)
  - [5. Sampling & Decoding Parameters (`temperature`, `top_p`, `top_k`)](#5-sampling--decoding-parameters-temperature-top_p-top_k)
  - [6. Latency & Throughput Metrics (TTFT, TPOT, TPS)](#6-latency--throughput-metrics-ttft-tpot-tps)
  - [7. Pre-Training vs Post-Training (SFT, RLHF, DPO, Reasoning)](#7-pre-training-vs-post-training-sft-rlhf-dpo-reasoning)
- [Part 2: Interview & Practice Questions (Q01–Q10)](#-part-2-interview--practice-questions-q01q10)

---

# 📖 Part 1: Learn the Topic

## 1. What Is an AI Engineer? (vs ML Engineer & AI Researcher)

The modern **AI Engineer** role emerged when foundation models became accessible via APIs and open weights. Instead of training neural networks from scratch on GPU clusters, an AI Engineer designs and ships **reliable, production software systems built on top of pre-trained models**.

| Dimension | AI Researcher | Machine Learning (ML) Engineer | AI Engineer |
| :--- | :--- | :--- | :--- |
| **Primary Goal** | Invent new architectures, loss functions, training algorithms | Train, tune, and deploy custom ML/DL models on domain datasets | Architect products using foundation models, RAG, Agents, Evals, and Guardrails |
| **Core Stack** | PyTorch, JAX, CUDA, Triton, math/papers | PyTorch, scikit-learn, XGBoost, Spark, Kubeflow | LLM APIs, Vector DBs, MCP, LangGraph/SDKs, Eval suites, Python/TypeScript |
| **Model Ownership** | Trains base models from random weights | Trains/fine-tunes task-specific models | Selects, orchestrates, grounds, evaluates, and optionally fine-tunes models |
| **Key Bottleneck** | Model capability & scaling laws | Data pipelines, feature stores, training convergence | Latency, hallucinations, context limits, eval reliability, cost, and safety |

---

## 2. How LLMs Work at Inference Time

Large Language Models (LLMs) are **autoregressive Transformer decoders** trained to predict the next token given a sequence of preceding tokens:

$$P(t_n \mid t_1, t_2, \dots, t_{n-1})$$

```text
Input Prompt ──▶ [Tokenizer] ──▶ Token IDs [15496, 995]
                                        │
                                        ▼
                       [Transformer Layers (Self-Attention + FFN)]
                                        │
                                        ▼
                      Logits over Vocabulary (e.g. 128k scores)
                                        │
                                        ▼
                 [Softmax + Sampling (temp, top_p)] ──▶ Next Token ID
                                        │
                                        └── Append token & repeat until <EOS> or max_tokens
```

**Two Distinct Phases of LLM Inference:**
1. **Prefill Phase (Compute-bound)**: The model processes all input prompt tokens **in parallel** to populate the initial Key-Value (KV) cache and produce the first output token. Large prompts increase prefill time.
2. **Decode Phase (Memory-bandwidth-bound)**: The model generates output tokens **one by one sequentially**, reading the entire model weights and growing KV cache from GPU HBM memory for each single token.

---

## 3. Tokenization, Vocabulary & Cost/Context Math

LLMs do not read raw characters or English words; they process **tokens** produced by subword tokenizers such as **Byte-Pair Encoding (BPE)** (`tiktoken` for OpenAI) or **SentencePiece**.

- **Rule of thumb (English)**: $1\text{ token} \approx 4\text{ characters} \approx 0.75\text{ words}$ ($100\text{ tokens} \approx 75\text{ words}$).
- **Non-English / Code / JSON**: Can consume **2x–4x more tokens** per word or symbol because rare scripts and whitespace/punctuation split into smaller byte pieces.
- **Tokenization side effects**: Models struggle with character-level arithmetic, reversing strings, or counting letters (e.g., `"strawberry"`) because the model only sees subword IDs, not individual characters.

#### Example: Counting Tokens & Estimating Request Cost in Python
```python
import tiktoken

encoding = tiktoken.encoding_for_model("gpt-4o")
prompt = "Summarize the Q3 revenue report in 3 bullet points."
tokens = encoding.encode(prompt)

print("Token IDs:", tokens)
print("Token count:", len(tokens))
print("Decoded back:", [encoding.decode([t]) for t in tokens])
```

---

## 4. Context Windows & KV Cache Mechanics

The **Context Window** is the maximum total number of tokens (`input_tokens + output_tokens + reasoning_tokens`) a model can hold in a single forward pass (commonly 128K to 1M+ tokens).

- **Quadratic Attention Cost & KV Cache**: Self-attention relates every token to previous tokens. Caching the **Key ($K$) and Value ($V$)** projections of already-processed tokens avoids recomputing the entire prompt on every generated token, trading GPU VRAM for speed.
- **Lost in the Middle**: Empirical benchmarks show LLMs retrieve information reliably from the **beginning** (System prompt) and **end** (recent user turn) of a huge context window, while accuracy drops significantly for facts buried in the middle.
- **Prompt Caching (Prefix Caching)**: Providers cache the KV state of static prompt prefixes (system instructions, tool schemas, reference docs), cutting input token cost by 50%–90% and reducing Time-to-First-Token (TTFT).

---

## 5. Sampling & Decoding Parameters (`temperature`, `top_p`, `top_k`)

Before choosing the next token, the model applies **Softmax** to raw logits $z_i$ scaled by **Temperature ($T$)**:

$$P_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

| Parameter | What It Controls | Recommended Usage |
| :--- | :--- | :--- |
| **`temperature`** (`0.0` – `2.0`) | Rescales logits before softmax. Lower = sharper/deterministic; higher = flatter/more creative | `0.0`–`0.2` for JSON extraction, SQL, coding; `0.7`–`0.9` for brainstorming/copywriting |
| **`top_p`** (Nucleus sampling, `0.0` – `1.0`) | Keeps only the smallest set of top tokens whose cumulative probability reaches $p$ | Usually set `temperature` OR `top_p` (e.g., `top_p=0.9`), not both aggressively |
| **`top_k`** (Integer) | Restricts sampling strictly to the top $k$ most likely tokens | Supported by Gemini/Anthropic/open-weights (`top_k=40`) |
| **`max_tokens` / `max_output_tokens`** | Hard cap on generated output tokens | Always set to protect against runaway loops and latency spikes |
| **`stop` sequences** | Strings that immediately halt generation when emitted | Useful for custom tool delimiters or multi-turn stop markers |
| **`seed`** | Best-effort deterministic sampling seed | Helpful for reproducible evals (not 100% bit-identical across GPU batches) |

---

## 6. Latency & Throughput Metrics (TTFT, TPOT, TPS)

When benchmarking LLM endpoints in production, average total response time hides the user experience:
- **TTFT (Time To First Token)**: Time from sending the HTTP request until the first streamed token arrives (driven by network + **Prefill**). Target $< 500\text{ms}$–$1.5\text{s}$ for interactive chat.
- **TPOT / ITL (Time Per Output Token / Inter-Token Latency)**: Average time between consecutive tokens during **Decode**. Human reading speed is ~5–10 tokens/sec (~100ms TPOT); $< 30\text{ms}$ feels instantaneous.
- **TPS (Tokens Per Second)**: $\frac{1000}{\text{TPOT (ms)}}$ throughput per stream (or aggregate cluster throughput across concurrent users).

---

## 7. Pre-Training vs Post-Training (SFT, RLHF, DPO, Reasoning)

1. **Pre-Training (Base Model)**: Self-supervised next-token prediction on trillions of web/code/book tokens. Produces a text-completion engine, not a helpful assistant.
2. **Supervised Fine-Tuning (SFT)**: Trains on curated `(instruction, ideal_response)` pairs so the model follows chat turns and instructions.
3. **Alignment / Preference Tuning (RLHF & DPO)**:
   - **RLHF (Reinforcement Learning from Human Feedback)**: Trains a separate Reward Model from human preference rankings and optimizes the LLM with PPO/GRPO.
   - **DPO (Direct Preference Optimization)**: Optimizes directly on `(prompt, chosen, rejected)` pairs without a separate reward model, making alignment simpler and more stable.
4. **Reasoning / Test-Time Compute Models**: Models trained with reinforcement learning to generate hidden or explicit **thinking/scratchpad tokens** before emitting the final answer — trading extra latency and token cost for dramatically higher accuracy on math, planning, and complex code.

---

# 🎯 Part 2: Interview & Practice Questions (Q01–Q10)

### Q01. How does an AI Engineer differ from a Machine Learning Engineer in day-to-day system design?

#### Answer:
An **ML Engineer** typically collects labeled tabular/vision/text data, engineers features, trains custom models (PyTorch, XGBoost), and manages training/serving MLOps pipelines. An **AI Engineer** starts with pre-trained foundation models and focuses on **application architecture**: prompt & context engineering, retrieval pipelines (RAG), tool-calling agents, deterministic/LLM-as-a-judge evaluations, latency/cost optimization, and safety guardrails.

---

### Q02. Why are LLM APIs slow at generating long outputs even on massive GPUs, and why is streaming essential?

#### Answer:
LLM **Prefill** processes input tokens in parallel (compute-bound), whereas **Decode** generates one output token at a time sequentially (memory-bandwidth-bound: every token requires loading gigabytes of weights + KV cache from GPU HBM). Because generating 1,000 tokens takes ~10–30 seconds end-to-end, **Server-Sent Events (SSE) streaming** delivers the first token in $< 1\text{s}$ (**TTFT**) and renders tokens progressively so perceived latency drops dramatically.

---

### Q03. Why does setting `temperature=0` NOT guarantee 100% bit-identical outputs across API calls?

#### Answer:
Even with greedy decoding (`temperature=0`, selecting `argmax` at every step), hosted LLM APIs run on distributed GPU clusters with **floating-point non-associativity** in dynamic batching (e.g., Mixture-of-Experts routing capacity or different batch sizes changing floating-point summation rounding when two top logits are nearly tied). Always design downstream code (JSON parsers, tests) to handle slight wording variations safely.

---

### Q04. Why do LLMs often fail simple character-level tasks like counting `"r"` in `"strawberry"`?

#### Answer:
LLMs operate on **subword token IDs**, not character arrays. A BPE tokenizer might encode `"strawberry"` as `["straw", "berry"]` (2 integer IDs, e.g., `[302, 16203]`). Without inspecting individual character tokens or writing/running Python code via a tool, the model has to recall spelling patterns from training weights rather than iterating character by character.

---

### Q05. What happens when `input_tokens + output_tokens` exceeds the model's context window?

#### Answer:
Production LLM APIs return an HTTP `400 Bad Request` error (`context_length_exceeded`), whereas naive local runners silently truncate the oldest tokens (often cutting off the System Prompt!). To prevent this, always count tokens before calling the API, reserve an explicit `max_output_tokens` budget, and apply sliding-window truncation, compaction/summarization, or RAG retrieval.

---

### Q06. How does the KV Cache work, and why can long-context requests trigger GPU Out-of-Memory (OOM) errors?

#### Answer:
During autoregressive generation, attention keys ($K$) and values ($V$) for earlier tokens do not change when new tokens are appended. Caching them in GPU VRAM avoids quadratic $O(n^2)$ recomputation per step. However, KV cache size grows linearly with `context_length * num_layers * batch_size`, so serving many simultaneous 128K-token sessions can exhaust GPU VRAM unless techniques like **Grouped-Query Attention (GQA)** and **PagedAttention (vLLM)** are used.

---

### Q07. What is the "Lost in the Middle" phenomenon and how do you mitigate it in production prompts?

#### Answer:
Research shows LLMs attend strongly to information at the **very start** (primacy) and **very end** (recency) of long prompts, while recall degrades for facts placed in the middle of large contexts.
**Mitigations**:
1. Keep context lean via top-$k$ retrieval + reranking instead of stuffing 100K raw tokens.
2. Place system rules at the top and the user question + highest-ranked evidence near the bottom.

---

### Q08. Explain the difference between `temperature` and `top_p` (Nucleus Sampling). Should you tune both simultaneously?

#### Answer:
- **`temperature`** scales all logits before softmax (`< 1` sharpens the distribution toward high-probability tokens; `> 1` flattens it).
- **`top_p`** dynamically truncates the tail of the probability distribution, keeping only the smallest set of top tokens whose probabilities sum to $\ge p$.
In practice, **adjust only one** (e.g., keep `top_p=1.0` and tune `temperature`, or set `temperature=1.0` and tune `top_p`) because tuning both aggressively makes behavior harder to reason about.

---

### Q09. How do you estimate and control the token cost of a multi-turn AI chat feature?

#### Answer:
In multi-turn chat, every new turn re-sends the **entire prior conversation history** as input tokens, creating $O(N^2)$ cumulative token growth over $N$ turns.
#### Example: Token Budget Guardrail in Python
```python
import tiktoken

def trim_history_to_budget(messages: list[dict], max_input_tokens: int, model: str = "gpt-4o") -> list[dict]:
    enc = tiktoken.encoding_for_model(model)
    system_msg = [m for m in messages if m["role"] == "system"]
    convo = [m for m in messages if m["role"] != "system"]

    def count(msgs: list[dict]) -> int:
        return sum(len(enc.encode(m["content"])) + 4 for m in msgs)

    # Keep newest turns while staying under budget
    while convo and count(system_msg + convo) > max_input_tokens:
        convo.pop(0)
    return system_msg + convo
```

---

### Q10. When should an AI Engineer choose a Reasoning Model (test-time compute) over a standard fast chat model?

#### Answer:
Use **standard fast models** (e.g., GPT-4o-mini, Claude Haiku, Gemini Flash) for classification, extraction, summarization, routing, and low-latency chat where TTFT $< 1\text{s}$ matters. Use **reasoning models** (e.g., o3/o4-mini, Claude extended thinking, Gemini Thinking, DeepSeek-R1) for multi-step planning, complex debugging, legal/financial verification, and math — where spending 5–30 seconds on internal reasoning tokens prevents costly logical errors.
