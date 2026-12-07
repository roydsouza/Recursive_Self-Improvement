---
title: "Research"
type: hub
updated: 2026-12-02
---

[[index|Recursive Self-Improvement]] › Research

![[Research Banner.svg]]

# 📚 Research: the state of the science

> [!abstract] In brief
> The science of RSI, split into **eight areas** by *what gets improved* (code, data, scaffold, learning algorithm, the research process) and *how we'd know and stay safe*. Each area page lists its key papers, newest first, verified at the source and graded. New to the topic? Read [[RSI in Plain English]] first.

*How the field of recursive self-improvement is organised, and the papers that matter in each part. Every paper is linked, summarised in plain words, placed relative to its neighbours, and graded for **value** and **impact** (1–5) with an **evidence rung**. See [[Grading Rubric]].*

## 🗺️ The taxonomy
The field divides by **what gets improved** and **how we'd know**:

```mermaid
flowchart TB
  F["🧭 Foundations and Theory"] --> W["What gets improved?"]
  W --> C["🧬 The agent's own code"]
  W --> D["🔁 The training data"]
  W --> S["🧰 The scaffold and prompts"]
  W --> M["🧠 The learning algorithm"]
  W --> R["🔬 The research process itself"]
  C & D & S & M & R --> K["How would we know, and stay safe?"]
  K --> MF["📈 Measuring and Forecasting"]
  K --> SC["🛡️ Safety and Control"]
```

| Area | In one line |
|---|---|
| 🧭 **[[Foundations and Theory]]** | The ideas the field rests on |
| 🧬 **[[Self-Modifying Agents and Code]]** | Agents that rewrite their own code, tools or architecture and keep the changes that score better |
| 🔁 **[[Self-Generated Data and Self-Training]]** | Models that create their own training signal |
| 🔬 **[[Automated AI Research]]** | AI systems that do the work of AI researchers |
| 🧰 **[[Scaffold and Prompt Self-Optimization]]** | Improving the system around the model rather than its weights |
| 🧠 **[[Meta-Learning and Learned Optimizers]]** | Learning to learn |
| 📈 **[[Measuring and Forecasting Takeoff]]** | How we would know RSI is happening |
| 🛡️ **[[Safety and Control of Self-Improving Systems]]** | Keeping self-improving systems safe and under control |

## 🧪 How papers get here
1. The **factory** collects candidate papers several times a day, and a tool-less model grades each abstract.
2. Papers rated 4–5 land in Incoming.
3. Minerva verifies each one at the source. Then it is summarised, related to its neighbours, graded, and filed under its area.
