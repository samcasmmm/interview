# 🎨 07. Multimodal AI & Model Fine-Tuning

> **Aligned with [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)** — **Part 1** teaches Multimodal AI pipelines (Vision-Language Models, OCR/document parsing, Audio STT/TTS/Realtime, Image Generation) and Fine-Tuning (**Prompt vs RAG vs Fine-Tuning**, **LoRA / QLoRA**, dataset curation, distillation). **Part 2** tests your mastery with 10 interview questions.

---

## 📑 Table of Contents

- [Part 1: Learn the Topic](#-part-1-learn-the-topic)
  - [1. Multimodal Foundation Models (Vision, Audio, Video)](#1-multimodal-foundation-models-vision-audio-video)
  - [2. Vision-Language Models (VLMs) & Image Token Budgeting](#2-vision-language-models-vlms--image-token-budgeting)
  - [3. Audio & Voice AI Pipelines (Whisper STT, TTS, Realtime)](#3-audio--voice-ai-pipelines-whisper-stt-tts-realtime)
  - [4. Prompting vs RAG vs Fine-Tuning Decision Matrix](#4-prompting-vs-rag-vs-fine-tuning-decision-matrix)
  - [5. Fine-Tuning Mechanics: Full FT vs LoRA vs QLoRA & DPO](#5-fine-tuning-mechanics-full-ft-vs-lora-vs-qlora--dpo)
  - [6. Model Distillation & Synthetic Dataset Curation](#6-model-distillation--synthetic-dataset-curation)
- [Part 2: Interview & Practice Questions (Q01–Q10)](#-part-2-interview--practice-questions-q01q10)

---

# 📖 Part 1: Learn the Topic

## 1. Multimodal Foundation Models (Vision, Audio, Video)

Modern foundation models (GPT-4o, Gemini 2.5, Claude Sonnet/Opus, Qwen2.5-VL) are natively **multimodal**—they project image patches, audio spectrograms, and video frames into the same embedding space as text tokens.

| Modality | Common Production Use Cases | Representative Models / APIs |
| :--- | :--- | :--- |
| **Vision + Text (VLM)** | Invoice/receipt OCR, chart & diagram parsing, UI screenshot QA, PDF layout extraction | GPT-4o, Claude Sonnet, Gemini Pro/Flash, Qwen2.5-VL |
| **Speech-to-Text (STT)** | Meeting transcription, voice agents, multilingual subtitling | Whisper (`large-v3`), Deepgram Nova, AssemblyAI |
| **Text-to-Speech (TTS)** | Low-latency conversational voice assistants, audiobooks | ElevenLabs, OpenAI TTS, Cartesia, Kokoro |
| **Native Speech-to-Speech** | Sub-500ms interruption-aware phone/voice agents | OpenAI Realtime API, Gemini Live API |
| **Image / Video Gen** | Marketing assets, product mockups, creative editing | FLUX, GPT Image, Imagen, Veo / Sora |

---

## 2. Vision-Language Models (VLMs) & Image Token Budgeting

When you send an image to a VLM, it is split into fixed pixel tiles/patches (e.g., $512 \times 512$ tiles), and **each tile consumes tokens** (often 85 tokens for low-res thumbnails vs 700–1,500+ tokens for high-resolution pages).
- **Best Practice**: Resize oversized photos before upload (`max_side <= 1568px`) unless reading tiny text on dense PDFs/receipts; combine VLM structured extraction (`Pydantic` / JSON Schema) to parse tables/receipts directly into typed database records!

#### Example: Structured Invoice Extraction from an Image in Python
```python
import base64
from openai import OpenAI
from pydantic import BaseModel

client = OpenAI()

class InvoiceExtract(BaseModel):
    vendor: str
    invoice_number: str
    total_amount: float
    currency: str

with open("invoice.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode("utf-8")

resp = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Extract invoice fields accurately."},
                {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{b64}", "detail": "high"}},
            ],
        }
    ],
    response_format=InvoiceExtract,
)
print(resp.choices[0].message.parsed)
```

---

## 3. Audio & Voice AI Pipelines (Whisper STT, TTS, Realtime)

Voice agents operate in two main architectures:
1. **Cascaded Pipeline (`STT -> LLM -> TTS`)**:
   - Microphone $\rightarrow$ VAD (Silero Voice Activity Detection) $\rightarrow$ Streaming STT (Deepgram/Whisper) $\rightarrow$ Streaming LLM $\rightarrow$ Sentence-chunked Streaming TTS (Cartesia/ElevenLabs).
   - Easier to log, debug, run RAG/tools, and control exact text guardrails; typical latency ~800ms–1.5s.
2. **Native End-to-End Speech-to-Speech (WebRTC / WebSocket)**:
   - Audio frames stream directly into and out of one multimodal model (OpenAI Realtime / Gemini Live), preserving vocal emotion, interruptions (barge-in), and achieving ~300–500ms latency.

---

## 4. Prompting vs RAG vs Fine-Tuning Decision Matrix

One of the highest-frequency AI Engineer interview questions: **when should you Fine-Tune instead of using Prompting or RAG?**

| Need / Problem | Best Solution | Why |
| :--- | :--- | :--- |
| **Inject fresh, private, or fast-changing facts** (docs, inventory, user records) | **RAG** | Fine-tuning does not reliably memorize exact mutable facts and cannot enforce per-user ACLs |
| **Change output style, tone, domain jargon, or strict compact formatting** | **Few-Shot Prompting $\rightarrow$ Fine-Tuning** | Fine-tuning bakes style/format into model weights, cutting prompt tokens |
| **Cut latency & cost by 10x on a narrow high-volume task** | **Fine-Tuning (Distillation)** | Fine-tune a fast 8B/mini model on outputs generated by a frontier model |
| **Teach a rare DSL / proprietary API / specialized medical or legal classification** | **Fine-Tuning** | Few-shot examples run out of context space when teaching thousands of edge cases |

> **Golden Rule**: Never start with fine-tuning! Build a baseline with **Prompting + RAG + Evals** first. Only fine-tune once you have a **clean golden eval dataset** proving where prompting plateaus or costs too much.

---

## 5. Fine-Tuning Mechanics: Full FT vs LoRA vs QLoRA & DPO

- **Full Fine-Tuning**: Updates all $N$ billion weights. Requires massive multi-GPU VRAM (weights + gradients + Adam optimizer states $\approx 16\text{ bytes/param}$) and risks **catastrophic forgetting** of general reasoning.
- **LoRA (Low-Rank Adaptation)**: Freezes original base weights $W$ and trains tiny low-rank adapter matrices $A \cdot B$ ($r = 8 \text{ to } 64$, $<1\%$ of parameters). Adapters can be hot-swapped per customer/task on top of one shared base model in vLLM!
- **QLoRA**: Loads the frozen base model in **4-bit NF4 quantization** while training 16-bit LoRA adapters—allowing fine-tuning of 70B models on a single 48GB GPU.
- **SFT vs DPO**: Use **SFT** to teach format, domain style, or tasks; add **DPO** (`chosen` vs `rejected` pairs) when you need to suppress subtle unwanted behaviors or align tone/refusal boundaries.

#### Example: Training Dataset Format (OpenAI / SFT JSONL)
```json
{"messages": [{"role": "system", "content": "Convert user request to internal SQL dialect."}, {"role": "user", "content": "Active users signed up this week"}, {"role": "assistant", "content": "SELECT id, email FROM users WHERE active = true AND created_at >= DATE_TRUNC('week', NOW());"}]}
```

---

## 6. Model Distillation & Synthetic Dataset Curation

- **Distillation**: Run a slow/expensive teacher model (e.g., `o3` or `Claude Opus`) on 5,000–20,000 representative inputs, filter outputs with deterministic validators + human/judge checks, and fine-tune a small student model (`8B` or `gpt-4o-mini`) to match teacher accuracy at a fraction of the cost and latency.
- **Dataset Hygiene**: Deduplicate near-identical prompts, balance class distributions, and strictly separate **train / validation / held-out test splits** so you never evaluate on memorized training examples (**data contamination**).

---

# 🎯 Part 2: Interview & Practice Questions (Q01–Q10)

### Q01. Why is Fine-Tuning usually the WRONG tool for teaching an LLM your company's internal wiki or product catalog?

#### Answer:
1. **Staleness**: Facts change daily; retraining and redeploying models every time a policy updates is slow and expensive.
2. **Hallucination & Attribution**: Fine-tuned weights store statistical associations, not verifiable citations—models still hallucinate numbers/dates with high confidence.
3. **No Access Control**: You cannot selectively hide confidential HR chunks from specific users inside shared model weights. **RAG** solves all three cleanly.

---

### Q02. How does LoRA reduce fine-tuning GPU memory by >10x, and what is Multi-LoRA serving?

#### Answer:
Instead of updating a dense weight matrix $W \in \mathbb{R}^{d \times k}$ and storing huge optimizer states for all parameters, **LoRA** freezes $W$ and injects trainable low-rank matrices $B \in \mathbb{R}^{d \times r}, A \in \mathbb{R}^{r \times k}$ ($r \ll d$), computing $W x + \frac{\alpha}{r} B A x$. Because an adapter is only ~20–100 MB, **Multi-LoRA serving** (e.g., in vLLM or Lorax) keeps **one** base model in GPU VRAM and dynamically applies different tenant/task LoRA adapters per request in the same batch.

---

### Q03. What is Catastrophic Forgetting during fine-tuning and how do you prevent it?

#### Answer:
**Catastrophic Forgetting** occurs when training aggressively on a narrow dataset overwrites the model's general instruction-following, coding, or safety capabilities.
**Prevention**:
1. Use **LoRA** instead of full fine-tuning with a conservative learning rate and few epochs (1–3 epochs).
2. Mix **10%–20% diverse general instruction examples** into the fine-tuning dataset (**replay / regularization**).
3. Run a general capability + safety regression eval alongside your domain eval after training.

---

### Q04. What are the tradeoffs between a Cascaded Voice Pipeline (`STT -> LLM -> TTS`) vs a Native Realtime Speech-to-Speech API?

#### Answer:
- **Native Realtime (Speech-to-Speech)**: Lowest latency (~300–500ms), handles natural turn-taking/barge-in, tone, and non-verbal cues directly. Harder to inspect intermediate transcripts, higher per-minute cost, and stricter tool/guardrail control needed.
- **Cascaded (`STT -> LLM -> TTS`)**: Higher latency (~1s), loses acoustic emotion, **but** allows cheaper modular optimization (swap Whisper/Deepgram/Cartesia), full text-level deterministic guardrails, and exact RAG injection before TTS speaks.

---

### Q05. Why shouldn't you blindly send raw 4000x3000px images to Vision-Language Models?

#### Answer:
VLMs split large images into many high-resolution tiles—inflating **input token cost, TTFT latency, and memory usage** without improving accuracy for general classification or object recognition. Downscale images appropriately (e.g., `detail: "low"` for coarse classification; ~1024–1568px longest edge for standard documents) and reserve high-detail tiling for dense tables, receipts, and small OCR text.

---

### Q06. Explain Knowledge Distillation with synthetic data and its biggest quality risk.

#### Answer:
**Distillation** uses a frontier teacher model to label/solve thousands of tasks (often with Chain-of-Thought) to fine-tune a small, cheap student model. Its biggest risk is **error amplification / style collapse**: if the teacher hallucinates or produces repetitive phrasing and you skip automated verification (unit tests, schema checks, execution verification), the student faithfully memorizes the teacher's mistakes.

---

### Q07. How do you handle multi-page scanned PDFs in a Multimodal pipeline when traditional OCR fails?

#### Answer:
Traditional OCR (`Tesseract`) breaks on multi-column academic layouts, merged financial table cells, checkboxes, and embedded charts. Convert each PDF page to an image (`pdf2image` / `pymupdf`) and pass pages concurrently to a fast **VLM** (`Gemini Flash` / `GPT-4o-mini` / `Qwen2.5-VL`) prompted to emit structured Markdown tables + JSON metadata, storing the clean Markdown in your RAG pipeline.

---

### Q08. What is the difference between Supervised Fine-Tuning (SFT) and Direct Preference Optimization (DPO)?

#### Answer:
- **SFT** minimizes cross-entropy loss on single `(prompt, target_response)` pairs—teaching the model *what* to output (format, task, domain knowledge).
- **DPO** trains on preference triples `(prompt, chosen_response, rejected_response)`, explicitly increasing the probability gap between preferred and dispreferred outputs—ideal for fixing subtle tone issues, reducing verbosity, or eliminating common failure modes after SFT.

---

### Q09. How many training examples do you typically need to see meaningful gains from LoRA SFT?

#### Answer:
For style, formatting, or narrow classification tasks, **100–500 high-quality, diverse examples** often produce dramatic gains (especially for replacing massive few-shot prompts). Complex domain reasoning or distillation typically benefits from **2,000–20,000+ verified examples**. Data **quality, diversity, and zero label noise** matter far more than raw volume.

---

### Q10. Why must you maintain a held-out evaluation set *before* launching a fine-tuning job?

#### Answer:
Training loss decreasing on your training split only proves memorization, not generalization. Without a frozen, uncontaminated held-out eval set evaluated **both before (baseline prompt/RAG) and after fine-tuning**, you cannot verify whether fine-tuning actually outperformed your prompted baseline or silently degraded edge-case accuracy.
