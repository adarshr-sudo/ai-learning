# Resources

Every link in the plan, grouped by what it's *for*. [PLAN.md](PLAN.md) says which week uses which.

## Courses (primary)

| Course | What it gives you | Used in |
|---|---|---|
| [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Neural nets and GPT internals, built by hand | Month 1 |
| [Full Stack LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) | Engineering an LLM application (2023 — supplement with current docs) | Months 2, 6 |
| [Qdrant Essentials](https://qdrant.tech/course/essentials/) | Vector search, HNSW, hybrid retrieval, reranking, evaluation | Month 3 |
| [HF AI Agents Course](https://huggingface.co/learn/agents-course) | Agent fundamentals, tool execution, frameworks | Month 4 |
| [HF MCP Course](https://huggingface.co/learn/mcp-course) | Model Context Protocol, servers and clients | Month 4 |
| [HF LLM Course](https://huggingface.co/learn/llm-course) | Transformers, tokenization, then datasets/fine-tuning | Months 1, 5 |
| [Stanford CS336](https://stanford-cs336.github.io/) | Language modelling from scratch: systems, resource accounting, GPU perf | Months 1, 6 |

## Fundamentals

| Resource | Use |
|---|---|
| [PyTorch basics](https://pytorch.org/tutorials/beginner/basics/intro.html) | Tensors, autograd, training loop |
| [3Blue1Brown — Neural Networks](https://www.3blue1brown.com/topics/neural-networks) | Mathematical intuition before the code |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Visual model of attention |
| [CS336 lectures](https://stanford-cs336.github.io/) | When you want the rigorous version |
| [HF models](https://huggingface.co/models) | Inspecting real model configs |

## LLM application engineering

| Resource | Use |
|---|---|
| [OpenAI prompt engineering](https://platform.openai.com/docs/guides/prompt-engineering) | Prompt and context design |
| [OpenAI structured outputs](https://platform.openai.com/docs/guides/structured-outputs) | Schema-validated JSON |
| [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling) | Tool integration |
| [OpenAI Cookbook](https://cookbook.openai.com/) | Working examples, closest thing to recipes |
| [Anthropic docs](https://docs.anthropic.com/) | Claude APIs and prompting |
| [Gemini docs](https://ai.google.dev/docs) | Multimodal |
| [Ollama](https://github.com/ollama/ollama) | Local model serving for comparison |
| [FastAPI](https://fastapi.tiangolo.com/tutorial/) | The backend service |

## Retrieval

| Resource | Use |
|---|---|
| [Sentence Transformers](https://sbert.net/) | Embedding and reranking models |
| [pgvector](https://github.com/pgvector/pgvector) | Vector search inside Postgres |
| [Qdrant concepts](https://qdrant.tech/documentation/concepts/) | Collections, payloads, filtering, indexing |
| [Qdrant hybrid tutorial](https://qdrant.tech/documentation/tutorials-basics/) | Dense + sparse + fusion |
| [LlamaIndex ingestion](https://docs.llamaindex.ai/) | Loading, chunking, metadata |
| [Ragas](https://docs.ragas.io/) | Faithfulness, context precision/recall |
| [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) | Extra guided RAG exercises |

## Agents & MCP

| Resource | Use |
|---|---|
| [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | When a workflow beats an agent |
| [MCP spec](https://modelcontextprotocol.io/) | Protocol architecture |
| [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) | Infrastructure tools in Go |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Fast prototyping |
| [LangChain Academy](https://academy.langchain.com/) | LangGraph: state, memory, interrupts |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Traces, handoffs, guardrails |

## Fine-tuning & local inference

| Resource | Use |
|---|---|
| [HF Transformers](https://huggingface.co/docs/transformers) | Model internals and inference |
| [HF Datasets](https://huggingface.co/docs/datasets) | Dataset prep and splits |
| [HF PEFT](https://huggingface.co/docs/peft) | LoRA/QLoRA |
| [HF TRL](https://huggingface.co/docs/trl) | SFT and post-training |
| [Unsloth](https://docs.unsloth.ai/) | Faster, lower-memory fine-tuning |
| [MLX](https://ml-explore.github.io/mlx/) | Apple Silicon compute |
| [MLX-LM](https://github.com/ml-explore/mlx-examples/tree/main/llms) | Local inference and LoRA on Mac |
| [vLLM](https://docs.vllm.ai/) | Serving, batching, PagedAttention |

## Production & operations

| Resource | Use |
|---|---|
| [LiteLLM](https://docs.litellm.ai/) | Gateway, routing, budgets, fallback |
| [Langfuse](https://langfuse.com/docs) | Tracing, cost per request |
| [DeepEval](https://docs.confident-ai.com/) | Automated eval suites in CI |
| [KubeRay](https://docs.ray.io/en/latest/cluster/kubernetes/index.html) | Ray on Kubernetes |
| [Ray Serve](https://docs.ray.io/en/latest/serve/index.html) | Distributed inference |
| [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/) | GPU node infrastructure |
| [OWASP GenAI](https://genai.owasp.org/) | LLM threat model, prompt injection |
| [HF Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) | Benchmark methodology context |

## Papers, by month

| Month | Papers |
|---|---|
| 1 | *Attention Is All You Need* · *Language Models are Few-Shot Learners* |
| 3 | *Retrieval-Augmented Generation* · *Dense Passage Retrieval* · *Lost in the Middle* · *ColBERT* |
| 4 | *ReAct* · *Toolformer* · *Reflexion* |
| 5 | *LoRA* · *QLoRA* · *Direct Preference Optimization* |
| 6 | *PagedAttention* · *FlashAttention* · *Speculative Decoding* · *DistServe* |

## Deliberately not on this list

Framework tutorials before you've built the loop by hand; "top 50 tools" listicles; any course whose only artefact is a certificate.
