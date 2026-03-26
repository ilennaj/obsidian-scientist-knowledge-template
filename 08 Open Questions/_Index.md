# Open Questions — Index

Each Open Question is a single focused, unanswered (or partially answered) question. Questions are tied to the context in which they arose and tracked through resolution.

Status values: `open` · `partially-answered` · `answered` · `abandoned`

**Organization is flexible.** Questions accumulate quickly — organize them however works for you beyond the status buckets below. Tags, hierarchy, priority interest groupings, and domain labels are all available. Everything is searchable: if you're unsure whether you've asked a question before, search keywords and the files will surface.

---

## Open

-

## Partially Answered

-

## Answered

-

## Abandoned

-

---

## By Priority Interest

*(Optional secondary organization — add sections as needed)*

---

## Dataview — Browse by Status

### Open

```dataview
TABLE WITHOUT ID file.link AS "Question", date-created AS "Created", priority-interests AS "Priority Interests", origin-note AS "Origin"
FROM "08 Open Questions"
WHERE type = "open-question" AND status = "open"
SORT date-created DESC
```

### Partially Answered

```dataview
TABLE WITHOUT ID file.link AS "Question", date-created AS "Created", last-updated AS "Updated", priority-interests AS "Priority Interests"
FROM "08 Open Questions"
WHERE type = "open-question" AND status = "partially-answered"
SORT last-updated DESC
```

### Answered

```dataview
TABLE WITHOUT ID file.link AS "Question", date-created AS "Created", last-updated AS "Answered", priority-interests AS "Priority Interests"
FROM "08 Open Questions"
WHERE type = "open-question" AND status = "answered"
SORT last-updated DESC
```

### Abandoned

```dataview
TABLE WITHOUT ID file.link AS "Question", date-created AS "Created", last-updated AS "Abandoned"
FROM "08 Open Questions"
WHERE type = "open-question" AND status = "abandoned"
SORT last-updated DESC
```

---

## Dataview — All Questions

```dataview
TABLE WITHOUT ID file.link AS "Question", status AS "Status", date-created AS "Created", last-updated AS "Updated", priority-interests AS "Priority Interests"
FROM "08 Open Questions"
WHERE type = "open-question"
SORT last-updated DESC
```

---

## Add a New Question

Use template: [[../09 Templates/T Open Question|T Open Question]]

Save to: `08 Open Questions/[The question, phrased precisely].md`

The filename should be the question itself, kept as short as possible while remaining specific.

---

*Back to [[../00 Index|Index]]*
