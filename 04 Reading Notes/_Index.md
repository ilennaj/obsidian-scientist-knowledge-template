# Reading Notes — Index

Reading Notes cover all reading sources: papers, books, articles, reports, blog posts. Each source gets a **bundle** of up to three related files, kept strictly separate:

| File | Purpose | Lives here? |
|---|---|---|
| **Citation note** | What the source is — metadata, main argument, key points, reception | ✅ `04 Reading Notes/` |
| **Reading journal** | Your thoughts, reactions, and questions *as you read* — raw, voice-preserved, dictation-friendly | ✅ `04 Reading Notes/` |
| **Synthesis** | Emergent ideas that transcend the source — only created on request | ❌ `07 Syntheses/` (linked from here) |

The citation note and reading journal always stay separate. They never merge. Syntheses live in `07 Syntheses/` and are linked back to the relevant reading note bundle.

Naming convention: `[Author(s) Year — Short Title — Citation].md` and `[Author(s) Year — Short Title — Reading Journal].md`

---

## Reading Queue

*Sources currently being read.*

-

---

## Completed

*Sources fully read and citation note filled in.*

-

---

## By Source Type

### Books

-

### Papers

-

### Articles & Blog Posts

-

### Reviews & Reports

-

---

## By Priority Interest

### [Interest Name]

-

---

## Dataview — All Reading Notes

```dataview
TABLE authors, year, type, status
FROM "04 Reading Notes"
WHERE type = "literature-note" OR type = "reading-journal"
SORT year DESC
```

---

## Add a New Reading Note Bundle

1. Create the citation note using: [[../09 Templates/T Literature Note|T Literature Note]]
2. Create the reading journal using: [[../09 Templates/T Reading Journal|T Reading Journal]]
3. Link both to each other in their frontmatter/body
4. If a synthesis emerges, create it in `07 Syntheses/` and link back here

Save to: `04 Reading Notes/[Author Year — Short Title — Citation].md`

Naming convention: `Smith et al 2023 — short title — Citation` and `Smith et al 2023 — short title — Reading Journal`

---

*Back to [[../00 Index|Index]]*
