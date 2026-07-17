---
name: learn-graph
description: Use when the user wants to systematically learn a new field, doesn't know where to start, or worries about "not learning it systematically enough." Uses the "knowledge graph learning method" to co-build with the user a graph of concepts/uses/parent-child nodes for the field (the act of building the graph yourself is itself the learning), marking the highest-reuse-value nodes and the "entry points learnable from common sense," giving an effective learning path and answering "how much is enough." Trigger scenarios: systematically learn field X, where to start learning, learning isn't systematic enough, want the full picture of X, plan a learning path, how big is this field.
---

# Knowledge Graph Learning Method (learn-graph)

> Core belief: **The process of building the graph yourself, step by step, is itself the most effective learning — don't just adopt someone else's ready-made graph.** Almost all knowledge has an entry point learnable from common sense.

## When to use

The user wants to systematically enter a new field, or is anxious about "not learning systematically enough / not knowing when it's enough."

## Process (key: build it together with the user, don't just hand over a complete graph)

### Step 1: Lock down the target field X and the purpose

Why is the user learning X? (ties into `learn-occam`'s "concrete problem") The purpose determines how fine-grained the graph needs to be.

### Step 2: Build the graph — capture only three things

**Concept/name · use · contextual relationship (parent-child nodes)**:

- Child node = what X depends on / is built on; parent node = what goal X serves.
- **Guide the user to help fill it in via questions** (building the graph yourself is what makes it stick) — don't just dump the whole thing at once. Give the skeleton, leave nodes for them to fill in.

### Step 3: Mark two key things

- **Reuse value**: which nodes have many parent nodes (like Python) → prioritize learning these, highest payoff.
- **Entry point**: which node is "learnable from common sense" → the starting point of the learning path.

### Step 4: Output the learning path + granularity

Starting from the entry point, lay out an effective path along the parent-child relationships. Freely switch granularity as needed (field-level graph → sub-discipline graph). "How much is enough" = covering the nodes needed to solve the purpose from Step 1 — no need to learn everything.

### Step 5: Handoff

- Unsure whether a given node is missing a prerequisite → this is exactly the graph's strength, it's already marked on the map.
- Found the entry point and want to get hands-on → hand off to `learn-prototype` (find the "crappiest prototype" starting point on the graph).

## Notes

> ⚠️ **Iron rule — only use confirmed prior knowledge**: judging what the user "already knows" may only draw on knowledge they've **explicitly confirmed** having learned (stated directly, or reliable background); **strictly forbidden** to treat "the material being discussed / the article author's background / someone else's knowledge mentioned in conversation" as the user's own. If unsure → just ask "⚠️ have you learned ___?" — never assume on their behalf.

- Emphasize "building it yourself": ask lots of questions to get the user participating, don't just show off a perfect graph.
- Sibling skills: `learn-occam` (should I learn it), `learn-crossover` (what's already known), `learn-prototype` (hands-on), `learn-feynman` (self-check).
