# Primary Nodes — Index

Primary Nodes are bounded information units — concepts, entities, datasets, findings. They contain factual and summarized content only. Interpretation belongs in [[../07 Syntheses/_Index|Syntheses]].

---

## By Priority Interest

*Organize nodes here by their associated priority interest(s).*

### [Interest Name]
-

---

## Alphabetical

*All nodes, flat list.*

-

---

## Recently Updated

*Update manually or use Dataview:*

```dataview
TABLE last-updated, priority-interests
FROM "02 Primary Nodes"
WHERE type = "primary-node"
SORT last-updated DESC
LIMIT 10
```

---

## Add a New Node

Use template: [[../09 Templates/T Primary Node|T Primary Node]]

Save to: `02 Primary Nodes/[Node Title].md`

---

*Back to [[../00 Index|Index]]*
