# Learning Log & Progressive Loading

`learning-log.jsonl` lives at the working root directory, append-only — never overwrite or modify existing entries.

## `/organize my learning` — record incremental learning into the log

**Trigger phrases:** `/organize my learning`, "organize what I've learned recently", "log my learning"

**Steps:**

1. **Read the log baseline**: read the root `learning-log.jsonl`, take the last entry's `date` and `courses` (last article read per course)
2. **Scan all course folders**: list all subfolders at the root (excluding hidden directories and `.templates`), and for each course:
   - List all `XX.md` files (excluding `syllabus.md`, `summary.md`)
   - Compare against the baseline to find **newly added documents** (completed since the last record)
   - Read these new documents and extract 3-5 core concepts/knowledge points
3. **Generate a log entry**: construct the following single-line JSON and **append** it to `learning-log.jsonl`:

```json
{
  "date": "YYYY-MM-DD",
  "courses": [
    {
      "name": "course name (folder name)",
      "new_docs": ["02.md", "03.md"],
      "key_concepts": ["concept 1", "concept 2", "concept 3"],
      "progress": "X of Y articles completed"
    }
  ],
  "summary": "one-sentence summary of this learning increment",
  "total_new_docs": 0
}
```

4. **Show the user a summary**: concisely present in English what was added to which courses, without repeating the raw JSON

**Rules:**
- Append only — never overwrite or modify existing entries
- Even with zero new documents, still append an entry, with `total_new_docs` as 0 and `summary` as "No new learning content this period"
- On the first run (log is empty), scan all existing documents as the initial baseline, with `summary` as "Learning log initialized"

## `/show my learning log` — review history

**Trigger phrases:** `/show my learning log`, "what have I learned recently", "review my learning record"

**Steps:**
1. Read all entries in the root `learning-log.jsonl`
2. Present them in reverse chronological order (newest first), formatted in English: date, course, number of new documents, key concepts

## Progressive loading principle

`learning-log.jsonl` is the **first point of entry** for understanding learning status. When the user asks "what have I learned recently," "how's my progress," or anything requiring learning-status awareness:

1. **Read `learning-log.jsonl` first** — it records the latest progress, completed documents, and core-concept summaries for every course
2. **When the log is sufficient, don't proactively open specific documents** — answer directly from the log
3. **Only drill into specific documents when:**
   - The user has a question about a specific concept and needs to see the original detail
   - The user explicitly asks "show me article N of course XX"
   - The log doesn't have enough information to answer, and you've told the user you need to look deeper

> Start from the lightest summary layer (the log), then drill down into specific documents only as needed, rather than loading every course's content at once.
