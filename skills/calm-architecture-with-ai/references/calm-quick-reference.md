# CALM quick reference

Shapes below follow the CALM 1.3 release schema. A complete, schema-checked example is in `../examples/order-system.architecture.json`. When in doubt, run `calm validate` rather than trusting this page or a model's memory.

## Architecture file skeleton

```json
{
    "$schema": "https://calm.finos.org/release/1.3/meta/calm.json",
    "unique-id": "my-system",
    "name": "My System",
    "description": "One or two sentences on what the system is for",
    "nodes": [],
    "relationships": []
}
```

Optional top-level: `flows`, `controls`, `metadata`, `adrs`.

## Node

Required: `unique-id`, `node-type`, `name`, `description`.
Optional: `interfaces`, `controls`, `metadata`, `details` (`detailed-architecture` or `required-pattern`).

Standard `node-type` values: `actor`, `ecosystem`, `system`, `service`, `database`, `network`, `ldap`, `webclient`, `data-asset`. Custom strings are allowed by the schema but are not understood by shared tooling unless your team agrees on them.

```json
{
    "unique-id": "order-service",
    "node-type": "service",
    "name": "Order Service",
    "description": "Validates orders, stores them and publishes order events"
}
```

## Relationships

Required: `unique-id`, `relationship-type` with exactly one of the keys below.
Optional: `description`, `protocol`, `controls`, `metadata`.

`protocol` enum: `HTTP`, `HTTPS`, `FTP`, `SFTP`, `JDBC`, `WebSocket`, `SocketIO`, `LDAP`, `AMQP`, `TLS`, `mTLS`, `TCP`.

Write `description` as intent plus direction, without repeating node names: "Publishes new trade events to", "Reads positions from".

| Type | Use for | Shape |
|---|---|---|
| `interacts` | a person or external actor using nodes | `{"actor": "customer", "nodes": ["order-web"]}` |
| `connects` | node-to-node communication | `{"source": {"node": "a", "interfaces": ["a-api"]}, "destination": {"node": "b"}}` (interfaces optional, must exist on that node) |
| `composed-of` | logical boundary (system made of parts) | `{"container": "order-system", "nodes": ["a", "b"]}` |
| `deployed-in` | runtime containment (service in a cluster) | `{"container": "k8s-cluster", "nodes": ["a", "b"]}` |
| `options` | decision points in patterns | see the FINOS pattern docs |

## Flow

Required: `unique-id`, `name`, `description`, `transitions` (at least one).
Each transition: `relationship-unique-id` (must already exist), `sequence-number`, `description`, optional `direction` (`source-to-destination` default, or `destination-to-source` for replies).

Flows never create connections. If a step has no relationship to walk, add the relationship first.

```json
{
    "unique-id": "place-order-flow",
    "name": "Place order",
    "description": "Customer submits an order and it is stored",
    "transitions": [
        { "relationship-unique-id": "customer-uses-order-web", "sequence-number": 1, "description": "Customer submits the order form" },
        { "relationship-unique-id": "order-web-calls-order-service", "sequence-number": 2, "description": "Web client posts the order" }
    ]
}
```

## Interface (on a node)

Each interface is exactly one of:

- **Flexible** (`interface-type`): `unique-id` plus any properties.
  `{"unique-id": "order-service-api", "protocol": "HTTPS", "port": 8443, "path": "/api/orders", "methods": ["GET", "POST"]}`
- **Modular** (`interface-definition`): only `unique-id`, `definition-url`, `config`. The config must match the schema at the URL. Do not mix host/port fields into this form.

## Controls

Allowed on the architecture, nodes, relationships and flows. Control names: letters, digits, hyphens only.

```json
"controls": {
    "encryption-at-rest": {
        "description": "Data stores encrypt data at rest",
        "requirements": [
            {
                "requirement-url": "https://your-org.example/standards/encryption-at-rest.json",
                "config": { "algorithm": "AES-256" }
            }
        ]
    }
}
```

Each requirement: `requirement-url` plus exactly one of `config` (inline) or `config-url` (external). Use your organisation's real requirement URLs; invented ones are the most common AI error here.

## Metadata

Object or array of objects, free-form. Typical architecture-level fields: `version`, `owner`, `data-classification`, `status`.

## CLI cheatsheet

```sh
calm init-ai -p claude            # or copilot, codex, kiro, bob, opencode
calm validate -a arch.json -f pretty
calm validate -a arch.json --strict -f junit -o calm-results.xml   # CI
calm validate -p pattern.json -a arch.json                         # against a pattern
calm generate -p pattern.json -o arch.json                         # scaffold from a pattern
calm docify -a arch.json -o docs/html                              # docs website
calm docify -a arch.json -o sad.md -t solution-architecture.md     # one Markdown doc from a template
calm template -a arch.json -o out/ --bundle my-bundle/             # any output from Handlebars
# add -u url-mapping.json to any of these to resolve unpublished URLs to local files
```
