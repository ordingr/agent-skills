# Prompt library

Copy, then replace the `<...>` parts. Every prompt names its source, its output shape, and what to do when the source is silent. Run one at a time and review the answer before the next.

## Phase 1: baseline

**Minimal file**
```text
Create a minimal CALM architecture file called <name>.architecture.json with no nodes or
relationships, using the $schema for CALM release <1.3>. Then run calm validate on it and
show me the output.
```

**Candidate nodes**
```text
Identify candidate CALM nodes for <an event-driven | a request/response | ...> architecture
from the business design below. Use only information found in the business design. Use the
standard CALM node types (actor, system, service, database, webclient, data-asset, network,
ldap, ecosystem) and tell me if something does not fit any of them. List each node with its
unique-id, type and a one-line description. Do not edit any file.

<paste the business context section>
```

**Candidate relationships**
```text
What relationships are found in the business design? For each, give source, destination,
direction, the CALM relationship type (interacts for people, connects for components) and a
description that states intent and direction. Use only the business design. Do not edit any file.
```

**Apply**
```text
Update <file> with the approved nodes and relationships. Then run
calm validate -a <file> -f pretty and paste the full output.
```

**Fix a missing actor**
```text
Add a node "<role>" of type actor and an interacts relationship from it to <node>. Show me
the JSON first; I want to review and approve it before the file changes.
```

**Flows**
```text
List candidate CALM flows described in the Business Workflows section. For each flow, list the
transitions in order, each pointing at an existing relationship unique-id. If a step needs a
relationship that does not exist, say so instead of inventing one. Make sure each flow starts with
the person who triggers it and ends with whoever receives the result. Do not edit any file.
```

## Phase 2: codebase

**Scope**
```text
List only the nodes in <file> whose node-type is service.
```

**Endpoints**
```text
For each service listed, find its endpoints in the codebase. For each endpoint give description,
path, method and port, and the file where you found it. If you cannot find endpoint information
for a service, answer "unable to find endpoint information" for that service. Do not guess.
```

**Interfaces, one protocol at a time**
```text
For every service except <websocket/messaging services>, propose CALM interface definitions for
the REST endpoints you found. Show the proposal only; I want to review and approve it.
```

## Phase 3: controls, metadata, boundary

**Controls**
```text
Add architecture-level controls:
- <control-name>: <description>, requirement-url <your real URL>, config <your real values>
Use exactly these URLs and values. If anything is missing, stop and ask me instead of filling it in.
Show the JSON first.
```

**Metadata**
```text
Add architecture-level metadata: version <x.y.z>, owner <team>, data-classification <level>.
```

**Boundary**
```text
Add a node "<system-id>" of type system and a composed-of relationship with it as the container
and every node except <external actors and shared services> inside it. Show the JSON first.
```

## Review helpers

```text
Show me a diff of the change you are about to make to <file>. Do not apply it yet.
```

```text
Check <file> against the business design: list any business workflow step that has no matching
flow transition, and any node that no flow uses.
```

```text
List every value in <file> that you filled in without a source in the business design or the
codebase.
```
