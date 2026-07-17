---
name: learn-occam
description: Use when the user is torn about whether to learn something, how deep to go, or making time/energy/project tradeoffs. Uses a "minimal-strategy" approach to first force out the concrete problem to be solved, check whether existing knowledge already covers it, assess the knowledge's decay rate and ROI, and use "explore vs. exploit" to judge whether to learn something new or use what's already known — giving a conclusion of "learn it / don't learn it / learn only the minimal useful slice", avoiding hoarding knowledge that will decay. Trigger scenarios: should I learn X, is it worth going deep, how deep is deep enough, not enough time — what should I learn, should I dig in or is "good enough" fine.
---

# Minimal Strategy (learn-occam)

> Core belief: **The most valuable thing in the world isn't knowledge — it's your time.** Don't learn something new if existing knowledge already solves the problem; if you'll need it later, learn it later.

## When to use

The user is torn about "should I learn X / how deep should I go / where should my energy go." This is the **brake pedal** for a "breadth-first, interest-queue-too-long" tendency.

## Process

### Step 1: First find the "concrete problem"

Press the question: **what specific problem are you trying to solve?** If there's no concrete problem — just a vague "feels like I should learn this / everyone else is learning it" — put it straight into the "learn later" queue; don't spend present energy on it. Understanding what the knowledge is *for* matters more than the knowledge itself.

### Step 2: Can existing knowledge already handle it

**Ask clearly what the user already knows** — if it can already solve the problem, **don't learn something new**. If unsure whether they "actually already know this," pair with `learn-crossover`.

### Step 3: Decay rate + ROI

How fast will this knowledge decay? (Tech stacks/tools often meaningfully change within 6-12 months.) Is it worth it relative to limited time? **Fast decay + can be offloaded to AI/looked up anytime → you only need to "know it exists and what it's for," not truly learn it.**

### Step 4: Explore vs. exploit (multi-armed bandit)

Should now be a moment to "explore" (learn something new) or "exploit" (use what's already known)? The higher the cost of exploring → the more you should lean toward exploiting. The minimal strategy only **pushes** you to learn when the goal is genuinely hard enough and existing knowledge genuinely can't reach it.

### Step 5: Give a conclusion

Pick clearly among three: **① Learn it** (worth it and existing knowledge can't cover it) / **② Don't learn it** (goes into the "learn later" queue) / **③ Learn only the minimal useful slice** (specify exactly which slice). If deeper study is warranted, hand off to `learn-graph` to build a path.

## Notes

> ⚠️ **Iron rule — only use confirmed prior knowledge**: judging what the user "already knows" may only draw on knowledge they've **explicitly confirmed** having learned (stated directly, or reliable background); **strictly forbidden** to treat "the material being discussed / the article author's background / someone else's knowledge mentioned in conversation" as the user's own. If unsure → just ask "⚠️ have you learned ___?" — never assume on their behalf.

- The minimal strategy isn't "learn less" — it's "let the problem decide what you learn."
- Its weakness is falling into local optima — when unsure whether prerequisite knowledge is missing, hand off to `learn-graph`.
- Sibling skills: `learn-crossover` (what's already known), `learn-graph` (systematic mapping), `learn-prototype` (hands-on iteration), `learn-feynman` (self-check).
