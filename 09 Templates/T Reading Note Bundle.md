# Reading Note Bundle — Overview Template

> This is not a note you fill in directly. It describes the three-file structure for any reading source and links to the two templates you'll actually create.

---

## The Bundle Structure

Every reading source gets up to three related files. They are always kept separate and never merged.

| File | Template | What goes here |
|---|---|---|
| **Citation note** | [[T Literature Note]] | Metadata, main argument, key points, takeaways — close to the source, no interpretation |
| **Reading journal** | [[T Reading Journal]] | Your reactions, questions, and thoughts *as you read* — raw voice, dictation-friendly, light editing only |
| **Synthesis** | [[T Synthesis]] | Emergent ideas that integrate across this source and others — created in `07 Syntheses/` only when explicitly needed |

---

## Naming Convention

```
[Author(s) Year — Short Title — Citation].md              ← citation note
[Author(s) Year — Short Title — Reading Journal].md       ← reading journal
```

Examples:
- `Agüera y Arcas 2025 — What Is Intelligence — Citation.md`
- `Agüera y Arcas 2025 — What Is Intelligence — Reading Journal.md`
- `Richards et al 2019 — dendritic computation — Citation.md`
- `Richards et al 2019 — dendritic computation — Reading Journal.md`

Both files save to: `04 Reading Notes/`

---

## Linking the Bundle Together

In the citation note, add under Related Nodes:
```
Reading journal: [[Author Year — Short Title — Reading Journal]]
```

In the reading journal frontmatter, the `source` field links back:
```yaml
source: "[[Author Year — Short Title]]"
```

Synthesis notes link to both from their `source-nodes` frontmatter field.

---

## Separation Rules

- The citation note does not contain reactions, opinions, or your own framing
- The reading journal does not contain clean summaries or synthesis language
- Synthesis notes do not feed back into the reading journal
- These distinctions hold even when you're the one writing all three

---

*Back to [[../09 Templates/_Index|Templates Index]]*
