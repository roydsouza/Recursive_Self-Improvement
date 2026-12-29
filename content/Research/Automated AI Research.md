---
title: "Automated AI Research"
type: research-area
updated: 2026-12-28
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
| [Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353) | 2026-12-23 | A platform pairing a Unified Loop — composable, dynamically rewritten and recursively nested improvement algorithms — with a Unified Gate that controls access to heterogeneous devices and environments, validated across text, image, video and audio and CPUs to 3D simulators. | Infrastructure for the recursion itself: the standardised loop-and-gate boundary that self-improving systems otherwise assume. Verified at source. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Do LLMs Have Research Taste? An Analysis Using BoLeBench](https://arxiv.org/abs/2612.35887) | 2026-12-21 | Measures whether models can pick which research ideas to pursue before spending compute, and what that taste is worth. | The idea-selection stage of automated research, isolated and measured — AIDE²'s front end, alone. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Recursive Autonomous Science through Self-Improving Agent Harnessing](https://arxiv.org/abs/2612.33746) | 2026-12-20 | Scientific discovery via automatically evolved harnesses that guide experimental design and predictive modeling, instead of hand-engineered pipelines. | Harness-RSI pointed at science itself: MatHarness's ambition generalised past materials. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis](https://arxiv.org/abs/2612.32345) | 2026-12-19 | LLM agents write, test and iteratively evolve executable algorithms, reusing what worked with sample-efficient bookkeeping. | The FunSearch/AlphaEvolve line with an efficiency focus — AI-for-AI on algorithms. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333) | 2026-12-10 | Benchmarks agents building successors end-to-end — including training language models from scratch — beyond small-model settings. | The full-stack version of the AIDE² question: the recursion stops being metaphorical. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [MORSE: Optimizing Streaming Memory Design via Open-World Auto-Research](https://arxiv.org/abs/2611.30011) | 2026-11-23 | A streaming system's own harness researches its memory design in the open world, revising from failures without predefined repair recipes. | Automated research applied to a system's own infrastructure — harness evolution one level up. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [MatHarness: Towards Long-Horizon Open-ended AutoResearch for Computational Materials Science](https://arxiv.org/abs/2611.28324) | 2026-11-20 | An agent harness spanning ideation to manuscript for open-ended, long-horizon materials research. | Tests whether AI-scientist pipelines survive contact with a real scientific field's depth. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Physics-Guided Recursive Self-Improvement of Amortized Bayesian Inference Across Physics](https://arxiv.org/abs/2611.27006) | 2026-11-20 | An agent coupled to physics simulators writes and improves its own inference methods, guided by conservation laws across domains. | RSI of a scientific method itself: the improver improves the inference that does the science. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [GenDB-V: AI-Generated and Formally Verified Database Systems](https://arxiv.org/abs/2611.02779) | 2026-11-02 | Agents synthesise database engines with correctness proofs attached, replacing hand-tuned systems that drift with hardware and workloads. | Verified generation as the pattern: AI-written artifacts with formal guarantees — the trust question answered by construction. Filed from Freya's find, verified at source. | 🔮 4 | 🔮 3 | 🟡 Preprint |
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
