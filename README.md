# Enterprise SRS Analyst — Claude Skill

A [Claude Skill](https://docs.claude.com) that turns vague software ideas into implementation-ready requirements documentation. Instead of jumping straight to a spec, it runs a structured discovery process first — asking adaptive, project-type-aware questions, challenging vague requirements ("fast" → "loads in under 2 seconds"), and separating confirmed requirements from recommendations and assumptions — before generating an IEEE 29148-style Software Requirements Specification (SRS).

## What it does

When triggered, the skill acts as a senior business analyst rather than a document generator:

- **Discovers before documenting.** For a request like *"I want to build an app like Airbnb,"* it won't produce a spec on the first message. It identifies the project category (marketplace, SaaS, e-commerce, CRM, ERP, healthcare, etc.) and asks a focused batch of category-specific questions.
- **Flags ambiguity.** Vague terms like "modern," "secure," or "user-friendly" get called out and replaced with measurable requirements.
- **Separates fact from assumption.** Every deliverable distinguishes *Confirmed Requirements*, *Recommendations*, *Assumptions*, and *Future Enhancements* — assumptions are never presented as settled requirements.
- **Generates structured documentation** using defined contracts for SRS, BRD, PRD, user stories, use cases, API specs, and database designs, with consistent ID schemes (`FR-001`, `UC-01`, `A-01`, `R-01`, etc.) for traceability.
- **Recommends architecture with justification** — frontend/backend/database/hosting choices explained in terms of project scale, not popularity.

## Installation

**Claude.ai / Claude Code / Cowork**
1. Download `enterprise-srs-analyst.skill` from the [Releases](../../releases) page (or clone this repo and zip the folder yourself).
2. Upload it via the Skills settings in your Claude client, or drop the file into a chat that supports skill installation.
3. Once installed, the skill triggers automatically when you describe a software project idea or ask for requirements documentation, an SRS/BRD/PRD, user stories, or use cases.

**Manual / API**
Copy the `enterprise-srs-analyst/` folder (containing `SKILL.md`) into wherever your Claude integration loads skills from.

## Example

> **You:** I want to build an app like Airbnb.
>
> **Claude (with this skill):** That's an exciting space to build in — but "like Airbnb" can mean a dozen different products... A few questions to start: Is this a two-sided marketplace or are you the sole host? How do you make money? Do you need real-time calendar sync at launch, or can bookings be simpler?

Only after discovery is complete does the skill generate the full SRS — see [`examples/casa-marketplace-srs.md`](examples/casa-marketplace-srs.md) for a sample end-to-end output.

## Repository structure

```
enterprise-srs-analyst/
├── SKILL.md      # The skill itself: frontmatter + full instruction set
└── README.md     # This file
```

## A note on size

`SKILL.md` is intentionally large (~6,700 lines) — it was built to explore the upper bound of how much domain knowledge, questioning strategy, and document-contract detail can be encoded in a single skill file. It works well, but most of that length is repeated reinforcement of a small set of core principles (measurable requirements, discovery-before-documentation, fact/assumption separation) rather than distinct new behavior. A leaner version — core principles and contracts in `SKILL.md`, with domain-specific question sets and full document contracts split into `references/` — is planned and would preserve the same behavior with a much smaller context footprint per invocation.

## License

Add your preferred license here (e.g. MIT) before publishing.
