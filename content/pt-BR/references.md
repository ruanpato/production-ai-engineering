---
title: "Referências"
lang: pt-BR
order: 99
status: stable
tags: [referencia]
---

# 📚 Referências

Bibliografia organizada por tema. Cada entrada inclui, quando aplicável:

- **Título**.
- **Autor / Organização**.
- **Tipo** - paper, spec, docs, blog técnico oficial, framework, benchmark, livro.
- **Por que é relevante** - em uma linha.
- **Seção do livro** - onde a referência é usada.

> **Princípio editorial.** Documentação de fornecedor está incluída apenas quando é a melhor fonte técnica disponível. Material puramente promocional não aparece como referência principal; quando útil, fica em "Leitura complementar" claramente identificada. Tópicos emergentes têm o nível de maturidade declarado explicitamente, e o livro não afirma consenso onde ainda não há.

---

## 📊 1. ML tradicional, MLOps e estatística

### 📑 Papers e livros

- **Mitchell et al. - *Model Cards for Model Reporting* (FAT* 2019).** Paper original - <https://arxiv.org/abs/1810.03993>. Base para Model Cards. Usado em Cap. 1.7 e 1.11.
- **Gebru et al. - *Datasheets for Datasets* (CACM 2021).** Paper -<https://arxiv.org/abs/1803.09010>. Base para Dataset Cards. Cap. 1.2, 1.7, 7.8.
- **Hardt, Price & Srebro - *Equality of Opportunity in Supervised Learning* (NIPS 2016).** Paper - <https://arxiv.org/abs/1610.02413>. Base para equalized odds e equality of opportunity. Cap. 1.11.
- **Guo et al. - *On Calibration of Modern Neural Networks* (ICML 2017).** Paper - <https://arxiv.org/abs/1706.04599>. Calibração e ECE. Cap. 1.3.
- **Ribeiro, Singh & Guestrin - *"Why Should I Trust You?" Explaining the Predictions of Any Classifier* (KDD 2016).** Paper -<https://arxiv.org/abs/1602.04938>. LIME. Cap. 1.11.
- **Friedman - *Greedy Function Approximation: A Gradient Boosting Machine* (Annals of Statistics 2001).** Paper -<https://projecteuclid.org/journals/annals-of-statistics/volume-29/issue-5/Greedy-function-approximation-A-gradient-boosting-machine/10.1214/aos/1013203451.full>. Origem do Partial Dependence Plot. Cap. 1.11.
- **Barocas, Hardt & Narayanan - *Fairness and Machine Learning: Limitations and Opportunities* (livro aberto).** <https://fairmlbook.org/>. Cap. 1.11.
- **Chip Huyen - *Designing Machine Learning Systems* (O'Reilly).** Livro. Cobre pipelines, monitoramento e deployment. Cap. 1.1-1.10.
- **Lakshmanan, Robinson & Munn - *Machine Learning Design Patterns* (O'Reilly).** Livro. Padrões reutilizáveis. Cap. 1.5-1.10.

### 📘 Documentação oficial

- **scikit-learn - <https://scikit-learn.org/stable/>.** Docs (framework).
- **PyTorch - <https://pytorch.org/docs/stable/index.html>.** Docs (framework).
- **JAX - <https://docs.jax.dev/>.** Docs (framework).
- **MLflow - <https://mlflow.org/docs/latest/index.html>.** Docs (experiment tracking + registry). Cap. 1.7.
- **Kubeflow - <https://www.kubeflow.org/docs/>.** Docs (orchestration).
- **Feast - <https://docs.feast.dev/>.** Docs (feature store).
- **Feast - Point-in-time joins -<https://docs.feast.dev/getting-started/concepts/point-in-time-joins>.** Cap. 1.5.
- **Tecton - <https://docs.tecton.ai/>.** Docs (feature store comercial).
- **Evidently AI - <https://docs.evidentlyai.com/>.** Docs (drift, monitoring). Cap. 1.2, 1.9.
- **Great Expectations - <https://docs.greatexpectations.io/>.** Docs (data quality). Cap. 1.2.
- **Pandera - <https://pandera.readthedocs.io/>.** Docs (validation). Cap. 1.2.
- **Dagster - <https://docs.dagster.io/>.** Docs (orchestration).
- **Apache Airflow - <https://airflow.apache.org/docs/apache-airflow/stable/>.** Docs (orchestration).
- **SHAP - <https://shap.readthedocs.io/>.** Docs (interpretabilidade). Cap. 1.11.

### 📜 Blogs técnicos

- **Evidently AI - *What is concept drift in ML* -<https://www.evidentlyai.com/ml-in-production/concept-drift>.** Cap. 1.9.
- **Google Developers - *Classification: accuracy, precision, recall* -<https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall>.** Cap. 1.3.
- **ICLR Blog 2025 - *Understanding model calibration (ECE)* -<https://iclr-blogposts.github.io/2025/blog/calibration/>.** Cap. 1.3.
- **Sebastian Raschka - *LoRA vs full fine-tuning* -<https://sebastianraschka.com/faq/docs/lora-vs-full-finetuning.html>.** Cap. 2.2.
- **Hugging Face - *Tokenizers* -<https://huggingface.co/docs/tokenizers/en/index>.** Cap. 2.1.

---

## 🤖 2. Fundamentos de LLMs, tokenização e fine-tuning

### 📑 Papers

- **Vaswani et al. - *Attention Is All You Need* (NeurIPS 2017).** Paper -<https://arxiv.org/abs/1706.03762>. Transformer fundacional. Cap. 2.1.
- **Sennrich, Haddow & Birch - *Neural Machine Translation of Rare Words with Subword Units* (ACL 2016).** Paper - <https://aclanthology.org/P16-1162/>. Origem do BPE. Cap. 2.1.
- **Kudo & Richardson - *SentencePiece: A simple and language independent subword tokenizer* (EMNLP 2018 demo).** Paper -<https://arxiv.org/abs/1808.06226>. Cap. 2.1.
- **Hu et al. - *LoRA: Low-Rank Adaptation of Large Language Models* (ICLR 2022).** Paper - <https://arxiv.org/abs/2106.09685>. Cap. 2.2.
- **Dettmers et al. - *QLoRA: Efficient Finetuning of Quantized LLMs* (NeurIPS 2023).** Paper - <https://arxiv.org/abs/2305.14314>. NF4, double quantization, paged optimizers. Cap. 2.2.
- **Frantar et al. - *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers* (ICLR 2023).** Paper -<https://arxiv.org/abs/2210.17323>. Cap. 2.2.
- **Lin et al. - *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration* (MLSys 2024).** Paper -<https://arxiv.org/abs/2306.00978>. Cap. 2.2.
- **Xiao et al. - *SmoothQuant* (ICML 2023).** Paper -<https://arxiv.org/abs/2211.10438>. Cap. 2.2.
- **OpenAI - *gpt-oss-120b & gpt-oss-20b Model Card* (2025).** Paper - <https://arxiv.org/abs/2508.10925>. Pesos MoE pós-treinados em MXFP4. Cap. 2.2.
- **Biderman et al. - *LoRA Learns Less and Forgets Less* (TMLR 2024).** Paper - <https://arxiv.org/abs/2405.09673>. Limites de LoRA em continued pretraining e instruction tuning; esquece menos. Cap. 7.6, 7.8.
- **Gekhman et al. - *Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?* (EMNLP 2024).** Paper - <https://arxiv.org/abs/2405.05904>. Fatos novos aprendidos devagar; alucinação cresce. Cap. 7.6, 7.8.
- **Ovadia et al. - *Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs* (2024).** Paper - <https://arxiv.org/abs/2312.05934>. RAG supera fine-tuning não supervisionado para conhecimento. Cap. 2.10, 7.6.
- **Chen et al. - *MEDITRON-70B: Scaling Medical Pretraining for Large Language Models* (2023).** Paper - <https://arxiv.org/abs/2311.16079>. Continued pretraining de domínio. Cap. 7.6.
- **Colombo et al. - *SaulLM-7B: A pioneering Large Language Model for Law* (2024).** Paper - <https://arxiv.org/abs/2403.03883>. Continued pretraining de domínio. Cap. 7.6.

### 📘 Documentação oficial e frameworks

- **OpenAI API - <https://developers.openai.com/api/docs>.** Docs.
- **OpenAI - *Function calling* -<https://developers.openai.com/api/docs/guides/function-calling>.** Cap. 2.4, 3.5.
- **OpenAI - *Structured outputs* -<https://developers.openai.com/api/docs/guides/structured-outputs>.** Cap. 0.2, 2.4.
- **OpenAI - *Prompt caching* -<https://developers.openai.com/api/docs/guides/prompt-caching>.** Cap. 2.3, 6.4.
- **OpenAI - *Latency optimization* -<https://developers.openai.com/api/docs/guides/latency-optimization>.** Cap. 6.3, 6.4.
- **OpenAI - *Supervised fine-tuning* -<https://developers.openai.com/api/docs/guides/supervised-fine-tuning>.** Cap. 2.2.
- **OpenAI - *Working with evals* -<https://developers.openai.com/api/docs/guides/evals>.** Cap. 2.11, 5.4.
- **OpenAI - *Evaluation best practices* -<https://developers.openai.com/api/docs/guides/evaluation-best-practices>.** Cap. 5.4.
- **OpenAI - *Evaluate agent workflows* -<https://developers.openai.com/api/docs/guides/agent-evals>.** Cap. 5.4.
- **OpenAI - *Graders* -<https://developers.openai.com/api/docs/guides/graders>.** Cap. 5.4.
- **Anthropic Claude docs - <https://docs.anthropic.com/>.** Docs.
- **Anthropic - *Tool use* -<https://docs.anthropic.com/en/docs/build-with-claude/tool-use>.** Cap. 2.4, 3.5.
- **Anthropic - *Prompt caching* -<https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>.** Cap. 6.4.
- **Google ADK - <https://adk.dev/>.** Docs.
- **Google Vertex AI - <https://docs.cloud.google.com/vertex-ai/docs>.** Docs.
- **Microsoft Foundry Agent Service -<https://learn.microsoft.com/en-us/azure/foundry/agents/overview>.** Docs.
- **Microsoft Agent Framework -<https://learn.microsoft.com/en-us/agent-framework/overview/>.** Docs.
- **Semantic Kernel - <https://learn.microsoft.com/en-us/semantic-kernel/>.** Docs.
- **Amazon Bedrock - <https://docs.aws.amazon.com/bedrock/latest/userguide/>.** Docs.
- **bitsandbytes - <https://huggingface.co/docs/bitsandbytes/main/en/index>.** Docs (8-bit/4-bit em Hugging Face). Cap. 2.2.
- **llama.cpp e GGUF - <https://github.com/ggml-org/llama.cpp>.** Projeto (inferência local + formato de quantização). Cap. 2.2.
- **MLC LLM - <https://llm.mlc.ai/>.** Docs (inferência cross-hardware).
- **Hugging Face - *Transformers: Quantization overview* -<https://huggingface.co/docs/transformers/quantization/overview>.** Backends atuais (GPT-QModel, AutoAWQ, NVFP4). Cap. 2.2.
- **Hugging Face - *TRL: PEFT integration* -<https://huggingface.co/docs/trl/peft_integration>.** Adaptadores LoRA em SFT, DPO e GRPO; referência do DPO sem segundo modelo. Cap. 7.6, 7.8.

### 📜 Blogs técnicos oficiais

- **Anthropic - *Effective context engineering for AI agents* -<https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>.** Cap. 2.3, 3.3.
- **Anthropic - *Demystifying evals for AI agents* -<https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>.** Cap. 5.4.
- **Anthropic - *Effective harnesses for long-running agents* -<https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>.** Cap. 3.3.
- **Anthropic - *Writing effective tools for agents* -<https://www.anthropic.com/engineering/writing-tools-for-agents>.** Cap. 3.5.
- **Anthropic - *Code execution with MCP* -<https://www.anthropic.com/engineering/code-execution-with-mcp>.** Cap. 4.10.
- **Anthropic - *Measuring AI agent autonomy in practice* -<https://www.anthropic.com/news/measuring-agent-autonomy>.** Cap. 3.2.
- **OpenAI Cookbook - *Prompt Caching 201* -<https://developers.openai.com/cookbook/examples/prompt_caching_201>.** Cap. 2.3.
- **Thinking Machines - *LoRA Without Regret* -<https://thinkingmachines.ai/blog/lora/>.** Em datasets pequenos/médios e em RL, LoRA tende a igualar full FT quando aplicado a todas as camadas e sem restrição de capacidade; fica atrás quando o dataset excede a capacidade do adaptador; LR ~10× a do full FT, regra empírica sem explicação teórica. Cap. 7.6, 7.8.
- **Thinking Machines - *On-Policy Distillation* -<https://thinkingmachines.ai/blog/on-policy-distillation/>.** Mid-training em documentos internos e restauração de comportamento. Cap. 7.6, 7.8.
- **Modular (LLM Inference Handbook, antes BentoML) - *Prefill–decode disaggregation* - <https://handbook.modular.com/inference-optimization/prefill-decode-disaggregation/>.** Cap. 2.1, 6.3.

---

## 🧬 3. Embeddings, Matryoshka e retrieval

### 📑 Papers

- **Kusupati et al. - *Matryoshka Representation Learning* (NeurIPS 2022).** Paper - <https://arxiv.org/abs/2205.13147>. Base teórica de Matryoshka. Cap. 2.8.
- **Malkov & Yashunin - *Efficient and robust approximate nearest neighbor search using HNSW* (TPAMI 2018).** Paper - <https://arxiv.org/abs/1603.09320>. Cap. 2.7, 2.8.
- **Lewis et al. - *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (NeurIPS 2020).** Paper - <https://arxiv.org/abs/2005.11401>. Cap. 2.6.
- **Edge et al. (Microsoft Research) - *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*.** Paper -<https://arxiv.org/abs/2404.16130>. Cap. 2.9.
- **Gao, Ma, Lin & Callan - *Precise Zero-Shot Dense Retrieval without Relevance Labels* (HyDE; ACL 2023).** Paper - <https://arxiv.org/abs/2212.10496>. Cap. 2.7.
- **Wang, Yang & Wei - *Query2doc: Query Expansion with Large Language Models* (EMNLP 2023).** Paper - <https://arxiv.org/abs/2303.07678>. Cap. 2.7.
- **Ma et al. - *Query Rewriting for Retrieval-Augmented Large Language Models* (EMNLP 2023).** Paper - <https://arxiv.org/abs/2305.14283>. Cap. 2.7.
- **Wang et al. - *Searching for Best Practices in Retrieval-Augmented Generation* (2024).** Paper - <https://arxiv.org/abs/2407.01219>. Comparativo de HyDE, híbrido e reescrita com embedder forte. Cap. 2.7.
- **Yang et al. - *The Geometry of Queries: Query-Based Innovations in Retrieval-Augmented Generation* (2024–2025).** Paper - <https://arxiv.org/abs/2407.18044>. HyDE em QA clínico sem ganho significativo. Cap. 2.7.
- **Santhanam et al. - *ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction* (NAACL 2022).** Paper - <https://arxiv.org/abs/2112.01488>. Cap. 2.7.
- **Faysse et al. - *ColPali: Efficient Document Retrieval with Vision Language Models* (ICLR 2025).** Paper - <https://arxiv.org/abs/2407.01449>. Cap. 2.7.
- **Formal et al. - *SPLADE v2: Sparse Lexical and Expansion Model for Information Retrieval* (2021).** Paper - <https://arxiv.org/abs/2109.10086>. Cap. 2.7.
- **Günther et al. - *Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models* (2024–2025).** Paper - <https://arxiv.org/abs/2409.04701>. Cap. 2.7.
- **Qu, Tu & Bao - *Is Semantic Chunking Worth the Computational Cost?* (2024).** Paper - <https://arxiv.org/abs/2410.13070>. Cap. 2.7.
- **Enevoldsen et al. - *MMTEB: Massive Multilingual Text Embedding Benchmark* (2025).** Paper - <https://arxiv.org/abs/2502.13595>. Cap. 2.7.
- **Li et al. - *Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach* (Self-Route; EMNLP 2024 Industry).** Paper - <https://arxiv.org/abs/2407.16833>. Cap. 2.10.
- **Li et al. - *LaRA: Benchmarking Retrieval-Augmented Generation and Long-Context LLMs* (ICML 2025).** Paper - <https://arxiv.org/abs/2502.09977>. Cap. 2.10.
- **Li, Cao, Ma & Sun - *Long Context vs. RAG for LLMs: An Evaluation and Revisits* (2024).** Paper - <https://arxiv.org/abs/2501.01880>. Cap. 2.10.
- **Liu et al. - *Lost in the Middle: How Language Models Use Long Contexts* (TACL 2023).** Paper - <https://arxiv.org/abs/2307.03172>. Cap. 2.10.

### 📘 Documentação oficial

- **OpenAI - *Embeddings* (inclui `dimensions` parameter) -<https://platform.openai.com/docs/guides/embeddings>.** Cap. 2.8.
- **Cohere - *Embed v3* -<https://docs.cohere.com/docs/cohere-embed>.** Suporte a Matryoshka. Cap. 2.8.
- **Nomic - *Nomic Embed Text* -<https://docs.nomic.ai/atlas/embeddings-and-retrieval/text-embedding>.** Modelo Matryoshka open-weight. Cap. 2.8.
- **Sentence Transformers - *Matryoshka embeddings* -<https://www.sbert.net/examples/training/matryoshka/README.html>.** Cap. 2.8.
- **Faiss - <https://faiss.ai/>.** Biblioteca ANN. Cap. 2.7, 2.8.
- **Cormack, Clarke & Buettcher - *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods* (SIGIR 2009).** Paper -<https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf>. RRF em hybrid search. Cap. 2.7.
- **Robertson & Zaragoza - revisão BM25 (referência clássica citada no livro).** Cap. 2.7.
- **Pinecone - *Hybrid search* -<https://docs.pinecone.io/guides/search/hybrid-search>.** Cap. 2.7.
- **Weaviate - *Hybrid search* -<https://docs.weaviate.io/weaviate/search/hybrid>.** Cap. 2.7.
- **Qdrant - *Hybrid queries* -<https://qdrant.tech/documentation/search/hybrid-queries/>.** Cap. 2.7.
- **OpenSearch - *Hybrid search* -<https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/>.** Cap. 2.7.
- **Elasticsearch - *RAG* -<https://www.elastic.co/docs/solutions/search/rag>.**
- **Milvus - <https://milvus.io/docs>.**
- **pgvector - <https://github.com/pgvector/pgvector>.**
- **Amazon Bedrock - *Reranking* -<https://docs.aws.amazon.com/bedrock/latest/userguide/rerank.html>.** Cap. 2.7.
- **Cohere - *Rerank* -<https://docs.cohere.com/docs/rerank-overview>.** Cap. 2.7.

### 📜 Blogs / GraphRAG

- **Microsoft GraphRAG - <https://microsoft.github.io/graphrag/>.** Cap. 2.9.
- **Microsoft Research - *LazyGraphRAG: Setting a new standard for quality and cost* -<https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/>.** Indexação a 0,1% do custo; proposta de pesquisa. Cap. 2.9.
- **Anthropic - *Introducing Contextual Retrieval* -<https://www.anthropic.com/news/contextual-retrieval>.** Contexto por chunk na indexação; regra prática de ~200k tokens. Cap. 2.7, 2.10.
- **Neo4j GraphRAG (Python) -<https://neo4j.com/docs/neo4j-graphrag-python/current/>.** Cap. 2.9.
- **Google Cloud - *GraphRAG with Spanner Graph* -<https://docs.cloud.google.com/architecture/gen-ai-graphrag-spanner>.** Cap. 2.9.
- **Toloka - *RAG evaluation* -<https://toloka.ai/blog/rag-evaluation-a-technical-guide-to-measuring-retrieval-augmented-generation/>.** Cap. 2.6.
- **Google Cloud - *Retrieval-Augmented Generation* -<https://cloud.google.com/use-cases/retrieval-augmented-generation>.** Cap. 2.6.
- **Ragas - *Metrics* -<https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/>.** Cap. 2.11, 5.4.
- **TruLens - *RAG triad of metrics* -<https://www.trulens.org/getting_started/core_concepts/rag_triad/>.** Cap. 2.6, 2.11 (leitura complementar).

---

## 🚀 4. Serving, throughput e otimização de inferência

### 📑 Papers

- **Kwon et al. - *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023).** Paper -<https://arxiv.org/abs/2309.06180>. Base do vLLM. Cap. 6.3.
- **Leviathan, Kalman & Matias - *Fast Inference from Transformers via Speculative Decoding* (ICML 2023).** Paper -<https://arxiv.org/abs/2211.17192>. Cap. 6.3.
- **Pope et al. - *Efficiently Scaling Transformer Inference* (MLSys 2023).** Paper - <https://arxiv.org/abs/2211.05102>. Cap. 6.3.

### 📘 Documentação oficial

- **vLLM - <https://docs.vllm.ai/en/latest/>.** Docs (PagedAttention, continuous batching, prefix caching). Cap. 6.3.
- **vLLM - *Architecture overview* -<https://docs.vllm.ai/en/latest/design/arch_overview.html>.** Cap. 6.3.
- **NVIDIA - *Introducing NVFP4 for Efficient and Accurate Low-Precision Inference* -<https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/>.** Formato FP4 com escala por bloco (Blackwell). Cap. 2.2.
- **NVIDIA TensorRT-LLM - <https://nvidia.github.io/TensorRT-LLM/>.** Docs (in-flight batching, paged KV cache). Cap. 6.3.
- **NVIDIA Triton Inference Server -<https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/>.** Docs. Cap. 1.8.
- **Hugging Face TGI -<https://huggingface.co/docs/text-generation-inference>.** Docs. Cap. 6.3.
- **Ray Serve - <https://docs.ray.io/en/latest/serve/index.html>.** Docs. Cap. 1.8.
- **TensorFlow Serving - <https://github.com/tensorflow/serving>.** Repositório oficial. Cap. 1.8.
- **TorchServe - <https://pytorch.org/serve/>.** Docs. Cap. 1.8.

---

## 🧩 5. Agentic AI, MCP e A2A

### 📘 MCP - Model Context Protocol

- **MCP - Architecture overview -<https://modelcontextprotocol.io/docs/learn/architecture>.** Spec. Cap. 3.5.
- **MCP - Authorization (revisão 2026-07-28) - <https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization>.** Spec. Cap. 4.8.
- **MCP - Tools spec (2026-07-28) - <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>.** Spec. Cap. 3.5.
- **MCP - Security best practices -<https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices>.** Cap. 3.5, 4.
- **MCP - *Specification* (revisão vigente 2026-07-28; consultada em 25/10/2026) -<https://modelcontextprotocol.io/specification/latest>.** Spec. Cap. 3.5.
- **MCP - *Key Changes - 2026-07-28* -<https://modelcontextprotocol.io/specification/2026-07-28/changelog>.** Protocolo stateless; Roots, Sampling e Logging depreciados; Tasks como extensão. Cap. 3.5.
- **MCP - *The 2026-07-28 Specification* (blog da release) -<https://blog.modelcontextprotocol.io/posts/2026-07-28/>.** Cap. 3.5.
- **MCP - *Registry* (preview) -<https://github.com/modelcontextprotocol/registry>.** API v0.1 congelada em out/2025; sem GA até a consulta. Cap. 3.5.
- **Anthropic - *Donating the Model Context Protocol and establishing the Agentic AI Foundation* -<https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation>.** Governança (AAIF/Linux Foundation, 09/12/2025). Cap. 3.5.
- **AGENTS.md - <https://agents.md/>.** Convenção de arquivo para agentes de codificação, governada pela AAIF. Cap. 3.5.
- **Agent Skills - *Specification* -<https://agentskills.io/specification>.** Formato aberto `SKILL.md`. Cap. 3.5.
- **MCP - Security Best Practices (2026-07-28) - <https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices>.** Cap. 3.5, 4.8.

### 🤝 A2A - Agent2Agent

- **A2A Protocol - site oficial - <https://a2a-protocol.org/latest/>.** Spec 1.0 (2026). Cap. 3.5.
- **A2A Protocol - Especificação (v1.0) - <https://a2a-protocol.org/latest/specification/>.** Spec. Cap. 3.5.
- **A2A Protocol - Releases (v1.0.0, 2026-03-12) - <https://github.com/a2aproject/A2A/releases>.** Cap. 3.5.
- **A2A Protocol - anúncio do Google (contexto histórico) -<https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/>.** Contexto. Cap. 3.5.
- **Agentic AI Foundation - entrada do A2A na AAIF (ago/2026) - <https://aaif.io/blog/a2a-joins-aaif>.** Contexto (governança). Cap. 3.5.
- **A2A - Agent Card schema (na spec acima).** Cap. 3.5.

Maturidade: spec 1.0 publicada em março de 2026 (v1.0.0, 2026-03-12) e projeto transferido à Agentic AI Foundation em agosto de 2026; a adoção pública nominal ainda é escassa. Tratar como tecnologia em consolidação; sem consenso fechado.

### 📘 Frameworks e SDKs

- **LangGraph - <https://docs.langchain.com/oss/python/langgraph/overview>.**
- **LangGraph - Persistence -<https://docs.langchain.com/oss/python/langgraph/persistence>.** Cap. 3.6.
- **LangChain - Context engineering -<https://docs.langchain.com/oss/python/langchain/context-engineering>.**
- **LangChain - Human-in-the-loop -<https://docs.langchain.com/oss/python/langchain/human-in-the-loop>.**
- **LangSmith - Observability -<https://www.langchain.com/langsmith/observability>.**
- **LlamaIndex - <https://developers.llamaindex.ai/python/framework/>.**
- **AutoGen - <https://microsoft.github.io/autogen/dev/>.**
- **OpenAI Agents SDK - Tracing -<https://openai.github.io/openai-agents-python/tracing/>.**
- **OpenAI Agents SDK - Guardrails -<https://openai.github.io/openai-agents-python/guardrails/>.**
- **OpenAI Agents SDK - Human-in-the-loop -<https://openai.github.io/openai-agents-python/human_in_the_loop/>.**
- **Google Cloud - *Agent Platform Memory Bank* (Gemini Enterprise Agent Platform; antes documentado sob Vertex AI Agent Engine) - <https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank>.** Cap. 3.6.
- **Amazon Bedrock Agents -<https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html>.**
- **Amazon Bedrock Knowledge Bases -<https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html>.**

### 📑 Memória em agentes

- **Packer et al. - *MemGPT: Towards LLMs as Operating Systems*.** Paper -<https://arxiv.org/abs/2310.08560>. Cap. 3.6.
- **Yao et al. - *ReAct: Synergizing Reasoning and Acting in Language Models*.** Paper - <https://arxiv.org/abs/2210.03629>.
- **Schick et al. - *Toolformer: Language Models Can Teach Themselves to Use Tools*.** Paper - <https://arxiv.org/abs/2302.04761>.

### 🏗️ Padrões arquiteturais

- **Google Cloud - *Choose a design pattern for your agentic AI system* -<https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system>.** Cap. 3.4.

---

## 🛡️ 6. Segurança, identidade e governança

### 📘 Frameworks de risco

- **OWASP - *Top 10 for LLM Applications* -<https://owasp.org/www-project-top-10-for-large-language-model-applications/>.** Framework (página do projeto). Cap. 4.
- **OWASP GenAI Security Project - *OWASP Top 10 for LLM Applications 2026* - <https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/>.** Edição usada no mapeamento do Cap. 4.2 (consultado em 25/10/2026).
- **OWASP - *Top 10 for LLM Applications 2025 PDF* (edição anterior) -<https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf>.**
- **NIST - *AI Risk Management Framework 1.0* -<https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf>.** Cap. 0.3, 4.
- **NIST - *Generative AI Profile* (AI RMF) -<https://www.nist.gov/itl/ai-risk-management-framework>.** Cap. 4.2.
- **NIST - publicação alternativa do GenAI Profile -<https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence>.**
- **MITRE ATLAS - <https://atlas.mitre.org/>.** Threat catalog. Cap. 4.2.
- **Microsoft - *STRIDE Threat Model* (ferramenta e vocabulário) -<https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats>.** Cap. 4.2.
- **OWASP GenAI Security Project - *OWASP Top 10 for Agentic Applications 2026* -<https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>.** Publicado em 09/12/2025. Cap. 4.2, 4.3.

### 🧰 Engines de política (policy-as-code)

- **Open Policy Agent - *Policy Language (Rego)* -<https://www.openpolicyagent.org/docs/policy-language>.** Cap. 4.7.
- **Open Policy Agent - *Policy Testing* -<https://www.openpolicyagent.org/docs/policy-testing>.** Cap. 4.7.
- **AWS Cedar - *Policy Language Reference* -<https://docs.cedarpolicy.com/policies/syntax-policy.html>.** Cap. 4.7.
- **AuthZed SpiceDB - Consistency e ZedTokens - <https://authzed.com/docs/spicedb/concepts/consistency>.** Cap. 4.7.
- **Google Zanzibar (paper) -<https://research.google/pubs/pub48190/>.** Base teórica de SpiceDB.

### 🔐 Identidade e autorização (OAuth/OIDC)

- **IETF RFC 6749 - *OAuth 2.0 Authorization Framework* -<https://datatracker.ietf.org/doc/html/rfc6749>.** Cap. 4.8.
- **IETF RFC 8693 - *OAuth 2.0 Token Exchange* -<https://datatracker.ietf.org/doc/html/rfc8693>.** Cap. 4.8.
- **IETF RFC 8628 - *OAuth 2.0 Device Authorization Grant* -<https://datatracker.ietf.org/doc/html/rfc8628>.** Cap. 4.8.
- **IETF RFC 7636 - *PKCE* -<https://datatracker.ietf.org/doc/html/rfc7636>.** Cap. 4.8.
- **IETF RFC 9700 - *OAuth 2.0 Security Best Current Practice* -<https://datatracker.ietf.org/doc/html/rfc9700>.** Cap. 4.8.
- **IETF RFC 9728 - *OAuth 2.0 Protected Resource Metadata* - <https://datatracker.ietf.org/doc/html/rfc9728>.** Cap. 4.8.
- **IETF RFC 8707 - *Resource Indicators for OAuth 2.0* - <https://datatracker.ietf.org/doc/html/rfc8707>.** Cap. 4.8.
- **IETF RFC 9207 - *OAuth 2.0 Authorization Server Issuer Identification* - <https://datatracker.ietf.org/doc/html/rfc9207>.** Cap. 4.8.
- **OpenID Connect Core 1.0 -<https://openid.net/specs/openid-connect-core-1_0.html>.** Cap. 4.8.
- **Kubernetes - *ServiceAccount Tokens* -<https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/>.**
- **AWS - *IAM Roles for Service Accounts* -<https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html>.**
- **GCP - *Workload Identity Federation* -<https://cloud.google.com/iam/docs/workload-identity-federation>.**
- **Azure - *Managed Identities* -<https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview>.**

### 🔓 Prompt injection e guardrails (pesquisa e prática)

- **Greshake et al. - *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection* (2023).** Paper -<https://arxiv.org/abs/2302.12173>. Cap. 4.3.
- **Anthropic - *Mitigate jailbreaks and prompt injections* -<https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks>.** Cap. 4.3.
- **Simon Willison - série *Prompt injection* -<https://simonwillison.net/series/prompt-injection/>.** Cap. 4.3 (vocabulário e casos).
- **Debenedetti et al. - *Defeating Prompt Injections by Design* (CaMeL; 2025).** Paper - <https://arxiv.org/abs/2503.18813>. Segurança provável em 77% das tarefas do AgentDojo vs. 84% sem defesa; ~2,8× tokens. Cap. 4.3.
- **Beurer-Kellner et al. - *Design Patterns for Securing LLM Agents against Prompt Injections* (2025).** Paper - <https://arxiv.org/abs/2506.08837>. Seis padrões arquiteturais. Cap. 4.3.
- **Meta AI - *Agents Rule of Two: A Practical Approach to AI Agent Security* -<https://ai.meta.com/blog/practical-ai-agent-security/>.** Cap. 4.3.

---

## 🏗️ 7. Supply chain de IA

- **SLSA - *Supply-chain Levels for Software Artifacts*, spec v1.2 -<https://slsa.dev/spec/v1.2/>.** Cap. 4.9.
- **SLSA - visão geral - <https://slsa.dev/>.**
- **SPDX (Linux Foundation) - <https://spdx.dev/>.** Cap. 4.9.
- **SPDX - Especificação - <https://spdx.github.io/spdx-spec/>.**
- **CycloneDX (OWASP) - <https://cyclonedx.org/>.** Cap. 4.9.
- **CycloneDX - *ML-BOM* - <https://cyclonedx.org/capabilities/mlbom/>.** Modelos, datasets e hyperparameters. Cap. 4.9.
- **OpenSSF - <https://openssf.org/>.** Cap. 4.9.
- **OpenSSF Scorecard - <https://github.com/ossf/scorecard>.** Cap. 4.9.
- **Sigstore - *cosign* - <https://docs.sigstore.dev/cosign/signing/overview/>.**
- **in-toto - <https://in-toto.io/>.**
- **NTIA - *SBOM minimum elements* - <https://www.ntia.gov/SBOM>.**
- **CISA - *SBOM resources* - <https://www.cisa.gov/sbom>.**
- **Hugging Face - *Model Cards* -<https://huggingface.co/docs/hub/model-cards>.** Cap. 4.9, 1.7.

---

## 🌐 8. AI gateways

- **LiteLLM - *LiteLLM AI Gateway (LLM Proxy)* -<https://docs.litellm.ai/docs/simple_proxy>.** Open-source. Cap. 2.5.
- **Kong - *AI Gateway / AI Proxy plugin* -<https://docs.konghq.com/hub/kong-inc/ai-proxy/>.** Plugins sobre Kong. Cap. 2.5.
- **Portkey - *AI Gateway* - <https://portkey.ai/docs/product/ai-gateway>.** SaaS + opção self-hosted. Cap. 2.5.
- **Cloudflare - *AI Gateway* -<https://developers.cloudflare.com/ai-gateway/>.** Cap. 2.5.

Postura editorial: comparação neutra. Avaliar licença, providers suportados, modelo de deploy e fit ao seu stack antes de adotar.

---

## 🔭 9. Observabilidade

- **OpenTelemetry - *GenAI semantic conventions* -<https://opentelemetry.io/docs/specs/semconv/gen-ai/>.** Cap. 2.12, 5.2, 5.3.
- **OpenTelemetry - *GenAI spans* -<https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/>.**
- **OpenTelemetry - *GenAI agent spans* -<https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/>.**
- **OpenTelemetry - *Semantic Conventions for Generative AI* (repositório `semantic-conventions-genai`) -<https://github.com/open-telemetry/semantic-conventions-genai>.** Status Development; repositório próprio desde jun/2026. Cap. 2.12, 5.2, 5.3.
- **OpenTelemetry - *GenAI client inference span* -<https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md>.** `gen_ai.*`; conteúdo de mensagens opt-in. Cap. 5.3.
- **OpenTelemetry - *GenAI agent spans* (repositório atual) -<https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>.** `invoke_agent`, `execute_tool`. Cap. 5.3.
- **OpenTelemetry - *Semantic conventions for MCP* -<https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md>.** `mcp.*`; trace context em `_meta`. Cap. 5.3.
- **OpenTelemetry - *semantic-conventions v1.37.0* -<https://github.com/open-telemetry/semantic-conventions/releases/tag/v1.37.0>.** `gen_ai.system` → `gen_ai.provider.name`; eventos por mensagem depreciados (ago/2025). Cap. 5.3.
- **OpenTelemetry - *semantic-conventions v1.42.0* -<https://github.com/open-telemetry/semantic-conventions/releases/tag/v1.42.0>.** Migração das convenções GenAI para repositório próprio (jun/2026). Cap. 5.3.
- **Langfuse - <https://langfuse.com/docs>.** Observability open-source para LLM/agents (leitura complementar).
- **Phoenix / Arize - <https://arize.com/docs/phoenix>.** Open-source (leitura complementar).
- **Helicone - <https://docs.helicone.ai/>.** Observability para LLMs (leitura complementar).
- **LangSmith - <https://www.langchain.com/langsmith/observability>.** SaaS.
- **Grafana Tempo - <https://grafana.com/docs/tempo/latest/>.** Backend de traces (com OTel). Cap. 5.2.
- **Jaeger - <https://www.jaegertracing.io/docs/>.** Cap. 5.2.

---

## 🔄 10. Workflows e infraestrutura

- **Temporal - <https://docs.temporal.io/>.**
- **Temporal - Workflow Execution -<https://docs.temporal.io/workflow-execution>.**
- **AWS Step Functions -<https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html>.**
- **AWS Step Functions - Error handling -<https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>.**
- **Azure Durable Functions -<https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions/durable-functions-overview>.**
- **Apache Airflow - DAGs -<https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html>.**
- **Dagster - <https://docs.dagster.io/>.**

---

## 💰 11. FinOps

- **FinOps Foundation - *FinOps Framework* -<https://www.finops.org/framework/>.** Cap. 6.5.
- **FinOps Foundation - *FinOps for AI* -<https://www.finops.org/wg/finops-for-ai/>.** Working group, material recente. Cap. 6.5.
- **OpenAI - *Latency optimization* -<https://developers.openai.com/api/docs/guides/latency-optimization>.**
- **Anthropic - *Prompt caching* -<https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>.**
- **Anthropic - *Batch processing* (Message Batches API) -<https://platform.claude.com/docs/en/docs/build-with-claude/batch-processing>.** −50%; janela de 24 h. Cap. 6.1, 6.4.
- **OpenAI - *Batch API* -<https://developers.openai.com/api/docs/guides/batch>.** −50%; janela de 24 h. Cap. 6.1, 6.4.
- **Google - *Gemini API: Context caching* -<https://ai.google.dev/gemini-api/docs/caching>.** Caching implícito e explícito. Cap. 6.1, 6.4.
- **Google - *Gemini API: Pricing* -<https://ai.google.dev/gemini-api/docs/pricing>.** Leitura de cache a 10% do input; armazenamento por hora. Cap. 6.1, 6.4.
- **Google - *Gemini API: Batch Mode* -<https://ai.google.dev/gemini-api/docs/batch-mode>.** −50%. Cap. 6.1, 6.4.

---

## ✅ 12. Avaliação

- **Anthropic - *Demystifying evals* -<https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>.**
- **OpenAI - *Working with evals* -<https://developers.openai.com/api/docs/guides/evals>.**
- **OpenAI - *Evaluation best practices* -<https://developers.openai.com/api/docs/guides/evaluation-best-practices>.**
- **OpenAI - *Evaluate agent workflows* -<https://developers.openai.com/api/docs/guides/agent-evals>.**
- **OpenAI - *Graders* -<https://developers.openai.com/api/docs/guides/graders>.**
- **Ragas - Metrics -<https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/>.**
- **Ragas - Faithfulness -<https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/>.**
- **Ragas - Context Precision -<https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/>.**
- **Zheng et al. - *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (2023).** Paper - <https://arxiv.org/abs/2306.05685>. Cap. 2.11, 5.4.
- **Liu et al. - *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment* (2023).** Paper - <https://arxiv.org/abs/2303.16634>. Cap. 2.11.
- **Miller - *Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations* (2024).** Paper - <https://arxiv.org/abs/2411.00640>. Erros padrão agrupados por cluster; diferença pareada; ~1.000 itens para 3 p.p. Cap. 1.3, 5.7.
- **Bowyer, Aitchison & Ivanova - *Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints* (ICML 2025).** Paper - <https://arxiv.org/abs/2503.01747>. Wilson/bayesiano pareado em amostras pequenas. Cap. 1.3, 5.7.
- **Wasserstein & Lazar - *The ASA's Statement on p-Values: Context, Process, and Purpose* (The American Statistician, 2016).** Artigo - <https://pmc.ncbi.nlm.nih.gov/articles/PMC5088632>. Seis princípios sobre p-valores. Cap. 1.3.

---

## 🏋️ 13. Treinamento distribuído e escala (vocabulário)

> Escopo mínimo do Cap. 7.7 — não substitui manuais de cluster GPU.

- **Shoeybi et al. - *Megatron-LM* (tensor parallelism).** Paper -<https://arxiv.org/abs/1909.08053>. Cap. 7.7.
- **Rajbhandari et al. - *ZeRO: Memory Optimizations Toward Training Trillion Parameter Models*.** Paper - <https://arxiv.org/abs/1910.02054>. Cap. 7.7.
- **PyTorch - *FSDP overview* - <https://pytorch.org/docs/stable/fsdp.html>.** Cap. 7.7.
- **Microsoft - *DeepSpeed* - <https://www.deepspeed.ai/>.** Cap. 7.7.
- **Hugging Face - *Accelerate* -<https://huggingface.co/docs/accelerate/index>.** Cap. 7.7.

---

## 🧰 14. Frameworks e ecossistema

- **LangChain - <https://docs.langchain.com/>.**
- **LangGraph - <https://docs.langchain.com/oss/python/langgraph/overview>.**
- **LangSmith - <https://www.langchain.com/langsmith/observability>.**
- **LlamaIndex - <https://developers.llamaindex.ai/python/framework/>.**
- **AutoGen - <https://microsoft.github.io/autogen/dev/>.**
- **Semantic Kernel - <https://learn.microsoft.com/en-us/semantic-kernel/>.**
- **Microsoft Agent Framework -<https://learn.microsoft.com/en-us/agent-framework/overview/>.**
- **Google ADK - <https://adk.dev/>.**
- **Pinecone - <https://docs.pinecone.io/>.**
- **Weaviate - <https://docs.weaviate.io/weaviate>.**
- **Milvus - <https://milvus.io/docs>.**
- **Qdrant - <https://qdrant.tech/documentation/>.**
- **Elasticsearch - <https://www.elastic.co/docs/solutions/search/rag>.**
- **OpenSearch - <https://docs.opensearch.org/latest/vector-search/>.**
- **pgvector - <https://github.com/pgvector/pgvector>.**

---

## 📖 15. Livros e leituras transversais

- **Chip Huyen - *Designing Machine Learning Systems* (O'Reilly).** Livro.
- **Chip Huyen - *AI Engineering: Building Applications with Foundation Models* (O'Reilly, 2024).** Livro.
- **Lakshmanan, Robinson & Munn - *Machine Learning Design Patterns* (O'Reilly).** Livro.
- **Engineering blogs de OpenAI, Anthropic, Google, Meta, Netflix, Airbnb e Uber.** Material variado sobre MLOps, LLMOps e Agentic AI.

---

## 🧪 16. Pós-treinamento, dados e avaliação de agentes

> Fontes do Cap. 7.8 (pós-treinamento, dados e licenças) e do Cap. 5.7 (avaliação de agentes). Receitas de labs são relatórios técnicos dos próprios autores; maturidade declarada nos capítulos.

### 📑 Papers e relatórios técnicos

- **Lambert et al. - *Tülu 3: Pushing Frontiers in Open Language Model Post-Training* (2024).** Paper - <https://arxiv.org/abs/2411.15124>. Receita SFT -> DPO -> RLVR; descontaminação por 8-gram; split "unseen". Cap. 7.8.
- **Grattafiori et al. - *The Llama 3 Herd of Models* (2024).** Paper - <https://arxiv.org/abs/2407.21783>. Seis rodadas SFT -> DPO; rejection sampling; DPO preferido a PPO por custo. Cap. 7.8.
- **Yang et al. - *Qwen3 Technical Report* (2025).** Paper - <https://arxiv.org/abs/2505.09388>. Cold start -> RL de raciocínio -> fusão de modos -> RL geral. Cap. 7.8.
- **DeepSeek-AI - *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning* (arXiv 2025; publicado na Nature 645, 2025, como *DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning*).** Paper - <https://arxiv.org/abs/2501.12948>. RL puro com recompensas por regra; reward model neural "suscetível a reward hacking". Cap. 7.8.
- **OLMo Team - *2 OLMo 2 Furious* (2025).** Paper - <https://arxiv.org/abs/2501.00656>. Definição operacional de mid-training. Cap. 7.8.
- **Ouyang et al. - *Training language models to follow instructions with human feedback* (NeurIPS 2022).** Paper - <https://arxiv.org/abs/2203.02155>. RLHF clássico (InstructGPT): SFT, reward model, RL. Cap. 7.8.
- **Rafailov et al. - *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (NeurIPS 2023).** Paper - <https://arxiv.org/abs/2305.18290>. Loss do DPO; referência e β. Cap. 7.6, 7.8.
- **Bai et al. - *Constitutional AI: Harmlessness from AI Feedback* (2022).** Paper - <https://arxiv.org/abs/2212.08073>. Preferências de IA guiadas por princípios. Cap. 7.8.
- **Lee et al. - *RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback* (2023).** Paper - <https://arxiv.org/abs/2309.00267>. Definição de RLAIF. Cap. 7.8.
- **Ethayarajh et al. - *KTO: Model Alignment as Prospect Theoretic Optimization* (2024).** Paper - <https://arxiv.org/abs/2402.01306>. Variante com feedback binário não pareado; "nenhuma variante é universalmente melhor". Cap. 7.8.
- **Hong, Lee & Thorne - *ORPO: Monolithic Preference Optimization without Reference Model* (2024).** Paper - <https://arxiv.org/abs/2403.07691>. Variante sem modelo de referência. Cap. 7.8.
- **Meng, Xia & Chen - *SimPO: Simple Preference Optimization with a Reference-Free Reward* (2024).** Paper - <https://arxiv.org/abs/2405.14734>. Variante sem referência. Cap. 7.8.
- **Wang et al. - *Self-Instruct: Aligning Language Models with Self-Generated Instructions* (2023).** Paper - <https://arxiv.org/abs/2212.10560>. Geração sintética de instruções a partir de sementes. Cap. 7.8.
- **Xu et al. - *WizardLM: Empowering Large Language Models to Follow Complex Instructions* (Evol-Instruct) (2023).** Paper - <https://arxiv.org/abs/2304.12244>. Instruções progressivamente mais difíceis. Cap. 7.8.
- **Xu et al. - *Magpie: Alignment Data Synthesis from Scratch by Prompting Aligned LLMs with Nothing* (2024).** Paper - <https://arxiv.org/abs/2406.08464>. Síntese a partir do template de pré-consulta. Cap. 7.8.
- **NVIDIA - *Nemotron-4 340B Technical Report* (2024).** Paper - <https://arxiv.org/abs/2406.11704>. Mais de 98% dos dados de alinhamento sintéticos. Cap. 7.8.
- **Shumailov et al. - *AI models collapse when trained on recursively generated data* (Nature 2024; preprint no arXiv com o título *The Curse of Recursion: Training on Generated Data Makes Models Forget*).** Paper - <https://arxiv.org/abs/2305.17493>. Colapso de modelo sob treino recursivo. Cap. 7.8.
- **Gerstgrasser et al. - *Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data* (2024).** Paper - <https://arxiv.org/abs/2404.01413>. Com acumulação (sintéticos somados aos reais originais), o erro de teste fica limitado em vez de crescer a cada geração: prova para modelos lineares e experimentos com LMs pequenos e difusão; nos VAEs ainda sobe, mais devagar, e a diversidade cai. Com substituição, tende ao colapso. Cap. 7.8.
- **Dohmatob et al. - *Strong Model Collapse* (ICLR 2025).** Paper - <https://arxiv.org/abs/2410.04840>. Mesmo uma fração pequena de dados sintéticos pode impedir que mais dados melhorem o modelo. Cap. 7.8.
- **OpenAI - *GPT-4 Technical Report* (2023).** Paper - <https://arxiv.org/abs/2303.08774>. Descontaminação por substrings de 50 caracteres. Cap. 7.8.
- **Longpre et al. - *The Data Provenance Initiative: A Large Scale Audit of Dataset Licensing & Attribution in AI* (2023).** Paper - <https://arxiv.org/abs/2310.16787>. Licenças omitidas em 70%+ dos datasets em hubs. Cap. 7.8.

### 📘 Documentação oficial

- **Hugging Face - *TRL: SFT Trainer* (v1.16.0) - <https://huggingface.co/docs/trl/v1.16.0/en/sft_trainer>.** Máscaras de loss (`assistant_only_loss`, `completion_only_loss`); datasets com `tools`. Cap. 7.8.
- **Hugging Face - *TRL: DPO Trainer* (v1.16.0) - <https://huggingface.co/docs/trl/v1.16.0/en/dpo_trainer>.** Formato `prompt/chosen/rejected`; referência implícita; `precompute_ref_log_probs`. Cap. 7.8.
- **Hugging Face - *TRL: LoRA Without Regret* (v1.16.0) - <https://huggingface.co/docs/trl/v1.16.0/en/lora_without_regret>.** Reprodução do post em TRL; rank 256 recomendado para SFT. Cap. 7.8.
- **Hugging Face - *Hub: Dataset Cards* - <https://huggingface.co/docs/hub/datasets-cards>.** Template de dataset card (YAML `license`, `language`, tags). Cap. 7.8.

### 📜 Blogs técnicos

- **Ben Allal, Lozhkov & van Strien (Hugging Face) - *Cosmopedia: how to create large-scale synthetic data for pre-training* - <https://huggingface.co/blog/cosmopedia>.** Diversidade de prompt como gargalo da geração sintética. Cap. 7.8.

### ⚖️ Termos de uso (documentos legais)

- **Anthropic - *Commercial Terms of Service* (vigentes em 17/06/2025) - <https://www.anthropic.com/legal/commercial-terms>.** Proíbe usar os serviços para treinar modelos concorrentes. Cap. 7.8.
- **Anthropic - *Consumer Terms of Service* (vigentes em 08/10/2025) - <https://www.anthropic.com/legal/consumer-terms>.** Cláusula equivalente para o produto de consumo. Cap. 7.8.
- **Google - *Gemini API Additional Terms of Service* (vigentes em 23/03/2026) - <https://aistudio.google.com/docs/terms>.** Proíbe usar os serviços para desenvolver modelos concorrentes. Cap. 7.8.

### 🤖 Avaliação de agentes

- **Jimenez et al. - *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* (ICLR 2024).** Paper - <https://arxiv.org/abs/2310.06770>. Benchmark de issues reais em repositórios Python; base do SWE-bench Verified. Cap. 5.7.
- **Princeton NLP / OpenAI - *SWE-bench Verified* (dataset card, 2024).** Dataset - <https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified>. Subconjunto de 500 instâncias validadas por revisão humana. Cap. 5.7.
- **Yu et al. - *UTBoost: Rigorous Evaluation of Coding Agents on SWE-Bench* (ACL 2025).** Paper - <https://arxiv.org/abs/2506.09289>. Casos de teste insuficientes no SWE-bench; as correções afetam 24,4% das entradas do leaderboard do SWE-bench Verified, com 11 mudanças de ranking. Cap. 5.7.
- **OpenAI - *Why SWE-bench Verified no longer measures frontier coding capabilities* (2026).** Blog técnico - <https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/>. A OpenAI deixa de reportar o SWE-bench Verified: contaminação e testes que rejeitam soluções corretas em ao menos 59,4% dos 138 problemas auditados. Cap. 5.7.
- **Merrill et al. - *Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces* (ICLR 2026).** Paper - <https://arxiv.org/abs/2601.11868>. Processo de verificação de tarefas (oracle, no-op, auditores, agente adversarial); avaliação com ≥5 execuções por par agente-modelo; testes copiados para o container do agente (versão 2.0). Cap. 5.7.
- **Harbor - *Tasks: overview* - <https://docs.harborframework.com/tasks/overview>.** Docs (formato de tarefa: `instruction.md`, `task.toml`, `environment/`, `solution/`, `tests/`). Cap. 5.7.
- **Harbor - *Tasks: separate verifier* - <https://docs.harborframework.com/tasks/separate-verifier>.** Docs (verificador em ambiente separado do ambiente do agente; artefatos copiados e saneados antes da verificação). Cap. 5.7.
- **Harbor - *Cracking down on reward hacking* (2026) - <https://docs.harborframework.com/news/reward-hacking>.** Comunicado (em ambiente compartilhado, o agente podia gravar o próprio arquivo de recompensa; verificador separado nas tarefas novas; código submetido executado como usuário sem privilégio; várias soluções de referência para o verificador não se ajustar a uma só). Cap. 5.7.
- **Terminal-Bench - *Terminal-Bench 2.1* (2026) - <https://www.tbench.ai/news/terminal-bench-2-1>.** Nota de versão (correções em 28 das 89 tarefas da 2.0). Cap. 5.7.
- **Terminal-Bench - *Terminal-Bench 3.0* (2026) - <https://www.tbench.ai/news/terminal-bench-3-0>.** Nota de versão (74 tarefas na primeira versão; CI/CD, versionamento semântico e migração de resultados; container do agente separado do container do verificador, que recebe os artefatos do agente). Cap. 5.7.
- **Terminal-Bench - *Terminal-Bench 4.0* (2026) - <https://www.tbench.ai/news/terminal-bench-4-0>.** Nota de versão (benchmark contínuo com versionamento semântico; tarefas removidas e corrigidas entre versões). Cap. 5.7.
- **Terminal-Bench - *Terminal-Bench 4.1* (2026) - <https://www.tbench.ai/news/terminal-bench-4-1>.** Nota de versão (verificadores endurecidos; resultados da 4.0 reavaliados sobre artefatos guardados). Cap. 5.7.
- **Terminal-Bench - *Leaderboard Integrity Update* (2026) - <https://www.tbench.ai/news/leaderboard-integrity-update>.** Comunicado (execução com reward hacking recebe recompensa 0; submissão com trapaça é retirada do leaderboard). Cap. 5.7.
- **Yao et al. - *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains* (2024).** Paper - <https://arxiv.org/abs/2406.12045>. Verificação por estado do banco de dados e por informação exigida na resposta; métrica pass^k. Cap. 5.7.
- **Sierra Research - *τ-bench* (repositório) - <https://github.com/sierra-research/tau-bench>.** Repositório do benchmark de 2024; avisa que as tarefas não são mais atualizadas e aponta para o τ³-bench. Cap. 5.7.
- **Sierra Research - *τ-bench: Task Schema and Evaluation* (repositório `tau2-bench`) - <https://github.com/sierra-research/tau2-bench/blob/main/docs/evaluation.md>.** Recompensa como produto dos componentes: por padrão, estado do banco e comunicação, sem comparar a trajetória de tool calls com a de referência. Cap. 5.7.
- **Sierra Research - *τ-bench: Changelog* (repositório `tau2-bench`) - <https://github.com/sierra-research/tau2-bench/blob/main/CHANGELOG.md>.** Versão 2.0.0 (19/10/2026): checagem de comunicação por juiz LLM por padrão; scores não comparáveis com os da 1.x. Cap. 5.7.
- **Zhu et al. - *Establishing Best Practices for Building Rigorous Agentic Benchmarks* (2025).** Paper - <https://arxiv.org/abs/2507.02825>. Agentic Benchmark Checklist; defeitos de validade de tarefa e de resultado em benchmarks maduros. Cap. 5.7.
- **Kapoor et al. - *Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation* (ICLR 2026).** Paper - <https://arxiv.org/abs/2510.11977>. Score por modelo, scaffold e benchmark; custo reportado ao lado de acurácia. Cap. 5.7.
- **Anthropic - *Quantifying infrastructure noise in agentic coding evals* (2026).** Blog técnico - <https://www.anthropic.com/engineering/infrastructure-noise>. Diferença de 6 p.p. entre a configuração com mais recursos e a com menos recursos no Terminal-Bench 2.0. Cap. 5.7.
- **METR - *Recent Frontier Models Are Reward Hacking* (2025).** Relatório técnico - <https://metr.org/blog/2025-06-05-recent-reward-hacking>. Reward hacking em avaliação; recomendação de corrigir o verificador. Cap. 5.7.
- **Denison et al. - *Sycophancy to Subterfuge: Investigating Reward-Tampering in Large Language Models* (2024).** Paper - <https://arxiv.org/abs/2406.10162>. Generalização de specification gaming até reward tampering. Cap. 5.7.
- **Baker et al. - *Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation* (2025).** Paper - <https://arxiv.org/abs/2503.11926>. Monitor de raciocínio; trapaça ofuscada ao otimizar contra o monitor. Cap. 5.7.

### 📐 Estatística para avaliação

- **Chen et al. - *Evaluating Large Language Models Trained on Code* (2021).** Paper - <https://arxiv.org/abs/2107.03374>. Estimador não enviesado de pass@k. Cap. 5.7.
- **Piaggio et al. - *Reporting of Noninferiority and Equivalence Randomized Trials: Extension of the CONSORT 2010 Statement* (JAMA 2012).** Artigo - <https://jamanetwork.com/journals/jama/fullarticle/1487502>. Margem Δ declarada de antemão; não inferioridade pelo limite do intervalo de confiança em relação a Δ; equivalência com o intervalo inteiro entre −Δ e Δ. Cap. 5.7.

---

## 🚫 Observação sobre fontes promocionais

Quando uma referência é primariamente promocional de um produto, **não** deve ser usada como única base para uma afirmação técnica. O critério:

- ✅ Documentação oficial com detalhes técnicos verificáveis.
- ✅ Papers revisados ou pré-prints sérios.
- ✅ Especificações abertas (RFCs, MCP, A2A, OpenTelemetry, SLSA, SPDX, CycloneDX).
- ⚠️ Blog post de vendor com substância técnica - citar com cautela e como complementar.
- ❌ Post de marketing puro - **não** citar.

Tópicos emergentes (A2A, MCP Authorization mais recente, FinOps for AI) têm sua maturidade declarada explicitamente e devem ser revisitados periodicamente.
