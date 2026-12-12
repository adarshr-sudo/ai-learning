# AI learning plan — 6 months

**Window:** December 2026 → June 2027 · **~265 hours** · **6 projects, one per month**

The rule that keeps this honest: each month ends with a **runnable project**, not a certificate. If the project doesn't work, the month doesn't count.

| Month | Theme | Project | Hours |
|---|---|---|---|
| 1 | AI & LLM fundamentals | Mini GPT from scratch | ~45h |
| 2 | LLM application engineering | Intelligent document processor | ~40h |
| 3 | Advanced RAG | Repo assistant (indexes Kubernetes) | ~45h |
| 4 | Agentic AI & MCP | Kubernetes AI troubleshooting agent | ~45h |
| 5 | Open-source models & fine-tuning | Incident classification model | ~45h |
| 6 | Production AI systems | Capstone: end-to-end production system | ~45h |

---

## Month 1 — AI & LLM fundamentals

**Primary course:** [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — Andrej Karpathy · free · video + coding.
Best starting point for understanding neural networks and GPT internals *as a software engineer*: you implement the components yourself instead of consuming a library.

| Resource | What to learn |
|---|---|
| [PyTorch Tutorials](https://pytorch.org/tutorials/) | Tensors, autograd, neural networks |
| [3Blue1Brown — Neural Networks](https://www.3blue1brown.com/topics/neural-networks) | Mathematical intuition |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | Tokenization and transformers |
| Build GPT from scratch | Implementing GPT |
| [Stanford CS336](https://stanford-cs336.github.io/) | Advanced language model internals |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Visual explanation of transformers |

**Papers:** *Attention Is All You Need* · *Language Models are Few-Shot Learners*

| Week | Focus |
|---|---|
| 1 | PyTorch, tensors and neural networks |
| 2 | Backpropagation, micrograd and makemore |
| 3 | Tokenization, embeddings and attention |
| 4 | Transformers and GPT implementation |

**Project — Mini GPT.** Implement and train a small GPT in PyTorch, without Hugging Face's model implementations. Target: trained on a small corpus, generating coherent text, with the attention implementation and training loop written by hand.

---

## Month 2 — LLM application engineering

**Primary course:** [Full Stack LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) — free · lectures and practical engineering.
Covers the engineering side of LLM applications. It's from 2023, so supplement with current API documentation — treat the architecture lessons as durable and the API details as perishable.

| Resource | What to learn |
|---|---|
| [OpenAI Prompt Engineering](https://platform.openai.com/docs/guides/prompt-engineering) | Prompt and context design |
| [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) | Schema-based JSON responses |
| [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling) | Tool integration |
| [OpenAI Cookbook](https://cookbook.openai.com/) | Practical implementations |
| [Anthropic Documentation](https://docs.anthropic.com/) | Claude APIs and prompting |
| [Google Gemini Documentation](https://ai.google.dev/docs) | Multimodal applications |
| [Ollama Documentation](https://github.com/ollama/ollama) | Local model APIs |
| [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) | Building AI backend services |

| Week | Focus |
|---|---|
| 5 | Model APIs and prompt engineering |
| 6 | Streaming, structured outputs and function calling |
| 7 | Multimodal AI and local inference |
| 8 | Document processing service |

**Project — Intelligent document processor.** Extract structured information from invoices, financial statements and contracts. Compare models on **accuracy, cost and latency** — the comparison is the point; a single-model demo proves nothing.

---

## Month 3 — Advanced RAG

**Primary course:** [Qdrant Essentials](https://qdrant.tech/course/essentials/) — hands-on vector search engineering.
The most relevant RAG material for a backend engineer: vector search, HNSW, hybrid retrieval, reranking, quantization and retrieval *evaluation*.

| Resource | What to learn |
|---|---|
| [Sentence Transformers](https://sbert.net/) | Embedding models |
| [pgvector](https://github.com/pgvector/pgvector) | PostgreSQL vector search |
| [Qdrant Hybrid Search Tutorial](https://qdrant.tech/documentation/tutorials-basics/) | Hybrid search and reranking |
| [LlamaIndex Documentation](https://docs.llamaindex.ai/) | Document ingestion and retrieval |
| [Ragas](https://docs.ragas.io/) | RAG evaluation |
| [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) | Additional guided RAG exercises |

**Papers:** *Retrieval-Augmented Generation* · *Dense Passage Retrieval* · *Lost in the Middle* · *ColBERT*

| Week | Focus |
|---|---|
| 9 | Embeddings and vector similarity |
| 10 | Vector databases and indexing |
| 11 | Chunking and metadata filtering |
| 12 | Hybrid search and reranking |
| 13 | RAG evaluation and final project |

**Project — GitHub repository assistant.** Index a large open-source repo (Kubernetes) and answer architectural and implementation questions **with references to actual files and functions**. Cited answers or it doesn't count.

---

## Month 4 — Agentic AI & MCP

**Primary courses:** [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course) — theory and practical assignments · [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course) — practical MCP implementations.

| Resource | What to learn |
|---|---|
| [LangChain Academy](https://academy.langchain.com/) | LangGraph and agent orchestration |
| [Model Context Protocol](https://modelcontextprotocol.io/) | Protocol architecture |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Building servers and clients |
| [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) | Go-based infrastructure tools |
| [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents) | Agent architecture patterns |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Agent implementation and tracing |

**Papers:** *ReAct: Reasoning and Acting* · *Toolformer* · *Reflexion*

| Week | Focus |
|---|---|
| 14 | Agent loops and tool calling from scratch |
| 15 | LangGraph, state management and memory |
| 16 | MCP servers and clients |
| 17 | Human approvals, recovery and agent project |

**Project — Kubernetes AI troubleshooting agent.** MCP integrations for Kubernetes, Prometheus and Grafana. The agent investigates incidents, proposes a root cause and recommends remediation — **with human approval required before any infrastructure change.** Write the MCP server in Go; that's the part that makes it infrastructure rather than a demo.

---

## Month 5 — Open-source models & fine-tuning

**Primary course:** [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) — revisit with the emphasis on datasets, training, fine-tuning and evaluation.

| Resource | What to learn |
|---|---|
| [HF Transformers](https://huggingface.co/docs/transformers) | Model internals and inference |
| [HF Datasets](https://huggingface.co/docs/datasets) | Training data preparation |
| [HF PEFT](https://huggingface.co/docs/peft) | Parameter-efficient fine-tuning |
| [HF TRL](https://huggingface.co/docs/trl) | Supervised fine-tuning and post-training |
| [Unsloth](https://docs.unsloth.ai/) | Efficient fine-tuning |
| [Apple MLX](https://ml-explore.github.io/mlx/) | Apple Silicon ML framework |
| [MLX-LM](https://github.com/ml-explore/mlx-examples/tree/main/llms) | Local inference and fine-tuning on Mac |
| [vLLM](https://docs.vllm.ai/) | High-performance inference |

**Papers:** *LoRA* · *QLoRA* · *Direct Preference Optimization*

| Week | Focus |
|---|---|
| 18 | Open-weight model architectures |
| 19 | Quantization and local inference |
| 20 | Dataset preparation and LoRA |
| 21 | Fine-tuning and benchmarking |

**Project — Technical incident classification model.** Fine-tune a small model on a set of technical incidents; compare base model vs fine-tuned vs commercial APIs on accuracy and cost per 1,000 classifications. Start with MLX on the M4 MacBook; move to cloud NVIDIA GPUs only when CUDA-dependent tooling demands it.

---

## Month 6 — Production AI systems

**Primary courses:** [Full Stack Deep Learning — LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) (deployment, evaluation, production engineering) · [Stanford CS336](https://stanford-cs336.github.io/) (advanced systems: resource accounting, GPU performance, optimisation).

| Resource | What to learn |
|---|---|
| [LiteLLM](https://docs.litellm.ai/) | AI gateways, routing, budgets and fallback |
| [vLLM](https://docs.vllm.ai/) | Model serving and batching |
| [Langfuse](https://langfuse.com/docs) | AI observability and tracing |
| [DeepEval](https://docs.confident-ai.com/) | Automated evaluations |
| [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/) | GPU infrastructure |
| [KubeRay](https://docs.ray.io/en/latest/cluster/kubernetes/index.html) | Distributed AI workloads |
| [Ray Serve](https://docs.ray.io/en/latest/serve/index.html) | Distributed inference |
| [OWASP GenAI Security](https://genai.owasp.org/) | LLM application security |
| [HF LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) | Historical model benchmarking approaches |

**Papers:** *PagedAttention (vLLM)* · *FlashAttention* · *Speculative Decoding* · *DistServe*

| Week | Focus |
|---|---|
| 22 | Deployment and serving: vLLM, batching, autoscaling |
| 23 | Evals in production: DeepEval, Langfuse, regression gates |
| 24 | GPU and distributed infrastructure: operator, KubeRay, Ray Serve, cost per token |
| 25 | Security and guardrails: OWASP LLM top 10, prompt injection, approval gates |
| 26 | Capstone: end-to-end system, benchmarked and documented |

> Weeks 22–26 were not in the original plan; they're my extension to match the resources listed for this month. Edit freely.

**Project — Capstone.** One system, end to end: an existing service (most likely the Kubernetes troubleshooting agent from Month 4) deployed with vLLM or a managed gateway, traced in Langfuse, gated by automated evals, with a cost-per-request figure and a documented threat model.

---

## How this plan bends for my situation

I'm an infrastructure engineer, not an ML researcher. Three deliberate calibrations:

1. **Months 1 and 5 are the only deep-ML months.** Everything else is engineering. Understanding attention matters; reproducing a training pipeline from a paper does not.
2. **Month 4 is the highest-value month** — MCP server in Go, K8s/Prometheus/Grafana integrations, human approval gates. That's the intersection of what I already know and what the market is short of.
3. **Evals appear in Month 3 and again in Month 6.** That's later than I'd choose (see the note in the repo README), and it's the one structural change I'd make: pull a minimal eval harness into Month 2, so Months 3–6 each have something to measure against.
