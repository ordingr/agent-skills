---
name: calm-architecture-with-ai
description: Build, extend and document a FINOS CALM (Common Architecture Language Model) architecture-as-code file with an AI assistant, using a review-then-apply loop with schema validation and git checkpoints. Use when the user wants to model a system in CALM, turn business context or a codebase into a CALM architecture JSON, add nodes, relationships, flows, interfaces, controls or metadata to an existing `*.architecture.json`, run `calm validate`, or generate architecture docs with `calm docify` / `calm template`. Also use when the user mentions "architecture as code", "CALM file", "calm init-ai", or the FINOS TraderX tutorial.
---

# CALM architecture with an AI assistant

CALM is a FINOS open standard that describes a system as JSON: **nodes** (the boxes), **relationships** (the lines), **flows** (business processes that walk the relationships), plus **interfaces**, **controls** (non-functional requirements) and **metadata**. Because it is JSON with a published schema, an AI assistant can draft it fast, the `calm` CLI can validate it, and one file can render many views (docs site, Markdown, diagrams).

The danger is the same as with any generated code: the model invents components, guesses values, and skips checks. This skill is a workflow that keeps the architect in charge.

## The core loop (use it for every change)

1. **Scope the ask.** One kind of change per step (nodes, then relationships, then flows, then interfaces, then controls, then metadata). Name the exact source: "the Business Workflows section of `business-context.md`", "the code under `trade-service/`".
2. **Propose, don't write.** Ask for the change as a list or JSON fragment and say "do not edit the file yet, I want to review it first". Read it against the source.
3. **Fix gaps by hand or by a precise follow-up prompt.** Missing actors and wrong flow start points are the usual misses.
4. **Apply.** Only after approval: "update `<file>` with the approved changes".
5. **Validate yourself.** Run `calm validate -a <file> -f pretty`. Do not trust the assistant's "validated successfully"; check the command actually ran and read the output. Fix every error. Treat warnings as work to do (see Validation).
6. **Checkpoint.** Commit with a message that names the step ("calm: add business flows"). Small commits make AI edits easy to diff and revert.

If you are the agent doing the work, follow the same loop: show the proposal, wait for approval when a human is in the loop, apply, run validation, report the real output.

## Setup

- Install the CLI: `npm install -g @finos/calm-cli` (or `brew install calm-cli`). Run `calm` with no arguments to see commands.
- Optional but useful: the **CALM Tools** VS Code extension (preview, inline validation, graph views).
- Add CALM-aware prompts for your assistant in the repo: `calm init-ai -p <provider>` where provider is `copilot`, `claude`, `codex`, `kiro`, `bob` or `opencode`. Commit what it generates so the whole team gets the same guidance.
- Keep the architecture in git from the first file.
- Pin the schema version. Use the `$schema` the installed CLI supports (current release is `https://calm.finos.org/release/1.3/meta/calm.json`; the 2025-2026 practitioner tutorial still shows 1.2). Upgrade deliberately, not because a model picked a different URL.

## Phase 1: baseline from business context

Start from what the system must do, not from the code.

1. Create a minimal file: `unique-id`, `name`, `description`, empty `nodes` and `relationships`, and `$schema`. Validate it.
2. Ask for **candidate nodes** with type and one-line description, "using only information found in the business design". That sentence is the single most useful anti-hallucination guard.
3. Ask for **candidate relationships** found in the business design, with direction.
4. Review. Check especially:
   - Every human role is an `actor` node (the video's run missed the trader; the tutorial's run found it). Actors connect with `interacts`.
   - Node types come from the standard list where one fits: `actor`, `ecosystem`, `system`, `service`, `database`, `network`, `ldap`, `webclient`, `data-asset`. The schema accepts any string, so `message-broker` or `data-store` will validate but downstream tools and patterns may not understand them. Prefer a standard type and put the detail in `description` or `metadata`, unless your organisation has agreed custom types.
   - The same thing is typed the same way each time (a web UI is a `webclient`, not sometimes `service` and sometimes `system`).
5. Apply, validate, commit ("calm: baseline nodes and relationships").
6. Ask for **candidate flows** from the business workflows. Flows may only reference relationships that already exist, so add any missing relationship first. Check who starts each flow (a person, not the UI) and who receives the outcome. Apply, validate, commit.

## Phase 2: enrich from the codebase

1. Ask the assistant to list only the `service` nodes, so the next prompt has a fixed scope.
2. For each service, extract endpoints from the code (path, method, port, description) and add: "If you cannot find endpoint information for a service in the code, answer 'unable to find endpoint information'." Never let it fill gaps from general knowledge.
3. Split by protocol. Handle REST in one pass and WebSocket or messaging in another; mixed batches produce mixed-quality interfaces.
4. Propose, review, apply, validate, commit ("calm: add service interfaces").
5. For a legacy or unfamiliar codebase, the official `calm-architecture-discovery` skill (FINOS docs) drafts a whole model from source. Treat its output as an 80 to 90 percent draft and run it through this same review loop.

## Phase 3: controls, metadata, boundary

- **Controls** (encryption in transit, at rest, access control, audit): give the assistant your real requirement URLs and config. Each requirement needs a `requirement-url` and exactly one of `config` or `config-url`; control names use letters, digits and hyphens only. If you do not have real values yet, mark them clearly as placeholders. The assistant will happily invent plausible-looking URLs and settings; those must never reach a reviewed baseline.
- **Metadata** at architecture level: name, owner/team, version, data classification. Do not record an AI tool as the author or owner; name the accountable team.
- **System boundary**: add a `system` node and a `composed-of` relationship listing the nodes inside it. External actors and shared directories stay outside. Check the preview: everything in the box should belong to the system.
- Validate and commit after each.

## Phase 4: documentation from the same file

- Website: `calm docify -a <file> -o docs/html`, then `npm install && npm start` in the output folder (or `npm run build` for static HTML).
- Single Markdown document from a Handlebars template: `calm docify -a <file> -o <out>.md -t <template>.md`. Keep templates versioned next to the model.
- Arbitrary outputs (reports, configs): `calm template -a <file> -o <out> --bundle <dir>`.
- Mermaid diagrams render as code blocks unless you pass `--export-diagrams svg|png`, which needs a local Chrome or Edge.
- Never hand-edit generated docs. Change the model and regenerate.

## Validation that actually protects you

- `calm validate -a <file>` checks structure and Spectral rules; `-p <pattern>` with `-a` also checks the architecture against a pattern.
- Warnings do not fail the command. Use `--strict` in CI so placeholders and lint warnings block a merge.
- In CI: `calm validate -a <file> --strict -f junit -o calm-results.xml`.
- Schema-valid is not the same as correct. Review the graph preview and each flow against the business source.
- If references point at URLs that are not published yet (internal standards, controls), use `-u url-mapping.json` to map them to local files instead of weakening validation.

## Working with the assistant

- **Prompt precision:** source section + exact output shape + "use only this source" + an explicit "unable to find" escape.
- **Review gate:** "show the proposal, I want to review and approve changes" before any write. Ask for a diff or JSON fragment.
- **Fresh context:** start a new chat session when the context fills up. The file and git history carry the state; the chat does not need to.
- **Expect variation:** models are nondeterministic. Names and wording will differ run to run; settle naming conventions early (kebab-case `unique-id`s, relationship descriptions that state intent and direction, such as "Publishes new trade events to").
- **Tool permissions:** allow-list only the exact `calm validate` command line for the workspace, not shell access in general.
- **Secrets and internal data:** a CALM file is meant to be shared. Do not put credentials, internal hostnames you would not publish, or personal data in it.

## References

- `references/calm-quick-reference.md`: minimal valid shapes for nodes, each relationship type, flows, interfaces, controls and metadata, plus a starter file.
- `references/prompt-library.md`: copy-ready prompts for each phase.
- `references/source-notes.md`: where this guidance came from and where the source video was weak.
