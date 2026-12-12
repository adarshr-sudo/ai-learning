# AI learning plan — 6 months

**Window:** December 2026 → June 2027 · **~265 hours** · **6 projects, one per month**

The rule that keeps this honest: each month ends with a **runnable project**, not a certificate. If the project doesn't work, the month doesn't count.

Every week has a **task** (what you produce) and the **resources** to open for it. Consolidated list of every link: [RESOURCES.md](RESOURCES.md).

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

**Primary course:** [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — Karpathy. Implement the components yourself instead of consuming a library.
**Papers:** *Attention Is All You Need* · *Language Models are Few-Shot Learners*

| Wk | Task — done when | Resources |
|---|---|---|
| 1 | **Two-layer MLP on MNIST, from scratch.** Tensors, `backward()`, SGD and a training loop written by hand. Done when loss curves are plotted and accuracy > 95%. | [PyTorch basics](https://pytorch.org/tutorials/beginner/basics/intro.html), [3B1B neural networks](https://www.3blue1brown.com/topics/neural-networks) |
| 2 | **Rebuild micrograd, then makemore (bigram → MLP).** Done when your autograd engine matches PyTorch's gradients on a non-trivial graph, and you can explain why the MLP beats the bigram. | [Zero to Hero: videos 1–3](https://karpathy.ai/zero-to-hero.html) |
| 3 | **BPE tokenizer from scratch + one attention head.** Done when your tokenizer round-trips a corpus and your attention output matches `nn.MultiheadAttention` for a fixed seed. | [HF LLM course ch. 2](https://huggingface.co/learn/llm-course/chapter2/1), [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) |
| 4 | **Mini GPT, trained.** Assembled from your own blocks, trained on a small corpus, generating coherent text. Done when sampling works and you have a loss curve + a note explaining each block. | [Zero to Hero: GPT videos](https://karpathy.ai/zero-to-hero.html), [CS336 lectures](https://stanford-cs336.github.io/) |

**Project — Mini GPT.** Trained on a small corpus with hand-written attention and training loop. No `transformers` model classes. The note must include parameter count, tokens seen, final loss and three samples.

---

## Month 2 — LLM application engineering

**Primary course:** [Full Stack LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) — architecture lessons are durable, API details are perishable; supplement with current docs.
**Papers:** none required this month — read the provider docs instead, they change faster.

| Wk | Task — done when | Resources |
|---|---|---|
| 5 | **One interface, four providers.** A CLI that sends the same prompt to OpenAI, Anthropic, Gemini and local Ollama behind a single abstraction; prints tokens, latency and cost per call. Done when all four run from one command. | [OpenAI prompt guide](https://platform.openai.com/docs/guides/prompt-engineering), [Anthropic docs](https://docs.anthropic.com/), [Gemini docs](https://ai.google.dev/docs), [Ollama](https://github.com/ollama/ollama) |
| 6 | **Streaming + structured output + one tool call.** A FastAPI service that streams tokens (SSE), validates responses against a JSON schema, and executes one function call. Done when malformed model output is rejected, not silently accepted. | [Structured outputs](https://platform.openai.com/docs/guides/structured-outputs), [Function calling](https://platform.openai.com/docs/guides/function-calling), [FastAPI](https://fastapi.tiangolo.com/tutorial/), [Cookbook](https://cookbook.openai.com/) |
| 7 | **Multimodal + local inference.** An endpoint that extracts fields from a scanned invoice image; same job run against a local model via Ollama. Done when you can state the accuracy/latency/cost difference between hosted and local. | [Gemini multimodal](https://ai.google.dev/docs), [Ollama](https://github.com/ollama/ollama) |
| 8 | **Document processor v1.** Invoices, statements and contracts → typed JSON, with a comparison table over 3 models. Done when 30 documents are processed and scored on accuracy, cost and p95 latency. | [Cookbook](https://cookbook.openai.com/), [FSLLM bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) |

**Project — Intelligent document processor.** Extraction accuracy is the headline number; cost and latency are the argument. A single-model demo proves nothing.

---

## Month 3 — Advanced RAG

**Primary course:** [Qdrant Essentials](https://qdrant.tech/course/essentials/) — vector search, HNSW, hybrid retrieval, reranking, quantization, evaluation.
**Papers:** *RAG* · *Dense Passage Retrieval* · *Lost in the Middle* · *ColBERT*

| Wk | Task — done when | Resources |
|---|---|---|
| 9 | **Embeddings + baseline recall.** Embed 5,000 chunks, retrieve top-k by cosine, and measure recall@5 against a hand-labelled set of 50 queries. Done when you have a baseline number to beat. | [Sentence Transformers](https://sbert.net/), [Qdrant concepts](https://qdrant.tech/documentation/concepts/) |
| 10 | **Two indexes, measured.** Qdrant (HNSW) and pgvector on the same corpus; sweep HNSW `m`/`ef_construct`. Done when you can plot recall vs latency and pick a config with a reason. | [pgvector](https://github.com/pgvector/pgvector), [Qdrant indexing](https://qdrant.tech/documentation/concepts/indexing/) |
| 11 | **Chunking and filters.** 256 / 512 / 1024-token chunks, with and without metadata filters. Done when recall@5 is measured for all six combinations. | [LlamaIndex ingestion](https://docs.llamaindex.ai/), [Qdrant filtering](https://qdrant.tech/documentation/concepts/filtering/) |
| 12 | **Hybrid + rerank.** BM25 + dense with a cross-encoder reranker, compared against dense-only. Done when you can say what hybrid bought you, in numbers. | [Qdrant hybrid tutorial](https://qdrant.tech/documentation/tutorials-basics/), [Sentence Transformers rerankers](https://sbert.net/) |
| 13 | **Repo assistant, evaluated.** Index Kubernetes; answers cite file and function. Done when Ragas scores faithfulness and answer-relevance, and every claim links to a real path. | [Ragas](https://docs.ragas.io/), [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) |

**Project — GitHub repository assistant.** Cited answers or it doesn't count: every response references an actual file and function, and the eval set proves it.

---

## Month 4 — Agentic AI & MCP

**Primary courses:** [HF AI Agents Course](https://huggingface.co/learn/agents-course) · [HF MCP Course](https://huggingface.co/learn/mcp-course)
**Papers:** *ReAct* · *Toolformer* · *Reflexion*

| Wk | Task — done when | Resources |
|---|---|---|
| 14 | **Agent loop from scratch.** Tool registry, ReAct-style loop, max-steps, structured errors. No framework. Done when it solves 5 of 10 scripted tasks and you can trace every step. | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), [ReAct](https://arxiv.org/abs/2210.03629) |
| 15 | **Same loop in LangGraph.** State, checkpoints, memory, retries, human-in-the-loop interrupt. Done when you can resume a run after a crash and explain what the framework gave you for free. | [LangChain Academy](https://academy.langchain.com/) |
| 16 | **Two MCP servers, in Go.** One wrapping the Kubernetes API (read-only), one wrapping Prometheus queries. Done when a client discovers tools and calls them. | [MCP spec](https://modelcontextprotocol.io/), [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk), [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) |
| 17 | **K8s troubleshooting agent + approval gate.** Investigate → probable cause → proposed remediation → **human approves before any change**. Done when a destructive action is impossible without approval, and cost per successful task is recorded. | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [MCP course](https://huggingface.co/learn/mcp-course) |

**Project — Kubernetes AI troubleshooting agent.** MCP integrations for Kubernetes, Prometheus and Grafana; root-cause with evidence; remediation gated on human approval. Writing the server in Go is what makes it infrastructure instead of a demo.

---

## Month 5 — Open-source models & fine-tuning

**Primary course:** [HF LLM Course](https://huggingface.co/learn/llm-course) — revisit for datasets, training, fine-tuning, evaluation.
**Papers:** *LoRA* · *QLoRA* · *DPO*

| Wk | Task — done when | Resources |
|---|---|---|
| 18 | **Read three model architectures.** Load 3 open-weight models, inspect configs (layers, heads, vocab), compare tokenizers on the same text. Done when you can predict parameter count from the config. | [HF Transformers](https://huggingface.co/docs/transformers), [HF models](https://huggingface.co/models) |
| 19 | **Quantization on the M4.** 4-bit vs 8-bit vs fp16 via MLX; measure tokens/sec, memory and a quality delta on 20 prompts. Done when you know what quantization costs you. | [MLX](https://ml-explore.github.io/mlx/), [MLX-LM](https://github.com/ml-explore/mlx-examples/tree/main/llms) |
| 20 | **Build the dataset.** 500 incident reports (synthetic + public) → cleaned, deduped, split, with a label schema. Done when a reviewer can reproduce the split from a seed. | [HF Datasets](https://huggingface.co/docs/datasets), [Unsloth data prep](https://docs.unsloth.ai/) |
| 21 | **LoRA fine-tune + benchmark.** Base vs fine-tuned vs commercial API on the same 100-row test set. Done when accuracy **and** cost per 1,000 classifications are both reported. | [PEFT](https://huggingface.co/docs/peft), [TRL](https://huggingface.co/docs/trl) |

**Project — Technical incident classification model.** Accuracy *and* cost per 1,000, across three options. Start on MLX; move to cloud GPUs only when CUDA-dependent tooling forces it.

---

## Month 6 — Production AI systems

**Primary courses:** [FSDL LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) (deployment, evaluation) · [CS336](https://stanford-cs336.github.io/) (resource accounting, GPU performance).
**Papers:** *PagedAttention* · *FlashAttention* · *Speculative Decoding* · *DistServe*

| Wk | Task — done when | Resources |
|---|---|---|
| 22 | **Serve it properly.** vLLM behind LiteLLM; measure tokens/sec across batch sizes and concurrency, with queue time separated from compute time. | [vLLM](https://docs.vllm.ai/), [LiteLLM](https://docs.litellm.ai/) |
| 23 | **Evals as a gate.** Langfuse tracing + DeepEval suite wired into CI; a regression blocks the merge. Done when a deliberately degraded prompt fails the gate. | [Langfuse](https://langfuse.com/docs), [DeepEval](https://docs.confident-ai.com/) |
| 24 | **GPU + distributed.** Ray Serve on KubeRay with the GPU operator; cost per 1,000 requests measured. Done when you can explain what your batching and replica count cost. | [KubeRay](https://docs.ray.io/en/latest/cluster/kubernetes/index.html), [Ray Serve](https://docs.ray.io/en/latest/serve/index.html), [GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/) |
| 25 | **Threat model + injection suite.** OWASP LLM top-10 mapped to *your* system; a prompt-injection test set that must fail closed. Done when attacks are blocked by design, not by prompt wording. | [OWASP GenAI](https://genai.owasp.org/) |
| 26 | **Capstone: end to end.** Serving + tracing + eval gate + threat model + cost-per-request, documented in one README. Done when someone else can deploy it from your docs. | [HF Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) for model selection context |

> Weeks 22–26 were not in the original plan — added to match the resources listed for this month. Edit freely.

**Project — Capstone.** Most likely the Month 4 agent, productionised: served, traced, gated by evals, with a cost-per-request figure and a threat model.

---

## How this plan bends for my situation

I'm an infrastructure engineer, not an ML researcher. Three calibrations:

1. **Months 1 and 5 are the only deep-ML months.** Everything else is engineering. Understanding attention matters; reproducing a training pipeline from a paper does not.
2. **Month 4 is the highest-value month** — MCP server in Go, K8s/Prometheus/Grafana, approval gates. That's the intersection of what I know and what the market is short of.
3. **Evals are pulled forward.** The plan puts them in Months 3 and 6; I want a minimal harness by Month 2, so Months 3–6 each have a baseline. Recorded in the README as a deliberate deviation.
