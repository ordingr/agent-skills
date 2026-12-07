# Source notes

## Where this skill comes from

- Video: "CALM Practitioner: Using the CALM AI Assistant to Build an Architecture" (JimCodesAI, March 2026), https://www.youtube.com/watch?v=N6PC1gWLs8w . A 35-minute walkthrough of the FINOS CALM practitioner tutorial using GitHub Copilot's CALM agent mode on the FINOS TraderX sample app.
- FINOS CALM documentation and tooling (finos/architecture-as-code, checked December 2026): the "Build a CALM Architecture" tutorial and its key takeaways, the CLI instructions, and the `calm-ai` node, relationship, flow, interface, control and metadata guides.
- The example in `examples/` was checked against the CALM JSON schema and for internal references (every relationship, interface and flow points at something that exists).

## What the video gets right

- Start from business context, then enrich from the code.
- Constrain prompts to the given source and give the model an "unable to find" answer.
- Ask for a proposal, review it, then apply.
- Validate after changes and commit each step as a baseline.
- Notice and fix what the model missed (the trader actor, who starts and ends each flow).
- Split REST and WebSocket interfaces into separate passes.
- Replace AI-filled control values with real company specifications.
- Start a fresh chat when the context window fills.
- Generate docs from the model instead of drawing them.

## Where the video is weak or out of date

- **Trusting "validated".** In the video the assistant once edited the file without running validation, and it was caught only by eye. The skill makes running `calm validate` yourself, and reading its output, part of every step.
- **Warnings pass silently.** `calm validate` exits successfully on warnings. The video never mentions `--strict` or CI; the skill adds both.
- **Schema-valid is not correct.** CALM accepts any string as a node type, so invented types such as `message-broker` or `data-store` (which the tutorial's own AI run produced) validate but drift from the standard set. The skill asks for standard types and consistent typing.
- **Schema version.** The tutorial pins release 1.2; current tooling targets 1.3. Pin the version your CLI supports and change it deliberately.
- **Broad permission grant.** The video allows the assistant to run the validate command without prompting. Fine for that exact command; the skill warns against widening it to general shell access.
- **AI as author.** The video records the copilot as part of the "created by" metadata. Name the accountable team instead.
- **Placeholder controls.** The video points this out but still commits the AI-filled control. The skill says to mark placeholders clearly and block them with `--strict`.
- **Scope.** The video does not cover patterns, standards, `calm generate`, URL mapping for unpublished references, or the official code-to-CALM discovery skill. The skill points to them briefly.
- **Transcript quality.** The auto-captions mangle "CALM" ("comm", "com", "comb"). The command shown in setup is `calm init-ai -p copilot`.
