# Open Agent Command Interface Specification

Version 0.1

## 1. Status

This document is a draft specification.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14,
RFC 2119, and RFC 8174 when, and only when, they appear in all capitals.

## 2. Introduction

Open ACI defines a standard interface for command-line applications that are
used by autonomous agents. It specifies runtime behavior, discovery endpoints,
structured input, structured output, diagnostics, and follow-up actions.

Open ACI does not replace ordinary human CLI design. It adds an agent-native
contract beside the human interface.

## 3. Design Principles

Open ACI is intentionally small and opinionated.

**One entrypoint.** Agent Mode is always selected with `--agent`. Aliases are
allowed, but `--agent` is the portable contract.

**One machine channel.** In Agent Mode, stdout is the channel for machine
payloads, including errors. Stderr is reserved for diagnostics that are not
required to parse the result.

**One envelope.** Agent Mode returns a single JSON object for each command
result. The object is either a Success Envelope or an Error Envelope.

**No terminal assumptions.** Agent Mode does not assume a TTY, a browser, a
pager, colors, cursor control, or interactive input.

**Commands teach continuation.** A command result should tell an agent the next
safe command when a good next step is known.

**Human legibility without prose mode.** Agent Mode stays machine-first, but an
Envelope may include a short `summary` that clients can display to a human.
`data` remains the authoritative result.

**Mutable guidance is discovered.** Skills, workflow guidance, and access URLs
change faster than CLI binaries. Agent Mode should expose commands that resolve
current references instead of making compiled-in guidance authoritative.

## 4. Relationship to OpenCLI

OpenCLI describes the syntax and invocation surface of a CLI: commands,
arguments, options, arity, examples, and exit codes.

Open ACI describes the operational contract an agent needs after invocation:

- how to enter agent mode;
- how to discover capabilities;
- how to check runtime readiness;
- how outputs and errors are shaped;
- how to pass structured inputs;
- how to identify safe next actions;
- how to discover and install agent skills.

A CLI MAY implement both OpenCLI and Open ACI. When both are present, OpenCLI is
the command grammar and Open ACI is the machine execution contract.

## 5. Terminology

**CLI** means a command-line application.

**Agent** means software that invokes a CLI programmatically and may decide
subsequent actions from the CLI output.

**Agent Mode** means the CLI behavior selected for agent callers.

**Envelope** means the top-level JSON object returned by a command in Agent
Mode.

**Manifest** means the CLI-level discovery document returned by the CLI.

**Context** means a resource-level or command-level operating guide returned by
the CLI.

**Next Action** means a structured follow-up command suggested by the CLI.

**Summary** means optional, human-display text included in an Envelope.

**Skill** means an external instruction package that teaches an agent a
workflow. Skills are referenced, not embedded, by Open ACI.

**Skill Reference** means a stable identifier, selector, or install instruction
that allows an agent to resolve a Skill.

## 6. Conformance

An Open ACI implementation MUST satisfy the Core profile. Implementations MAY
also satisfy Discovery, Structured Input, and Skills profiles.

### 6.1 Core Profile

A Core implementation MUST:

- expose Agent Mode through a global `--agent` flag;
- emit JSON envelopes in Agent Mode;
- emit JSON error envelopes in Agent Mode;
- suppress interactive terminal behavior in Agent Mode;
- preserve ordinary human CLI behavior outside Agent Mode.

### 6.2 Discovery Profile

A Discovery implementation MUST expose `agent doctor`, `agent manifest`, and
context commands.

### 6.3 Structured Input Profile

A Structured Input implementation MUST support `--input-json <json|@file|->`
for commands with structured request bodies.

### 6.4 Skills Profile

A Skills implementation MUST expose `agent skills list` and SHOULD expose
`agent skills install`.

## 7. Agent Mode

A CLI implementing Open ACI MUST expose a global `--agent` flag. The portable
spelling is:

```sh
cli --agent <command>
```

Aliases MAY exist, but they do not satisfy this requirement unless `--agent`
also exists.

In Agent Mode, a CLI MUST:

- emit machine-readable JSON;
- disable prompts unless the command explicitly declares itself interactive and
  the agent has opted in;
- disable pagers, progress bars, spinners, animations, and browser launches;
- avoid ANSI escape sequences unless explicitly requested;
- avoid writing machine-critical data only to stderr;
- redact secrets in stdout, stderr, logs, warnings, and errors;
- emit an Envelope for successful commands;
- emit an Error Envelope for failures.

In Agent Mode, a CLI MUST write the Envelope or Error Envelope to stdout. Stderr
MAY contain diagnostics, but agents MUST be able to decide from stdout alone.

In Agent Mode, a CLI SHOULD include `next_actions` whenever there is a useful,
safe follow-up command.

Agent Mode MUST NOT change the semantics of the command being run. It changes
presentation, diagnostics, and machine affordances.

### 7.1 Human Display and Interruptibility

Agent Mode is a machine contract. Ordinary human CLI mode remains appropriate
when a person is exploring, choosing between ambiguous actions, or directly
supervising side effects. Agent Mode is appropriate when an agent, script,
orchestrator, or UI wrapper needs stable output, structured errors, and
continuation data.

A client that exposes Agent Mode to a human SHOULD render `summary`, `warnings`,
and `next_actions` rather than raw JSON by default. The `summary` field is
display text only. Consumers MUST NOT parse it for command state.

For long-running commands, implementations SHOULD make continuation explicit
with `next_actions` such as `watch`, `cancel`, `get`, or `logs` when those
operations exist.

If a command can be safely interrupted after it starts, the Envelope SHOULD
include `meta.interruptible: true`. If the operation has already created a
server-side resource, interruption SHOULD NOT hide that resource; the Envelope
or Error Envelope SHOULD include enough `data`, `error`, `meta`, or
`next_actions` information for the agent to inspect or cancel it.

When Agent Mode receives SIGINT and can still emit JSON, it SHOULD return an
Error Envelope with `error.code` set to `interrupted`.

## 8. Output Envelope

Every successful Agent Mode command MUST return one JSON object.

Required fields:

```json
{
  "aci": "0.1",
  "ok": true,
  "resource": "runs",
  "operation": "get",
  "summary": "Run run_123 completed.",
  "data": {},
  "warnings": [],
  "next_actions": []
}
```

Field semantics:

- `aci` is the Open ACI version implemented by the output.
- `ok` is `true` for success.
- `resource` identifies the resource namespace, if one exists.
- `operation` identifies the operation performed.
- `summary` is optional, human-display text. It MUST NOT be the only source of
  command state.
- `data` contains command-specific output.
- `warnings` contains non-fatal issues.
- `next_actions` contains suggested follow-up commands.

Implementations MAY include additional information under `meta`.
Implementations MUST NOT add arbitrary top-level fields. Extension fields, if
needed, MUST be named with the `x_` prefix. Consumers MUST ignore unknown
`x_` fields.

## 9. Error Envelope

Every failed Agent Mode command MUST return one JSON object when the CLI can
detect `--agent` in the invocation.

```json
{
  "aci": "0.1",
  "ok": false,
  "resource": "runs",
  "operation": "get",
  "summary": "Authentication is required before reading runs.",
  "error": {
    "code": "not_authenticated",
    "message": "Not authenticated.",
    "remedy": "Run cli login or set CLI_API_KEY.",
    "retryable": false
  },
  "warnings": [],
  "next_actions": []
}
```

The `error` object MUST include `code` and `message`. It SHOULD include
`remedy` and `retryable`.

The `summary` field MAY be included for human display. Consumers MUST use the
`error` object, not `summary`, to classify the failure.

Error codes SHOULD be stable. Error messages MAY change.

The Error Envelope MUST be written to stdout. The process SHOULD still exit
with a non-zero status according to the CLI's existing exit-code conventions.

## 10. Next Actions

A Next Action is a structured command the agent may run next.

```json
{
  "id": "watch",
  "label": "Watch run",
  "description": "Wait until the run reaches a terminal state.",
  "argv": ["cli", "--agent", "runs", "watch", "run_123"],
  "safe": true,
  "primary": true,
  "requires_confirmation": false
}
```

Required fields:

- `id`
- `label`
- `argv`
- `safe`

Rules:

- `argv` MUST be an array of strings.
- `argv` is the canonical executable representation.
- A Next Action MUST NOT rely on shell parsing.
- At most one action SHOULD set `primary: true`.
- Destructive actions MUST set `safe: false`.
- Mutating actions SHOULD set `requires_confirmation: true` unless the command
  is explicitly safe or reversible.

## 11. Agent Manifest

A CLI implementing the Discovery profile MUST expose:

```sh
cli --agent agent manifest
```

The manifest MUST be available without authentication unless the CLI itself
cannot start without authentication.

Example:

```json
{
  "aci": "0.1",
  "name": "example",
  "version": "1.2.3",
  "agent_mode": {
    "argv": ["example", "--agent"]
  },
  "global_flags": {
    "agent": "--agent",
    "input_json": "--input-json"
  },
  "resources": [
    {
      "name": "runs",
      "commands": ["list", "get", "launch", "watch", "context"],
      "context_argv": ["example", "--agent", "runs", "context"]
    }
  ],
  "doctor_argv": ["example", "--agent", "agent", "doctor"],
  "skills": {
    "list_argv": ["example", "--agent", "agent", "skills", "list"],
    "install_argv": ["example", "--agent", "agent", "skills", "install"]
  }
}
```

## 12. Doctor

A CLI implementing the Discovery profile MUST expose:

```sh
cli --agent agent doctor
```

Doctor reports whether the CLI is usable in the current runtime.

Doctor SHOULD check:

- CLI version;
- authentication state;
- config source;
- API endpoint or target environment;
- network/API connectivity when credentials are available;
- skills installation state when the Skills profile is implemented;
- whether Agent Mode behavior is active.

Doctor MUST NOT require credentials to report missing credentials.

## 13. Context

A CLI implementing the Discovery profile SHOULD expose context commands for
resource-oriented CLIs.

Canonical form:

```sh
cli --agent <resource> context
```

Context SHOULD include:

- resource description;
- identifier shape;
- command coverage;
- relationships to other resources;
- common workflows;
- relevant skills;
- pitfalls;
- safe starting commands.

Context SHOULD NOT embed full skill bodies. It SHOULD reference skills by
stable IDs and install commands.

## 14. Structured Input

A CLI implementing the Structured Input profile MUST support:

```sh
cli --agent <command> --input-json '{"field":"value"}'
cli --agent <command> --input-json @request.json
cli --agent <command> --input-json -
```

Input MUST be a JSON object unless the command explicitly accepts an array.

Precedence:

1. direct flags and positional arguments;
2. `--input-json`;
3. command defaults.

If a field is provided both by flag and by `--input-json`, the direct flag MUST
win unless the CLI reports a conflict.

## 15. Skills

A CLI implementing the Skills profile MUST expose:

```sh
cli --agent agent skills list
```

It SHOULD expose:

```sh
cli --agent agent skills install [selector]
```

Skill IDs SHOULD be stable and SHOULD use namespace form:

```text
<namespace>/<skill-name>
```

Examples:

```text
runs/launch-run
simulations/get-results
onboarding/onboard
```

The CLI MAY install skills by delegating to an external installer. If it does,
Agent Mode output MUST report the command attempted, whether it succeeded, and
the remediation for failures.

Skill access MUST be resolvable through Agent Mode commands, not only through
static data compiled into the binary. A binary SHOULD NOT package a skill body,
repository URL, registry URL, or download URL as the authoritative source for
accessing a skill.

If a CLI ships default skill references, those references are bootstrap hints.
They SHOULD be refreshable through configuration, discovery, or an external
installer without requiring a CLI release. Agent Mode output SHOULD identify
the source used to resolve a skill when that source affects installation or
trust decisions.

## 16. Security and Safety

An Open ACI implementation MUST NOT expose secrets in envelopes, warnings,
errors, logs, or next actions.

An implementation MUST distinguish safe and destructive next actions.

An implementation SHOULD make discovery commands available without credentials
so agents can learn the CLI before mutating anything.

An implementation SHOULD avoid network calls in `agent manifest` and context
commands. `agent doctor` MAY call the network because runtime health is its
purpose.

## 17. Compatibility

The `aci` field identifies the Open ACI version used by an output document.

Within a minor version:

- required fields MUST NOT be removed;
- field meanings MUST NOT be changed incompatibly;
- new optional top-level fields MUST NOT be added except through `meta` or
  `x_` extension fields;
- new warning and error codes MAY be added.

Consumers MUST ignore unknown `x_` fields and unknown members under `meta`.

## 18. Non-Goals

Open ACI does not define:

- a transport protocol;
- a local server;
- an MCP server;
- a shell;
- a package manager;
- a universal exit-code taxonomy;
- a skill file format;
- the human UX of the CLI.
