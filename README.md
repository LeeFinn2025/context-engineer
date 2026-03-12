# context-engineer

A skill for building and maintaining structured Context repositories that turn fragmented business knowledge into reusable, AI-readable context.

## What It Does

- Bootstraps a new context repository from user interviews
- Ingests raw notes and routes them into the right knowledge layer
- Maintains index files and repository structure
- Suggests lifecycle transitions across drafts, workspace, and context
- Diagnoses repository health and coverage

## Repository Structure

```text
.
├── SKILL.md
└── references/
    ├── bootstrap-guide.md
    ├── templates.md
    └── tool-compat.md
```

## Core Model

```text
drafts/ -> workspace/ -> context/
```

The skill treats context as an engineered knowledge system: ideas begin as drafts, active work lives in workspace, and confirmed knowledge settles into context.

## Files

- `SKILL.md`: main skill definition and operating principles
- `references/bootstrap-guide.md`: bootstrap flow and scaffolding guidance
- `references/templates.md`: document templates for common content types
- `references/tool-compat.md`: compatibility notes for Claude Code, Cursor, Windsurf, and related tools
