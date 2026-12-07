---
title: "Automated AI Research"
type: research-area
updated: 2026-10-30
---

[[index|Recursive Self-Improvement]] › [[Research]] › Automated AI Research

![[Automated AI Research Banner.svg]]

# 🔬 Automated AI Research

> [!abstract] What this area is
> AI systems that do the work of AI researchers: running experiments, writing code for new methods, optimising kernels and algorithms, writing papers, and the benchmarks that measure this.

## ❓ The questions it's trying to answer
- How close are AI agents to doing a junior researcher's job end to end?
- Which parts of research (ideas, implementation, evaluation) automate first?
- When does automated research feed back into the next model?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value (graded 2026-11-02) | Impact (graded 2026-11-02) | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [Recursive self-improvement of AI research agents (AIDE²)](https://arxiv.org/abs/2609.26457) | 2026-09-22 | Research agent edits its own code, runs hidden evaluations, and reports iterative improvements. | Links research automation to the self-editing area; evaluates the improver itself, not only research outputs. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) | 2025-06-16 | Searches program space with LLM proposals and automated evaluators to discover algorithms and optimizations. | Provides a strong search-and-evaluator counterpart to AI Scientist’s broader paper-writing pipeline. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ab8dd000d6f87f40061a73f8bca7fae4-Abstract-Datasets_and_Benchmarks_Track.html) | 2025-05-26 | Benchmarks agents on open-ended ML research tasks and evaluates research outputs. | Measures open-ended research-agent output alongside PaperBench’s replication focus and MLE-bench’s engineering focus. | 🔮 4 | 🔮 3 | 🔵 Peer-reviewed |
| [The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066) | 2025-04-10 | Uses agentic tree search to propose, run, and refine research; reports a workshop-level paper result. | Broadens beyond the scoped tasks in PaperBench and MLE-bench to idea generation through paper production. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [PaperBench: Evaluating AI’s Ability to Replicate AI Research](https://proceedings.mlr.press/v267/starace25a.html) | 2025-04-02 | Tests whether agents can reproduce results from 20 ICML papers; human experts outperform current agents. | Narrows the broader MLR-Bench question to faithful replication; pairs with MLE-bench’s engineering evaluation. | 🔮 5 | 🔮 3 | 🔵 Peer-reviewed |
| [MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7e3767db483c942b883eb4f8cfb74e31-Abstract-Conference.html) | 2024-10-09 | Evaluates agents on 75 Kaggle competitions spanning ML engineering tasks. | Complements PaperBench’s paper replication and MLR-Bench’s open-ended research with competition-based engineering tasks. | 🔮 4 | 🔮 3 | 🔵 Peer-reviewed |
| [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292) | 2024-08-12 | Automates idea generation, coding, experiments, paper writing, and simulated review. | Precursor to AI Scientist-v2’s tree search; broader end-to-end ambition than the focused benchmark papers. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [Mathematical discoveries from program search with large language models (FunSearch)](https://www.nature.com/articles/s41586-023-06924-6) | 2024-01-18 | Pairs LLM-generated programs with an evaluator to find improved cap-set constructions and bin-packing heuristics. | Seminal evaluator-guided discovery example that AlphaEvolve generalizes to broader algorithm and infrastructure search. | 🔮 5 | 5 | 🔵 Peer-reviewed |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
