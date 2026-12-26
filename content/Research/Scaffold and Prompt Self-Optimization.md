---
title: "Scaffold and Prompt Self-Optimization"
type: research-area
updated: 2026-12-26
---

[[index|Recursive Self-Improvement]] › [[Research]] › Scaffold and Prompt Self-Optimization

![[Scaffold and Prompt Self-Optimization Banner.svg]]

# 🧰 Scaffold and Prompt Self-Optimization

> [!abstract] What this area is
> Improving the system around the model rather than its weights: prompts, workflows, tool use and agent designs that search for better versions of themselves. Closest to what the Coven does with its own harness.

## ❓ The questions it's trying to answer
- How much capability is left in the scaffold, not the weights?
- Do optimised scaffolds transfer across models and tasks?
- Can a harness safely adopt its own improvements?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value (graded 2026-11-26) | Impact (graded 2026-11-26) | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368) | 2026-12-24 | Evolves the harness, scales what works across environments, then internalises the harness's tricks back into the model for long-horizon tool use. | The missing piece after OmniHarness: transfer is evolution first, then absorption into weights. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984) | 2026-12-24 | A unified critic for omni-modal video generation, evolved as a harness under verifiable RL, tracking shifting generators and changing evaluation rules. | Harness-RSI applied to evaluation itself: the judge becomes the self-improving artifact. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) | 2026-11-25 | Gives models a context API to compact their own window (in NVIDIA's open-source nooa) and measures model-driven against harness-managed compaction. | The scaffold's most contested job handed to the model; a careful where-we-stand study, not a hype paper. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory](https://arxiv.org/abs/2611.33612) | 2026-11-25 | Separates procedural memory from failures and from successes, and shows each polarity teaches different lessons across heterogeneous task streams. | Memory design as harness design: which experiences the scaffold keeps decides what it learns. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks](https://arxiv.org/abs/2611.32946) | 2026-11-24 | Benchmarks 12 models across 5 agent harnesses on 100 everyday tasks (53,100 rollouts, graded for correctness and safety): model choice matters more than harness choice, the top three models sit within 1.1 points, and all harnesses land at 42.9–45.2 pass@1. | The area's first controlled model-vs-harness split, and a bound on its ambition: for everyday tasks the harness buys little. The harness papers' large gains live in narrower, verifiable domains instead. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance](https://arxiv.org/abs/2611.33098) | 2026-11-24 | A Claude Code harness where the frontier model keeps the lead but hands easy subtasks (code investigation, tests, corpus search) to small local SLM subagents: −67% frontier cost on long-horizon coding and −59% on agentic search with no loss in performance; a laptop-sized 2B SLM saves 66%. | Cost-shaping the harness: subagent structure as the lever, not better prose. The same judgment this Coven's serving policy makes — cheap models for the subtasks that don't need a frontier. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [OmniHarness-RSI: Modality-Aware Harness Evolution for Omnimodal Understanding](https://arxiv.org/abs/2611.32951) | 2026-11-24 | Evolves agent harnesses for omnimodal understanding by factoring the search space into three modality-capability dimensions, with structured attribution driving targeted code revisions: +8.86, +8.13 and +6.23 points on WorldSense, Daily-Omni and OmniVideoBench, and cross-dataset transfer without adaptation. | Harness evolution with a factored search space beats modality-agnostic RSI — and evolved harnesses transfer within their domain, a partial answer to the transfer question the ShellBench bound raises. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](https://arxiv.org/abs/2612.33053) | 2026-12-20 | Replaces ad-hoc failure notes with behavioral rubrics the harness evolves against, making self-evolution auditable. | The governance layer harness evolution needs: changes get rubrics, not vibes. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation](https://arxiv.org/abs/2611.31053) | 2026-11-23 | Discovers physical task dependencies through interaction and meta-distils harness changes across tasks instead of overfitting per scene. | Transfer for embodied harnesses: the cross-task step Embodied-Harness lacked. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories](https://arxiv.org/abs/2611.29062) | 2026-11-21 | Learns one shared history→harness generator that writes per-user retrieval and guidance code in a single pass at deployment (no per-user scored search): best aggregate in 7 of 9 settings, up to +5.95 points, with 90.32% fewer answer-time tokens than long-context prompting. | Amortized harness optimization: the library idea moved up a level — a generator that learns from scored refinements across users, instead of a library of harnesses across tasks. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation](https://arxiv.org/abs/2611.27499) | 2026-11-20 | Recursively improves the navigation harness — tools, memory, agent roles — rather than the model, across VLN benchmarks. | Navigation as the harness-RSI testbed: the same loop, in an environment that fights back. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation](https://arxiv.org/abs/2611.27689) | 2026-11-20 | An Actor–Reflector robot agent that grounds failure diagnosis in execution evidence and refines its operational guidance across attempts without weight updates: 82.4%, 76.7% and 94.4% on RoboTwin 2.0, RoboSPA and RMBench, and 96.7% average in the real world [3]. | Harness RSI reaching robotics: the Reflector turns execution evidence into guidance, so the environment is the probe. Memory organization and failure attribution are the levers, as in the desktop papers. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [SIR-Agent: Skill-Augmented Image Restoration Agent with Recursive Self-Improvement](https://arxiv.org/abs/2611.27285) | 2026-11-20 | An image-restoration agent that keeps restoration knowledge in a growing skill library and improves it recursively: chain-feedback revision fixes weak operations inside skills, and a meta-learning layer then improves the revision strategy itself; validated on 14 benchmarks and 7 unseen tasks [8]. | Two-level recursion where the improver improves itself — the amendment's shape (edits plus a library of lessons) at the skill layer, with the skills spared from model fine-tuning. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Fix Where It Fails: Root-Cause-Guided Agentic Harness Optimization for Scene Graph Generation (RoHa-SGG)](https://arxiv.org/abs/2611.27529) | 2026-11-20 | An RCA agent diagnoses where a frozen scene-graph model loses ground-truth triplets and a proposer agent searches inference harnesses that fix those causes: every metric improves on all five model-dataset pairs, and root-cause guidance reaches unguided search's final score up to 3× faster. | Diagnose first, then edit where it fails: the guided search is ~3× cheaper. The RCA/proposer split parallels the amendment's scoped editors — one agent studies the mechanism, the other proposes the change. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Exercised, Rarely Recovered: What Public Reports Say About Recovery in 50 AI Agent Harnesses and Runtimes](https://arxiv.org/abs/2611.27090) | 2026-11-20 | Grades public evidence on recovery (checkpoint/resume, undo, approval, compensation) across 12 persistent runtimes, 26 coding-agent harnesses and 12 research runtimes: recovery is exercised almost everywhere, but of 128 real-use reports only 19 end in full recovery — and research runtimes' guarantees appear in benchmarks, never in operation. | The area's operational audit: harnesses fail and rarely recover cleanly, and nobody's compensation promises survive contact with real runs. Self-improving scaffolds need recovery-first design before they need bigger gains. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents](https://arxiv.org/abs/2610.21887) | 2026-10-15 | Open-ended self-improving agent lineages share both successful and failed modifications with signed performance deltas, retrieve each other's high-confidence failures, and a task-blind auditor injects under-represented mechanism categories: matches DGM-Hyperagents' final performance in 1.7–2.9× fewer evolution iterations. | Lessons from failures, not just wins — the "lesson carries evidence" pattern applied to improvement attempts themselves, plus a structural check on search collapse across branches. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [Harness²: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224) | 2026-10-09 | Google Research's plug-and-play framework that improves an agent's harness (prompts, guardrails, memory, skills, sub-agents, scripts) without retraining: a contrastive Propose–Probe–Compose step at task level and a continual experience library at harnessing level; up to +11.5 points on WorkBuddy-Bench, +4.5 on JobBench, +11.8 pp on LAB. | The keystone for everything above: the November papers refine its loop (guidance, factorization, amortization) or its library (failures, evidence). The Coven's own adaptation of it is ratified — see the Conclave link below [1]. | 🔮 5 | 🔮 3 | 🟡 Preprint |

> [!summary] What this month's papers show (2026-11-26)
> - **Three directions after [Harness²](https://arxiv.org/abs/2610.14224) [1]:** the loop gets **amortized** — HyperHarness's shared generator [2], OmniHarness-RSI's factored search space [9]. It gets **guided** — RoHa-SGG's root-cause agents [5]. And it gets **trusted** — MetaShare's failure ledger [4], Exercised's recovery audit [6].
> - **The bound on the whole area:** ShellBench finds model choice still matters more than harness choice on everyday tasks (top-3 models within 1.1 points; harnesses clustered at 42.9–45.2 pass@1) [10]. Big harness gains concentrate in narrow, verifiable domains.
> - **Next lever:** Delegent points at which model runs each subtask [7].

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*

## Sources

[1] https://arxiv.org/abs/2610.14224 — Harness^2: Recursive Agent Harnessing for an Open World
    > "Task-level recursion refines the current task's harness using a contrastive Propose-Probe-Compose step that reliably guides edits without ground-truth verifiers, and can be scaled further via parallel or sequential recursion."
[2] https://arxiv.org/abs/2611.29062 — HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories
    > "HyperHarness achieves the highest aggregate score in seven of nine settings and ranks second in the remaining two, improving over the strongest baselines by up to 5.95 points while cutting matched answer-time tokens by 90.32% over long-context prompting."
[3] https://arxiv.org/abs/2611.27689 — Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation
    > "Our method achieves success rates of 82.4%, 76.7%, and 94.4% on the three benchmarks, respectively. Real-world evaluation further yields an average success rate of 96.7% across three manipulation tasks."
[4] https://arxiv.org/abs/2610.21887 — MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents
    > "MetaShare's median matches or exceeds DGM-Hyperagents' final performance and reaches its own best-performing agent in 1.7--2.9$\\times$ fewer evolution iterations."
[5] https://arxiv.org/abs/2611.27529 — Fix Where It Fails: Root-Cause-Guided Agentic Harness Optimization for Scene Graph Generation
    > "With root-cause guidance, the harness search reaches the final score of an unguided search up to three times faster."
[6] https://arxiv.org/abs/2611.27090 — Exercised, Rarely Recovered: What Public Reports Say About Recovery in 50 AI Agent Harnesses and Runtimes
    > "Yet of 128 such reports, only 19 describe the run fully recovering; 54 are partial and 45 failed."
[7] https://arxiv.org/abs/2611.33098 — Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance
    > "With the help of a 27B FP8 SLM, Delegent reduces the frontier cost of long-horizon coding by 67% and of agentic search by 59%, with no loss in task performance, and even a 2B SLM that fits on a laptop reduces the coding cost by 66%."
[8] https://arxiv.org/abs/2611.27285 — SIR-Agent: Skill-Augmented Image Restoration Agent with Recursive Self-Improvement
    > "The CFSR analyzes restoration chains to identify and revise weak operations in existing skills."
[9] https://arxiv.org/abs/2611.32951 — OmniHarness-RSI: Modality-Aware Harness Evolution for Omnimodal Understanding
    > "Experiments on WorldSense, Daily-Omni, and OmniVideoBench demonstrate test accuracy improvements of 8.86, 8.13, and 6.23 percentage points, respectively, consistently outperforming modality-agnostic RSI."
[10] https://arxiv.org/abs/2611.32946 — ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks
    > "We find that model choice impacts performance more than harness choice, but the three leading models differ by only 1.1 percentage points."
