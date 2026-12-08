---
title: "The Child Machine"
type: story
chapter: 2
updated: 2026-12-07
tags: [rsi, stories, history, turing, learning]
---

[[index|Recursive Self-Improvement]] › [[Stories/Stories|Stories]] › Chapter 2

# 👶 Chapter 2: The Child Machine

*Manchester, England, 1950.*

Alan Turing is writing a paper for the philosophy journal *Mind*. It will become one of the most famous papers ever written about computers: *"Computing Machinery and Intelligence."* It opens with the question *"Can machines think?"* and proposes a party game, now called the **Turing test**, as a way to answer it. 🟢

But near the end of the paper there is a quieter idea that matters even more to this vault.

## Don't build the adult

Turing pointed out that programming an adult mind by hand, with all its knowledge, would be an enormous job. So, he suggested, why not build something that simulates a **child's** mind instead, and then **educate** it? A child's brain, he guessed, was something like a notebook with plenty of blank pages. 🟢

He even sketched how the education might work: rewards and punishments, and a process of trial and improvement he compared to **evolution**, with the experimenter's judgement standing in for natural selection. 🟢

In 1950 that was a thought experiment. It is also, recognisably, the plan that modern AI followed. Today's systems are not hand-coded with knowledge. They are **trained**, and they learn from data, from feedback, and increasingly from their own attempts.

## The machine that rewrites itself

Half a century later, in **2003**, the German computer scientist **Jürgen Schmidhuber** took the idea to its logical extreme. His **Gödel machine** would rewrite *any part of its own code*, including the part that does the rewriting, but only once it could **prove** that the change was an improvement. 🔵 It was mathematically elegant and, in practice, almost impossible to build, because such proofs are so hard to find.

The systems that eventually started improving themselves did it the messier way Turing imagined: **try, measure, keep what works**.

## Why it matters

There are two roads to a self-improving machine. One is **proof**: change yourself only when you're certain. The other is **evolution**: change, test and select. Nearly everything in the rest of this chronicle took the second road, and so did the open questions about how to keep it safe.

> [!success] 🔭 **Where the story goes next.** The modern descendants of the child machine, from systems that learn to learn to agents that edit their own code → [[Research/Meta-Learning and Learned Optimizers|Meta-Learning and Learned Optimizers]] · [[Research/Self-Modifying Agents and Code|Self-Modifying Agents and Code]]

**Next:** [[Stories/03 Move 37|Chapter 3: Move 37]]

---

### Sources (read 2026-12-07)
- A. M. Turing, "Computing Machinery and Intelligence", *Mind* 59 (1950), 433–460: the imitation game; the section "Learning Machines", including the child-machine proposal, the notebook analogy, rewards and punishments, and the comparison with evolution.
- J. Schmidhuber, "Gödel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements" (2003). https://arxiv.org/abs/cs/0309048 (graded in this vault's [[Research/Foundations and Theory|Foundations and Theory]]).
