# Research-of-Thought (RoT)

> *We train LLMs to reason better. But can we train them to think like researchers?*

**Research-of-Thought (RoT)** is a concept framework for aligning LLMs with the cognitive behavior patterns of rigorous scientific research — not just making them more accurate at reasoning, but changing *how they approach open problems*.

## The problem

Current reasoning models (o1, DeepSeek-R1, QwQ, etc.) are optimized for **closed-space convergence**: given a well-defined problem with a known correct answer, find the shortest valid path to it. This works for math competitions and coding challenges.

Scientific research is different. It's **open-space exploration**: the problem may be ill-posed, the answer may not exist, and the real work is in *mapping the space* — modeling constraints, exhausting candidate directions, proving impossibility in certain frameworks, switching between mathematical representations, and precisely calibrating what is proven vs. conjectured vs. untested.

These two modes optimize in nearly opposite directions. More RL on correct answers won't get you from one to the other.

## What this repo contains

- **[`Research-of-Thought.md`](./Research-of-Thought.md)** — The concept paper (currently in Chinese). Defines a six-dimension decomposition of research cognition, introduces the RoT training data paradigm, and proposes the **template-matching hypothesis** for how representation switching works in scientific discovery.

## Core ideas (30-second version)

1. **Research capability is orthogonal to reasoning accuracy.** A model can reason perfectly within a wrong framework, or reason sloppily while exploring the right space. Current training only targets the former.

2. **The topology matters, not just the length.** Chain-of-Thought is a linear path. Research thinking is a DAG — with branches, dead ends, backtracking, and representation switches. Training data should preserve the full search trace, not just the survivor path.

3. **Representation switching is the killer feature.** "This problem is unsolvable" can become "this problem is solvable" just by changing which mathematical structure you map the measurements into. This isn't "trying a different method" — it's redefining what counts as data.

4. **We train dispositions, not skills.** The goal isn't teaching models to know more or derive more accurately. It's changing their default behavior when facing an open problem: model first, exhaust, self-attack, switch representations when stuck, calibrate uncertainty, verify.

## Status

**Early-stage concept formation.** This is a working document, not a finished paper. The framework is being developed alongside experiments on LoRA fine-tuning with RoT-structured training data in the wireless communications / signal processing domain.

Feedback, criticism, and collaboration are welcome. If you find this direction interesting or think it's fundamentally misguided, open an issue.

## Related directions

This work sits at the intersection of several under-explored questions:
- Can research behavior be operationally defined and trained, rather than just "emerging" at scale?
- What training data captures *cognitive trajectories* (including failures and switches) rather than just correct answers?
- How do you evaluate a model's research process when there's no ground-truth answer?

---

*"The goal is not a model that solves more problems. It's a model that explores unknown spaces like a researcher would."*
