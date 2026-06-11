# Plugins: Authoring

A Cefas DB plugin is a Go type that implements one of the plugin contracts and registers itself during package initialization.

## Pick the plugin kind

| Kind | Use it when |
| --- | --- |
| Index | You maintain searchable state and return candidate item IDs. |
| Distance | You evaluate two typed values and return a numeric distance. |
| Estimator | You observe values and return approximate aggregate answers. |
| Audience | You compose selection, reach, dedup, frequency cap, and aggregation workflows. |

## Minimal distance plugin

```go
package mydistance

import (
  "github.com/osvaldoandrade/cefas/pkg/core/model"
  "github.com/osvaldoandrade/cefas/pkg/plugin"
)

type Op struct{}

func (Op) Manifest() plugin.Manifest {
  return plugin.Manifest{
    Name: "mydistance",
    Kind: plugin.KindDistance,
    Version: "1",
    Description: "example distance operator",
  }
}

func (Op) Name() string { return "mydistance" }

func (Op) Supports(a, b model.AttrType) bool {
  return a == model.AttrS && b == model.AttrS
}

func (Op) Eval(a, b model.AttributeValue) (float64, error) {
  return 0, nil
}

func init() {
  plugin.Default.MustRegister(Op{})
}
```

## Index configuration

Index plugins receive an opaque JSON config. Decode it into a typed config and validate it before building state.

```go
type Config struct {
  Field string `json:"field"`
  K     int    `json:"k,omitempty"`
}
```

Every index plugin should reject missing required fields with a clear error. Defaults should be explicit and tested.

## Per-index state

Index plugins usually maintain state per `(table, indexName)` descriptor. Use a stable key such as `table + "/" + name` and guard state with a mutex or another concurrency primitive.

## Tests

Use `pkg/plugin/testharness` instead of booting a full server. A plugin unit test should seed model items, build the plugin state, and assert query or estimate behavior directly.

## Wire the plugin into the server

Add a blank import in `pkg/plugin/builtins/builtins.go`.

```go
import (
  _ "github.com/osvaldoandrade/cefas/pkg/plugin/mydistance"
)
```

After rebuilding `cefas-server`, the CLI can show it:

```sh
cefas list-plugins
cefas describe-plugin --name mydistance
```

## Boundary checklist

- Do not import `internal/*`.
- Do not import API handlers.
- Do not import the SQL executor.
- Put shared types in `pkg/core`.
- Add unit tests for manifest validation, configuration, and core behavior.
