# Reading Notes — Index

Reading Notes cover all reading sources: papers, books, articles, reports, blog posts. Each source gets a **bundle of exactly two files**, always kept strictly separate:

| File | Purpose | Lives here? |
|---|---|---|
| **Citation note** | What the source is — metadata, main argument, key points, takeaways — close to the source, no interpretation | ✅ `04 Reading Notes/[Status]/[Source Name]/` |
| **Reading journal** | Your thoughts, reactions, and questions *as you read* — raw, voice-preserved, dictation-friendly | ✅ `04 Reading Notes/[Status]/[Source Name]/` |

Synthesis is **not** part of the bundle. If a source contributes to a synthesis, that note lives in `07 Syntheses/` and is created separately, only on explicit request.

Sources move through three status directories as you engage with them:

```
04 Reading Notes/
  Inbox/             ← citation stub exists; not yet actively reading
  Currently Reading/ ← reading journal active
  Completed/         ← fully read; citation note finalized
```

Within each status directory, bundles follow the naming:
```
[Status]/
  [Author(s) Year — Short Title]/
    [Author(s) Year — Short Title — Citation].md
    [Author(s) Year — Short Title — Reading Journal].md
```

---

## Currently Reading

-

---

## Completed

-

---

## Inbox

### By Source Type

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

1. Create a subdirectory inside `Inbox/`: `04 Reading Notes/Inbox/[Author Year — Short Title]/`
2. Create the citation note using: [[../09 Templates/T Literature Note|T Literature Note]]
3. When you begin actively reading, create the reading journal using: [[../09 Templates/T Reading Journal|T Reading Journal]] and move the bundle folder to `Currently Reading/`
4. Move the bundle folder to `Completed/` when fully read
5. Update this index when a source changes status

File naming:
- `04 Reading Notes/Inbox/Smith et al 2023 — short title/Smith et al 2023 — short title — Citation.md`
- `04 Reading Notes/Currently Reading/Smith et al 2023 — short title/Smith et al 2023 — short title — Reading Journal.md`

---

*Back to [[../00 Index|Index]]*
