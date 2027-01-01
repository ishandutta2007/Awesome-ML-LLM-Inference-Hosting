<p align="center">
  <img src="assets/banner.svg" alt="Awesome ML and LLM Inference Hosting - Serverless GPU Platforms, Managed APIs & Serving Engines" width="100%" />
</p>

# Awesome ML & LLM Inference Hosting

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🚀 Top ML & LLM Inference Hosting Ecosystem (Serverless GPUs, Managed APIs & Serving Engines)

**Curated List of SaaS Inference Platforms & Open-Source LLM Serving Projects**  
*Focused on Serverless GPU Platforms, Managed LLM Inference APIs, Per-Token Pricing & Self-Hosted Serving Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS LLM inference platforms** and **open-source serving engines** for **ML & LLM Inference Hosting**. These tools run trained models—large language models (LLMs), vision-language models (VLMs), and embeddings—on managed or self-hosted GPU infrastructure, handling GPU provisioning, request routing, autoscaling, and token metering so teams can serve production predictions without operating inference clusters themselves.

**Examples** include Together AI, Fireworks AI, Baseten, Modal, Replicate, Hugging Face Inference Endpoints, Groq, Anyscale, OctoAI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the serving-engine layer**. **vLLM** is the most widely deployed open-source LLM serving engine—PagedAttention, continuous batching, and OpenAI-compatible APIs. **SGLang** provides RadixAttention for prefix caching and high-throughput serving. **llama.cpp** enables efficient CPU/GPU inference with GGUF quantization, often outperforming vLLM on single-request workloads under connection reuse. **NVIDIA Dynamo** is an open-source orchestration layer above inference engines—disaggregated prefill/decode, KV-aware routing, and multi-node scaling. The gap versus SaaS is **managed GPU capacity and zero-ops scaling**—Together AI serves 200+ models with per-token billing, while self-hosted engines require you to provision GPUs, manage autoscaling, and operate the serving stack.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global AI and LLM inference hosting market is estimated at **$15B–$25B+ in annual spend** and is growing rapidly as enterprises shift from model training to production inference. The sector is **moderately fragmented**, with specialized serverless GPU providers (Modal, Baseten, Together AI, Fireworks AI), custom-silicon challengers (Groq), and hyperscalers competing on latency, per-token economics, and open-weights catalog breadth rather than a single winner-take-all platform.

## ☁️ SaaS/Hosted Platforms

| Platform | Company Size (Revenue / Valuation) | Key Capabilities & Positioning | Pricing | Free Tier Limit | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Elastic Inference Service](https://www.elastic.co/)** | `~$10B+ market cap` (NYSE: ESTC) | Managed LLM usage within Elasticsearch Serverless with linear throughput scaling. | From `$0.08/M` tokens (Elastic Inference Service) | `1,000` free Agent Builder executions / `10,000` free Workflows | Elastic users wanting managed LLM inference inside Elasticsearch Serverless |
| **[Groq](https://groq.com/)** | `$6.9B valuation` | Custom LPU silicon delivering ultra-low-latency inference (~500 tok/s, 5–10× faster decode than GPUs). | From `$0.075/M` input, `$0.30/M` output (GPT-OSS 20B) | `~30 RPM`, `6,000–30,000 TPM`, `100K–500K` daily tokens | Voice agents and real-time translation where generation speed is critical |
| **[Hugging Face Inference Endpoints](https://huggingface.co/inference-endpoints)** | `$4.5B valuation` | Dedicated autoscaling inference directly from the HF Hub with uniform global pricing. | From `$0.033/hr` CPU / `$0.50/hr` T4 GPU | `$2/mo` included inference credits on Inference Providers | Teams wanting dedicated, autoscaling inference with transparent published rates |
| **[Together AI](https://www.together.ai/)** | `$3.3B valuation` | Breadth-optimized inference platform with 200+ open-source models, fine-tuning, and automatic prompt caching. | From `$0.15/M` input, `$0.60/M` output (GPT-OSS 120B) | `$1`–`$5` signup trial credits (rate-limited free tier on select models) | Teams wanting the broadest open-weights catalog with per-token billing and fine-tuning |
| **[Baseten](https://www.baseten.co/)** | `$2.15B valuation` | Enterprise-grade GPU platform with Truss packaging, T4–B200 GPUs, and cold-start mitigation. | From `$6.50/hr` per-minute dedicated GPU | `$30` free trial credits on signup | Teams wanting dedicated GPU exclusivity with per-minute billing and enterprise support |
| **[Modal](https://modal.com/)** | `$1.1B valuation` | Python-native serverless GPU platform (`@modal.function`) with 2–4s pre-warmed cold starts and scale-to-zero. | From `$0.000694/sec` (`~$2.50/hr` A100 80GB) | `$30/mo` ongoing compute credits (up to 3 seats, 10 GPUs, 100 containers) | Spiky or unpredictable Python workloads wanting per-second billing |
| **[Anyscale](https://www.anyscale.com/)** | `$1.0B valuation` | Distributed Python platform combining Ray compute and serverless inference on one API. | From `$0.39/M` tokens (Llama 3.3 70B) / `$0.5682/hr` T4 GPU | `$100` free credits on signup | Teams wanting Ray-based distributed compute and inference on one platform |
| **[Fireworks AI](https://fireworks.ai/)** | `$552M valuation` | Latency-optimized GPU platform with FireAttention engine (4× lower latency than vLLM) and batch tier at ~50% off. | From `$0.10/M` tokens (serverless) / `$10.00/hr` (B200 GPU) | `$1` free trial credits (10 RPM without card; no permanent free tier) | Latency-sensitive workloads and fine-tuned LoRA serving without premium pricing |
| **[Replicate](https://replicate.com/)** | `$350M valuation` | Multimodal breadth platform for image, video, and audio models with Zapier/Vercel integrations. | From `$0.000100/sec` CPU (`~$0.36/hr`) / `$0.000225/sec` T4 GPU | Limited free trial predictions (unpaid tier capped at 1 req/sec) | Teams experimenting with image, video, or audio models |
| **[OctoAI](https://octo.ai/)** | `$250M est. valuation` (acq. by NVIDIA) | Agent-focused inference platform supporting text, image, and audio with low per-task cost (`$0.011`/task). | From `$0.01/M` input, `$0.02/M` output (LFM 2.2 6B) | `$10` free trial credits on signup | Agent workflows needing multimodal text, image, and audio inference |

## 🛠️ Open-Source GitHub Projects

- **[Ollama](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  **Simplified local LLM runner with OpenAI-compatible API**—easy model pulling, GGUF/Safetensors support, and cross-platform execution. **Best for**: local development and small-scale deployment—accepting lower throughput than vLLM or TensorRT-LLM.

- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=social&color=white)](https://github.com/ggerganov/llama.cpp/stargazers)  
  **Efficient CPU/GPU inference with GGUF quantization**—runs LLMs on consumer hardware with quantized weights. **Performance**: on RTX 4090 with Qwen2.5-1.5B, **180 tok/s at batch 1**, **752 tok/s at batch 8**, **2,157 tok/s at batch 64** (Q4_K_M). **Critical finding**: with one request at a time, **llama.cpp delivered 2.35× the throughput of vLLM under connection reuse**—but nearly tied when each request opened a new connection. **GSM8K accuracy**: **52.4% ± 2.2%** (Q4_K_M). **Best for**: teams wanting efficient inference on consumer GPUs or CPUs with quantization—accepting that throughput depends heavily on HTTP connection handling.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  **High-throughput LLM serving engine**—PagedAttention for efficient KV cache management, continuous batching, and OpenAI-compatible APIs. **Concurrency behavior**: on H100 with Llama-2-7B, **80% success at concurrency 1**, **75% at concurrency 4, 8, and 16**, dropping to **66.7% at 32** and **50% at 64**. **Memory**: allocates GPU memory aggressively—**1B models may reach ~90% of total GPU memory**. **Best for**: teams wanting the most widely deployed open-source LLM serving engine with PagedAttention—accepting aggressive GPU memory allocation and strict context length limits.

- **[LocalAI](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  **Drop-in OpenAI-compatible REST API for local inferencing**—supports LLMs, image generation, audio, and embeddings across CPU and GPU backends without external cloud dependencies. **Best for**: self-hosted multi-modal local inference stacks.

- **[SGLang](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  **Fast LLM serving with RadixAttention for prefix caching**—moderate memory usage (**~40% of GPU memory for 7B models**). **Concurrency**: maintains **>70% success rates at lower concurrencies (1, 4, 8)** on A6000, but **almost no valid responses beyond concurrency 16**. **Requires**: additional Python server implementation. **Best for**: teams wanting prefix caching and efficient serving at moderate concurrency—accepting that high-concurrency stability is limited.

- **[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  **NVIDIA's LLM inference library**—optimized for NVIDIA GPUs with TensorRT compilation. **Concurrency**: **85.7% success at concurrency 1**, **89.2% at 4**, **87.7% at 8**, **78.5% at 16**, **68.6% at 32**, **67.2% at 64** on H100 with Llama-2-7B—more stable at high concurrency than vLLM or TGI. **Memory**: utilizes **full available GPU memory**. **Limitation**: supports only chat-oriented models in current evaluation. **Best for**: teams on NVIDIA GPUs wanting maximum stable concurrency—accepting full GPU memory utilization and chat-only model support.

- **[TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  **Hugging Face's LLM serving toolkit**—prefix caching and FlashInfer optimizations. **Concurrency**: **83.3% at concurrency 1**, **87.5% at 4**, **82.5% at 8**, declining to **67.1% at 16**, **56.5% at 32**, and **25% at 64** on H100 with Llama-2-7B. **Memory**: consumes **~90% of GPU memory for 8B models**. **Best for**: teams in the Hugging Face ecosystem wanting optimized serving—accepting substantial GPU memory consumption and declining high-concurrency performance.

- **[NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  **Production-grade multi-framework inference server**—supports TensorRT-LLM, vLLM, PyTorch, ONNX Runtime, and dynamic batching across multi-GPU and multi-node deployments. **Best for**: enterprise ML teams standardizing heterogeneous model serving.

- **[LMDeploy](https://github.com/InternLM/lmdeploy)** [![GitHub_Stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=social&color=white)](https://github.com/InternLM/lmdeploy/stargazers)  
  **Efficient LLM serving toolkit**—TurboMind engine with persistent batching, KV-cache quantization, and stable capacity under increasing concurrency. **Best for**: teams wanting an additional high-performance serving option.

- **[NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dynamo/dynamo?style=social&color=white)](https://github.com/ai-dynamo/dynamo/stargazers)  
  **Open-source datacenter-scale inference orchestration**—sits above vLLM, SGLang, TensorRT-LLM, and PyTorch to coordinate multi-node inference. **Capabilities**: **disaggregated prefill/decode** (independent scaling of each phase); **KV-aware routing** (eliminates redundant prefill—**2× faster TTFT**); **KV Block Manager** (offloads KV cache GPU → CPU → SSD → remote storage); **ModelExpress** (**7× faster cold-start** via GPU-to-GPU weight streaming); **Planner** (SLA-driven autoscaling); **Grove** (K8s operator for topology-aware gang scheduling). **Performance**: **750× higher throughput** on DeepSeek-R1 on GB300 NVL72. **Best for**: teams serving LLMs across multiple GPUs or nodes needing coordinated disaggregated serving—accepting that it is an orchestration layer, not a standalone inference engine.

**Frameworks for building custom systems**: For **the most widely deployed open-source LLM serving engine**, **vLLM** provides PagedAttention, continuous batching, and OpenAI-compatible APIs—accepting aggressive GPU memory allocation and concurrency limits beyond 32. For **prefix caching with moderate memory usage**, **SGLang** uses RadixAttention at ~40% GPU memory for 7B models—accepting limited high-concurrency stability. For **efficient CPU/GPU inference with quantization**, **llama.cpp** runs GGUF models on consumer hardware—with 2.35× throughput advantage over vLLM under connection reuse at single-request concurrency. For **multi-node coordinated serving**, **NVIDIA Dynamo** provides disaggregated prefill/decode, KV-aware routing, and 7× faster cold starts—sitting above vLLM, SGLang, and TensorRT-LLM. For **maximum stable concurrency on NVIDIA GPUs**, **TensorRT-LLM** maintains 67.2% success at concurrency 64—accepting full GPU memory utilization. **No open-source project matches Together AI's 200+ model catalog** or **Fireworks AI's FireAttention latency claims**—those are commercial platform capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Per-token vs. per-minute vs. per-second billing are not directly comparable**: Fireworks and Together show **$/M tokens**; Baseten shows **$/minute**; Modal shows **$/second**; Replicate shows **$/prediction**. You cannot compare them head-to-head without modeling your workload. **Rough rule**: above ~30% sustained utilization of a dedicated GPU, per-minute (Baseten, Modal) starts to beat per-token (Fireworks, Together). Below that, per-token wins because you avoid paying for idle.
- **Per-token pricing compresses toward the serving engine's cost curve, not the hardware's**: Fireworks runs its own custom engine (FireAttention) on shared GPUs—the per-token rate reflects their utilization curve, not raw GPU cost. This is why **Together and Baseten published identical rates for Inkling ($1.00 input / $4.05 output)**—the ~34% cost gap between them in one benchmark was entirely a token-count effect (retries), not a pricing effect.
- **Groq is the production pick for latency-sensitive use cases**: Custom silicon (LPU) delivers **5–10× faster decode** than GPU-based clusters—but per-token pricing is higher (~$0.99/M on Llama-70B late 2025). **Best for**: voice agents and real-time translation where speed is the primary constraint.
- **llama.cpp's throughput advantage depends on HTTP connection handling**: Under connection reuse with one request at a time, **llama.cpp delivered 2.35× the throughput of vLLM**—but nearly tied when each request opened a new connection. This is a critical benchmarking detail that can invert conclusions.
- **vLLM and TGI degrade at high concurrency**: vLLM drops to **50% success at concurrency 64**; TGI drops to **25% at concurrency 64**. **TensorRT-LLM** maintains **67.2% at concurrency 64**—the most stable at high concurrency in one benchmark. Choose based on your expected concurrency, not just peak throughput.
- **Fireworks AI has no permanent free tier**: Trial credits only (e.g., Fire Pass). **Rate limits**: 6,000 RPM ceiling; 10 RPM without a card. **On-demand GPU rental**: $10.00/B200-hour—billed per GPU-second, and dedicated boxes bill while idle during development.
- **Hugging Face Inference Endpoints bill per minute while running**: **CPU from $0.033/hour**; **T4 at $0.50/hr**; **A100 at $2.50/hr**; **H200 at $5.00/hr**. Instance costs the same in every region. You pay for running instances even when idle—autoscaling helps but does not eliminate idle cost.
- **Groq's free tier is rate-limited**: ~30 RPM, 6,000–30,000 TPM, 100K–500K daily tokens depending on model. **Elastic Inference Service** starts at **$0.08/M tokens**—but it is an add-on to Elasticsearch Serverless, not a standalone service.

---

**Made for ML engineers, platform teams, and architects evaluating LLM inference hosting and serving engine infrastructure.**  
Let's make inference hosting choices more open, concurrency-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-LLM-Inference-Hosting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-LLM-Inference-Hosting&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated guide to ML & LLM inference hosting! If you found this repository helpful, please consider **starring, forking, and sharing** it with your team.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-ML-LLM-Inference-Hosting&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-ML-LLM-Inference-Hosting_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-ML-LLM-Inference-Hosting_growth.svg">
  </picture>
</a>
