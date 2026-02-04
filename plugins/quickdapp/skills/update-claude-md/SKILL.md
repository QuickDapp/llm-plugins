---
name: update-claude-md
description: Safely update CLAUDE.md while preserving QuickDapp-specific instructions.
---

When updating a QuickDapp project's `CLAUDE.md` file, follow these steps:

## 1. Identify QuickDapp sections

Read the existing `CLAUDE.md` and identify QuickDapp-specific sections. These typically include:

- **Overview** — Project description, variant type, and high-level architecture
- **Documentation** — Links to QuickDapp docs and version-specific references
- **CLI Commands** — Available scripts (`bun run dev`, `bun run build`, `bun run db:push`, etc.)
- **Coding Guidelines** — TypeScript conventions, DrizzleORM patterns, GraphQL schema-first approach, React named exports, `serverConfig`/`clientConfig` usage, Tailwind CSS patterns
- **Web3 sections** (if Web3 variant) — Wallet connection, contract interactions, chain config, transaction handling

## 2. Preserve QuickDapp content

When adding user instructions to `CLAUDE.md`:

- Never remove or modify existing QuickDapp sections unless the user explicitly requests it.
- Add user-specific instructions in a clearly separated section (e.g., under a `## Project-Specific Instructions` heading or similar, matching the existing file's style).
- Maintain the existing formatting style (heading levels, list styles, code block usage).

## 3. Detect and resolve conflicts

Before writing changes, check if the user's requested instructions conflict with existing QuickDapp conventions. Common conflicts include:

- Different styling approach (e.g., CSS modules vs Tailwind)
- Different state management patterns
- Different database access patterns (e.g., raw SQL vs DrizzleORM)
- Different export styles (e.g., default exports vs named exports)
- Different configuration patterns

If a conflict is detected:

1. Flag the conflict to the user, explaining both the QuickDapp convention and the user's request.
2. Ask the user which should take precedence.
3. If the user chooses to override a QuickDapp convention, add a note in `CLAUDE.md` making the override explicit (e.g., "Note: This project uses CSS modules instead of the default Tailwind CSS approach.").

## 4. Write the update

- Apply the changes while preserving all QuickDapp content that isn't being intentionally overridden.
- Ensure the final file is well-structured with clear section separation.
- Do not add redundant content that duplicates existing QuickDapp sections.
