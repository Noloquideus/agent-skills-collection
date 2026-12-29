# LLM models, providers, and infrastructure

## Where to find LLM models

Catalogs for comparing models by cost, performance, context window, tool support, and licenses.

| Name | Use for |
| --- | --- |
| Hugging Face Models | Largest catalog of models, weights, and fine-tuned versions |
| OpenRouter Models | Model catalog with prices and available API providers |
| Models.dev | Open database of models, providers, prices, and technical specs |
| Artificial Analysis | Comparison of quality, cost, speed, and latency |
| Arena | Model ranking based on user comparisons |
| OpenRouter Rankings | Model popularity by real API usage |
| LLM Directory | Catalog of models and providers with capability filters |
| Ollama Library | Models for local runs |
| ModelScope | Large catalog of open AI models, including Chinese work |
| GitHub Models | Model catalog for developers |
| NVIDIA NGC | NVIDIA-optimized models and containers |
| Kaggle Models | Models and usage examples |
| Civitai | Mostly image generation models and LoRA |
| Replicate Explore | Model catalog with API launch |
| Vercel AI Gateway Models | Models and providers with prices and specs |
| Infrabase | Catalog of inference providers and GPU infrastructure |

## Main LLM model families

Families are listed rather than individual versions: new releases appear regularly, and current versions are available at the family links.

### Commercial models

| Name | Use for |
| --- | --- |
| OpenAI GPT | General-purpose models, reasoning, programming, and multimodality |
| Anthropic Claude | Programming, document analysis, and agent tasks; Opus, Sonnet, and Haiku families |
| Google Gemini | Multimodal models, long context, and information analysis |
| xAI Grok | General-purpose models, reasoning, and tool use |
| Perplexity Sonar | Answers that use web search |
| Cohere Command | Enterprise LLMs, search, and RAG |
| Amazon Nova | Multimodal models in the AWS ecosystem |
| AI21 Jamba | Hybrid language models for enterprise tasks |
| Microsoft MAI | Microsoft in-house AI models |
| GigaChat | Russian-language models from Sber |
| YandexGPT | Russian-language models from Yandex |

### Models with available weights

Some of these families also include closed commercial versions.

| Name | Use for |
| --- | --- |
| Meta Llama | General-purpose models for self-hosting |
| DeepSeek | Reasoning, math, and programming |
| Qwen | General-purpose, reasoning, vision, and coding models from Alibaba |
| Mistral | Efficient language models of various sizes |
| Mixtral | Mixture of Experts language models |
| Google Gemma | Compact models for local use |
| Microsoft Phi | Small language models for limited compute |
| OpenAI gpt-oss | OpenAI models with available weights |
| GLM | General-purpose and reasoning models from Z.ai |
| Kimi | Agent models, programming, and long context |
| MiniMax | Language and multimodal models |
| Baichuan | Chinese-English language models |
| Yi | Multilingual models from 01.AI |
| InternLM | Models for reasoning and agent tasks |
| InternVL | Multimodal models for image analysis |
| Falcon | Open language models from TII |
| OLMo | Open research models from Allen AI |
| IBM Granite | Enterprise and specialized models |
| NVIDIA Nemotron | Reasoning, agent, and specialized models |
| SmolLM | Compact models for local runs |
| Liquid LFM | Efficient models for edge devices and servers |
| RWKV | Alternative language model architecture |
| BLOOM | Multilingual research model |
| Ling / Ring | General-purpose and reasoning models from inclusionAI |
| StepFun | Language and multimodal models |

## Models by specialization

### Programming

| Name | Use for |
| --- | --- |
| OpenAI Codex | Specialized models and agents for software development |
| Qwen Coder | Code generation, analysis, and editing |
| DeepSeek Coder | Programming and engineering problem solving |
| Codestral | Mistral models for working with code |
| Devstral | Models for agent development and repository editing |
| StarCoder | Open models for code generation |
| Code Llama | Meta models for programming |
| IBM Granite Code | Models for enterprise development |

### Embedding models

For vector databases, RAG, semantic search, and recommendations.

| Name | Use for |
| --- | --- |
| OpenAI Embeddings | Commercial embedding models |
| BGE | Open multilingual embeddings |
| E5 | Semantic search models |
| Jina Embeddings | Text and multimodal embeddings |
| Nomic Embed | Open embedding models |
| Voyage AI | Embeddings for search, code, and RAG |
| Cohere Embed | Enterprise embedding models |
| Qwen Embedding | Multilingual embedding models |
| GTE | Semantic search models from Alibaba |
| Sentence Transformers | Ecosystem of text-to-vector models |

### Reranking models

For reordering search results before they are passed to an LLM.

| Name | Use for |
| --- | --- |
| Cohere Rerank | Commercial document ranking model |
| BGE Reranker | Open reranking models |
| Jina Reranker | Multilingual ranking of search results |
| Qwen Reranker | Document ranking models |
| FlashRank | Lightweight local reranking |

## Official AI model API providers

Direct access to models from their developers.

| Name | Use for |
| --- | --- |
| OpenAI API | GPT, reasoning, embeddings, audio, and images |
| Anthropic API | Claude family |
| Google AI Studio | Gemini API |
| xAI API | Grok models |
| DeepSeek API | DeepSeek models |
| Mistral La Plateforme | Mistral, Codestral, and other models |
| Alibaba Model Studio | Qwen models and third-party AI models |
| Moonshot AI | Kimi model API |
| Z.ai API | GLM family models |
| MiniMax API | Language, voice, and video models |
| Cohere API | LLM, embeddings, and reranking |
| Perplexity API | AI search and answer generation |
| AI21 Studio | Jamba models |
| StepFun API | Language and multimodal models |
| Yandex AI Studio | Russian and third-party AI models |
| GigaChat API | Sber models |
| Upstage | Solar family and document processing models |
| Liquid AI | LFM family models |

## AI API aggregators

Access to models from different developers through one API. Useful for switching models, fallback, and cost optimization.

| Name | Use for |
| --- | --- |
| OpenRouter | Universal API to models from different developers |
| Vercel AI Gateway | Single access point to AI models |
| Hugging Face Inference Providers | Access to models through various inference providers |
| AI/ML API | Single API for text and multimodal models |
| Eden AI | AI API aggregator for different modalities |
| Unify | Request routing between AI models |
| Requesty | LLM router with usage analytics |
| LLM Gateway | Single API and model routing |
| NanoGPT | Access to various models through one platform |
| Chutes | Distributed AI inference and API for open models |
| Kilo Gateway | Model access for coding agents |
| Polza.ai | Russian-language service for access to various AI models |
| ProxyAPI | Single API to foreign AI services; check access terms and data processing |

## Inference providers

Platforms for running ready models through an API without operating your own GPU infrastructure.

| Name | Use for |
| --- | --- |
| GroqCloud | Fast inference on specialized LPUs |
| Cerebras Inference | High-speed text generation |
| Together AI | Inference, fine-tuning, and dedicated GPUs |
| Fireworks AI | Production inference and model fine-tuning |
| DeepInfra | Server API for open AI models |
| Nebius Token Factory | Inference API and AI infrastructure |
| Novita AI | LLM API, image generation, and GPU Cloud |
| SambaNova | Inference on a specialized hardware platform |
| Hyperbolic | Inference and GPU rental |
| Baseten | Production serving and AI model deployment |
| Replicate | Running AI models through an API |
| fal.ai | High-performance multimodal inference |
| Modal | Serverless GPU compute and custom inference services |
| FriendliAI | Optimized language model inference |
| Parasail | Infrastructure and API for open model inference |
| Inference.net | Distributed AI inference |
| Hugging Face Inference Endpoints | Dedicated API endpoints for Hugging Face models |
| Runpod Serverless | Custom inference endpoints on GPU |

## Enterprise cloud AI platforms

| Name | Use for |
| --- | --- |
| Amazon Bedrock | Models from different developers, agents, and enterprise RAG |
| Google Vertex AI | Training, deployment, and use of AI models |
| Microsoft Foundry | Integration of OpenAI and other models in Azure |
| IBM watsonx.ai | Enterprise AI models and lifecycle management |
| Oracle OCI Generative AI | Generative models in Oracle Cloud |
| NVIDIA NIM | Optimized inference microservices |
| Databricks Mosaic AI | Training and using models on top of enterprise data |
| Snowflake Cortex AI | AI functions inside an analytics platform |
| Cloudflare Workers AI | Serverless inference through Cloudflare infrastructure |
| DigitalOcean Gradient AI | Deployment of models and agent applications |
| Scaleway Generative APIs | European cloud AI infrastructure |

## Free APIs and free-tier models

Free quotas can change and may have limits on request rate, available models, and handling of user data.

| Name | Use for |
| --- | --- |
| OpenRouter Free Models | Models with free API variants |
| Google AI Studio | Free quotas for selected Gemini models |
| GroqCloud Pricing | Free developer access with limits |
| Cerebras Inference | Developer access to supported models |
| GitHub Models | Limited model access for development |
| Hugging Face Inference Providers | Limited inference credits |
| Cloudflare Workers AI | Free daily quota and paid usage |
| Free LLM API Resources | GitHub collection of free APIs |
| LLM Prices | Cost comparison of models from different providers |

## LLM Gateway and model routing

For a custom layer between a backend application and AI providers.

| Name | Use for |
| --- | --- |
| LiteLLM | OpenAI-compatible gateway, routing, retries, fallback, and cost tracking |
| Portkey | AI Gateway, observability, and request management |
| Helicone | AI Gateway and LLM request monitoring |
| Cloudflare AI Gateway | Caching, analytics, and request limits |
| TensorZero | LLM Gateway, experiments, and model optimization |
| Bifrost | High-performance AI Gateway |
| Kong AI Gateway | Enterprise gateway for AI API access |
| Envoy AI Gateway | AI request routing in cloud infrastructure |
| Semantic Router | Routing requests by meaning |
| RouteLLM | Model selection based on quality and cost |
| Martian | Intelligent routing between models |
| GPTCache | Semantic caching of LLM responses |

## Local LLM runs

For offline work, confidential data, and independence from external APIs.

| Name | Use for |
| --- | --- |
| Ollama | Simple local model runs with an API |
| LM Studio | Graphical interface and local OpenAI-compatible API |
| llama.cpp | Efficient inference on CPU and GPU |
| LocalAI | Local OpenAI-compatible AI platform |
| Jan | Desktop app for working with local LLMs |
| GPT4All | Local work with models and documents |
| KoboldCpp | Local inference of GGUF models |
| Text Generation WebUI | Interface for launching and configuring LLMs |
| MLX LM | Running language models on Apple Silicon |
| MLC LLM | Deploying models on various devices |
| ExecuTorch | Running PyTorch models on mobile and edge devices |
| ONNX Runtime | Optimized execution of AI models |

## Production LLM serving

For self-hosting AI models on a server and handling a large number of requests.

| Name | Use for |
| --- | --- |
| vLLM | High-performance inference server with an OpenAI-compatible API |
| SGLang | Optimized serving of LLMs and agent requests |
| TensorRT-LLM | Inference optimization on NVIDIA GPUs |
| NVIDIA Triton Inference Server | Production serving of various ML models |
| Hugging Face TGI | Text generation server; check current maintenance status |
| Ray Serve | Distributed serving of AI models |
| BentoML | Packaging and deploying AI services |
| KServe | Model serving in Kubernetes |
| llm-d | Distributed LLM inference on Kubernetes |
| Llama Stack | Infrastructure for developing and running AI applications |
| LMDeploy | LLM optimization and deployment |
| Xinference | Unified serving of various AI models |
| Hugging Face Accelerate | Distributed execution and training of models |

## GPU rental for models

| Name | Use for |
| --- | --- |
| Runpod | GPU instances and serverless inference |
| Vast.ai | GPU rental marketplace |
| Lambda | GPU infrastructure for AI |
| CoreWeave | Large-scale cloud GPU infrastructure |
| Nebius | Cloud for AI compute |
| Crusoe | Specialized AI infrastructure |
| TensorDock | GPU server marketplace |
| Cudo Compute | Cloud GPU compute |
| Shadeform | GPU infrastructure aggregator |
| Akash Network | Decentralized compute marketplace |
| Vultr GPU | Cloud GPU servers |
| GPU Mart | GPU server rental |
| Massed Compute | Dedicated GPUs for AI tasks |
| Hugging Face Spaces | Hosting AI demos with optional GPU |
| Google Colab | Experimental compute in Jupyter Notebook |
| Kaggle Notebooks | Experimental model runs with limited GPU quotas |

## Fine-tuning, quantization, and model optimization

| Name | Use for |
| --- | --- |
| Unsloth | Optimized LLM fine-tuning |
| Axolotl | Configurable fine-tuning |
| LLaMA-Factory | Unified training of various LLMs |
| Hugging Face TRL | SFT, DPO, and reinforcement learning |
| Hugging Face PEFT | Parameter-efficient fine-tuning |
| Torchtune | Model fine-tuning on PyTorch |
| DeepSpeed | Distributed training of large models |
| Megatron-LM | Training of large-scale language models |
| NVIDIA NeMo | Training and optimization of AI models |
| bitsandbytes | Quantization and GPU memory savings |
| GPTQModel | GPTQ quantization of language models |
| LLM Compressor | Model compression for efficient inference |
| GGUF | Model format widely used for local inference |

## LLM quality testing and comparison

| Name | Use for |
| --- | --- |
| Artificial Analysis Leaderboards | Quality, speed, and cost |
| SWE-bench | Solving real tasks from software repositories |
| LiveCodeBench | Evaluating model programming ability |
| Aider Leaderboards | Code editing quality |
| Terminal-Bench | Evaluating terminal AI agents |
| LM Evaluation Harness | Unified model testing |
| OpenCompass | Comprehensive LLM evaluation |
| Promptfoo | Testing prompts, models, and AI applications |
| DeepEval | Automated testing of LLM applications |
| Ragas | RAG quality evaluation |
| Inspect AI | Framework for evaluating AI model capabilities |
| MTEB | Testing embedding models |

## LLM application monitoring

| Name | Use for |
| --- | --- |
| Langfuse | Request tracing, prompts, cost, and quality evaluation |
| LangSmith | Debugging and monitoring AI agents |
| Arize Phoenix | LLM and RAG observability |
| Opik | Tracing and evaluation of AI applications |
| Braintrust | Testing and evaluation of AI systems |
| Weights & Biases Weave | LLM monitoring and evaluation |
| MLflow | Lifecycle management of ML and LLM models |
| OpenLLMetry | OpenTelemetry instrumentation for LLM applications |
