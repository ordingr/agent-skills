# agent-skills

Reusable skills for AI coding agents (Claude Code, GitHub Copilot, Codex and other tools that read `SKILL.md` folders).

Each skill lives in its own folder under `skills/`, with a `SKILL.md` (frontmatter `name` and `description`, then instructions) and optional reference files.

## Skills

| Skill | What it does |
|---|---|
| [calm-architecture-with-ai](skills/calm-architecture-with-ai) | Build, extend and document a FINOS CALM architecture-as-code file with an AI assistant, using a review-then-apply loop and strict validation |

## Using a skill

Copy the skill's folder into your agent's skills directory, for example `.claude/skills/` for Claude Code, `.github/skills/` for Copilot, or `.agents/skills/`. Each skill's own README has details.

## License

MIT, see [LICENSE](LICENSE).
