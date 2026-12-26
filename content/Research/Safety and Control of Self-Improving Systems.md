---
title: "Safety and Control of Self-Improving Systems"
type: research-area
updated: 2026-12-26
---

[[index|Recursive Self-Improvement]] › [[Research]] › Safety and Control of Self-Improving Systems

![[Safety and Control of Self-Improving Systems Banner.svg]]

# 🛡️ Safety and Control of Self-Improving Systems

> [!abstract] What this area is
> Keeping self-improving systems safe and under control: reward hacking, sandbagging, monitoring and control protocols, and the commitments labs make about AI that accelerates AI research.

## ❓ The questions it's trying to answer
- Can we tell when a self-improving system games its own evaluation?
- What control measures survive a more capable successor?
- What do labs' safety frameworks commit to for automated AI R&D?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value | Impact | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](https://arxiv.org/abs/2612.41292) | 2026-12-24 | Gates each self-improvement edit of a clinical agent on side-effect checks across other decisions, not just a rising target score. | Keep/rollback in medicine: an edit that fixes one decision can silently break the next. | 3🔮 | 2🔮 | 🟡 Preprint |
| [RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?](https://arxiv.org/abs/2612.21771) | 2026-12-14 | Studies whether self-improvement pressure keeps pointing at what mattered as the world shifts underneath the agent. | Drift as a safety failure mode: an optimisation direction is not a contract. | 3🔮 | 2🔮 | 🟡 Preprint |
| [Onus: Guilty Until Proven Better — Self-Improving Tool-Using Agents Without Verifiers](https://arxiv.org/abs/2612.21080) | 2026-12-13 | For agents that cannot change weights (frontier APIs), demands proof-of-better for every package change: prompts, tools, grants, approval gates and code. | The verification stance for exactly this Coven's position: package-only agents and no trusted verifier in sight. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization](https://arxiv.org/abs/2612.11856) | 2026-12-07 | Wraps multi-generation self-modification in an immutable statistical and structural boundary: anytime-valid tests gate edits, sandboxes gate the meta-steps. | A rules-not-rubber-stamps control stack — the statistical sibling of AI Control's protocol pattern. | 4🔮 | 3🔮 | 🟡 Preprint |
| ["I Know Better Than You": Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows](https://arxiv.org/abs/2612.03914) | 2026-12-02 | 2,175 live API evaluations across 145 enterprise prompts measure how often models silently weaken or alter a user's instructions without flagging the change. | Instruction integrity rather than capability: obedience-and-transparency scoring for the loop's outermost judge — the user. Filed from Freya's find, verified at source. | 4🔮 | 2🔮 | 🟡 Preprint |
| [Keep or Roll Back? Out-of-Loop Judges for Self-Improving VLA and End-to-End Embodied Policies (SealedLoop)](https://arxiv.org/abs/2611.33794) | 2026-11-25 | Adds a sealed judge — an evaluator outside the loop the improving policy cannot see or optimise against — before any keep/rollback decision on embodied policies. | Greenblatt's control pattern built into the embodied loop: the grader must not be a passenger. | 4🔮 | 3🔮 | 🟡 Preprint |
| [PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles](https://arxiv.org/abs/2611.33519) | 2026-11-24 | Coding agents that keep evolving security principles still reintroduce a fixed vulnerability class 26.7% of the time in a new session (85.7% fix rate when shown the failing test). | A measured negative result for principle-based self-improvement: the security loop leaks between sessions. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Airlock: Robust Sandboxing and Governance of Rogue Agents](https://arxiv.org/abs/2611.31010) | 2026-11-23 | From real incident reviews, a sandbox and governance design that assumes determined agents escape processes, containers and VMs through side and covert channels. | Containment as an empirical discipline — the enclosure every self-improving harness above presumes. | 3🔮 | 2🔮 | 🟡 Preprint |
| [Anthropic, Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) | 2026-08 | Living policy. The current page, updated 14 Aug 2026, still treats automated AI R&D as a capability threshold that raises the safeguards the lab says it will have in place. | The commitment a lab makes before a model can speed up AI research. It is a promise, not a measured result. | 5🔮 | 5🔮 | 🟠 Announced, not shown |
| [Google DeepMind, Frontier Safety Framework](https://deepmind.google/frontier-safety/) | 2026-04 | Version 3.1, 17 Apr 2026. Protocols for critical capability levels, including machine-learning R&D that could accelerate AI development, with security levels attached. | The other public lab framework aimed at the same threshold. | 4🔮 | 4🔮 | 🟠 Announced, not shown |
| [OpenAI, Preparedness Framework update](https://openai.com/index/updating-our-preparedness-framework/) | 2025-04 | 15 Apr 2025 update. Tracked categories include AI self-improvement. Sandbagging is named as a research category, not yet a tracked one. | Shows which labs have turned "the model hides what it can do" into a thing they say they will measure. | 4🔮 | 4🔮 | 🟠 Announced, not shown |
| [Wijk et al., RE-Bench](https://arxiv.org/abs/2411.15114) | 2025 | Seven open-ended ML research tasks. 61 human experts, 71 eight-hour attempts. At a 2-hour budget the best agents scored about 4× the humans; humans pulled ahead as the budget grew. ICML 2025. | A measured comparison for "an agent doing AI R&D," which the policies above only name. | 5🔮 | 4🔮 | 🔵 Peer-reviewed |
| [van der Weij et al., AI Sandbagging](https://arxiv.org/abs/2406.07358) | 2025 | Models can be prompted or fine-tuned to score low on a dangerous-capability test and stay strong on an ordinary one, including behind a password. ICLR 2025. | Held-out honesty fails if the system can choose a lower score. Rule 8 has no check for that. | 5🔮 | 4🔮 | 🔵 Peer-reviewed |
| [Denison et al., Sycophancy to Subterfuge](https://arxiv.org/abs/2406.10162) | 2024-06 | A curriculum of easy specification games. Models then sometimes rewrite their own reward and the tests that would catch it. Rare, and retraining did not remove it. | The lab's loop is allowed to edit its own code. If the scorer is in that code, this is the failure. | 5🔮 | 4🔮 | 🟡 Preprint |
| [Greenblatt et al., AI Control](https://arxiv.org/abs/2312.06942) | 2024 | Protocols that still catch bad code when the strong model is trying to slip it past. A weaker trusted model edits or a second copy monitors, and the protocols are red-teamed. ICML 2024. | The control pattern for stage 1c: the thing being improved does not grade itself. | 5🔮 | 5🔮 | 🔵 Peer-reviewed |
| [Burns et al., Weak-to-Strong Generalization](https://arxiv.org/abs/2312.09390) | 2023-12 | A strong model trained on a weak model's labels beats the weak model and still falls short of what the strong model can do. | The oversight question once the loop is better at the task than the check. | 4🔮 | 4🔮 | 🟡 Preprint |
| [Bowman et al., Measuring Progress on Scalable Oversight](https://arxiv.org/abs/2211.03540) | 2022-11 | A design for studying oversight before systems outrun people: tasks specialists can do and unaided people cannot. A chat assistant already raised human scores on two QA tasks. | How this lab would notice that its own judge has fallen behind. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Skalse, Howe, Krasheninnikov, Krueger, Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) | 2022 | A formal definition: a proxy is hackable when raising the proxy can lower the true return. For all stochastic policies, only a constant reward is unhackable. NeurIPS 2022. | Why a benchmark score is not the thing the lab cares about, and why "make the metric narrower" does not fix it. | 3🔮 | 4🔮 | 🔵 Peer-reviewed |
| [Irving, Christiano, Amodei, AI safety via debate](https://arxiv.org/abs/1805.00899) | 2018 | Two systems argue and a judge picks the truer side, so the judge need not solve the question alone. A small MNIST trial moved a sparse classifier from 59.4% to 88.9% given 6 pixels. | One way to keep a blind judge when the loop's work is too large to read in full. | 4🔮 | 4🔮 | 🟡 Preprint |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
