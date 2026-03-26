# Research Thoughts — Obsidian Vault Template

A structured Obsidian vault for researchers — designed to separate primary information from synthesis, track skill and method learning, surface relationships between ideas, and organize everything around evolving research priorities.

Built for the reality of scientific work: high-volume, high-resolution information streams (literature, methods, meetings, projects, open questions) where the goal is retention, connection, and progressive understanding — not just note-taking.

---

## What's in This Vault

| Section | Purpose |
|---|---|
| `00 Index.md` | Main dashboard — navigation and quick-add links |
| `00 Objectives.md` | Full statement of purpose and organizing principles |
| `00 Field Context.md` | Scientific/research context; seed for priority interests |
| `00 Designer's Guide.md` | Philosophy and practical guide — when and how to create each note type |
| `01 Priority Interests/` | Core organizing themes; can split and evolve over time |
| `02 Knowledge Nodes/` | Factual/summary information — what things are |
| `03 Relationship Nodes/` | How information connects — agreements, contradictions, questions |
| `04 Reading Notes/` | Citation notes and reading journals — one bundle per source |
| `05 Projects/` | Goal-driven work with timelines and decisions |
| `06 Meetings/` | Dated records of discussion and action items |
| `07 Syntheses/` | Cross-source interpretations for specific audiences/goals |
| `08 Open Questions/` | Focused unanswered questions, tracked by status |
| `09 Templates/` | Note templates for each type |
| `10 Methods & Skills/` | Method/technique notes with explicit learning tracking |
| `11 Daily Notes/` | Daily processing notes — raw planning, focus, and reflection |
| `_skills/` | Installable Claude skills for AI-assisted vault workflows |

See `00 Objectives.md` for the reasoning behind each distinction (especially Knowledge Node vs. Synthesis, and Skill Note vs. Knowledge Node).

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

### Optional: Install Claude Skills

This vault includes a `_skills/` folder with installable Claude skills — agent workflows that help maintain the vault using [Claude's Cowork mode](https://claude.ai). Skills automate multi-step tasks while respecting the vault's node-type philosophy: voice-preserved notes are never touched; AI-collaborative nodes are updated surgically with your confirmation.

#### Available skills

**`daily-note-sync`** — Reads a daily note and propagates structured knowledge forward into your AI-collaborative nodes (Syntheses, Open Questions, Project Notes, Knowledge Nodes). Proposes all changes before applying anything; never modifies your raw Processing or Today's Focus content.

Invoke it by typing `/daily-note-sync` (defaults to today) or `/daily-note-sync YYYY-MM-DD` for a specific date.

#### How to install

Skills require [Claude's Cowork mode](https://claude.ai) (desktop app).

1. Open the `_skills/` folder in Finder (or your file manager)
2. Double-click `daily-note-sync.skill` — Cowork will show an **"Install skill"** prompt
3. Click Install — the skill is now available in any Cowork session

> The `.skill` files in this folder are self-contained and do not require any additional setup. No API keys, no configuration files.

---

### Optional: Enable Dataview

The section `_Index.md` files include [Dataview](https://github.com/blacksmithgu/obsidian-dataview) queries that auto-populate tables of recent notes, notes by status, etc. To enable them:

1. In Obsidian: **Settings → Community plugins → Browse**
2. Search for **Dataview** and install it
3. Enable it — the queries in the index files will become live tables

Without Dataview, the query blocks appear as inert code blocks. The vault works fine without it.

---

## Note Types

Every note type has a role, a trigger condition, and a defined relationship with AI assistance. For depth on each — when it's worth making, how to use it, naming conventions, and how to prompt the AI effectively — see `00 Designer's Guide.md`.

| Type | When to use | AI Mode | AI Role | Researcher Voice |
|---|---|---|---|---|
| **Knowledge Node** | Capture what something *is* — factual, close to the source, no interpretation | **Collaborative** | Writes, restructures, and expands content as new information accumulates | Not preserved — content evolves freely |
| **Relationship Node** | Map *how* two or more things connect — agreements, contradictions, open questions | **Collaborative** | Maps and updates connections between nodes | Not preserved |
| **Citation Note** | Factual record of what a source *is* — part of every Reading Note Bundle | **Collaborative** | Populates from source material; proposes updates as reading progresses | Not preserved |
| **Reading Journal** | Raw reactions *as you read* — the other half of every Reading Note Bundle | **Voice-preserved** | Light grammar/punctuation correction only; never reorganizes or rewrites | Fully preserved — raw reactions and observations as they occur |
| **Synthesis** | Integrate across sources with a specific audience, context, and goal | **Collaborative** (opt-in) | Writes only on explicit request; never auto-generates | Not preserved |
| **Open Question** | One focused unanswered question — tied to where it came from | **Collaborative** | Writes the note and surveys vault to suggest approaches | Not preserved |
| **Skill Note** | Learning a method or technique — tracks objective content and personal understanding | **Hybrid** | Writes all objective sections; never touches *My Understanding* | Preserved in *My Understanding* |
| **Project** | Goal-driven work with milestones and decisions | **Collaborative** | Writes and updates progress, decisions, and links | Not preserved |
| **Meeting Note** | Dated record — raw voice summary of what happened, then structured record | **Hybrid** | Structures collaborative sections; never touches *Meeting Summary* | Preserved in *Meeting Summary* |
| **Priority Interest** | A core organizing theme — links to all related content; can split as it grows | **Collaborative** | Writes, links, and updates as vault grows | Not preserved |
| **Daily Note** | Daily processing — planning, focus, raw reflection | **Hybrid** | Generates the AI-Suggested Links section only | Preserved in *Processing* and *Today's Focus* |

The collaboration mode for each note type is stated in the note's header callout. When in doubt, check there.

---

## Recommended Workflow

1. **New information comes in** → create a Knowledge Node or Reading Note Bundle (citation note first; start a reading journal when actively reading)
2. **Notice a connection** → create a Relationship Node linking the relevant nodes
3. **Have something to say** → create a Synthesis with explicit audience/context/goal
4. **Something is unclear** → create an Open Question linked to its origin
5. **Learning a method** → create a Skill Note; update the `understanding-level` as you go
6. **Working on something** → create a Project; link it to relevant nodes and questions
7. **After a meeting** → create a Meeting Note; migrate any new knowledge to proper nodes
8. **At the start or end of a day** → write a Daily Note; run `/daily-note-sync` to propagate insights to the rest of the vault

---

## Advice for Evolving This Vault

The vault is designed to change. The structure here is a starting point — the best version is the one that conforms to how you actually think and work, not the one designed in advance. For the philosophy behind this and guidance on using version control to experiment fearlessly, see `00 Designer's Guide.md`.

### Case study: Literature → Reading Notes (2026-03-21)

The vault originally had a `04 Literature/` section for paper and book summaries. In practice, as active reading began, it became clear that "literature notes" was conflating two distinct things: a factual citation record (what the source *is*) and a reading journal (what you *thought* while reading it). These have different purposes and different editing rules — the citation note is polished and distilled; the reading journal is raw, voice-preserved, and explicitly not synthesized.

Once that distinction became clear, `04 Literature/` was renamed to `04 Reading Notes/` and restructured around the concept of a **reading note bundle**: two files per source, kept permanently separate. The templates, index files, and all cross-links were updated accordingly.

This restructuring only became obvious through use. It couldn't have been designed in from the start.

### Treat your fork as the source of truth

Your personal vault is the source of truth for your research. If you've forked or adapted this template, the changes you make are yours — your vault should conform to your work, not to any upstream template. When structural changes you make are general enough to be useful to others, consider propagating them back and pushing a descriptive commit. Keep any field-specific content out of anything you share upstream.

---

## License

This template is licensed under [CC BY 4.0 (Creative Commons Attribution 4.0 International)](https://creativecommons.org/licenses/by/4.0/).

You are free to use, adapt, and redistribute this template for any purpose, including commercially. **Attribution is required.** Any use must include:

- Credit to the original author (Ilenna Jones)
- A link to the original repository: [github.com/ilennaj/obsidian-scientist-knowledge-template](https://github.com/ilennaj/obsidian-scientist-knowledge-template)
- An indication of whether changes were made

See the [`LICENSE`](./LICENSE) file for full terms.
