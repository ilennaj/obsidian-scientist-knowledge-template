# Reading Notes — Index

Reading Notes cover all reading sources: papers, books, articles, reports, blog posts. Each source gets a **bundle** of up to three related files, kept strictly separate:

| File | Purpose | Lives here? |
|---|---|---|
| **Citation note** | What the source is — metadata, main argument, key points, reception | ✅ `04 Reading Notes/[Source Name]/` |
| **Reading journal** | Your thoughts, reactions, and questions *as you read* — raw, voice-preserved, dictation-friendly | ✅ `04 Reading Notes/[Source Name]/` |
| **Synthesis** | Emergent ideas that transcend the source — only created on request | ❌ `07 Syntheses/` (linked from here) |

Each source gets its own subdirectory inside `04 Reading Notes/`. The citation note and reading journal live together in that subdirectory, always kept separate from each other. Syntheses live in `07 Syntheses/` and link back.

Directory and file naming:
```
04 Reading Notes/
  [Author(s) Year — Short Title]/
    [Author(s) Year — Short Title — Citation].md
    [Author(s) Year — Short Title — Reading Journal].md
```

---

## Reading Queue

*Sources currently being read.*

- [[Agüera y Arcas 2025 — What Is Intelligence — Citation|Agüera y Arcas 2025 — *What Is Intelligence?*]] — reading journal active

---

## Completed

*Sources fully read and citation note filled in.*

-

---

## By Source Type

### Books

- [[Agüera y Arcas 2025 — What Is Intelligence — Citation|Agüera y Arcas 2025 — *What Is Intelligence?*]]

### Papers

- [[Prinz et al 2004 — similar network activity from disparate circuit parameters — Citation|Prinz et al 2004 — similar network activity from disparate circuit parameters]] *(citation stub)*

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

Create a subdirectory: `04 Reading Notes/[Author Year — Short Title]/`

Save files to:
- `04 Reading Notes/Smith et al 2023 — short title/Smith et al 2023 — short title — Citation.md`
- `04 Reading Notes/Smith et al 2023 — short title/Smith et al 2023 — short title — Reading Journal.md`

---

*Back to [[../00 Index|Index]]*
