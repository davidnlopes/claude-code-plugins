# Quality gates

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |
| Plugin manifests | `task check:manifests` | `marketplace.json` and every `plugin.json` and `hooks.json` parse as JSON. |
| Shell, YAML and workflows | `task lint:shell lint:yaml lint:actions` | Tracked shell scripts pass shellcheck, tracked YAML passes `yamllint --strict`, and workflows pass actionlint, excluding vendored skills. |
