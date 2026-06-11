# Plugins: Core Boundaries

Cefas DB keeps plugin code away from engine internals. This is enforced by tests, not convention.

```mermaid
flowchart LR
  Server[pkg/api and internal packages] --> Core[pkg/core]
  Server --> Plugin[pkg/plugin]
  Plugin --> Core
  Core -. forbidden .-> Plugin
  Core -. forbidden .-> Server
  Plugin -. forbidden .-> Server
```

## Core packages

Core packages define stable concepts:

| Concept | Package |
| --- | --- |
| Model aliases and item types | `pkg/core/model` |
| Conditions | `pkg/core/condition` |
| TTL service | `pkg/core/ttl` |
| Change streams | `pkg/core/stream` |
| Index lifecycle | `pkg/core/index` |
| Query planner and top-k | `pkg/core/query` |

Core code does not import concrete plugin packages.

## Plugin packages

Plugin packages live under `pkg/plugin/<name>`. They can depend on core packages and shared helpers under `pkg/plugin/internal`, but they must not import `internal/storage`, `pkg/api`, `pkg/client`, or the SQL executor directly.

The server wires built-in plugins through blank imports in `pkg/plugin/builtins`.

## Boundary tests

Run:

```sh
go test ./pkg/core/... -run CoreHasNoEngineImports
go test ./pkg/plugin/... -run PluginHasNoEngineImports
```

These tests parse imports and fail if a package crosses the boundary. That makes the architecture reviewable in CI.

## Practical rule

If a plugin needs a capability from the engine, do not import the engine. Add a small interface or data type to `pkg/core`, make the engine implement it, and keep the plugin dependent only on that core contract.
