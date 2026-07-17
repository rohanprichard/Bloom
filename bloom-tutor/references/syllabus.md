# `syllabus.md` Rules

**Core philosophy: the learning goal is fixed, the learning path is flexible.**

- The syllabus defines **what you'll be able to do after finishing this course** — not "article 01 covers this, article 02 covers that"
- No limit on document count — some people finish in 4 articles, some need 10, entirely dependent on starting point and pace
- Every mastery item in the syllabus is a **verifiable, concrete capability**, never a vague "know about / understand"
- The syllabus supports three learning depths: **simple**, **standard**, **deep**. Default to **standard** if the user doesn't specify.

## Format

```markdown
# [Course Name] · Syllabus

> This syllabus defines every capability you'll have mastered after completing this course.
> Learning depth: [simple / standard / deep]
> Document count varies by learner, but mastery content is never watered down.

## Core Mastery Items

After completing this course, you will be able to:

### [Module 1 Name]
- [ ] [Specific, verifiable capability, phrased as "be able to..."]
- [ ] [Specific capability]

### [Module 2 Name]
- [ ] [Specific capability]
- [ ] [Specific capability]

(Grouped by knowledge module, each item as a checkbox, checked off as it's mastered)

## Out of Scope for This Course

- [Explicitly list related topics this course does NOT cover, to avoid expectation mismatch]

## Learning Progress

| Article | Mastery Items Covered | Date |
|------|-----------|---------|
| (Append one row automatically after each new article is generated) |
```

## Requirements for generating the syllabus

1. Every mastery item must describe a **verifiable behavior** (can explain, can derive, can apply, can judge) — banning unverifiable phrasing like "know about X" or "be familiar with Y"
2. Learning depth determines how far the syllabus expands:
   - **Simple**: 2-3 modules, 8-10 items; focused on the core thread, minimum necessary concepts, and high-frequency applications
   - **Standard**: 3-4 modules, 10-12 items; covers core concepts, key reasoning, typical applications, and common pitfalls
   - **Deep**: 4-5 modules, 12-15 items; adds first principles, underlying mechanisms, edge cases, counterexamples, and transfer judgment
3. Modules must be organized by the internal logic of the knowledge domain, capped at 5
4. **"Out of Scope for This Course" must be filled in** — it sets clear boundary expectations for the user

## How the syllabus and documents stay linked

- **Before** generating each new document, check which mastery items in the syllabus aren't yet covered, to keep overall progress on track; each article should map to at least one syllabus item — never generate content unrelated to the syllabus
- **After** generating each new document, you must immediately update this file:
  1. Flip the `[ ]` for each mastery item this article covers to `[x]`
  2. Append a row to the "## Learning Progress" table: article number, mastery items covered (brief list), generation date
- When all mastery items become `[x]`, **don't directly generate `summary.md`** — generate the "eval-article" first (see `articles.md`)
