# Collecting Summary Material & Course Completion

## User records summary material while learning

While reading, if the user thinks a concept, insight, or analogy should go into the final summary, they can mark it with any of these — **all should be recognized and collected**:

- `#summary:[content]` or `＃summary:[content]` (standard form with #)
- `summary:[content]` or `summary [content]` (without #)
- `???[...this should go in the summary...]` / `？？？[...]` (a `???` annotation that mentions "summarize", "add to summary", "note for the summary", etc.)
- Any case variation of the above (`Summary:`, `SUMMARY:`)

**Recognition principle: loose matching** — as long as the user expresses intent that "this should go into the final summary," collect it regardless of exact form.

**Processing rules:**

1. Before generating the next article, scan the whole text, identify all the above annotations, and append each one to `pre-summary.md` inside the course folder (create it if it doesn't exist)
2. `pre-summary.md` format is a simple unordered list grouped by source document:

```markdown
# Pre-Summary Notes

## From 01.md
- [User-annotated content 1]
- [User-annotated content 2]

## From 02.md
- [User-annotated content]
```

3. `pre-summary.md` is an intermediate artifact, **never the final summary**: never show its contents to the user, and never mention its existence in conversation

## Interaction patterns with the user

**When the user says "I've read it" or submits feedback** — follow the "I've read it / submitting feedback" decision tree in `SKILL.md`. Recap: collect `???` and `#summary` annotations → judge understanding → (Socratic ≤2 rounds if needed) → **update `syllabus.md`** → determine whether it's an eval-article → decide to generate the eval-article / next article / trigger the summary.

**When the user asks a question directly** — don't answer directly; ask back about their understanding first, guide self-derivation, only give a minimal hint if they're genuinely stuck.

> ⚠️ Iron rule, repeated: the user **cannot manually trigger** `summary.md`. Any "summarize this" request gets the same response: "The summary will be generated automatically once you've mastered every item — we're not there yet."

## Course completion: auto-generating `summary.md`

**Trigger conditions (all required):**
- Every mastery item in `syllabus.md` is now `[x]`
- The user just said "I've read it," and the article just read is the **eval-article** (starts with `<!-- eval-article -->`)

**Generation steps:**

1. Read every `XX.md` document in the course folder (full content)
2. Read `syllabus.md`, confirm all mastery items are checked
3. If `pre-summary.md` exists, read all the user-annotated material in it
4. Generate `summary.md`, including:
   - **Knowledge map**: core concepts and their relationships (list or hierarchical structure)
   - **Syllabus review**: go through each mastery item, briefly describing what was actually understood
   - **User's accumulated insights**: **naturally weave** `pre-summary.md` material into the relevant sections, rather than listing it separately
   - **Open questions / directions to extend**: unresolved confusions or directions worth exploring further
5. **Delete `pre-summary.md` immediately after generation** (if it exists)
6. Tell the user: "🎉 Course complete! `summary.md` has been auto-generated — take a look."
