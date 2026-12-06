# 🔌 02. Pre-Trained Models, Cloud APIs & Open-Source Ecosystem

> **Aligned with [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)** — **Part 1** teaches how to work with proprietary model platforms (OpenAI, Anthropic, Gemini), structured outputs, streaming, Hugging Face, and local/self-hosted inference (Ollama & vLLM). **Part 2** covers interview questions and production trade-offs.

---

## 📑 Table of Contents

- [Part 1: Learn the Topic](#-part-1-learn-the-topic)
  - [1. Proprietary Model Platforms & Selection Matrix](#1-proprietary-model-platforms--selection-matrix)
  - [2. Streaming Responses (SSE) & Error/Retry Patterns](#2-streaming-responses-sse--errorretry-patterns)
  - [3. Structured Outputs (JSON Schema, Pydantic & Zod)](#3-structured-outputs-json-schema-pydantic--zod)
  - [4. Hugging Face Ecosystem (`transformers`, Hub, Inference)](#4-hugging-face-ecosystem-transformers-hub-inference)
  - [5. Open-Weights Models & Local/Self-Hosted Inference (Ollama, vLLM)](#5-open-weights-models--localself-hosted-inference-ollama-vllm)
  - [6. Quantization Explained (FP16, INT8, INT4, GGUF, AWQ)](#6-quantization-explained-fp16-int8-int4-gguf-awq)
- [Part 2: Interview & Practice Questions (Q01–Q10)](#-part-2-interview--practice-questions-q01q10)

---

# 📖 Part 1: Learn the Topic

## 1. Proprietary Model Platforms & Selection Matrix

In production AI systems, you rarely rely on a single model. Engineers route workloads across **frontier**, **fast/mini**, and **reasoning** tiers:

| Provider / Ecosystem | Typical Strengths | Enterprise Hosting Options |
| :--- | :--- | :--- |
| **OpenAI (GPT-4o / o-series)** | Strong tool calling, Structured Outputs (constrained decoding), Realtime audio, broad SDK ecosystem | OpenAI API, **Azure OpenAI** (private VNet/HIPAA) |
| **Anthropic (Claude Sonnet/Opus/Haiku)** | Strong coding, long-horizon agentic instruction adherence, prompt caching, XML-friendly reasoning | Anthropic API, **AWS Bedrock**, **Google Vertex AI** |
| **Google (Gemini Pro / Flash)** | Massive 1M+ token context windows, native multimodal (video/audio/PDF), ultra-low-cost Flash tier | Gemini API, **Google Vertex AI** |
| **Groq / Cerebras / Fireworks / Together** | Custom ASIC / optimized GPU inference delivering hundreds of tokens/sec for open-weights (Llama, Qwen, DeepSeek) | Dedicated APIs / VPC deployments |

**Model Routing Rule of Thumb**:
- **Router / Classifier / Guardrail**: Smallest fast model (`Flash` / `Haiku` / `mini` / 8B open-weights) — $<300\text{ms}$ latency.
- **Core Generation / Coding / Agents**: Mid-to-frontier model (`Sonnet` / `GPT-4o` / `Gemini Pro`).
- **Hard Planning / Verification**: Reasoning model with thinking budget.

---

## 2. Streaming Responses (SSE) & Error/Retry Patterns

Production LLM gateways communicate over **HTTP Server-Sent Events (SSE)** (`text/event-stream`) and must gracefully handle transient `429 Rate Limit` (`Retry-After`), `503 Overloaded`, and network timeouts using **exponential backoff + jitter** and **fallback models**.

#### Example: Streaming + Resilient Exponential Backoff in TypeScript
```typescript
import OpenAI from 'openai';

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export async function streamAnswer(prompt: string, onToken: (delta: string) => void) {
  const stream = await client.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    stream: true,
    stream_options: { include_usage: true }, // Captures final token usage for billing/telemetry
  });

  for await (const chunk of stream) {
    const delta = chunk.choices[0]?.delta?.content;
    if (delta) onToken(delta);
    if (chunk.usage) {
      console.log('Usage:', chunk.usage);
    }
  }
}
```

---

## 3. Structured Outputs (JSON Schema, Pydantic & Zod)

Historically, prompting *"Reply ONLY in valid JSON"* failed in production because models wrapped JSON in triple-backtick markdown fences or hallucinated extra fields.

**Modern Structured Outputs** use **Constrained Decoding (Finite State Machine / CFG token masking)** inside the inference engine: at each generation step, tokens that would violate the target JSON Schema are masked to $-\infty$ probability, guaranteeing **100% schema-valid JSON**.

#### Example: Guaranteed Schema Extraction with Python + Pydantic
```python
from openai import OpenAI
from pydantic import BaseModel, Field
from typing import Literal

client = OpenAI()

class TicketClassification(BaseModel):
    category: Literal["billing", "bug", "feature_request"]
    urgency: int = Field(ge=1, le=5)
    summary: str

completion = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Classify the incoming support ticket."},
        {"role": "user", "content": "My card was charged twice for invoice #4421!"},
    ],
    response_format=TicketClassification,
)

parsed: TicketClassification = completion.choices[0].message.parsed
print(parsed.model_dump())
```

---

## 4. Hugging Face Ecosystem (`transformers`, Hub, Inference)

**Hugging Face** is the central open-source ecosystem for AI Engineers:
- **Model Hub**: Hosts hundreds of thousands of open-weight models (`meta-llama`, `Qwen`, `mistralai`, `BAAI/bge-*` embeddings), model cards, licenses (Apache 2.0 vs Llama Community License), and `safetensors` weights (safe serialization without arbitrary `pickle` code execution).
- **`transformers` Library**: Unified Python API (`AutoTokenizer`, `AutoModelForCausalLM`, `pipeline`) for loading and running models locally or fine-tuning them.
- **Datasets & Evaluate**: Standardized datasets and metric suites.

#### Example: Running a Local Cross-Encoder / Pipeline with `transformers`
```python
from transformers import pipeline

classifier = pipeline(
    "zero-shot-classification",
    model="facebook/bart-large-mnli",
    device_map="auto",
)

result = classifier(
    "We need to migrate our PostgreSQL database to Kubernetes.",
    candidate_labels=["devops", "finance", "hr"],
)
print(result["labels"][0], round(result["scores"][0], 3))
```

---

## 5. Open-Weights Models & Local/Self-Hosted Inference (Ollama, vLLM)

When privacy, compliance (HIPAA/GDPR on-prem), zero per-token API fees, or offline execution matter, AI Engineers run open-weights models (`Llama 3.x`, `Qwen 2.5/3`, `DeepSeek`, `Mistral`, `Gemma`):

| Tool | Best For | Key Internal Advantage |
| :--- | :--- | :--- |
| **Ollama** | Local laptop dev, offline prototypes, single-user CLI/REST | Built on `llama.cpp`; runs quantized GGUF models easily on Apple Silicon CPU/GPU (`ollama run llama3.2`) |
| **vLLM** | High-concurrency production GPU serving | **PagedAttention** + **Continuous Batching** — eliminates KV cache fragmentation and multiplies concurrent throughput 10x+ |
| **TGI (Text Generation Inference)** / **SGLang** | Enterprise Kubernetes clusters | Prefix caching (RadixAttention in SGLang), tensor parallelism across multi-GPU nodes |

#### Example: Calling Local Ollama via OpenAI-Compatible Client
```python
from openai import OpenAI

# Ollama exposes an OpenAI-compatible endpoint on localhost:11434/v1
local_client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

resp = local_client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Explain PagedAttention in 2 sentences."}],
)
print(resp.choices[0].message.content)
```

---

## 6. Quantization Explained (FP16, INT8, INT4, GGUF, AWQ)

A 70B-parameter model in **FP16 (2 bytes/param)** requires $70 \times 2 = \mathbf{140\text{ GB}}$ of VRAM just for weights (before KV cache!), exceeding a single 80GB A100 GPU.
**Quantization** compresses weights to lower bit-widths with minimal perplexity loss:
- **FP16 / BF16 (16-bit)**: Standard training/serving precision; BF16 preserves FP32 exponent range.
- **FP8 / INT8 (8-bit)**: ~2x memory reduction with near-zero quality drop on Hopper/Ada GPUs.
- **INT4 (`Q4_K_M` in GGUF, `AWQ`, `GPTQ`)**: ~4x memory reduction (`70B` shrinks to ~40GB VRAM), making large models fit on consumer or single enterprise GPUs.

---

# 🎯 Part 2: Interview & Practice Questions (Q01–Q10)

### Q01. What is the difference between "JSON Mode" and strict "Structured Outputs" (Constrained Decoding)?

#### Answer:
- **Legacy JSON Mode (`response_format={"type": "json_object"}`)**: Guarantees the response is syntactically valid JSON, **not** that it matches your keys, types, or enums—the model can still rename fields or omit required properties.
- **Structured Outputs (`json_schema` / Constrained Decoding)**: Compiles your JSON Schema into a grammar/FSM inside the token sampler, masking invalid next tokens at decode time so the output is guaranteed to match required fields, types, and enums.

---

### Q02. Why are `safetensors` preferred over PyTorch `.bin` / `.pt` pickle files on Hugging Face?

#### Answer:
Standard PyTorch `.bin` checkpoints use Python's **`pickle`** module, which can execute arbitrary malicious Python code on `torch.load()`. **`safetensors`** stores only raw tensor buffers + a JSON header, eliminating remote code execution risks and enabling zero-copy memory-mapped (`mmap`) loading that boots models significantly faster.

---

### Q03. How does vLLM's PagedAttention and Continuous Batching outperform naive Hugging Face `model.generate()` in production?

#### Answer:
1. **PagedAttention**: Instead of pre-allocating one contiguous VRAM block per request's maximum context length (which wastes 60%–80% of VRAM on internal fragmentation), PagedAttention divides the KV cache into fixed-size virtual pages (like OS virtual memory), allowing far higher concurrent batch sizes.
2. **Continuous Batching (Iteration-Level Scheduling)**: Naive static batching waits for the longest sequence in a batch to finish before accepting new requests; Continuous Batching inserts newly arrived requests at every single decode iteration as soon as any sequence hits `<EOS>`.

---

### Q04. When should you self-host open-weights models (vLLM/Ollama) instead of calling OpenAI/Anthropic/Gemini APIs?

#### Answer:
Prefer **managed APIs** when you need frontier reasoning quality, fast iteration, burst scaling without GPU ops, and pay-per-token economics at low-to-medium volume. Prefer **self-hosted open-weights** when strict data residency/air-gapped compliance prohibits external APIs, when you have sustained high utilization ($> 50\%$ GPU duty cycle) making dedicated GPUs cheaper, or when you deploy custom LoRA fine-tuned weights.

---

### Q05. How do you design a multi-provider LLM abstraction with automatic fallback and circuit breaking?

#### Answer:
Wrap provider SDKs behind a unified interface (or use a gateway like LiteLLM / Portkey), set strict request timeouts, retry idempotent calls only on transient `429`/`5xx` with exponential jitter, and fail over to a secondary provider/region (e.g., OpenAI $\rightarrow$ Azure OpenAI $\rightarrow$ Anthropic Claude) when the primary provider's error rate trips a circuit breaker.

---

### Q06. What happens if a Pydantic/Zod schema is very deeply nested or uses unsupported regex features in Constrained Decoding?

#### Answer:
Compiling large recursive schemas or complex regexes into finite-state grammars can add high first-request schema compilation latency (seconds) or hit provider schema depth/union limits. Keep extraction schemas **flat, concise, and free of recursive cycles**, and validate complex cross-field business rules in application code afterwards.

---

### Q07. Estimate the minimum GPU VRAM needed to load a 32B-parameter model in INT4 quantization for inference.

#### Answer:
- Model weights: $32\text{B} \times 0.5\text{ bytes (4-bit)} \approx \mathbf{16\text{ GB}}$.
- Activation buffers + CUDA runtime + KV cache overhead: Typically add **20%–40%** (more for long contexts / high concurrency).
- Result: Fits comfortably on a single **24GB GPU** (e.g., RTX 4090 / A10G) for low concurrency, or **40–48GB** (L40S / A6000) for multi-user serving.

---

### Q08. Why is `stream_options={"include_usage": True}` (or equivalent) critical when building streaming LLM features?

#### Answer:
In streaming SSE mode, individual text delta chunks do not carry token counts. Without requesting the final usage chunk (or counting tokens locally with `tiktoken`), you lose visibility into actual prompt/completion/cached token consumption—breaking cost attribution, per-tenant quota enforcement, and observability dashboards.

---

### Q09. How do OpenAI/Anthropic/Gemini differ from local Ollama when handling tool schemas and structured JSON?

#### Answer:
Frontier hosted APIs use dedicated post-training and constrained decoding tuned heavily for complex multi-tool schemas. Small local 7B–8B quantized models (`llama3.2`, `qwen2.5:7b` at Q4) can occasionally emit malformed tool arguments or ignore optional field constraints under long prompts—requiring strict Pydantic validation + automated retry-with-error-feedback loops.

---

### Q10. How do you handle `429 Rate Limit` (RPM vs TPM) errors in batch document-processing pipelines?

#### Answer:
LLM APIs enforce both **Requests Per Minute (RPM)** and **Tokens Per Minute (TPM)**. A single batch job sending 100 long 20K-token prompts simultaneously hits **TPM** even if RPM is low!
- **Solution**: Implement a token-bucket rate limiter tracking *estimated tokens + requests*, respect `Retry-After` / `x-ratelimit-reset-tokens` headers, and submit offline non-urgent jobs via provider **Batch APIs** (50% cheaper, separate quota pool, 24h SLA).
