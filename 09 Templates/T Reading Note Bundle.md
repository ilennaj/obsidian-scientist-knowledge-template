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

## Directory and File Structure

Each source gets its own subdirectory inside `04 Reading Notes/`:

```
04 Reading Notes/
  [Author(s) Year — Short Title]/
    [Author(s) Year — Short Title — Citation].md
    [Author(s) Year — Short Title — Reading Journal].md
```

Examples:
```
04 Reading Notes/
  Agüera y Arcas 2025 — What Is Intelligence/
    Agüera y Arcas 2025 — What Is Intelligence — Citation.md
    Agüera y Arcas 2025 — What Is Intelligence — Reading Journal.md
  Richards et al 2019 — dendritic computation/
    Richards et al 2019 — dendritic computation — Citation.md
    Richards et al 2019 — dendritic computation — Reading Journal.md
```

**Important for relative links inside these files:** because files are two levels deep (`04 Reading Notes/[Source]/[File].md`), all relative wikilinks to other vault sections must use `../../` to reach the vault root — e.g., `[[../../07 Syntheses/_Index|Syntheses]]`, `[[../../02 Primary Nodes/Marr's Levels of Analysis|Marr's Levels of Analysis]]`.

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
