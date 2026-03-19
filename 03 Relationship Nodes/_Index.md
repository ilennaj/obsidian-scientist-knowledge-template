# Relationship Nodes — Index

Relationship Nodes map *how* information connects. Each node names the nodes being related and characterizes the connection — agreement, contradiction, open question, goal alignment, or other. They do not contain primary information.

---

## By Relationship Type

### Agreements
-

### Contradictions / Tensions
-

### Open Questions (as relationships)
-

### Goal Alignments
-

### Causal / Sequential
-

### Methodological
-

---

## By Priority Interest

### [Interest Name]
-

---

## Recently Updated

```dataview
TABLE last-updated, nodes-connected, relationship-type
FROM "03 Relationship Nodes"
WHERE type = "relationship-node"
SORT last-updated DESC
LIMIT 10
```

---

## Add a New Relationship Node

Use template: [[../09 Templates/T Relationship Node|T Relationship Node]]

Save to: `03 Relationship Nodes/[Description of Relationship].md`

Naming suggestion: `[Node A] — [relationship type] — [Node B]`

---

*Back to [[../00 Index|Index]]*
