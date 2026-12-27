# Local AI on my own hardware (MacBook Pro M5 Pro 48 GB, RTX 4060 8 GB)

- Last reviewed: 2026-12-27
- Confidence: medium

## What this page is
A shortlist of open-weight models that fit the two machines I actually own, and the jobs I would give each one.
The research was done on 26 Dec 2026, and every source below was accessed that day. It is a desk review: **nothing
here was benchmarked on my machines yet.** VRAM figures for the RTX 4060 are calculated, not measured, and the
speed figures come from other people's machines.

For the general picture, see [Local LLMs](../tools/ai_knowledge/local_llms.md) and the
[Home Lab Hardware Reference](home-lab-hardware-guide.md).

## The machines

- **MacBook Pro:** Apple M5 Pro, 15-core CPU, 16-core GPU, 48 GB unified memory, 307 GB/s memory bandwidth
  ([Apple tech specs](https://support.apple.com/en-us/126318)). After macOS and apps, roughly 36-38 GB is usable
  for weights and context (an estimate, not a measurement).
- **Home server GPU:** one NVIDIA RTX 4060 with 8 GB VRAM. It is shared over time with photo ML, transcription,
  media transcoding, embeddings and image generation, so each model must leave room for the others.

## Mac shortlist

| Rank | Model | Job | Fit and speed | Source |
|---|---|---|---|---|
| 1 | Qwen4-35B-A3B (MoE, 3B active) | fast chat and coding | about 59-78 tok/s with MTP speculation, measured on a **Mac mini** M5 Pro 48 GB with community builds; run in llama.cpp or oMLX | [model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [benchmark](https://github.com/mganesh1610/apple-silicon-mlx-mtp-benchmark) |
| 2 | Muse Glimmer 1.5 30B (open weights, released 18 Dec 2026) | harder reasoning, long documents, agentic coding | 19 GB in Ollama; about 18 tok/s on an M5 Pro (weakly sourced, method not stated) | [model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), [Ollama tags](https://ollama.com/library/muse-glimmer-1.5/tags), [speed report](https://ai-on-mac.com/articles/macbook-ai-development-2026/) |
| 3 | Gemma 4 12B | bulk classification and triage | already in use; I found no evidence that another model triages better | [model card](https://huggingface.co/google/gemma-4-12B-it) |
| 4 | Whisper large-v3-turbo, or BSC's Catalan Whisper fine-tune | speech to text, Catalan included | Parakeet v3 and Qwen3-ASR do not list Catalan | [turbo](https://huggingface.co/openai/whisper-large-v3-turbo), [BSC Catalan](https://huggingface.co/BSC-LT/faster-whisper-bsc-large-v3-cat), [Parakeet v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| 5 | Qwen3-Embedding-0.6B | embeddings | 32K context and up to 1024 dimensions, against 512 tokens for mxbai-embed-large | [model card](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) |

**What I would avoid:** Qwen3-Coder-Next 80B-A3B, which many guides still recommend for 48 GB machines. At 4-bit it is
48.5 GB as Q4_K_M GGUF and 44.8 GB as MLX, so it does not fit with any useful context
([GGUF](https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF), [MLX](https://huggingface.co/mlx-community/Qwen3-Coder-Next-4bit)).

**Runtime:** no runtime wins everything on this chip. In the benchmark above, for Qwen4, oMLX read long prompts about
1.57x faster and used 5-7 GB less memory, while llama.cpp generated tokens 8-15% faster. Those runs were on a Mac
mini, and sustained speed on a laptop may be lower.

## RTX 4060 (8 GB) shortlist

| Rank | Model | Job | VRAM (calculated) | Source |
|---|---|---|---|---|
| 1 | Qwen3.5 4B | triage fallback, short summaries | about 4.0 GiB at 8K context | [GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF) |
| 2 | Qwen3-Embedding-0.6B | search embeddings | small | [model card](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) |
| 3 | Whisper large-v3-turbo in WhisperX; BSC large-v3 fine-tune for Catalan | speech | turbo, with a small batch | [WhisperX](https://raw.githubusercontent.com/m-bain/whisperX/main/README.md), [BSC Catalan](https://huggingface.co/BSC-LT/faster-whisper-bsc-large-v3-cat) |
| 4 | Qwen2.5-Coder 7B | code autocomplete | keep | [model card](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) |
| — | Qwen3.5 9B | better triage | about 7.0 GiB: only when the card is otherwise free | [model card](https://huggingface.co/Qwen/Qwen3.5-9B) |

On embeddings, Qwen's own published table puts Qwen3-Embedding-0.6B ahead of BGE-M3 on retrieval (64.64 against
54.60). That is a vendor figure, and Catalan retrieval is not measured for either model
([Qwen card](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), [BGE-M3](https://huggingface.co/BAAI/bge-m3)).
Switching means re-embedding the whole index.

**Running two at once:** the 4B model plus Whisper turbo (about 5.5-6.5 GiB) fits, and so does the 4B plus BGE-M3.
The 4B plus Whisper large-v3 at batch 8 does not fit, and neither does any 9B model plus Whisper. Large MoE models
with partial CPU offload ([XDA write-up](https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/))
are not worth it for these jobs.

For scale: Qwen2.5 7B ran at 42.2 tok/s on a hosted RTX 4060 in a vendor benchmark, on an old Ollama release
([Database Mart](https://www.databasemart.com/blog/ollama-gpu-benchmark-rtx4060)).

## Gap to the frontier

On the Artificial Analysis Intelligence Index v5.1, Claude Opus 5.6 scores 65, Muse Glimmer 1.5 scores 31 and
Qwen4-35B-A3B scores 24 ([index](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1),
[Muse](https://artificialanalysis.ai/models/muse-glimmer-1-5), [Qwen4](https://artificialanalysis.ai/models/qwen4-35b-a3b),
[Opus 5.6](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)).

So local models earn their place on bulk text, triage, transcription and search, where they cost only electricity.
For judgement and hard coding they score about half of what the frontier models do, and I keep those jobs on a
hosted model.

## What is still unknown

- Measured speeds on the M5 Pro laptop itself for Gemma 4, Muse Glimmer 1.5 and Qwen4.
- Measured speeds on my desktop RTX 4060 for the new picks.
- Any published benchmark for triage or classification quality at this size.
- LM Studio against Ollama on this chip.
- Muse Glimmer 1.5 was 8 days old at review time, and the Qwen4 speed figures come from community builds.

Next step: pull the top two Mac models and the 4B model, and time them on my own prompts.

## Sources / References

All accessed 26 Dec 2026.

- Apple, MacBook Pro (M5 Pro) tech specs: https://support.apple.com/en-us/126318
- Apple-silicon MLX/MTP benchmark (Mac mini M5 Pro 48 GB): https://github.com/mganesh1610/apple-silicon-mlx-mtp-benchmark
- Qwen4-35B-A3B: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Muse Glimmer 1.5 30B: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B and https://ollama.com/library/muse-glimmer-1.5/tags
- Muse Glimmer 1.5 speed report: https://ai-on-mac.com/articles/macbook-ai-development-2026/
- Gemma 4 12B: https://huggingface.co/google/gemma-4-12B-it
- Qwen3-Coder-Next sizes: https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF and https://huggingface.co/mlx-community/Qwen3-Coder-Next-4bit
- Whisper large-v3-turbo: https://huggingface.co/openai/whisper-large-v3-turbo
- BSC Catalan Whisper: https://huggingface.co/BSC-LT/faster-whisper-bsc-large-v3-cat
- Parakeet TDT 0.6B v3: https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3
- Qwen3-ASR 1.7B: https://huggingface.co/Qwen/Qwen3-ASR-1.7B
- Qwen3-Embedding-0.6B: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B
- BGE-M3: https://huggingface.co/BAAI/bge-m3
- Qwen3.5 4B GGUF: https://huggingface.co/unsloth/Qwen3.5-4B-GGUF
- Qwen3.5 9B: https://huggingface.co/Qwen/Qwen3.5-9B
- Qwen2.5-Coder 7B: https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct
- WhisperX: https://raw.githubusercontent.com/m-bain/whisperX/main/README.md
- MoE offload on 8 GB GPUs: https://www.xda-developers.com/i-stopped-thinking-my-8gb-gpu-was-too-small-after-learning-to-offload-moe-llm-layers-to-ram/
- RTX 4060 Ollama benchmark: https://www.databasemart.com/blog/ollama-gpu-benchmark-rtx4060
- Artificial Analysis Intelligence Index v5.1: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1
- Artificial Analysis model pages: https://artificialanalysis.ai/models/muse-glimmer-1-5 , https://artificialanalysis.ai/models/qwen4-35b-a3b , https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6
