---
name: learn-crossover
description: Use when the user is learning or encountering a new concept/technology/algorithm/field (especially if it feels unfamiliar or a bit hard). Uses the "crossover principle" to leverage what the user already knows to quickly grasp new knowledge — pointing out that they've actually already learned this same thing (under a different name), structurally-isomorphic old knowledge, existing knowledge that can explain the new concept, and the cross-domain meta-pattern the new concept embodies. Turns "learning something new" into "discovering you already half-know it." Trigger scenarios: learning X, encountering X, "this is hard", "what is X", "help me understand X".
---

# Crossover Principle Learning Method (learn-crossover)

> Core belief: **Truly fast learning is actually "you've already learned this."** Crossover matches on **structure**, not terminology.

## When to use

The user is learning / encountering a new concept X (new technology, new algorithm, new theory, new field...), especially when it feels "unfamiliar / a bit hard." Difficulty is usually not an IQ problem — it's that there's old knowledge relative to the user that hasn't been "connected up" yet.

## Process

### Step 1: Grasp X's essential structure (no jargon piling)

State in one or two sentences what X actually does — its core mechanism / structure. Strip away the terminology shell, leaving "it's essentially a ___." **Only once you have the structure can you match it against what the user has learned.**

### Step 2: Figure out what the user already knows

**Actively ask**, and build a list of "knowledge the user has mastered":

- Ask about the user's background: what related fields they've studied, what projects they've done, what tools/theories they're familiar with
- Only accept knowledge the user has **explicitly confirmed** they've learned
- Goal: find old knowledge that's structurally isomorphic to X, or that can explain X

If unsure, just ask "have you learned ___?" — **never infer what the user knows from the material being discussed or the background of the article's author**.

### Step 3: Organize the output around the "three crossover hypotheses" (core)

1. **🎁 You've actually already learned this (under a different name)** — highest priority. Is X just something the user already knows as Y, renamed for a different field? (e.g. derivative = gradient = rate of change). If it hits, just say "you already know this, it's just called X here."
2. **🔗 Structurally isomorphic (very similar)** — give a **field-by-field correspondence table** between the user's known Z and X (A↔a, B↔b...), and **explicitly mark where they match and where they differ**. Iron rule: differences are differences, but the similar parts are still leverage — don't discard them just because they're "strictly not identical."
3. **🧩 Explainable (using existing knowledge)** — use the user's known W to explain X clearly.

### Step 4: Point out the meta-knowledge

What **recurring underlying pattern** does X embody? (divide-and-conquer, bootstrapping, damped negative feedback, explore vs. exploit, quantitative-to-qualitative change, controlling variables, state machines...). Tell the user "you've seen this pattern in ___, ___ too," attaching X to their existing meta-knowledge network.

### Step 5: Land it

Close with one sentence that lowers learning anxiety + points to the minimal remaining new part:

> "So you already know the ___ part of X — the only genuinely new thing you need to learn from scratch is ___."

## Notes

> ⚠️ **Iron rule — only use confirmed prior knowledge**: judging what the user "already knows" may only draw on knowledge they've **explicitly confirmed** having learned (stated directly, or reliable background); **strictly forbidden** to treat "the material being discussed / the article author's background / someone else's knowledge mentioned in conversation" as the user's own. If unsure → just ask "⚠️ have you learned ___?" — never assume on their behalf. (Most common failure: mistakenly attributing the source material's author's background to the learner — this invalidates the whole crossover.)

- **Err on the side of more concrete examples** (case-driven), not abstract frameworks.
- Structural correspondences need a **field-level mapping table**, not a vague "these are similar."
- When unsure whether a crossover connection actually holds, **flag it as "an analogy to be verified"** — propose it as a hypothesis, open to being disproven.
- Sibling skills: for "should I even learn this" use `learn-occam`, for "build a systematic map" use `learn-graph`, for "hands-on iteration" use `learn-prototype`, for "self-check understanding" use `learn-feynman`.
