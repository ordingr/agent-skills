# calm-architecture-with-ai

An agent skill for building and documenting a [FINOS CALM](https://calm.finos.org/) architecture-as-code file with an AI assistant, without letting the assistant invent your architecture.

It turns the workflow from the FINOS CALM practitioner tutorial (and the video walkthrough of it) into a repeatable loop: scope, propose, review, apply, validate, commit. It also fixes the gaps in that material: strict validation in CI, standard node types, pinned schema versions, and no placeholder controls in a reviewed baseline.

## Contents

| File | What it is |
|---|---|
| `SKILL.md` | The skill: when to use it, the review loop, and the four phases (business baseline, codebase enrichment, controls and metadata, docs) |
| `references/calm-quick-reference.md` | Minimal shapes for nodes, relationships, flows, interfaces, controls, metadata, and a CLI cheatsheet |
| `references/prompt-library.md` | Copy-ready prompts for each phase |
| `references/source-notes.md` | Sources, and where the source video was weak or out of date |
| `examples/order-system.architecture.json` | A small, schema-checked CALM 1.3 example |

## Install

Copy this folder into your agent's skills directory, for example:

- Claude Code: `.claude/skills/calm-architecture-with-ai/` (project) or `~/.claude/skills/calm-architecture-with-ai/` (personal)
- GitHub Copilot in VS Code: `.github/skills/calm-architecture-with-ai/`
- Codex and other agents that read `.agents/skills/`: `.agents/skills/calm-architecture-with-ai/`

You also need the CALM CLI: `npm install -g @finos/calm-cli`.

## License

MIT. CALM is a FINOS project licensed under Apache 2.0; this skill is independent and summarises its public documentation in its own words.
