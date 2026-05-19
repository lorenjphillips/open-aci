# Open ACI

Open ACI is the **Open Agent Command Interface**: a specification for making
command-line interfaces safe, discoverable, and useful when the caller is an
autonomous coding agent rather than a human at a terminal.

Open ACI is complementary to [OpenCLI](https://opencli.org/). OpenCLI describes
how a CLI is invoked. Open ACI describes how a CLI behaves when an agent invokes
it: non-interactive execution, structured outputs, runtime diagnostics,
capability discovery, resource context, and next actions.

## Core Position

Open ACI has one mandatory entrypoint:

```sh
cli --agent <command>
```

The spelling `--agent` is part of the standard. A CLI may expose aliases, but
an Open ACI conforming CLI must support `--agent`.

## When to Use Agent Mode

Use ordinary CLI mode when a human is exploring, choosing between ambiguous
actions, or directly supervising side effects. Use Agent Mode when a coding
agent, script, orchestrator, or UI wrapper needs stable JSON, structured
errors, resource context, and suggested next commands.

Humans should not need to inspect raw Agent Mode JSON. A client can render the
envelope's `summary`, `warnings`, and `next_actions` while preserving the full
machine contract for the agent.

## Status

Draft proposal, version `0.1`.

## Documents

- [Specification](SPEC.md)
- [Core JSON Schema](schemas/open-aci-0.1.schema.json)
- [Coval Example](examples/coval-agent-mode.json)

## Design Questions for CLI Authors

Before implementing Open ACI, answer these questions:

1. What does "agent mode" disable: prompts, pagers, browser launches, spinners,
   colors, animations, background retries, or all of the above?
2. Which outputs are stable contracts, and which are human presentation only?
3. Which commands can be discovered without authentication or network access?
4. What should an agent run first to determine whether the CLI is usable?
5. Which commands mutate state, and how should agents preview or confirm them?
6. Which command results naturally imply a next action?
7. Which resources deserve context, and which workflows deserve skills?
8. How are secrets redacted from stdout, stderr, logs, and errors?
9. How does structured input merge with traditional flags and positional args?
10. What compatibility promise applies to envelopes, manifests, and contexts?
11. Which commands need a human-facing `summary`?
12. Which long-running commands can be watched, canceled, or safely interrupted?
13. Which skill references or access URLs must be discovered at runtime instead
    of compiled into the binary?

## Minimal Example

```sh
example --agent agent doctor
example --agent agent manifest
example --agent runs context
example --agent runs launch --input-json @run.json
```

Agent-mode output is always machine-readable:

```json
{
  "aci": "0.1",
  "ok": true,
  "resource": "runs",
  "operation": "launch",
  "summary": "Run run_123 was queued.",
  "data": {
    "id": "run_123",
    "status": "queued"
  },
  "warnings": [],
  "next_actions": [
    {
      "id": "watch",
      "label": "Watch run",
      "argv": ["example", "--agent", "runs", "watch", "run_123"],
      "safe": true,
      "primary": true,
      "requires_confirmation": false
    }
  ]
}
```
