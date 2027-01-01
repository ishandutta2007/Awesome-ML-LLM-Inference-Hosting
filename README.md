# Awesome-ML-LLM-Inference-Hosting

## Top ML & LLM Inference Hosting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Serverless GPU Platforms, Managed Inference APIs & Self-Hosted Serving Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML & LLM Inference Hosting**. These tools run trained models—large language models, vision models, embeddings—on managed infrastructure, handling GPU provisioning, request routing, autoscaling, and token metering so teams can serve predictions without operating inference clusters themselves.

**Examples** include Together AI, Fireworks AI, Baseten, Modal, Replicate, Hugging Face Inference Endpoints, Groq, Anyscale, OctoAI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the serving-engine layer**. **vLLM** is the most widely deployed open-source LLM serving engine—PagedAttention, continuous batching, and OpenAI-compatible APIs. **SGLang** provides RadixAttention for prefix caching and high-throughput serving. **llama.cpp** enables efficient CPU/GPU inference with GGUF quantization, often outperforming vLLM on single-request workloads under connection reuse. **NVIDIA Dynamo** is an open-source orchestration layer above inference engines—disaggregated prefill/decode, KV-aware routing, and multi-node scaling. The gap versus SaaS is **managed GPU capacity and zero-ops scaling**—Together AI serves 200+ models with per-token billing, while self-hosted engines require you to provision GPUs, manage autoscaling, and operate the serving stack.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Together AI](https://www.together.ai/)**  
  **Breadth-optimized inference platform with 200+ models**—serves open-source releases within days of upstream publication. **Pricing**: per-token rates vary by model; **DeepSeek V4 Pro 0813 at $1.32/M input, $3.96/M output**; **GPT-OSS 120B at $0.15/M input, $0.60/M output** with automatic prompt caching. **Fine-tuning and training** available in the same API. **Positioning**: 50–70% cheaper than Replicate on equivalent LLM models—the "AI Native Cloud" strategy is volume and catalog breadth. **Best for**: teams wanting the broadest open-weights catalog with per-token billing and fine-tuning—accepting that per-token pricing compresses toward the serving engine's cost curve, not the hardware's.

- **[Fireworks AI](https://fireworks.ai/)**  
  **Latency-optimized GPU platform with FireAttention engine**—marketed as **4× lower latency than vLLM** on equivalent configurations. **Pricing**: per-token rates for serverless; **on-demand GPU rental at $10.00/B200-hour** (billed per GPU-second); **batch tier at ~50% of serverless rate** for non-interactive workloads. **Fine-tuned LoRA models served at the same rate as base models**—a real differentiator versus providers that charge a premium. **Rate limits**: **6,000 RPM ceiling**; 10 RPM without a card; spend tiers from $50–$50,000/month. **Critical caveat**: **no permanent free tier**—trial credits only. **Best for**: latency-sensitive workloads and teams wanting fine-tuned LoRA serving without premium pricing—accepting that FireAttention claims are vendor-published and dedicated GPU rentals bill while idle.

- **[Baseten](https://www.baseten.co/)**  
  **Enterprise-polish GPU platform with Truss packaging**—Truss framework bundles dependencies, secrets, and serving config in one manifest. **Pricing**: **per-minute billing** for dedicated GPUs (T4 through B200); **$6.50/hr per-minute dedicated** rate observed. **GPU range**: T4 through B200. **Positioning**: enterprise-grade with reasonable cold-start mitigation. **Best for**: teams wanting dedicated GPU exclusivity with per-minute billing and enterprise support—accepting that per-minute wins only above ~30% sustained utilization of a dedicated GPU.

- **[Modal](https://modal.com/)**  
  **Python-native serverless GPU platform with per-second billing**—infrastructure-as-code in pure Python; decorate a function with `@modal.function(gpu="A100")` and deploy with one command. **Pricing**: **A100 80GB at $0.000694/sec (~$2.50/hr)**; **H100 SXM5 at $0.001097/sec (~$3.95/hr)**; **1 TiB/month egress included**. **Starter plan**: **$30/month ongoing compute credits** (up to 3 seats, max 10 concurrent GPUs, 100 containers). **Cold starts**: **2–4s with pre-warming**; **<1s for small models**. **Per-second billing with scale-to-zero**—no charge when idle. **Best for**: teams with spiky or unpredictable Python workloads wanting per-second billing without cluster management—accepting that per-hour rates may appear higher than reserved instances.

- **[Replicate](https://replicate.com/)**  
  **Multimodal breadth platform with pay-per-prediction pricing**—the default platform for image, video, and audio models. **Pricing**: **per-second compute starting at $0.000100/sec (~$0.36/hr CPU)** and **$0.000225/sec (~$0.81/hr Nvidia T4 GPU)**. **Free tier**: limited free trial predictions on select models; API requires prepaid balance; unpaid tier rate-limited to **1 req/sec (6 RPM)**. **Positioning**: less competitive on LLM per-token rates but wins on multimodal variety and integration ecosystem (Zapier, Vercel, CMS plugins). **Best for**: teams experimenting with image, video, or audio models—accepting that LLM per-token economics are not Replicate's strength.

- **[Hugging Face Inference Endpoints](https://huggingface.co/inference-endpoints)**  
  **Dedicated autoscaling inference with published hourly rates**—deploy any ML model on dedicated infrastructure from the HF Hub. **Pricing**: **CPU instances from $0.033/hour** (Intel Sapphire Rapids, 1 vCPU, 2GB); **GPU instances**: **NVIDIA T4 at $0.50/hr** (16GB), **L4 at $0.80/hr** (24GB), **A10G at $1.00/hr** (24GB), **L40S at $1.80/hr** (48GB), **A100 at $2.50/hr** (80GB), **H200 at $5.00/hr** (141GB), **RTX PRO 6000 at $2.75/hr** (96GB). **Billing**: per-minute; instance costs the same in every region. **Free tier**: **$2 of included inference credits monthly** on Inference Providers. **Best for**: teams wanting dedicated, autoscaling inference with transparent published rates—accepting that you pay for running instances even when idle.

- **[Groq](https://groq.com/)**  
  **LPU-based ultra-low-latency inference**—delivers industry-leading generation speeds (**~500 tok/s**). **Pricing**: **$0.075/M input, $0.30/M output** (GPT-OSS 20B); **$0.15/$0.60** (GPT-OSS 120B). **Free tier**: **~30 RPM, 6,000–30,000 TPM, 100K–500K daily tokens** depending on model. **Positioning**: custom silicon (LPU) delivers 5–10× faster decode than GPU-based clusters—the production pick for voice agents and real-time translation. **Best for**: latency-critical applications where generation speed is the primary constraint—accepting that per-token pricing is higher than GPU platforms.

- **[Anyscale](https://www.anyscale.com/)**  
  **Distributed Python platform with Ray and serverless inference**—**pay-as-you-go with no monthly minimum**; committed contracts unlock volume discounts. **Pricing**: **Llama 3.3 70B at $0.39/M input and output**; **DeepSeek-R1 at $1.00/M**; **CPU-only Ray compute at $0.0135/hr**; **T4 at $0.5682/hr**, **A10G at $1.3635/hr**, **A100 at $4.9591/hr**. **$100 free credits on signup**. **Positioning**: the only open-weights host that goes from serverless chat endpoint to multi-node distributed training job on one account and one Python API. **Best for**: teams wanting Ray-based distributed compute and inference on one platform—accepting that per-accelerator pricing adds up for long-running jobs without committed contracts.

- **[Elastic Inference Service](https://www.elastic.co/)**  
  **Managed LLM usage within Elasticsearch Serverless**—**as low as $0.08 per million tokens** for Elastic Inference Service; **Elastic Managed LLM at $4.50/M input and $21/M output**. **Billing**: usage-based, measured in millions of tokens—linear scaling with throughput. **Agent Builder**: **1,000 free executions**, then **$0.025/execution**; **Workflows**: **10,000 free executions**, then **$0.0108/execution**. **Best for**: Elastic users wanting managed LLM inference within their existing Elasticsearch Serverless deployment—accepting that it is an add-on to the Elastic platform, not a standalone inference service.

- **[OctoAI](https://octo.ai/)**  
  **Inference platform with text, image, and audio for agents**—**CodeLlama 34B Instruct at $0.8/M input and output**; **LFM 2.2 6b at $0.01/M input, $0.02/M output** (lowest recorded request cost). **Cost per task**: **$0.011** with 1,500 scaffold tokens. **Positioning**: agent-focused inference with multimodal capabilities. **Best for**: agent workflows needing text, image, and audio inference—accepting that detailed pricing varies by model and task.

## Open-Source GitHub Projects

- **[vLLM](https://github.com/vllm-project/vllm)**  
  **High-throughput LLM serving engine**—PagedAttention for efficient KV cache management, continuous batching, and OpenAI-compatible APIs. **Concurrency behavior**: on H100 with Llama-2-7B, **80% success at concurrency 1**, **75% at concurrency 4, 8, and 16**, dropping to **66.7% at 32** and **50% at 64**. **Memory**: allocates GPU memory aggressively—**1B models may reach ~90% of total GPU memory**. **Best for**: teams wanting the most widely deployed open-source LLM serving engine with PagedAttention—accepting aggressive GPU memory allocation and strict context length limits.

- **[SGLang](https://github.com/sgl-project/sglang)**  
  **Fast LLM serving with RadixAttention for prefix caching**—moderate memory usage (**~40% of GPU memory for 7B models**). **Concurrency**: maintains **>70% success rates at lower concurrencies (1, 4, 8)** on A6000, but **almost no valid responses beyond concurrency 16**. **Requires**: additional Python server implementation. **Best for**: teams wanting prefix caching and efficient serving at moderate concurrency—accepting that high-concurrency stability is limited.

- **[llama.cpp](https://github.com/ggerganov/llama.cpp)**  
  **Efficient CPU/GPU inference with GGUF quantization**—runs LLMs on consumer hardware with quantized weights. **Performance**: on RTX 4090 with Qwen2.5-1.5B, **180 tok/s at batch 1**, **752 tok/s at batch 8**, **2,157 tok/s at batch 64** (Q4_K_M). **Critical finding**: with one request at a time, **llama.cpp delivered 2.35× the throughput of vLLM under connection reuse**—but nearly tied when each request opened a new connection. **GSM8K accuracy**: **52.4% ± 2.2%** (Q4_K_M). **Best for**: teams wanting efficient inference on consumer GPUs or CPUs with quantization—accepting that throughput depends heavily on HTTP connection handling.

- **[NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)**  
  **Open-source datacenter-scale inference orchestration**—sits above vLLM, SGLang, TensorRT-LLM, and PyTorch to coordinate multi-node inference. **Capabilities**: **disaggregated prefill/decode** (independent scaling of each phase); **KV-aware routing** (eliminates redundant prefill—**2× faster TTFT**); **KV Block Manager** (offloads KV cache GPU → CPU → SSD → remote storage); **ModelExpress** (**7× faster cold-start** via GPU-to-GPU weight streaming); **Planner** (SLA-driven autoscaling); **Grove** (K8s operator for topology-aware gang scheduling). **Performance**: **750× higher throughput** on DeepSeek-R1 on GB300 NVL72. **Best for**: teams serving LLMs across multiple GPUs or nodes needing coordinated disaggregated serving—accepting that it is an orchestration layer, not a standalone inference engine.

- **[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)**  
  **NVIDIA's LLM inference library**—optimized for NVIDIA GPUs with TensorRT compilation. **Concurrency**: **85.7% success at concurrency 1**, **89.2% at 4**, **87.7% at 8**, **78.5% at 16**, **68.6% at 32**, **67.2% at 64** on H100 with Llama-2-7B—more stable at high concurrency than vLLM or TGI. **Memory**: utilizes **full available GPU memory**. **Limitation**: supports only chat-oriented models in current evaluation. **Best for**: teams on NVIDIA GPUs wanting maximum stable concurrency—accepting full GPU memory utilization and chat-only model support.

- **[TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference)**  
  **Hugging Face's LLM serving toolkit**—prefix caching and FlashInfer optimizations. **Concurrency**: **83.3% at concurrency 1**, **87.5% at 4**, **82.5% at 8**, declining to **67.1% at 16**, **56.5% at 32**, and **25% at 64** on H100 with Llama-2-7B. **Memory**: consumes **~90% of GPU memory for 8B models**. **Best for**: teams in the Hugging Face ecosystem wanting optimized serving—accepting substantial GPU memory consumption and declining high-concurrency performance.

### Additional Strong Open-Source Options

- **LMDeploy** — Efficient LLM serving toolkit—stable capacity under increasing concurrency alongside vLLM, TGI, and TensorRT-LLM. **Best for**: teams wanting an additional high-performance serving option.
- **Ollama** — Simplified local LLM runner with OpenAI-compatible API—easy model pulling and running. **Best for**: local development and small-scale deployment—accepting lower throughput than vLLM or TensorRT-LLM.
- **Turing Engine** — Small, readable LLM inference server for testing KV-cache and quantization ideas—every number in docs comes from committed results files. **Best for**: researchers wanting a hackable inference server for experimentation—accepting that it is not faster than vLLM or llama.cpp in most settings.

**Frameworks for building custom systems**: For **the most widely deployed open-source LLM serving engine**, **vLLM** provides PagedAttention, continuous batching, and OpenAI-compatible APIs—accepting aggressive GPU memory allocation and concurrency limits beyond 32. For **prefix caching with moderate memory usage**, **SGLang** uses RadixAttention at ~40% GPU memory for 7B models—accepting limited high-concurrency stability. For **efficient CPU/GPU inference with quantization**, **llama.cpp** runs GGUF models on consumer hardware—with 2.35× throughput advantage over vLLM under connection reuse at single-request concurrency. For **multi-node coordinated serving**, **NVIDIA Dynamo** provides disaggregated prefill/decode, KV-aware routing, and 7× faster cold starts—sitting above vLLM, SGLang, and TensorRT-LLM. For **maximum stable concurrency on NVIDIA GPUs**, **TensorRT-LLM** maintains 67.2% success at concurrency 64—accepting full GPU memory utilization. **No open-source project matches Together AI's 200+ model catalog** or **Fireworks AI's FireAttention latency claims**—those are commercial platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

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
