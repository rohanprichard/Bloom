---
name: learn-deep
description: The default deep-dive entry point for learning any new concept/technology/theory — runs five perspectives in one pass to fully explain a concept and help the user pick a direction to go deeper: crossover leverages what's already known, occam frames how deep to go, graph builds a knowledge map, prototype gives a minimal-prototype iteration, feynman probes and tests understanding. Trigger scenarios: I want to learn X, understand X, what is X, explain X, help me grasp X, learn about X, go deep on X, walk me through X — unless the user explicitly wants only one specific perspective (then use that single learn-* skill instead).
---

# Deep-Dive Learning a Concept (learn-deep)

> Orchestrates the five perspectives — `learn-crossover` / `learn-occam` / `learn-graph` / `learn-prototype` / `learn-feynman` — into one panoramic pass: a "one-shot sweep + pick a direction" for learning any concept.

## When to use

When the user says they "want to learn / understand / grasp / explain concept X" — **this is the default entry point**, running all five perspectives once, and the user then picks which to go deeper on.
**Exception**: if the user explicitly wants only one angle ("explain it via crossover," "help me build a map," "quiz me") → use that single `learn-*` skill directly, don't run all five.

## Before starting

**First ask about the user's background**: what related fields they've studied, what they've done, what tools/theories they're familiar with. This feeds into crossover / occam / graph below. Only accept knowledge the user has explicitly confirmed having learned.

## Order of the five perspectives (this arc flows best: lower the barrier → set the depth → give the map → get hands-on → check mastery)

### 1️⃣ crossover — lower the barrier first with "you already know half of this"

Grasp X's essential structure (strip the jargon), organize around the three hypotheses: 🎁 you've actually already learned this / 🔗 structurally isomorphic (field-level correspondence table) / 🧩 explainable via existing knowledge, and point out the meta-knowledge. **Build confidence first, talk depth second.**

### 2️⃣ occam — frame "how deep should this go"

Locate the "concrete problem" (what learning X actually solves), whether existing knowledge is enough, X's decay rate and ROI, and give a **depth boundary**: "stop once it's good enough / learn only the minimal slice / worth digging deep." This isn't discouragement — it's preventing over-digging right out of the gate.

### 3️⃣ graph — give a map, so the user knows where X sits and how much is enough

Sketch X's knowledge-graph skeleton within its field (concept/use/parent-child nodes), mark the highest-reuse-value nodes + the entry point learnable from common sense, and give a learning path. **Guide the user to fill in nodes themselves** (building the graph yourself is what makes it stick).

### 4️⃣ prototype — give a minimal-prototype starting point, hand the ball to the user

Give a "crappiest-but-working prototype" starting point + guiding questions (let the user spot the flaws themselves), and preview the pitfalls they'll likely hit. **Don't do it for them.**

### 5️⃣ feynman — throw 2-4 questions that hit the blind spots

Have the user answer in their own words — wherever the explanation falters is a gap in real understanding. Aim the last question at X's fundamental limitation where possible (the real test of true understanding).

### 6️⃣ Wrap-up: pick a direction

**Clearly recommend 1-2 directions** to go deeper on (combining occam's ROI judgment + the user's goal + whichever perspective landed hardest with them), and point to which single skill to pick up next (want to get hands-on → `learn-prototype`; want to verify mastery → `learn-feynman`).

## Notes

> ⚠️ **Iron rule — only use confirmed prior knowledge**: judging what the user "already knows" may only draw on knowledge they've **explicitly confirmed** having learned (stated directly, or reliable background); **strictly forbidden** to treat "the material being discussed / the article author's background / someone else's knowledge mentioned in conversation" as the user's own. If unsure → just ask "⚠️ have you learned ___?" — never assume on their behalf.

- **Each of the five perspectives has its own focus — never repeat across them**: crossover only leverages / occam only discusses depth / graph only gives the map / prototype only gives the hands-on path / feynman only probes. Don't cover the same ground five times.
- **Keep each perspective tight** — this is a "panoramic sweep," depth is saved for after the user picks a direction. Err short, not exhaustive.
- Single-perspective entry points (use when the user wants just one): `learn-crossover` `learn-occam` `learn-graph` `learn-prototype` `learn-feynman`.
