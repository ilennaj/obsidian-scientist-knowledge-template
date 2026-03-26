# Reading Note Bundle — Overview

> This is not a note you fill in directly. It describes the two-file structure for any reading source and links to the templates you'll actually create.

---

## The Bundle Structure

Every reading source gets exactly two files, always kept strictly separate and never merged.

| File | Template | What goes here |
|---|---|---|
| **Citation note** | [[T Literature Note]] | Metadata, main argument, key points, takeaways — close to the source, no interpretation |
| **Reading journal** | [[T Reading Journal]] | Your reactions, questions, and thoughts *as you read* — raw voice, dictation-friendly, light editing only |

**Synthesis is not part of the bundle.** If reading a source gives rise to a synthesis — a cross-source integration, a new claim, a reframing — that lives in `07 Syntheses/` and is created separately, only on explicit request. See [[../00 Designer's Guide#When to Make a Synthesis|00 Designer's Guide — When to Make a Synthesis]].

---

## Status Flow

Sources move through three status directories as you engage with them:

```
04 Reading Notes/
  Inbox/             ← citation stub exists; not yet actively reading
  Currently Reading/ ← reading journal active; move the bundle folder here when you start
  Completed/         ← fully read; citation note finalized; move the folder here when done
```

---

## Directory and File Structure

Each source gets its own subdirectory inside its status directory:

```
04 Reading Notes/
  Inbox/
    Smith et al 2023 — short title/
      Smith et al 2023 — short title — Citation.md
      Smith et al 2023 — short title — Reading Journal.md
  Currently Reading/
    Jones 2021 — another source title/
      Jones 2021 — another source title — Citation.md
      Jones 2021 — another source title — Reading Journal.md
```

**Important for relative links inside these files:** files are three levels deep (`04 Reading Notes/[Status]/[Source]/[File].md`), so all relative wikilinks to other vault sections must use `../../../` to reach the vault root — e.g., `[[../../../07 Syntheses/_Index|Syntheses]]`.

---

## Linking the Bundle Together

In the citation note, add under Related Nodes:
```
Reading journal: [[Author Year — Short Title — Reading Journal]]
```

In the reading journal frontmatter, the `source` field links back:
```yaml
source: "[[Author Year — Short Title — Citation]]"
```

---

## Separation Rules

- The citation note does not contain reactions, opinions, or your own framing
- The reading journal does not contain clean summaries or synthesis language
- Neither file contains cross-source integration — that belongs in `07 Syntheses/`
- These distinctions hold even when you're the one writing all three

---

*Back to [[../09 Templates/_Index|Templates Index]]*
