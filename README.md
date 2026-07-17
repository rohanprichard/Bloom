# Bloom — Tutor Skills (English)

An English translation of the **Bloom tutor skills** — a personal AI tutor for Claude Code based on Benjamin Bloom's *2 Sigma Problem* research (1984). The original project ([Li-Evan/Bloom](https://github.com/Li-Evan/Bloom)) is written in Chinese; this repo is a faithful English translation of its skills so the tutoring runs in English end to end.

> Bloom's research found that one-on-one tutoring pushes learning outcomes about two standard deviations (2σ) above conventional classroom instruction. These skills simulate that one-on-one Socratic tutor: each topic becomes a folder, and the tutor generates adaptive course documents one at a time, tailoring every next lesson to your highlights and feedback.

## What's included

| Skill | What it does |
|-------|--------------|
| **bloom-tutor** | The core tutoring loop. Starts a course (a folder with a verifiable `syllabus.md`), teaches one adaptive article at a time, adjusts to your feedback and inline `???` notes, and auto-generates a summary once you've mastered every item. |
| **learn-deep** | Default deep-dive entry point — runs all five learning perspectives below in one pass to explain a concept and help you pick a direction to go deeper. |
| **learn-crossover** | Leverages what you already know to grasp something new — "you've already learned half of this, under a different name." |
| **learn-occam** | Decides *whether* and *how deep* to learn something, based on the concrete problem, knowledge decay rate, and ROI. |
| **learn-graph** | Co-builds a knowledge-graph map of a field with you, marking high-reuse nodes and common-sense entry points. |
| **learn-prototype** | Meliorist, hands-on iteration — build the crappiest working prototype, spot its flaws yourself, improve, repeat. |
| **learn-feynman** | Self-check via the Feynman technique — explain it in your own words while the tutor probes the vague spots to surface real gaps. |

## How the tutor works

1. Say *"I want to learn X"* (or *"make a folder to learn X"*). The tutor creates a course folder with a `syllabus.md` of concrete, verifiable mastery items, plus the first article `01.md`.
2. Read the article. Answer its thinking questions in the **Your Feedback** section, or drop `???` inline anywhere you're confused.
3. Say *"I've read it"*. The tutor reviews your answers, checks off covered mastery items, and generates the next article — adapting depth and direction to how you did.
4. When every mastery item is checked, the tutor produces a final evaluation article, then an auto-generated `summary.md`.

The syllabus supports three depths — **simple / standard / deep** — and article count is open-ended: some topics finish in 4 articles, some in 10, paced to you.

## Installation

### As Claude Code skills

Copy the skill folders into your Claude Code skills directory:

```bash
git clone https://github.com/rohanprichard/Bloom.git
cp -R Bloom/bloom-tutor Bloom/learn-* ~/.claude/skills/
```

### As a Claude Code plugin

```
/plugin marketplace add rohanprichard/Bloom
/plugin install bloom@rohanprichard
```

## Credit

This is an English translation. All original design and content are by **Li Zhengping** ([Li-Evan/Bloom](https://github.com/Li-Evan/Bloom)), MIT licensed. This translation is also MIT licensed — see [LICENSE](./LICENSE).
