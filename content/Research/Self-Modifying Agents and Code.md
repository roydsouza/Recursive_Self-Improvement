---
title: "Self-Modifying Agents and Code"
type: research-area
updated: 2026-10-30
---

[[index|Recursive Self-Improvement]] › [[Research]] › Self-Modifying Agents and Code

![[Self-Modifying Agents and Code Banner.svg]]

# 🧬 Self-Modifying Agents and Code

> [!abstract] What this area is
> Agents that rewrite their own code, tools or architecture and keep the changes that score better: open-ended, evolutionary, 'Gödel-machine-like' systems built from today's language models.

## ❓ The questions it's trying to answer
- Do self-modifications compound, or plateau after a few rounds?
- How are changes validated, and can the validator be gamed?
- What stops a modification from breaking the improver itself?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value (graded 2026-11-02) | Impact (graded 2026-11-02) | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications](https://arxiv.org/abs/2610.15708) | 2026-10-11 | Improves a coding-agent codebase by editing behavioral specs against tests while keeping the model frozen. | Uses test-backed specification edits, a more constrained loop than AIDE² or Darwin Gödel Machine code changes. | 🔮 4 | 🔮 3 | 🔵 Peer-reviewed |
| [Recursive self-improvement of AI research agents (AIDE²)](https://arxiv.org/abs/2609.26457) | 2026-09-22 | Lets a research agent modify its code and evaluate changes; reports seven improvements in an eight-day run. | Overlaps the Automated AI Research area; unlike AlphaEvolve’s candidate search, it changes the research agent itself. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) | 2025-06-16 | Uses an evolutionary loop and evaluators to improve algorithms and infrastructure, including a training component. | Evaluator-guided search complements Darwin Gödel Machine; emphasizes algorithm candidates and infrastructure over agent rewrites. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) | 2025-05-29 | Mutates its own agent code, scores variants, and retains an archive for continued exploration. | Closest counterpart to AIDE²; both rewrite agents, while its archive explores variants more openly. | 🔮 5 | 🔮 3 | 🟡 Preprint |
| [A Self-Improving Coding Agent](https://arxiv.org/abs/2504.15228) | 2025-04-21 | Autonomously edits its own coding-agent scaffold and evaluates resulting changes. | Precursor to newer self-editing coding agents such as SpecForge and AIDE², with narrower reported evaluation. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | 2023-05-25 | Builds a growing library of executable skills from environment feedback. | Contrasts with self-code editing above: improvement accumulates as executable skills rather than agent rewrites. | 🔮 4 | 3 | 🟡 Preprint |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
