# AI Engineering from Foundations to Production

> A sequential, evidence-driven roadmap for becoming an AI engineer: understand the mathematics, implement the core algorithms, build useful AI systems, evaluate them, and learn to operate them responsibly.

This is the sequential study roadmap for **The AI Forge**. The actual locally readable subject coverage is in [AI-ENGINEERING-CURRICULUM.md](AI-ENGINEERING-CURRICULUM.md): it organises the concepts, practical builds, and evidence requirements across all 20 phases. This roadmap explains the order, progression, estimated time, milestones, and completion standards. The [upstream lesson index](CURRICULUM-LESSON-INDEX.md) separately preserves the referenced lesson titles and estimates.

## How to follow the journey

1. Start at Phase 0 and move forward in order. Do not mark a phase complete just because its lessons were opened.
2. Study the corresponding phase and topic sections in [AI-ENGINEERING-CURRICULUM.md](AI-ENGINEERING-CURRICULUM.md), then use the upstream lesson index to locate additional lesson references. A lesson is a study session; split a long lesson across sessions if needed.
3. Follow the lesson loop: understand the problem and concept → implement the small version from scratch → compare with the production tool → complete the exercise/quiz → save the artifact.
4. Keep code, tests, experiment notes, evaluation results, and project links. These are evidence of capability.
5. Record actual study time in [My AI Engineering Journey](my-progress-journey/README.md) and lesson-level tutor state in [LEARNING.md](LEARNING.md).
6. Take review quizzes and revisit weak areas before moving into dependent topics.

**Important:** The time values below are planning estimates copied from the personal learning plan, not deadlines or guarantees. The upstream repository's README and ROADMAP currently report different lesson counts and total-hour figures. Therefore, this Forge plan uses the phase-level estimates as a provisional planning baseline and does not claim a verified grand total. Check the upstream roadmap when starting a phase for the current lesson list and timings.

## The complete 20-phase sequence

| Order | Phase | What this stage develops | Evidence to keep | Planned time |
|---:|---|---|---|---:|
| 00 | [Setup & Tooling](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling) | A reliable engineering environment: Python, Git, shell, notebooks, APIs, data, debugging, containers, and compute setup. | Working environment, reproducible setup notes, Git history, and a small Python utility. | 16 h |
| 01 | [Math Foundations](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/01-math-foundations) | Linear algebra, calculus, probability, statistics, information theory, optimization, tensors, and numerical reasoning. | Small implementations, worked derivations, visualizations, and tested numerical exercises. | 23 h |
| 02 | [ML Fundamentals](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/02-ml-fundamentals) | Supervised and unsupervised learning, feature work, evaluation, model selection, pipelines, and monitoring. | Trained baseline models, evaluation reports, experiment records, and a reproducible ML pipeline. | 26 h |
| 03 | [Deep Learning Core](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/03-deep-learning-core) | Neural networks, forward/backward passes, loss functions, optimizers, regularization, and deep-learning frameworks. | A neural network built from scratch, training curves, tests, and a framework comparison. | 15 h |
| 04 | [Computer Vision](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/04-computer-vision) | Image representation, CNNs, detection, segmentation, generative vision, vision transformers, and deployment. | A tested image pipeline with documented data, metrics, failure cases, and inference demo. | 27 h |
| 05 | [NLP — Foundations to Advanced](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/05-nlp-foundations-to-advanced) | Text processing, embeddings, sequence models, attention, retrieval, language understanding, and evaluation. | Text-processing utilities, an NLP model, retrieval experiments, and evaluation results. | 30 h |
| 06 | [Speech & Audio](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/06-speech-and-audio) | Audio signals, features, speech recognition, speech synthesis, speaker tasks, streaming, and audio evaluation. | A working audio or voice-assistant pipeline with latency and quality measurements. | 18 h |
| 07 | [Transformers Deep Dive](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/07-transformers-deep-dive) | Attention, positional information, encoder/decoder architectures, GPT/BERT, inference optimizations, and scaling. | Transformer components implemented and tested, plus a small end-to-end transformer. | 14 h |
| 08 | [Generative AI](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/08-generative-ai) | Autoencoders, GANs, diffusion, image/video/audio/3D generation, conditioning, and generative evaluation. | Reproducible generation experiments, comparison grids, and evaluation notes. | 14 h |
| 09 | [Reinforcement Learning](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/09-reinforcement-learning) | Markov decision processes, value methods, policy gradients, actor-critic, PPO, reward modelling, and RL evaluation. | A trained agent in a controlled environment with reward curves and an evaluation report. | 13 h |
| 10 | [LLMs from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/10-llms-from-scratch) | Tokenization, data pipelines, transformer language models, pretraining, tuning, quantization, and inference. | A small language model pipeline, training logs, checkpoints, and benchmark results. | 26 h |
| 11 | [LLM Engineering](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/11-llm-engineering) | Prompting, structured outputs, embeddings, context engineering, RAG, fine-tuning, tools, evals, and production apps. | A tested LLM application with retrieval/tool use, evaluation dataset, cost/latency notes, and safeguards. | 19 h |
| 12 | [Multimodal AI](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/12-multimodal-ai) | Vision-language models, modality alignment, image/video/audio understanding, multimodal retrieval, and computer use. | A multimodal prototype with representative test cases and modality-specific evaluation. | 65 h |
| 13 | [Tools & Protocols](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/13-tools-and-protocols) | Tool contracts, function calling, MCP, A2A, agent skills, observability, protocol security, and integration. | A working tool integration or MCP server/client, conformance tests, and security notes. | 76 h |
| 14 | [Agent Engineering](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/14-agent-engineering) | Agent loops, planning, memory, orchestration, handoffs, workbenches, tracing, and evaluation. | An agent with explicit tools, state, bounded execution, traces, tests, and evaluation. | 55 h |
| 15 | [Autonomous Systems](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/15-autonomous-systems) | Long-horizon tasks, self-improvement research, permission boundaries, durable execution, and human oversight. | A bounded autonomous workflow with budgets, checkpoints, approval gates, and rollback tests. | 20 h |
| 16 | [Multi-Agent & Swarms](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/16-multi-agent-and-swarms) | Agent roles, communication, orchestration, shared memory, coordination, consensus, and multi-agent evaluation. | A multi-agent system with measurable coordination quality and documented failure modes. | 28 h |
| 17 | [Infrastructure & Production](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/17-infrastructure-and-production) | Model serving, inference optimization, scaling, observability, deployment, reliability, security, and cost control. | A deployed AI service with load tests, dashboards/logs, cost estimates, and an operations runbook. | 34 h |
| 18 | [Ethics, Safety & Alignment](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/18-ethics-safety-alignment) | Alignment, misuse, prompt injection, red-teaming, privacy, fairness, governance, and safety evaluation. | A threat model, red-team cases, mitigation tests, model/system cards, and risk documentation. | 31 h |
| 19 | [Capstone Projects](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/19-capstone-projects) | Integrate the entire stack in substantial projects spanning models, RAG, agents, multimodality, evaluation, and production. | Several portfolio-quality projects with source code, tests, architecture docs, demos, and measured results. | 620 h |

## Sequential milestones

These milestones are gates in the journey. Complete the evidence before treating the next stage as mastered.

1. **Engineering-ready:** Phase 0 — can set up, run, debug, version, and reproduce a project.
2. **Mathematical and ML foundations:** Phases 1–2 — can explain, implement, train, and evaluate classical models.
3. **Neural modelling:** Phases 3–4 — can build and assess neural networks and vision systems.
4. **Language and signal intelligence:** Phases 5–7 — can work with text, audio, and transformer architectures.
5. **Generative modelling:** Phases 8–10 — understands generative approaches and can construct a small language-model pipeline.
6. **Applied LLM systems:** Phase 11 — can deliver an evaluated LLM application rather than only prompt a chatbot.
7. **Multimodal and connected tools:** Phases 12–13 — can connect modalities, tools, and protocols safely.
8. **Agentic systems:** Phases 14–16 — can design bounded agents and coordinated multi-agent workflows.
9. **Production and responsibility:** Phases 17–18 — can deploy, observe, secure, and evaluate AI systems responsibly.
10. **Independent engineering:** Phase 19 — can scope, build, test, document, deploy, and defend substantial AI projects.

## A repeatable lesson schedule

Use this sequence for every lesson. It gives the journey a consistent rhythm without pretending every lesson takes the same amount of time.

| Session block | Activity | Completion evidence |
|---|---|---|
| 1. Understand | Read the problem, concept, diagrams, and prerequisites. Write a short explanation in your own words. | Concept notes and answers to “why does this exist?” |
| 2. Build | Implement the smallest working version from scratch before relying on a high-level library. | Source code that runs and tests that verify it. |
| 3. Compare | Use the production library/tool and compare its behaviour with your implementation. | Comparison notes, experiment output, and known limitations. |
| 4. Apply | Complete the exercises and adapt the idea to a realistic use case. | A working exercise or small applied feature. |
| 5. Verify | Take the quiz, inspect failures, fix mistakes, and retry weak areas. | Quiz result and review notes. |
| 6. Ship | Save a reusable artifact and commit the work. | Git commit, README update, demo, report, or reusable tool. |

A typical lesson may take one or more study sessions. Use the upstream lesson's own time estimate; do not compress a long implementation into one sitting just to keep a calendar.

## Weekly cadence

A sustainable default is **10–12 focused hours per week**, adjusted around school, work, and other responsibilities:

- 3–4 hours: concepts and worked examples.
- 4–5 hours: implementation, debugging, and exercises.
- 1–2 hours: review, quizzes, and correcting gaps.
- 1 hour: documentation, Git commits, and project evidence.

This is a suggested rhythm, not a fixed deadline. The phase estimates are not a promise that every learner will finish in a particular number of weeks.

## Completion standard

A lesson is complete only when you can:

- Explain the idea without copying the lesson text.
- Reproduce the key implementation and explain important design choices.
- Run relevant tests and interpret the results.
- Identify at least one limitation or failure mode.
- Apply the concept to a different problem.
- Save evidence in the repository.

A phase is complete when its required lessons and practical work have been completed, review items are addressed, and the phase evidence is recorded. A capstone is complete when another engineer can clone it, follow its documentation, run its tests, and understand the measured results.

## Progress and source of truth

- **Lesson-level state:** [LEARNING.md](LEARNING.md), maintained by the curriculum learning skills.
- **Personal time and milestones:** [my-progress-journey/README.md](my-progress-journey/README.md).
- **Original lessons and code:** [upstream curriculum](https://github.com/rohitg00/ai-engineering-from-scratch).
- **Upstream lesson inventory and current estimates:** [ROADMAP.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/ROADMAP.md).

Do not mark upstream lesson status as your personal completion status. The upstream roadmap describes the course repository; your journal records what you have personally studied and verified.
