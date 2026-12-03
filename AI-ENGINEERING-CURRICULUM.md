# THE AI FORGE — Full AI Engineering Curriculum

> This file is the locally readable subject guide for the repository. It explains what the journey covers, why each area matters, what a learner should understand, and what practical work demonstrates learning. It is an original organised syllabus, not a verbatim copy of another repository's lesson pages.

AI engineering combines software engineering, mathematics, data, model development, evaluation, integration, deployment, security, and responsible operation. Learning to call an AI API is only one small part of the discipline.

## How to study every topic

For every topic, complete these stages:
1. **Problem and purpose:** identify the problem the concept solves and why the concept exists.
2. **Mental model:** explain it in plain language and draw its inputs, transformations, and outputs.
3. **Principles:** understand the mathematics, algorithm, data structure, or protocol involved.
4. **Implementation:** build a small working version and test normal and edge cases.
5. **Engineering practice:** compare the implementation with established libraries and production patterns.
6. **Application:** apply the concept to a realistic product or workflow.
7. **Evidence:** save code, tests, experiment results, explanations, and limitations.

Reading is not completion. A learner must be able to explain, apply, evaluate, and defend the important decisions.

---

## Phase 00 — Setup & Tooling
**Goal:** establish reproducible engineering habits and a reliable development environment.

### Topics
- Computer and operating-system basics: filesystems, paths, processes, memory, environment variables, terminal navigation, and exit codes.
- Python setup: interpreters, virtual environments, packages, dependency pinning, project structure, notebooks, and reusable modules.
- Python programming: types, control flow, functions, scope, collections, iteration, comprehensions, files, JSON, CSV, exceptions, logging, classes, modules, type hints, and asynchronous basics.
- Git and collaboration: repositories, staging, commits, branches, merges, remotes, pull requests, conflict resolution, code review, and useful commit history.
- Code quality: debugging, tracebacks, breakpoints, formatting, linting, unit tests, fixtures, and documentation.
- Data and APIs: schemas, missing values, validation, HTTP, JSON APIs, status codes, authentication concepts, timeouts, retries, and SQL fundamentals.
- Compute foundations: CPU, RAM, storage, GPU/VRAM, cloud machines, containers, Docker images, and basic deployment vocabulary.

**Practical work:** build a command-line dataset inspector that reads CSV and JSON, validates fields, reports missing data, logs errors, and exports a summary. Add tests, document setup, use a feature branch, and containerise it.

**Evidence:** clean setup instructions, working tests, Git history, API/data handling demonstration, and a reproducible container.

## Phase 01 — Mathematical Foundations
**Goal:** understand the mathematical language used to represent data, uncertainty, and learning.

### Topics
- Linear algebra: scalars, vectors, matrices, tensors, shapes, dot products, norms, distances, matrix multiplication, transpose, rank, linear systems, basis, eigenvalues, eigenvectors, and dimensionality reduction.
- Calculus: functions, derivatives, partial derivatives, chain rule, gradients, Jacobian/Hessian intuition, computational graphs, and automatic differentiation.
- Probability: events, conditional probability, independence, Bayes' theorem, random variables, distributions, expectation, variance, covariance, and likelihood.
- Statistics: sampling, estimators, confidence intervals, hypothesis tests, correlation, causation, and uncertainty.
- Information theory: entropy, cross-entropy, KL divergence, mutual information, and information gain.
- Numerical computing and optimisation: floating-point precision, numerical stability, normalisation, objective functions, gradient descent, learning rates, and convergence.

**Practical work:** implement vector and matrix operations, simulate probability experiments, derive a simple regression gradient, and use gradient descent to fit data. Verify results with NumPy.

**Evidence:** worked derivations, tested numerical implementations, visualisations, and explanations of where these ideas appear in ML.

## Phase 02 — Machine Learning Fundamentals
**Goal:** train predictive models and determine whether they generalise beyond training data.

### Topics
- ML problem types: supervised, unsupervised, and reinforcement learning; features, labels, examples, and baselines.
- Data preparation: collection, cleaning, missing values, encoding, scaling, feature engineering, train/validation/test splits, leakage, imbalance, and sampling bias.
- Regression: linear, polynomial, Ridge, and Lasso.
- Classification: logistic regression, decision trees, random forests, gradient boosting, nearest neighbours, support vector machines, and probability thresholds.
- Unsupervised learning: k-means, hierarchical and density-based clustering, anomaly detection, and PCA.
- Evaluation: MAE, MSE, RMSE, R-squared, confusion matrix, precision, recall, F1, ROC-AUC, PR-AUC, cross-validation, calibration, and error analysis.
- Model selection and lifecycle: hyperparameter search, pipelines, experiment tracking, model persistence, dataset shift, drift, and monitoring.

**Practical work:** train a customer-churn or credit-risk baseline. Compare multiple algorithms, justify metrics, inspect errors, and package a reproducible prediction pipeline.

**Evidence:** dataset description, baseline comparison, evaluation report, reproducible pipeline, and limitations.

## Phase 03 — Deep Learning Core
**Goal:** understand neural networks and gradient-based training.

### Topics
- Neurons, weights, biases, affine transformations, layers, tensor shapes, logits, and activation functions.
- Forward propagation, loss functions, computational graphs, chain rule, backpropagation, and gradient checking.
- Optimisation: SGD, momentum, RMSProp, Adam, learning-rate schedules, batch sizes, and gradient clipping.
- Generalisation: initialisation, normalisation, dropout, weight decay, early stopping, overfitting, and learning curves.
- Framework practice: tensors, automatic differentiation, modules, optimisers, data loaders, CPU/GPU devices, training/evaluation modes, and checkpoints.

**Practical work:** implement a small multilayer neural network with NumPy, then recreate it in PyTorch. Compare gradients, training curves, and predictions.

**Evidence:** tested implementation, training logs, model comparison, and explanation of a failed or unstable training run.

## Phase 04 — Computer Vision
**Goal:** build systems that classify, locate, and interpret visual information.

### Topics
- Image representation: pixels, channels, colour spaces, resolution, image tensors, augmentation, and normalisation.
- Convolutional networks: kernels, stride, padding, pooling, receptive fields, CNN architectures, and transfer learning.
- Classification: labels, logits, top-k predictions, class imbalance, and confusion analysis.
- Object detection: bounding boxes, IoU, anchors and anchor-free ideas, and non-maximum suppression.
- Segmentation: semantic and instance masks, pixel-level metrics, and failure analysis.
- Modern vision: vision transformers, image embeddings, vision-language alignment, and generative vision overview.
- Deployment: preprocessing consistency, batching, latency, model size, hardware constraints, and inference APIs.

**Practical work:** create an image classification or object-detection service with a documented dataset, held-out evaluation, failure gallery, and inference endpoint.

**Evidence:** preprocessing pipeline, metrics, failure examples, reproducible inference, and deployment notes.

## Phase 05 — Natural Language Processing
**Goal:** represent, process, search, and model human language.

### Topics
- Text normalisation, Unicode, tokenisation, sentence splitting, vocabulary, n-grams, bag-of-words, and TF-IDF.
- Embeddings: distributional representations, Word2Vec-style learning, similarity, semantic search, and sentence embeddings.
- Sequence modelling: padding, truncation, masking, RNNs, LSTMs, and GRUs.
- Language tasks: classification, named-entity recognition, tagging, generation, and retrieval.
- Attention foundations and the transition from recurrent models to transformers.
- NLP evaluation: precision/recall, retrieval metrics, task-specific metrics, human evaluation, multilingual coverage, and error analysis.

**Practical work:** build a support-ticket classifier or semantic search system. Compare lexical matching with embeddings and report retrieval/classification errors.

**Evidence:** text pipeline, trained model or retrieval service, evaluation set, and error analysis.

## Phase 06 — Speech & Audio
**Goal:** build systems that process sound and support spoken interaction.

### Topics
- Signal fundamentals: waveform, amplitude, frequency, sample rate, channels, bit depth, sampling, aliasing, and resampling.
- Audio features: framing, windowing, Fourier transform, spectrograms, mel scale, and MFCCs.
- Audio preparation: noise, clipping, silence detection, segmentation, and augmentation.
- Speech recognition: ASR pipeline, transcription, word error rate, character error rate, and alignment.
- Speech synthesis: TTS, pronunciation, prosody, vocoders, and naturalness.
- Voice systems: voice activity detection, streaming chunks, buffering, turn-taking, interruptions, latency, and noisy environments.

**Practical work:** create a voice-note transcription or voice assistant prototype. Measure transcription quality and end-to-end latency under different conditions.

**Evidence:** reproducible audio pipeline, quality measurements, latency report, and known limitations.

## Phase 07 — Transformers Deep Dive
**Goal:** understand the architecture behind modern language models.

### Topics
- Attention: query, key, value, scaled dot-product attention, attention masks, causal masks, and multi-head attention.
- Position information: learned and sinusoidal positional embeddings and rotary position concepts.
- Transformer blocks: residual connections, layer normalisation, feed-forward networks, dropout, and tensor flow.
- Architectures: encoder-only, decoder-only, encoder-decoder, BERT-style masked modelling, and GPT-style autoregressive modelling.
- Generation: teacher forcing, next-token prediction, logits, softmax, greedy decoding, temperature, top-k, top-p, and stopping.
- Efficiency: context windows, attention complexity, KV cache, batching, and scaling trends.

**Practical work:** implement single-head attention, multi-head attention, and a tiny decoder-only transformer. Test shape correctness and causal masking.

**Evidence:** implementation, tests, architecture diagram, and explanation of long-context cost.

## Phase 08 — Generative AI
**Goal:** understand how models learn data distributions and generate new content.

### Topics
- Autoencoders: reconstruction, bottlenecks, latent spaces, and representation learning.
- Variational autoencoders: probabilistic latent spaces, reconstruction objectives, and KL regularisation.
- GANs: generator/discriminator roles, adversarial objectives, mode collapse, and training instability.
- Diffusion: forward noising, reverse denoising, noise schedules, conditioning, guidance, and sampling.
- Generative tasks: image, audio, video, and 3D generation; controllability and conditioning.
- Evaluation and responsibility: fidelity, diversity, memorisation, human review, provenance, consent, and harmful outputs.

**Practical work:** run a small generative experiment or controlled inference study. Compare outputs across settings and document quality, diversity, failure modes, and compute cost.

**Evidence:** reproducible experiment, comparison set, evaluation notes, and limitations.

## Phase 09 — Reinforcement Learning
**Goal:** learn how agents choose actions using feedback and long-term reward.

### Topics
- Agent, environment, state, action, reward, policy, episode, return, and discount factor.
- Markov property, Markov decision processes, reward design, and exploration/exploitation.
- Value functions, Bellman equations, dynamic programming, Monte Carlo, temporal-difference learning, Q-learning, and SARSA.
- Deep Q-networks, replay buffers, target networks, policy gradients, actor-critic, advantage estimation, and PPO concepts.
- Evaluation: baselines, multiple seeds, reward curves, success rates, reward hacking, and safety constraints.

**Practical work:** train an agent in a grid-world or control environment and compare it with a random baseline over multiple runs.

**Evidence:** environment definition, algorithm, training curves, evaluation report, and reward-design analysis.

## Phase 10 — Large Language Models from Scratch
**Goal:** connect raw text, tokenisation, transformer training, and generation.

### Topics
- Corpus collection, cleaning, deduplication, filtering, data splits, and dataset governance.
- Character, word, and subword tokenisation; byte-pair encoding intuition; vocabulary and special tokens.
- Sequence packing, context length, token embeddings, positional information, transformer blocks, and output projection.
- Causal language-modelling objective, cross-entropy loss, batching, masks, training loops, and checkpoints.
- Compute estimates, parameter count, activation memory, pretraining, supervised fine-tuning, instruction data, LoRA, and overfitting.
- Inference: sampling, KV cache, batching, quantisation, throughput, perplexity, and task-specific evaluation.

**Practical work:** train a very small decoder-only model on a permitted dataset or complete a miniature transparent training experiment. Save tokenizer, config, checkpoints, and logs.

**Evidence:** end-to-end pipeline from raw text to generated tokens and a reproducible run.

## Phase 11 — LLM Engineering
**Goal:** build useful, evaluated applications around language models.

### Topics
- Hosted and local model interfaces, API contracts, authentication, rate limits, retries, timeouts, and provider failure.
- Prompt design, instruction structure, examples, constraints, prompt versioning, and structured outputs.
- Context engineering: token budgets, conversation state, summaries, and relevant context selection.
- Embeddings and RAG: ingestion, parsing, chunking, metadata, vector search, hybrid retrieval, reranking, grounding, and citations.
- Fine-tuning decisions: when to prompt, retrieve, fine-tune, or use deterministic code; supervised fine-tuning and parameter-efficient adaptation.
- Tool/function calling: schemas, validation, permissions, idempotency, side effects, and human approval.
- Evaluation: golden datasets, regression tests, faithfulness, hallucination, refusal quality, latency, cost, caching, and prompt injection.

**Practical work:** build a knowledge assistant with document ingestion, retrieval, source references, structured output, evaluation data, and cost/latency measurements.

**Evidence:** application code, evaluation suite, grounded examples, safety tests, and operations metrics.

## Phase 12 — Multimodal AI
**Goal:** build systems that work across text, images, audio, and video.

### Topics
- Modality-specific encoders, embeddings, feature spaces, alignment, and contrastive learning.
- Vision-language tasks: image question answering, captioning, grounding, OCR, document layout, charts, and tables.
- Audio-text alignment, speech and sound understanding, and multimodal input handling.
- Video frames, temporal sampling, timestamps, event summaries, and temporal reasoning.
- Cross-modal retrieval, multimodal indexing, computer-use interfaces, privacy, and modality-specific evaluation.

**Practical work:** build a document or media assistant that accepts at least two modalities. Test each modality separately and together.

**Evidence:** representative test set, modality-specific metrics, cross-modal failure analysis, and privacy notes.

## Phase 13 — Tools & Protocols
**Goal:** connect models to external capabilities through explicit, testable, secure interfaces.

### Topics
- Tool contracts, names, descriptions, JSON schemas, typed arguments, validation, and structured results.
- Function-calling lifecycle, tool selection, execution, errors, retries, timeouts, rate limits, and idempotency.
- Authentication, authorisation, least privilege, secrets, audit trails, and side-effect boundaries.
- Model Context Protocol: clients, servers, tools, resources, prompts, transports, discovery, and lifecycle.
- Agent-to-agent communication: identity, capability descriptions, task handoff, message schemas, and interoperability.
- Reusable agent skills, observability, integration tests, protocol security, and versioning.

**Practical work:** implement a small tool server and client with two safe tools, permission checks, schema validation, and integration tests.

**Evidence:** documented contracts, working client/server, conformance tests, and security notes.

## Phase 14 — Agent Engineering
**Goal:** design controlled AI agents with state, tools, planning, and measurable behaviour.

### Topics
- Agent components: model, instructions, tools, state, environment, and execution loop.
- Reactive loops, planning, task decomposition, stopping conditions, state machines, and workflow graphs.
- Memory: working state, conversation history, summaries, durable memory, retrieval, freshness, and access control.
- Orchestration: sequential, parallel, conditional workflows, handoffs, retries, and human approvals.
- Safety boundaries: allowlisted tools, sandboxing, budgets, permissions, and side-effect control.
- Evaluation and observability: task success, tool correctness, traces, spans, scenario suites, regression tests, and reproducibility.
- Choosing not to use an agent when deterministic code or a simple workflow is better.

**Practical work:** build a bounded research or support agent with allowlisted tools, persistent task state, execution budget, traces, and evaluation tests.

**Evidence:** traces explaining decisions, repeatable evaluations, safe stopping, and recovery tests.

## Phase 15 — Autonomous Systems
**Goal:** safely operate long-running workflows that persist across tasks and time.

### Topics
- Durable jobs, queues, workers, checkpoints, retries, resumable state, cancellation, and leases.
- Delivery semantics, idempotency, duplicate prevention, dead-letter queues, and failure recovery.
- Long-horizon goals, task decomposition, progress criteria, and bounded autonomy.
- Permission boundaries, approval gates, irreversible actions, escalation, and audit trails.
- Verification, independent checks, rollback, monitoring, and prevention of unbounded loops.

**Practical work:** implement a resumable research or data-processing workflow that pauses for approval before consequential actions and recovers after simulated failure.

**Evidence:** restart recovery, budget enforcement, approval flow, and audit log.

## Phase 16 — Multi-Agent Systems & Swarms
**Goal:** coordinate specialised agents when collaboration provides measurable value.

### Topics
- Specialist roles, capability matching, task boundaries, and delegation contracts.
- Central orchestration, peer-to-peer, and hierarchical coordination patterns.
- Shared memory, private context, message schemas, conflict resolution, and knowledge management.
- Consensus, critique, debate, independent verification, and disagreement handling.
- Duplicate work, circular delegation, cascading failures, and responsibility assignment.
- Evaluation of team success, communication overhead, latency, cost, and single-agent baselines.

**Practical work:** implement researcher, verifier, and report-writer roles. Compare the multi-agent workflow against a single-agent baseline.

**Evidence:** measurable collaboration benefit, cost comparison, and failure analysis.

## Phase 17 — Infrastructure & Production
**Goal:** operate AI applications as reliable, secure, observable software services.

### Topics
- Batch, online, streaming, and asynchronous inference architectures.
- API design, request validation, authentication, quotas, model gateways, and deployment environments.
- Containers, configuration, secrets, CPU/GPU serving, concurrency, batching, and autoscaling.
- Performance: latency percentiles, throughput, cold starts, quantisation, caching, memory, and capacity planning.
- Reliability: health checks, readiness, retries, circuit breakers, graceful degradation, backups, migrations, and rollback.
- Observability: structured logs, metrics, traces, dashboards, alerts, incident response, and runbooks.
- Model lifecycle: versioning, registries, CI/CD, drift monitoring, retraining triggers, and release gates.

**Practical work:** deploy an AI-backed API with automated tests, health checks, structured logs, load-test results, cost estimates, and an operations runbook.

**Evidence:** reproducible deployment, service-level measurements, failure handling, and tested rollback.

## Phase 18 — Ethics, Safety & Alignment
**Goal:** identify and reduce risks created by data, models, tools, and deployed AI products.

### Topics
- Data consent, provenance, licensing, privacy, retention, and data minimisation.
- Fairness, representation, subgroup performance, transparency, explainability limits, and accountability.
- Threat modelling: assets, actors, trust boundaries, attack surfaces, and abuse cases.
- Prompt injection, data exfiltration, unsafe tool calls, poisoning, privacy leakage, and insecure dependencies.
- Safety design: refusal behaviour, escalation, filtering, sandboxing, least privilege, and defence in depth.
- Red teaming, adversarial tests, vulnerability triage, regression suites, and residual risk.
- Model/system cards, impact assessments, incident disclosure, governance, and post-deployment review.

**Practical work:** threat-model an AI application, write abuse scenarios, build a red-team test set, implement mitigations, and report residual risks.

**Evidence:** threat model, test results, mitigation record, and honest residual-risk statement.

## Phase 19 — Capstone Projects
**Goal:** prove the ability to design, build, evaluate, deploy, and maintain complete AI products.

### Capstone A — Domain knowledge assistant
- Define a real user problem and supported question types.
- Build ingestion, parsing, chunking, retrieval, reranking, grounded answers, and source traceability.
- Evaluate retrieval separately from answer quality; add access control and monitoring.

### Capstone B — Tool-using AI workflow
- Define tool contracts and strict permissions.
- Build orchestration, state, retries, approvals, and audit logs.
- Test prompt injection, invalid arguments, unavailable services, and duplicate actions.

### Capstone C — Multimodal application
- Define supported media types, input limits, and user workflow.
- Implement modality-specific preprocessing, evaluation, and traceable outputs.
- Test privacy, malformed media, and out-of-domain cases.

### Capstone D — Production model service
- Select or train a model and compare it with a baseline.
- Package model and preprocessing behind a documented API.
- Add tests, load tests, observability, security, deployment, and rollback.

### Capstone E — Independent engineering project
- Write problem statement, user stories, non-goals, and acceptance criteria.
- Produce architecture diagrams, data contracts, threat model, and implementation plan.
- Ship a usable release, collect feedback, and publish a technical postmortem.

**Graduation evidence:** source code, reproducible setup, architecture and data-flow documentation, tests, evaluation data and results, security analysis, deployment/demo, operations notes, and an explanation of trade-offs.

---

## Skills practised across every phase

| Skill | Required practice |
|---|---|
| Software design | Modular boundaries, cohesion, coupling, interfaces, refactoring, readable code |
| Testing | Unit, integration, contract, regression, and end-to-end tests |
| Data engineering | Validation, lineage, quality checks, versioning, access, reproducibility |
| Security | Authentication, authorisation, secrets, least privilege, dependency hygiene, audit |
| Experimentation | Hypotheses, baselines, controlled comparisons, seeds, metrics, clear reports |
| Communication | READMEs, diagrams, design decisions, incident notes, explaining limitations |
| Product thinking | User problem, acceptance criteria, usability, accessibility, measurable outcomes |

## Evidence checklist for every phase

- [ ] I can explain the concepts without reading the notes.
- [ ] I understand the important mathematics, algorithms, or protocols.
- [ ] I completed the practical build or an equivalent implementation.
- [ ] I wrote tests and checked edge cases.
- [ ] I compared against a baseline or established tool where appropriate.
- [ ] I evaluated errors, limitations, and risks.
- [ ] I documented setup, results, and design decisions.
- [ ] I committed the work and recorded actual study time.

## Scope and accuracy

This is a locally available, original syllabus and study guide. It organises the learning coverage into teachable topics and practical work; it does not claim to reproduce every upstream lesson page, code file, or quiz verbatim. The upstream lesson index is a separate reference for lesson ordering and estimates. Where upstream counts or total-hour figures conflict, this repository does not invent a reconciled number.
