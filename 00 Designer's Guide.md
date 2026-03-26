# Designer's Guide

## Philosophy

Note-taking is personal. What works well for one person — their workflow, their tools, their relationship with different kinds of information — may not work the same way for you. Everything in this guide reflects how the vault was built and the reasoning behind the decisions that were made. It is not a specification.

**You are a designer too.** If a node type doesn't fit how you think, remove it. If a template feels cluttered, strip it down. If you'd rather keep skill notes in a paper notebook because writing math by hand helps it stick, don't create skill notes here — that section of the vault will just stay empty. If you already use Zotero or another reference manager and don't need a reading note bundle in Obsidian, skip it or adapt it into something thinner. The vault should work for you, not the other way around.

The structure here has been stress-tested through real research use. Everything in the default template was included because it proved genuinely useful — but the best knowledge base is the one you'll actually maintain and grow into. Start with what resonates, leave the rest, and add what fits how you think.

The guidance below is organized by note type. Each section answers: *when is it worth making one, and how does it work?* For the reasoning behind each distinction, see [[00 Objectives]]. For the full list of templates, see [[09 Templates/_Index|09 Templates]].

---

## Version Control

This vault is designed to be synced to a GitHub repository, and keeping it that way is strongly recommended. The setup instructions in the README cover this. Version control is not just a backup — it changes how you can relate to your vault.

The key thing version control gives you is **the freedom to experiment without fear of losing anything.** If an AI-assisted reorganization makes a mess, or if you try a new folder structure that doesn't work out, you can always roll back. This makes it much easier to hand large-scale restructuring tasks to an AI, because the worst case is just a git reset.

**Before any major structural change, commit your current state.** This is especially true when you're about to ask an AI to reorganize a large section of the vault — for example, refactoring all your open questions because you've lost track of which ones are linked, partially answered, or belong together. You might ask the AI to group several partial questions into one parent question, build a hierarchy across a domain, or bridge related questions that were filed separately. These are powerful operations, but they touch many files at once. A clean commit beforehand means you always have a snapshot to compare against or return to.

The same logic applies when doing major reorganization yourself — renaming a node type, restructuring a folder, or substantially changing how a section works. Commit first, then experiment.

---

## Contents

- [[#When to Make a Priority Interest]]
- [[#When to Make a Knowledge Node]]
- [[#When to Make a Relationship Node]]
- [[#When to Make a Reading Note Bundle]]
- [[#When to Make a Synthesis]]
- [[#When to Make an Open Question]]
- [[#When to Make a Skill Note]]
- [[#When to Write a Daily Note]]

---

## When to Make a Priority Interest

### When to start

Priority Interests don't need to be defined before you start building the vault. You can go top-down — state your interests first, then build — or bottom-up: let the vault grow and reflect on what it contains. Both work. Bottom-up tends to produce more accurate interests because they're grounded in what you're actually doing.

A good time to define or update Priority Interests is once you have a meaningful amount of content across at least a few node types (reading notes, open questions, projects, meeting notes).

### How to ask an agent to generate them

A mature vault can grow large enough that no single AI context window can hold all of it at once. This is part of why the vault uses section indexes (`_Index.md` files in each folder): they allow an AI collaborator to load a focused subset of the vault — one node type at a time — evaluate it, and then move on to the next section without needing to hold everything in memory simultaneously.

This has a practical implication for Priority Interest generation: rather than asking an agent to "look at the whole vault," give it a structured survey procedure that works section by section. A procedure that works well:

1. For each populated node type (reading notes, open questions, projects, knowledge nodes, meeting notes), identify the top candidate interests — roughly three per type
2. Compare across node types: where do the candidates cluster or overlap? Where do they diverge?
3. From that comparison, propose a candidate set — merging close overlaps into one interest, keeping genuinely distinct directions separate
4. Organize into a two-tier structure if useful: broad parent interests that contain more specific active directions

You don't have to follow this exact procedure — it's an example. The key is giving the agent a survey strategy so it works incrementally through the vault rather than trying to hold it all at once.

### What a Priority Interest node contains

- A description of the interest and its core questions
- Links to all related content: knowledge nodes, relationship nodes, reading notes, projects, open questions, skill notes
- An evolution log — when and why it changed, split, or merged

### Template

Use: [[09 Templates/T Priority Interest|T Priority Interest]]

---

## When to Make a Knowledge Node

### What it is

A Knowledge Node is a Wikipedia-style article about any object that knowledge can accumulate around: a concept, model, algorithm, framework, organization, person, place, or dataset. The defining question is: *is there a bounded thing here that I want to be able to look up and build on over time?* If yes, it deserves a Knowledge Node.

Examples of objects that become Knowledge Nodes: a model or algorithm central to your work, a theoretical framework that shapes how you approach a problem, a lab or organization whose work you follow, a mathematical concept you encounter across multiple sources, a dataset or experimental preparation you return to repeatedly.

### How knowledge accumulates here

Knowledge Nodes are collaborative by design — they are one of the places in the vault where the AI and the researcher contribute together, and the content is expected to evolve. Unlike voice-preserved notes (Daily Notes, Reading Journals), **voice is not preserved here**. The AI can restructure, expand, and update the content as new information comes in. You can do the same directly by editing the file.

You can add to a Knowledge Node by:
- **Prompting the AI** — ask it to update the node based on a reading you just finished, a paper you flagged, or a conversation you had. It will propose the change.
- **Direct editing** — paste in an equation, a quote from a source with an inline citation, a definition you want to keep, or a fact you just learned. The AI can clean up the formatting later.

Well-suited content for a Knowledge Node includes equations and formal definitions, verbatim quotes from authoritative sources (cited inline), key properties or structural descriptions, context about where the object fits in a broader landscape, and historical background when lineage matters.

### What does not belong here

Interpretation, synthesis, and reasoning across sources do not belong in a Knowledge Node — those go in Syntheses. Reactions and open-ended thinking about the object — *I'm not sure I agree with this framing*, *this seems related to X in a way I haven't worked out* — belong in Open Questions or your Daily Notes. The Knowledge Node should stay close to what is known, not what you think about it.

### When to create one vs. when to wait

Not every concept you encounter needs a Knowledge Node right away. A good threshold: if you find yourself wanting to reference something by name across multiple notes, or if you've accumulated enough facts about an object that they're scattered across citation notes and daily notes and hard to find, that's the moment to consolidate into a Knowledge Node. Stubs are fine — a node with just a summary and a few key facts is better than no node.

### Template

Use: [[09 Templates/T Knowledge Node|T Knowledge Node]]

---

## When to Make a Relationship Node

### The test

Can you capture the connection between two nodes in a single sentence without losing anything important? If yes, a wikilink or inline note is sufficient. If the connection has internal structure — agreements on one side, tensions on the other, open questions it raises — it deserves its own node.

### What Relationship Nodes are not

**Relationship Nodes are not Priority Interest hubs.** A Priority Interest aggregates all content related to a theme. A Relationship Node makes a specific claim about how two or three *named things* connect. The scope is always narrow: one connection, fully mapped.

### The four most productive uses

| Use | Example |
|---|---|
| **Cross-level analogy** | Concept from one level of analysis ↔ concept from another — where the mapping holds, where it breaks, what the gap reveals (e.g., a molecular mechanism mapped onto a systems-level model component) |
| **Literature comparison** | Two papers converging on or partially contradicting the same claim — the comparison itself is the contribution, not just a footnote inside one citation note |
| **Causal structure claim** | Mechanism X → outcome Y, under investigation — tracks the evidence structure and what would confirm or falsify the claim |
| **Method comparison** | Two methods that could address the same research question, with different costs, assumptions, and failure modes — documents the tradeoff as a research decision |

### Naming convention

`[Node A] — [relationship keyword] — [Node B]`

Examples:
- `Kahneman 2011 and Gigerenzer 2009 — Ongoing Debate — Rationality in Decision-Making` *(literature comparison)*
- `Environmental Disturbance — Causal Claim — Population Resilience` *(causal structure)*
- `Regularization in ML — Analogy — Homeostatic Plasticity` *(cross-level analogy)*
- `Method A and Method B — Tradeoff — Estimating Causal Effect` *(method comparison)*

### Template

Use: [[09 Templates/T Relationship Node|T Relationship Node]]

---

## When to Make a Reading Note Bundle

A reading note bundle is always exactly two files per source. No more.

### The two files

**Citation note** — what the source *is*. Covers: metadata (authors, year, venue/publisher), main argument or thesis, key points, methods, key findings, takeaways, and any limitations noted by the authors. Stays close to the source — summarized, not interpreted. The design intention is to support memory and later retrieval without requiring re-reading. This is an AI-collaborative note: it can be populated or updated with your confirmation.

**Reading journal** — your reactions *as you read*. Raw, voice-preserved, dictation-friendly. One top-level entry per reading session; sub-entries for different passages or topics within a session. Captures: reactions and impressions as they come, questions the text raised, passages worth flagging, connections you noticed, things to follow up on. This is a voice-preserved note — the AI never reorganizes, synthesizes, or rewrites its contents. The entries belong to you, unfiltered.

### The key design intention

The citation note and reading journal are kept strictly separate from each other, and both are kept separate from synthesis. The citation note captures what the source says. The reading journal captures what you think as you encounter it. Neither is a place for cross-source integration — that belongs in `07 Syntheses/`, created separately and only when you ask.

### Synthesis is not part of the bundle

If reading a source sparks a synthesis idea — a connection to other sources, a new claim, a reframing — that synthesis lives in `07 Syntheses/`, not inside the reading note. The citation note may link to relevant syntheses once they exist, but they are never created as part of the bundle workflow.

### Status flow

Sources move through three status directories as you engage with them:

`Inbox/` → stub exists, not yet actively reading
`Currently Reading/` → reading journal is active; move the bundle folder here when you start
`Completed/` → fully read; citation note finalized; move the bundle folder here when done

### Templates

- Citation note: [[09 Templates/T Literature Note|T Literature Note]]
- Reading journal: [[09 Templates/T Reading Journal|T Reading Journal]]

---

## When to Make a Synthesis

Synthesis is always opt-in. An AI collaborator should never generate a synthesis node unprompted — but it may suggest one when it observes patterns that warrant it.

### What a synthesis is

An interpretation that integrates across multiple sources, with an explicit audience and goal in mind. It is always labeled as synthesis — not as fact. It can take the form of a logic chain, a narrative, an argument for a specific reader, or a framing for a particular use. It is not a summary of one source (that belongs in the citation note) and not a raw reaction (that belongs in the reading journal).

### When a synthesis is warranted — signals to watch for

- A reading journal entry notes a strong connection to another paper, project, or prior idea that can't be captured in a wikilink
- A daily note processing section starts integrating across multiple things unprompted
- A meeting note surfaces a claim or framing that spans several nodes
- The same cross-source observation keeps appearing in multiple notes
- You are preparing something for an audience — a talk, a paper section, a memo, a post — and need to articulate an integrated position

Reading note journals are a particularly fertile source of synthesis prompts: the raw reactions recorded there often contain the seeds of a cross-source connection before you have consciously formulated it. But synthesis is not tied to a single reading note; it integrates across multiple.

### The AI's role

The AI may suggest that a synthesis node could be worth making — for example, when it notices that reading journal entries, daily notes, or meeting notes are converging on the same connection from multiple directions. It should make this suggestion, not act on it. A synthesis is only created when you explicitly ask for one.

### Naming convention

Synthesis titles should reflect the claim or framing, not just the sources involved. A title like `Why Two Competing Models of X Make the Same Prediction at Scale` is more useful than `Smith 2019 and Jones 2021 Synthesis`. The title is the thesis.

### Template

Use: [[09 Templates/T Synthesis|T Synthesis]]

---

## When to Make an Open Question

### How they arise — explicit and implicit

Open questions can be created explicitly ("I have a question about X") or implicitly. An AI collaborator should be sensitive to language of wondering and curiosity: phrases like "I'm wondering...", "I'm curious about...", "What if...", "I don't quite understand why..." are all signals that an open question node may be warranted. When the AI detects this language, it should propose creating a node — not create one silently. You decide whether the question is worth formalizing.

### What makes a good open question node

- One focused question per note — not a collection of musings
- Phrased precisely enough to eventually answer it
- Tied to its origin: where did this question come from? (a paper, meeting, reading journal entry, daily note)
- The filename is the question itself, kept as short as possible while remaining specific

### Organization

Open questions accumulate quickly. The index will grow, and that's fine — don't try to keep it perfectly curated. The primary organization is by status: **open**, **partially-answered**, **answered**, **abandoned**. Beyond that, organize however works for you: by priority interest, by domain, by urgency, by project. Tags and hierarchy are available if you want them.

Everything in the vault is searchable. If you're not sure whether you've asked a question before, search for keywords — the question files will surface. Obsidian's search and Dataview queries both work well here.

### A special function: directed vault synthesis

An open question is not just a placeholder for something unknown — it is a prompt for the AI to survey what's already in your vault and suggest possible approaches or partial answers based on what you already know. This is distinct from a synthesis, which integrates sources into a new claim. An open question invites the AI to reason from your existing vault content toward an unanswered inquiry: *given what is already here, what is known, what is missing, and what would move this forward?*

This makes open questions a lightweight but powerful thinking tool, especially for questions that cross multiple priority interests or node types.

### Template

Use: [[09 Templates/T Open Question|T Open Question]]

---

## When to Make a Skill Note

### What it is

A Skill Note tracks your relationship with a method, technique, or analytical tool — not just what it is, but where you are with it. The key difference from a Knowledge Node is that a Skill Note is explicitly allowed to be personal and incomplete. It holds both the objective content of the method (mechanics, assumptions, parameters, implementation) and an honest account of your current understanding — including what's still murky.

The template mirrors how you'd actually document a method: what it is at its core, how it works, when to use it, when not to, what assumptions it makes, what decisions the user has to make, and practical implementation notes (libraries, key function calls, reference snippets). That's the factual side.

### The learning-tracking dimension

The part that makes Skill Notes distinct is the **My Understanding** section, which has three parts: *what clicked* — the insight or framing that made the method make sense; *what's still murky* — an honest account of where your understanding is incomplete or uncertain; and *how I learned this* — tracing the source of first exposure (a course, paper, colleague, worked example, or project application).

There is also an **Understanding Log** at the bottom: a dated table tracking how your understanding level has evolved over time, with a corresponding `understanding-level` field in the frontmatter (levels: introduced, familiar, working, fluent, deep).

The value of naming confusion explicitly — in "what's still murky" — is that it makes it possible to follow up. Knowing that you don't understand a particular aspect of a method is different from vaguely feeling uncertain about it. A named confusion is a specific thing you can return to in the next learning session, look up, or ask about. Skill Notes make learning more continuous across sessions because each one picks up where the last left off, rather than restarting from scratch.

### Related methods and resources

The template includes a **Related Methods** table (for methods that are similar, complementary, prerequisites, or contrasts) and a **Key Resources** section (textbooks, papers, tutorials, courses). Resources here often come from your reading notes — a citation note for a methods paper can link into the Skill Note as a reference, connecting the two.

### When to create one

Skill Notes reward depth over breadth. A useful threshold: would you ever need to remember your *competence level* with this method, not just what it is? If so, it warrants a Skill Note rather than a Knowledge Node. Methods you use actively in your work, are currently learning, or return to repeatedly across projects are the best candidates. You don't need one for every technique you've heard of — only for the ones where your learning trajectory actually matters.

### Template

Use: [[09 Templates/T Skill Note|T Skill Note]]

---

## When to Write a Daily Note

### When

Whenever you sit down to start your day or a working session. The canonical use case: morning, coffee, open a daily note, start thinking out loud. But it works equally well mid-day to reset, or at the end of the day to close out. There's no wrong time — the note is just a place to think on the page before the day gets complicated.

### What goes in it

**Processing** — whatever is in your head: what you've been thinking about since yesterday, something you read, a problem you're turning over, an observation, a frustration, a thread you want to pull on. No required structure. Dictation works well here. This is raw and unpolished by design.

**Today's Focus** — a short, specific to-do list for the day. Each item should be concrete enough that "done" is unambiguous. Link tasks to relevant vault nodes (a project, a paper, an open question) so the note stays connected to the rest of the knowledge base.

### What the AI does — and doesn't do

The AI never touches your Processing section or your Today's Focus. Both are voice-preserved. The only AI contribution is the **AI-Suggested Links** section at the bottom, generated from the content of your note and pointing to relevant parts of the vault. Treat these links as a navigation aid — they surface connections to follow up on, not a summary of what you wrote.

### Controlling the number of suggested links

The daily note template includes a `max-suggested-links` frontmatter field (default: 5). The AI will cap the suggested links list at that number, prioritizing the most directly relevant vault nodes. If you find five links too few or too many, change the value in the template and all future notes will follow it. A smaller number keeps the section scannable; a larger number gives more coverage of the vault.

### Template

Use: [[09 Templates/T Daily Note|T Daily Note]]

---

*Back to [[00 Index]]*
