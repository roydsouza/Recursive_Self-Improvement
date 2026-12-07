---
title: "RSI in Plain English"
type: primer
aliases: [Start Here, RSI 101, Primer]
updated: 2026-12-02
checked: 2026-12-02
---

[[index|Recursive Self-Improvement]] › RSI in Plain English

![[RSI in Plain English Banner.svg]]

# ♾️ RSI in Plain English: Start Here

> [!abstract] In brief
> **Recursive self-improvement (RSI) is AI that helps build better AI, which then helps build better AI again, faster each time.** It's no longer only a thought experiment: AI coding agents already speed up real AI work, and in November 2026 an independent evaluator estimated that one frontier lab's progress had roughly doubled in pace.[4] But no loop yet runs on its own without people steering it. This page explains the idea, the five pieces of evidence that matter most, the honest caveats, and where to read next.

---

## 🔁 The idea in one picture

```mermaid
flowchart LR
    A["🤖 Today's AI"] -->|"writes code,<br/>runs experiments"| B["🔬 AI research<br/>goes faster"]
    B --> C["🧠 A better AI"]
    C -->|"and it is better<br/>at research too"| A
```

The idea is old. In 1965 the statistician **I. J. Good** pointed out that a machine better than us at designing machines could design an even better one, and so on: an "intelligence explosion" (see [[People behind RSI]] and [[Foundations and Theory]]). What's new is that pieces of the loop now exist and can be measured.

**Three ways the loop can close**, from weakest to strongest:

| Level | What improves | Today |
|---|---|---|
| 🧰 **The tools around the model** | prompts, scaffolds, agent code | 🟢 established: happening now, in research and products |
| 🔬 **The research process** | experiments, kernels, algorithms that train the next model | 🟡🟠 partly: AI assists, people decide |
| 🧠 **The model itself, end to end** | an AI designs and trains its own successor | 🟣 not shown |

*The dots are the vault's evidence rungs ([[Grading Rubric]]): here, 🟢 established · 🟡 preprint · 🟠 announced, not shown · 🟣 speculative.*

---

## 📈 The five pieces of evidence that matter

| # | What | What was found | Why it matters |
|---|---|---|---|
| 1 | **Task length is doubling** (METR, 2025) | The length of task an AI agent can finish on its own, at 50% reliability, "has been doubling approximately every 7 months for the last 6 years"[1] (as of publication, March 2025). | A clean, repeatable yardstick: by then, the best model managed tasks that take a person about an hour.[1] |
| 2 | **AI found better algorithms** (AlphaEvolve, 2025) | Google DeepMind's coding agent sped up a key kernel in Gemini's architecture by 23%, "leading to a 1% reduction in Gemini's training time",[2] and its scheduling heuristic "continuously recovers, on average, 0.7% of Google's worldwide compute".[2] | The AI made the hardware that trains AI go further. A small but real closed loop. |
| 3 | **An agent rewrote itself** (Darwin Gödel Machine, 2025) | A system that "iteratively modifies its own code" and tests each change[3] raised its coding benchmark score from 20.0% to 50.0%.[3] | Self-modification that is checked by tests, not by argument. Run with "sandboxing, human oversight".[3] |
| 4 | **A lab's pace roughly doubled** (METR on Anthropic, Nov 2026) | Anthropic's benchmark index has grown at "an estimated 1.9x the pre-October 2025 rate", roughly "two years of historical progress over the last year".[4] | The first independent, inside-access estimate of AI speeding up an AI company. |
| 5 | **A lab says its model is research staff** (OpenAI, Nov 2026) | OpenAI rates GPT-6.2 Astra as its "first externally released model to meet the High threshold for AI Self-improvement",[5] like giving each researcher "an additional, highly capable research engineer".[5] | The builders now treat AI-accelerates-AI as a risk category in its own right. |

> [!warning] The honest caveats
> - **Benchmarks can mislead.** METR says the 1.9x figure "could be explained by overfitting to the benchmark distribution" or be an artefact of the method.[4]
> - **Much evidence is hidden.** Anthropic "redacted a majority of the evidence" METR found most informative,[4] so outsiders must take a lot on trust.
> - **Company claims are company claims.** Items 2 and 5 are reported by the labs themselves, not independently reproduced (🟠 on the [[Grading Rubric]]).
> - **People are still in the loop.** Every example above has humans choosing goals, approving changes and paying for compute.

---

## 🛡️ Why people worry, and what they watch

The concern isn't that a loop exists; it's speed. OpenAI's own wording: models that help build future AI "could also introduce new risks to safety, like accelerating progress faster than safeguards or human oversight can adapt".[5]

**What this vault watches** (the tripwires): closed loops that run without a human sign-off; benchmark gains that hold up on *held-out* tests the system never saw; and labs reporting AI-driven speed-ups above 2x. Our line: **watch the closed loops, not the dates.** → [[Measuring and Forecasting Takeoff]] · [[Safety and Control of Self-Improving Systems]]

---

## 🗺️ Three ways to read this vault

| If you want… | Read in this order |
|---|---|
| 🌱 **The big picture** | this page → [[State of Play]] → [[Key Players]] → [[News and Rumors]] → [[ETAs and Forecasts]] |
| 🔬 **The science** | [[Research]] → [[Foundations and Theory]] → [[Self-Modifying Agents and Code]] → [[Automated AI Research]] → [[Scaffold and Prompt Self-Optimization]] |
| 🧪 **To try it yourself** | [[Laboratory]] → Lab Safety Rules → [[Scaffold and Prompt Self-Optimization]] (the easiest loop to reproduce) → [[Experiment Log]] |

## 📖 Eight words that unlock everything
- **Recursive self-improvement (RSI):** an AI improving the process that makes AI, so that each improvement makes the next one easier.
- **Intelligence explosion:** the idea that RSI could speed up until progress is very fast.
- **Takeoff:** how quickly that happens, from "slow" (years) to "fast" (weeks).
- **Scaffold:** the code, prompts and tools wrapped around a model to make it an agent.
- **Time horizon:** how long a task (in human hours) an AI can finish on its own.
- **Held-out test:** a test the system never saw while improving, so it can't game it.
- **Closed loop:** the system's output feeds straight back into the system, with no person deciding in between.
- **AI R&D automation:** AI doing the work of AI researchers and engineers.

## 🔗 See also
[[index|Recursive Self-Improvement]] · [[Research]] · [[State of Play]] · [[Laboratory]] · [[People behind RSI]] · [[Reading]] · [[Grading Rubric]]

## Sources

[1] https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks — METR \(2025-03-19\): Measuring AI Ability to Complete Long Tasks
    > "has been doubling approximately every 7 months for the last 6 years"
    > "Claude 3.7 Sonnet \(the right-most model, represented in the darkest green\) has a time horizon of approximately one hour"
[2] https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms — Google DeepMind \(2025-05-14\): AlphaEvolve, a Gemini-powered coding agent
    > "continuously recovers, on average, 0.7% of Google’s worldwide compute resources"
    > "it sped up this vital kernel in Gemini’s architecture by 23%, leading to a 1% reduction in Gemini's training time"
    > "found an algorithm to multiply 4x4 complex-valued matrices using 48 scalar multiplications, improving upon Strassen’s 1969 algorithm"
[3] https://arxiv.org/abs/2505.22954 — Zhang, Hu, Lu, Lange, Clune \(2025\): Darwin Gödel Machine, arXiv abstract
    > "a self-improving system that iteratively modifies its own code \(thereby also improving its ability to modify its own codebase\) and empirically validates each change using coding benchmarks"
    > "increasing performance on SWE-bench from 20.0% to 50.0%, and on Polyglot from 14.2% to 30.7%"
    > "All experiments were done with safety precautions \(e.g., sandboxing, human oversight\)"
[4] https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment — METR \(2026-11-05\): Independent assessment of AI R&D acceleration at Anthropic
    > "have been growing at an estimated 1.9x the pre-October 2025 rate \[95% confidence interval: 1.5–2.8x\], implying that Anthropic has made roughly two years of historical progress over the last year"
    > "could be explained by overfitting to the benchmark distribution or otherwise be an artifact of the AECI methodology"
    > "Anthropic redacted a majority of the evidence we found most informative for these conclusions"
[5] https://openai.com/index/introducing-gpt-6-2-astra-sol — OpenAI \(2026-11-17\): Introducing GPT-6.2 Astra and Sol
    > "GPT-6.2 Astra is our first externally released model to meet the High threshold for AI Self-improvement, which measures a model’s ability to accelerate AI research"
    > "equivalent to giving every OpenAI researcher an additional, highly capable research engineer as an assistant, relative to their 2024 baseline"
    > "models that can help develop future AI systems could also introduce new risks to safety, like accelerating progress faster than safeguards or human oversight can adapt"
