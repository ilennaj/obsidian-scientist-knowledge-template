# Vault Objectives

*This document is the canonical reference for the purpose and organizing logic of this vault. It is not a working note — it describes the system.*

---

## Purpose

This vault is a **living research knowledge base** designed to:

1. **Retain and organize the primary content** of a high-volume, high-resolution information stream — without losing fidelity to the source material.
2. **Separate primary information from interpretation** — facts and summaries are held in Knowledge Nodes; inferences, syntheses, and narratives are held in Syntheses; open questions are held separately.
3. **Surface relationships** between pieces of information through Relationship Nodes — structured mappings that identify how concepts, findings, and ideas agree, contradict, converge, or remain open.
4. **Anchor new information to Priority Interests** — a set of evolving core themes that organize the knowledge base. When a priority interest grows complex enough, it may split into sub-interests, each with its own node cluster.
5. **Summarize literature** clearly — main argument, key points, and takeaways — to support memory and later retrieval without requiring re-reading.
6. **Track skill and method learning** — statistical techniques, computational methods, analysis approaches — with explicit tracking of both the objective content and personal understanding level. Skills are first-class objects in this vault, not just appendices to projects.
7. **Facilitate active learning** — the vault is not only a retrieval system but a thinking tool. Writing knowledge nodes, connecting relationship nodes, and articulating open questions are acts of learning, not just documentation.
8. **Clarify logic across contexts** — Syntheses can be written for different audiences, goals, or framings, making the same underlying information legible in multiple ways.
9. **Track projects and meetings** with enough structure to reconstruct decisions and next steps.

---

## Core Distinctions

### Knowledge Node vs. Relationship Node

| Knowledge Node | Relationship Node |
|---|---|
| Like a Wikipedia article | Like a Wikipedia disambiguation or "See also" page |
| Describes *what* something is | Describes *how* things are connected |
| Contains summary, key facts, context | Contains relationship type, linked nodes, open tensions |
| No interpretation | May note agreements, contradictions, questions, or goals |

### Primary Information vs. Synthesis

| Primary Information | Synthesis |
|---|---|
| Stays close to the source | Integrates across sources |
| Summarized, not interpreted | Interpreted, explicitly labeled |
| Lives in Knowledge Nodes and Literature Notes | Lives in Syntheses section |
| Does not include personal reasoning | Can include logic chains and audience-specific framings |

### Open Questions

Open Questions are *always kept separate* from both primary information and synthesis. They are:
- Tied to the context in which they arose (a paper, meeting, conversation)
- Linked back to relevant nodes
- Tracked by status: open, partially answered, answered, abandoned

### Skill Notes vs. Knowledge Nodes

| Skill Note | Knowledge Node |
|---|---|
| A method, technique, or tool *you can do* | A concept, entity, or finding *that exists* |
| Tracks personal understanding level explicitly | No personal learning dimension |
| Includes "what clicked" and "what's murky" | Contains only objective content |
| Has an understanding log (how knowledge has grown) | Has an update log (dated table) |
| Lives in `10 Methods & Skills` | Lives in `02 Knowledge Nodes` |

The boundary: if it's something you *apply* and your *competence with it matters*, it's a Skill Note. If it's something you *reference* as a fact or concept, it's a Knowledge Node.

---

## AI Collaboration Model

Every note in this vault falls into one of three collaboration modes. This determines whether the AI can write and restructure content, whether it is excluded from the content entirely, or whether the two are separated within the same note.

| Node Type | Mode | AI Role | Researcher Voice |
|---|---|---|---|
| Knowledge Node | **Collaborative** | Writes, restructures, and expands content as new information accumulates | Not preserved — content evolves freely |
| Citation Note | **Collaborative** | Populates from source material; proposes updates as reading progresses | Not preserved |
| Synthesis | **Collaborative** (opt-in) | Writes only on explicit request; never auto-generates | Not preserved |
| Open Question | **Collaborative** | Writes the note and surveys vault to suggest approaches | Not preserved |
| Relationship Node | **Collaborative** | Maps and updates connections between nodes | Not preserved |
| Priority Interest | **Collaborative** | Writes, links, and updates as vault grows | Not preserved |
| Project | **Collaborative** | Writes and updates progress, decisions, and links | Not preserved |
| Meeting Note | **Hybrid** | Structures the collaborative sections (key points, decisions, action items, knowledge links); never touches Meeting Summary | Preserved in *Meeting Summary* — raw account of what happened, voice-preserved |
| Skill Note | **Hybrid** | Writes all objective sections (mechanics, assumptions, implementation); never touches My Understanding | Preserved in *My Understanding* — what clicked, what's murky, how I learned this |
| Daily Note | **Hybrid** | Generates the AI-Suggested Links section at the bottom only | Preserved in *Processing* and *Today's Focus* — never reorganized, synthesized, or rewritten |
| Reading Journal | **Voice-preserved** | No content contribution; light grammar/punctuation correction for dictation clarity only | Fully preserved — raw reactions, questions, and observations as they occur |

---

## Priority Interests

Priority Interests are the **top-level organizing framework** of the vault. They are not fixed — they are expected to:
- Grow as more information accumulates
- Split into sub-interests when a topic becomes its own cluster
- Occasionally merge or become dormant

Each Priority Interest maintains:
- A description and core questions
- Links to all related Knowledge Nodes, Relationship Nodes, Literature, Projects, Open Questions, and Skill Notes
- An evolution log noting when and why it changed

---

## Logic Clarification

The vault supports thinking through the same information from multiple lenses:
- **Context lens** — what domain or field is this being interpreted within?
- **Audience lens** — who is the reasoning aimed at?
- **Goal lens** — what question or decision is the synthesis trying to support?

These lenses live inside Synthesis notes, not inside Knowledge Nodes.

---

## Research Context

*Fill in this section to describe your field, scale of focus, and primary methodological domains. It shapes how the vault is used: what tends to live in Knowledge Nodes, what Skill Notes cover, how Relationship Nodes are framed. See `00 Field Context.md` for a structured template.*

| | |
|---|---|
| **Primary field** | *[Your field]* |
| **Sub-field / focus** | *[Your sub-field or specific focus area]* |
| **Scale or level of analysis** | *[e.g., molecular, cellular, systems, organismal, population, computational, theoretical]* |
| **Primary lens** | *[The conceptual or analytical lens that most shapes how you interpret new information]* |

This context shapes the vault in the following ways:
- Knowledge Nodes will tend to represent *[the core objects of your field — concepts, organisms, datasets, models, findings]*
- Skill Notes will cover *[the methods most central to your work]*
- Relationship Nodes will often map *[the kinds of connections most important in your field — e.g., cross-scale, cross-species, theory-to-data, mechanism-to-function]*
- Priority Interests will be updated as your research focus evolves

*Update this section when your field focus or research context shifts.*

---

## Working Principles

- Knowledge Nodes are **not interpretation zones** — they accumulate factual knowledge about a bounded object (concept, model, framework, organization, person, place, dataset) in Wikipedia-style. Content can include equations, formal definitions, and verbatim quotes from sources (cited inline). Voice is not preserved; the AI and researcher contribute and update collaboratively. Reactions and interpretations belong in Open Questions or Daily Notes, not here.
- Syntheses are **explicitly marked** as interpretation and cross-source integration.
- Open Questions are **parsimonious** — one focused question per note, not a list of musings.
- Relationship Nodes are **flat and specific** — they describe one relationship cluster at a time, not general "topics."
- Skill Notes are **honest about uncertainty** — the "what's murky" section is as important as the objective content.
- This vault evolves — nodes are updated, priority interests split, questions get answered, skills deepen.

---

*This document should be updated when the organizing logic changes, not when individual notes change.*
