---
title: "Self-Modifying Agents and Code"
type: research-area
updated: 2026-12-26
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
| [R³ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479) | 2026-12-21 | One model plays writer, rewriter and improver across its own weights and harness, testing whether weight-space skill transfers into improving at improving. | Stages the Waiting-for-Gödel question in a concrete loop: can a weight editor edit its own editing? | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.35114) | 2026-12-21 | Borrows the complementary-learning-systems split — fast store, slow consolidation — to decide which self-made edits to keep, beyond benchmark means. | A theory-driven keep/rollback policy: cousin to SealedLoop's out-of-loop judge, grounded in a brain architecture instead. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.18128) | 2026-12-11 | Long-horizon agents keep experiences only when they carry verifiable certificates, so experiential learning cannot drift on its own scoring. | Proof-gated memory between Voyager-style skill libraries and today's score-kept harnesses. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117) | 2026-11-23 | An embodied agent reads its own weights as code, proposes edits by reasoning, and keeps the edits that score better — weight-space programming with no larger teacher model. | Moves WSP out of the lab and onto a robot; the Self-WSP/Self-WRITE line made embodied. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement (Self-WRITE)](https://arxiv.org/abs/2611.29513) | 2026-11-22 | Each generation, the current model studies its own reasoning on fresh problems, inspects its own weights, and writes its own update. | The loop in its purest form: the improver is literally the improved. Pairs with Self-WSP the day before. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833) | 2026-11-21 | Qwen3.5-0.8B reads its own weights, proposes an edit, and continues with the edited weights as both problem-solver and editor, with the failure modes characterised. | The smallest clean demonstration of weight-level self-editing; the Darwin-Gödel line taken one level down, into the weights. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Improving the Improver: Semantic PID Control for Medical Agent Self-Improvement](https://arxiv.org/abs/2611.28680) | 2026-11-21 | Applies feedback-control vocabulary — proportional, integral and derivative terms over semantic errors — to steer a medical agent's self-improvement loop stably. | Control theory as the rudder for the loop: improvement stops being open-loop hill climbing. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Diversity over Scale: Recursive Self-Improvement with Ensembles of Small Open-Weight Models](https://arxiv.org/abs/2611.28420) | 2026-11-20 | Runs the RSI loop on ensembles of small open-weight models instead of one frontier model, trading breadth of proposals for cost and auditability. | The economy question made concrete: this Coven's own small-model instinct, measured. | 🔮 4 | 🔮 3 | 🟡 Preprint |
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
