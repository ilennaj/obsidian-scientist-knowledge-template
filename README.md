# Research Thoughts — Obsidian Vault Template

A structured Obsidian vault template for researchers across fields — designed to separate primary information from synthesis, track skill and method learning, surface relationships between ideas, and organize everything around evolving research priorities.

Built for the reality of scientific work: high-volume, high-resolution information streams (literature, methods, meetings, projects, open questions) where the goal is retention, connection, and progressive understanding — not just note-taking.

> **This is a GitHub Template Repository.** Click **"Use this template"** above to create your own copy. See Setup Instructions below.

---

## What's in This Vault

| Section | Purpose |
|---|---|
| `00 Index.md` | Main dashboard — navigation and quick-add links |
| `00 Objectives.md` | Full statement of purpose and organizing principles |
| `00 Field Context.md` | Scientific/research context; seed for priority interests |
| `01 Priority Interests/` | Core organizing themes; can split and evolve over time |
| `02 Primary Nodes/` | Factual/summary information — what things are |
| `03 Relationship Nodes/` | How information connects — agreements, contradictions, questions |
| `04 Reading Notes/` | Citation notes and reading journals for papers, books, articles, blog posts — one bundle per source |
| `05 Projects/` | Goal-driven work with timelines and decisions |
| `06 Meetings/` | Dated records of discussion and action items |
| `07 Syntheses/` | Cross-source interpretations for specific audiences/goals |
| `08 Open Questions/` | Focused unanswered questions, tracked by status |
| `09 Templates/` | Note templates for each type |
| `10 Methods & Skills/` | Method/technique notes with explicit learning tracking |

See `00 Objectives.md` for the reasoning behind each distinction (especially Primary Node vs. Synthesis, and Skill Note vs. Primary Node).

---

## Using This as a Template

### Prerequisites

- [Obsidian](https://obsidian.md) (free)
- Git and a GitHub account
- Optionally: the [Dataview plugin](https://github.com/blacksmithgu/obsidian-dataview) for live index queries

---

### Setup Instructions

**The key rule: always open an existing folder as a vault. Never use Obsidian's "Create new vault" — it creates a named subfolder inside your repo, causing a nesting problem.**

#### Step 1 — Fork or use this template on GitHub

On the GitHub page for this repo, click **"Use this template"** → **"Create a new repository"**. Give it a name. Keep it private or public as you prefer.

#### Step 2 — Clone your new repo locally

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

#### Step 3 — Open the repo folder as an Obsidian vault

1. Open Obsidian
2. Click **"Open folder as vault"** (not "Create new vault")
3. Navigate to and select the cloned repo folder (the one containing `.obsidian/`)
4. Obsidian will open the vault — `.obsidian/` is already configured

> **Why this order matters:** "Create new vault" makes Obsidian generate a *new named subfolder* for the vault, putting `.obsidian/` one level too deep inside the repo. "Open folder as vault" tells Obsidian to treat the folder you select — the repo root — as the vault root.

#### Step 4 — Personalize

1. Edit `00 Field Context.md` with your research area, scale of focus, and methodological domains
2. Edit `00 Objectives.md` if your organizing principles differ from the defaults
3. Delete or rename `Welcome.md` (it's Obsidian's default placeholder)
4. Add your first Priority Interest using the template in `09 Templates/T Priority Interest.md`

#### Step 5 — Commit and push your changes

```bash
git add .
git commit -m "Personalize vault for [your name/project]"
git push origin main
```

---

### Optional: Enable Dataview

The section `_Index.md` files include [Dataview](https://github.com/blacksmithgu/obsidian-dataview) queries that auto-populate tables of recent notes, notes by status, etc. To enable them:

1. In Obsidian: **Settings → Community plugins → Browse**
2. Search for **Dataview** and install it
3. Enable it — the queries in the index files will become live tables

Without Dataview, the query blocks appear as inert code blocks. The vault works fine without it.

---

## Note Types and When to Use Each

| Type | Use when... |
|---|---|
| **Primary Node** | You want to capture what something *is* — factual, close to the source, no interpretation |
| **Relationship Node** | You want to map *how* two or more things connect — agreements, contradictions, open questions |
| **Reading Note Bundle** | Two files per source: a citation note (main argument, key points) + a reading journal (raw reactions as you read, voice-preserved) |
| **Skill Note** | Learning a method or technique — tracks both objective content and personal understanding level |
| **Synthesis** | Integrating across sources with a specific audience, context, and goal in mind |
| **Open Question** | One focused unanswered question — tied to where it came from |
| **Project** | Goal-driven work with milestones and decisions |
| **Meeting Note** | Dated record — points discussed, decisions made, action items |
| **Priority Interest** | A core organizing theme — links to all related content; can split as it grows |

---

## Recommended Workflow

1. **New information comes in** → create a Primary Node or Reading Note Bundle (citation note first; start a reading journal when actively reading)
2. **Notice a connection** → create a Relationship Node linking the relevant nodes
3. **Have something to say** → create a Synthesis with explicit audience/context/goal
4. **Something is unclear** → create an Open Question linked to its origin
5. **Learning a method** → create a Skill Note; update the `understanding-level` as you go
6. **Working on something** → create a Project; link it to relevant nodes and questions
7. **After a meeting** → create a Meeting Note; migrate any new knowledge to proper nodes

---

## License

This template is licensed under [CC BY 4.0 (Creative Commons Attribution 4.0 International)](https://creativecommons.org/licenses/by/4.0/).

You are free to use, adapt, and redistribute this template for any purpose, including commercially. **Attribution is required.** Any use must include:

- Credit to the original author (Ilenna Jones)
- A link to the original repository: [github.com/ilennaj/obsidian-scientist-knowledge-template](https://github.com/ilennaj/obsidian-scientist-knowledge-template)
- An indication of whether changes were made

See the [`LICENSE`](./LICENSE) file for full terms.
