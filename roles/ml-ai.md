# ML / AI Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Machine learning fundamentals, deep learning, LLMs, MLOps, and ML system design.

---

## Interview rounds

| Round | Topics |
|-------|--------|
| ML fundamentals | Stats, linear algebra, classic ML |
| Deep learning | CNNs, RNNs, transformers |
| LLM / GenAI | Prompting, RAG, fine-tuning, agents |
| Coding | Python, NumPy, LeetCode Medium |
| ML system design | Training pipelines, serving, monitoring |
| Behavioral | [Behavioral](../behavioral/README.md) |

---

## ML fundamentals (40 questions)

| # | Question |
|---|----------|
| 1 | Bias-variance tradeoff |
| 2 | Overfitting vs underfitting — detection and fixes |
| 3 | Cross-validation strategies |
| 4 | Train/validation/test split best practices |
| 5 | Precision, recall, F1 — when to optimize each |
| 6 | ROC curve and AUC |
| 7 | Confusion matrix interpretation |
| 8 | Logistic regression — math and assumptions |
| 9 | Linear regression — OLS, regularization |
| 10 | L1 vs L2 regularization |
| 11 | Decision trees — splitting criteria |
| 12 | Random forests vs gradient boosting |
| 13 | XGBoost vs LightGBM |
| 14 | SVM — kernel trick |
| 15 | K-means clustering |
| 16 | DBSCAN vs K-means |
| 17 | PCA — dimensionality reduction |
| 18 | Feature scaling: normalization vs standardization |
| 19 | Handling missing data |
| 20 | Feature selection methods |
| 21 | Imbalanced classification techniques |
| 22 | A/B testing for ML models |
| 23 | Statistical significance in experiments |
| 24 | Bayes theorem application |
| 25 | Maximum likelihood estimation |
| 26 | Naive Bayes classifier |
| 27 | KNN — curse of dimensionality |
| 28 | Ensemble methods |
| 29 | Hyperparameter tuning strategies |
| 30 | Learning curves interpretation |
| 31 | Calibration of probability outputs |
| 32 | Feature importance methods |
| 33 | SHAP values |
| 34 | Model interpretability vs performance |
| 35 | Causal inference basics |
| 36 | Uplift modeling |
| 37 | Time series: stationarity, ARIMA |
| 38 | Recommendation systems: collaborative filtering |
| 39 | Content-based vs hybrid recommenders |
| 40 | Evaluation metrics for ranking |

---

## Deep learning (30 questions)

| # | Question |
|---|----------|
| 1 | Neural network forward/backward pass |
| 2 | Activation functions: ReLU, sigmoid, softmax |
| 3 | Loss functions for classification vs regression |
| 4 | Optimizers: SGD, Adam, AdamW |
| 5 | Learning rate scheduling |
| 6 | Batch normalization vs layer normalization |
| 7 | Dropout — how it prevents overfitting |
| 8 | CNN architecture: conv, pool, fc layers |
| 9 | Popular architectures: ResNet, VGG, EfficientNet |
| 10 | Transfer learning workflow |
| 11 | Data augmentation strategies |
| 12 | RNN vs LSTM vs GRU |
| 13 | Attention mechanism intuition |
| 14 | Transformer architecture |
| 15 | Self-attention formula |
| 16 | BERT vs GPT — encoder vs decoder |
| 17 | Tokenization: BPE, WordPiece |
| 18 | Positional encoding |
| 19 | Fine-tuning vs feature extraction |
| 20 | LoRA and parameter-efficient fine-tuning |
| 21 | Quantization basics |
| 22 | Knowledge distillation |
| 23 | GANs — generator/discriminator |
| 24 | Diffusion models overview |
| 25 | Multi-GPU training: DDP |
| 26 | Mixed precision training |
| 27 | Gradient clipping |
| 28 | Vanishing/exploding gradients |
| 29 | Weight initialization strategies |
| 30 | PyTorch vs TensorFlow trade-offs |

---

## LLM & GenAI (35 questions)

| # | Question |
|---|----------|
| 1 | Transformer scaling laws |
| 2 | Prompt engineering techniques |
| 3 | Few-shot vs zero-shot prompting |
| 4 | Chain-of-thought prompting |
| 5 | RAG architecture — retrieval + generation |
| 6 | Vector databases for RAG |
| 7 | Embedding models selection |
| 8 | Chunking strategies for documents |
| 9 | Fine-tuning vs RAG vs prompt engineering |
| 10 | RLHF overview |
| 11 | LLM evaluation metrics |
| 12 | Hallucination detection and mitigation |
| 13 | Context window limitations |
| 14 | Token counting and cost optimization |
| 15 | Streaming responses |
| 16 | Function calling / tool use |
| 17 | Agent architectures: ReAct, plan-and-execute |
| 18 | MCP (Model Context Protocol) |
| 19 | Multi-agent systems |
| 20 | Guardrails and safety filters |
| 21 | PII handling in LLM apps |
| 22 | Caching LLM responses |
| 23 | Batch inference optimization |
| 24 | Model serving: vLLM, TGI |
| 25 | Open source vs proprietary models |
| 26 | LangChain vs LlamaIndex |
| 27 | Semantic search implementation |
| 28 | Hybrid search (BM25 + vector) |
| 29 | Re-ranking strategies |
| 30 | LLM observability and tracing |
| 31 | Fine-tuning data preparation |
| 32 | Instruction tuning |
| 33 | Multimodal models overview |
| 34 | Vision-language models |
| 35 | AI system design: chatbot end-to-end |

---

## MLOps (20 questions)

| # | Question |
|---|----------|
| 1 | ML pipeline stages |
| 2 | Feature stores |
| 3 | Model registry |
| 4 | Experiment tracking (MLflow, W&B) |
| 5 | Data versioning (DVC) |
| 6 | Model deployment strategies |
| 7 | A/B testing models in production |
| 8 | Model monitoring: drift detection |
| 9 | Data drift vs concept drift |
| 10 | Retraining triggers |
| 11 | CI/CD for ML |
| 12 | Batch vs online inference |
| 13 | Model latency optimization |
| 14 | GPU vs CPU inference |
| 15 | Containerized model serving |
| 16 | Kubernetes for ML workloads |
| 17 | Feature pipeline vs training pipeline |
| 18 | Shadow deployment |
| 19 | Canary releases for models |
| 20 | ML system design: recommendation engine |

---

## Coding problems

| # | Problem | Area |
|---|---------|------|
| 1 | Implement softmax | DL fundamentals |
| 2 | Matrix multiplication from scratch | Linear algebra |
| 3 | K-means implementation | ML |
| 4 | Two Sum | DSA warm-up |
| 5 | Top K Frequent Elements | Feature engineering |
| 6 | LRU Cache | Serving cache |
| 7 | Binary Search | Hyperparameter search |
| 8 | BFS/DFS on grid | Graph ML |
| 9 | Dynamic programming — coin change | Optimization |
| 10 | Merge intervals | Data preprocessing |

→ Full DSA: [Master List](../coding/MASTER-LIST.md)

---

## Best resources

| Resource | Link |
|----------|------|
| **ashishps1 AI Engineering** | [learn-ai-engineering](https://github.com/ashishps1/learn-ai-engineering) |
| ML Interview | [chiphuyen/ml-interviews-book](https://github.com/chiphuyen/ml-interviews-book) |
| Made With ML | [madewithml.com](https://madewithml.com/) |
| Fast.ai | [course.fast.ai](https://course.fast.ai/) |
| Papers With Code | [paperswithcode.com](https://paperswithcode.com/) |
