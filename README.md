![agent-scope-diff](docs/images/header.png)

# agent-scope-diff

`agent-scope-diff` is a shell-first CLI for comparing agent manifests, MCP configs, tool-permission snapshots, and related JSON/YAML files. It normalizes common config shapes into a capability snapshot, then prints a compact, risk-focused diff—closer to reviewing access posture than reading a raw structural `git diff`. Use it in local reviews or CI to catch new tools, widened permissions, secret references, MCP servers, and identity or endpoint changes before they ship.

```text
! new permission scope introduced: github.write [high]
! permission widened: notion.read -> notion.write [high]
+ tool added: github.write [high]
+ tool added: gmail.send [high]
+ environment variable added: AWS_ACCESS_KEY_ID [caution]
~ model changed: gpt-4.1 -> gpt-5 [info]
- tool removed: slack.read [info]
7 finding(s): 4 high, 1 caution, 2 info
```

Requires **Python 3.9+**. Runtime dependencies are empty; JSON always works, and YAML is parsed via an optional [PyYAML](https://pyyaml.org/) install or a built-in fallback parser.

## Install

From a checkout:

```bash
python3 -m pip install .
```

From PyPI:

```bash
pipx install agent-scope-diff
# or: python3 -m pip install agent-scope-diff
```

With Homebrew:

```bash
brew tap pfrederiksen/tap
brew install agent-scope-diff
```

For development (adds PyYAML, plus pytest on Python 3.10 and newer):

```bash
python3 -m pip install -e ".[dev]"
```

Then run:

```bash
agent-scope-diff before.json after.json
```

You can also run without installing:

```bash
PYTHONPATH=src python3 -m agent_scope_diff.cli before.json after.json
```

## Quick start

```bash
# Human-readable diff (color unless --no-color or NO_COLOR is set)
agent-scope-diff fixtures/simple-before.json fixtures/simple-after.json --no-color

# Machine-readable JSON
agent-scope-diff fixtures/simple-before.json fixtures/simple-after.json --json

# Markdown report with a label
agent-scope-diff fixtures/mcp-before.yaml fixtures/mcp-after.yaml --markdown --context "MCP migration"

# CI gate: exit 2 when any high-severity finding remains
agent-scope-diff before.yaml after.yaml --fail-on-high
```

## Usage

```bash
agent-scope-diff before.json after.json
agent-scope-diff before.yaml after.yaml --json
agent-scope-diff before.json after.json --markdown
agent-scope-diff before.json after.json --quiet-high-only
agent-scope-diff before.json after.json --fail-on-high
agent-scope-diff --compare-dir configs/before configs/after
```

Provide either two positional files (`before` / `after`) **or** `--compare-dir BEFORE_DIR AFTER_DIR`, not both. Choose at most one of `--json`, `--markdown`, `--sarif`, and `--github-actions` (default is human-readable text).

### Flags

```text
--json                render machine-readable JSON
--markdown            render a Markdown report
--sarif               render SARIF 2.1.0 JSON
--github-actions      render GitHub Actions workflow annotations
--quiet-high-only     only show high severity findings
--no-color            disable terminal color (human output)
--summary-only        only print the summary (human and Markdown)
--context NAME        add a label to human/JSON/Markdown/SARIF output
--fail-on-high        exit with status 2 when high severity findings exist
--compare-dir A B     compare matching JSON/YAML files across two folders
--normalizer NAME     auto | generic | openai-agents | claude-desktop | langgraph
--severity-config     JSON/YAML file with severity override rules
--baseline FILE       suppress accepted findings from a baseline
--write-baseline FILE write current findings to a baseline JSON file
```

### Examples

SARIF for code-scanning style consumers:

```bash
agent-scope-diff fixtures/simple-before.json fixtures/simple-after.json --sarif > agent-scope-diff.sarif
```

GitHub Actions annotations:

```bash
agent-scope-diff fixtures/simple-before.json fixtures/simple-after.json --github-actions
```

Compare directories (matching `.json` / `.yaml` / `.yml` relative paths; reports `config_file_added` / `config_file_removed` for unpaired files):

```bash
agent-scope-diff --compare-dir configs/before configs/after --markdown
```

Create and reuse a baseline of accepted findings:

```bash
agent-scope-diff before.yaml after.yaml --write-baseline agent-scope-baseline.json
agent-scope-diff before.yaml after.yaml --baseline agent-scope-baseline.json
```

## Configuration

### Environment variables

| Variable   | Effect |
| ---------- | ------ |
| `NO_COLOR` | When set (any value), disables ANSI color in human-readable output—same as `--no-color`. |

There is no separate config file for the CLI itself. Behavior is controlled by flags plus optional severity and baseline files.

### Severity config (`--severity-config`)

A JSON or YAML object. Overrides are applied in order: `category_overrides`, then `subject_overrides`, then each entry in `rules`. Valid severities: `info`, `caution`, `high`.

```json
{
  "category_overrides": {
    "model_changed": "caution"
  },
  "subject_overrides": {
    "internal.search.read": "info"
  },
  "rules": [
    {
      "category": "tool_added",
      "subject_contains": ".write",
      "severity": "high"
    }
  ]
}
```

Rule match fields (all optional; a rule matches when every provided field matches):

| Field | Meaning |
| ----- | ------- |
| `category` | Exact finding category |
| `current_severity` | Exact severity before this rule runs |
| `source` | Exact `source` (for example a relative path from `--compare-dir`) |
| `subject` | Exact subject |
| `subject_contains` | Case-insensitive substring of subject |
| `explanation_contains` | Case-insensitive substring of explanation |
| `severity` | New severity when the rule matches |

```bash
agent-scope-diff before.json after.json --severity-config severity.json
```

### Baseline (`--baseline` / `--write-baseline`)

`--write-baseline FILE` writes:

```json
{
  "version": 1,
  "findings": [ /* finding objects */ ]
}
```

`--baseline FILE` accepts that object (using the `findings` array) or a bare JSON/YAML list of finding objects. Suppression matches on `category`, `subject`, `before`, `after`, and `source`.

## Output and exit codes

### Output modes

| Mode | Flag | Notes |
| ---- | ---- | ----- |
| Human | _(default)_ | Colored lines plus a summary; respects `--no-color` / `NO_COLOR` and `--summary-only` |
| JSON | `--json` | `context`, `summary` counts, and `findings` |
| Markdown | `--markdown` | Title, summary, and a findings table; supports `--summary-only` |
| SARIF | `--sarif` | SARIF 2.1.0 JSON |
| GitHub Actions | `--github-actions` | `error` / `warning` / `notice` annotations from severity |

Findings include `category`, `severity`, `subject`, `before`, `after`, `explanation`, and optional `source` (set for directory compares).

### Exit codes

| Code | Meaning |
| ---- | ------- |
| `0` | Success (findings may still be present) |
| `1` | Parse/load error, invalid path, or other recoverable CLI failure |
| `2` | `--fail-on-high` was set and at least one high-severity finding remains after filtering/baseline |

## Supported inputs

The CLI supports:

- JSON files (`.json`)
- YAML files (`.yaml`, `.yml`)
- Other suffixes: JSON is tried first, then YAML
- Directory comparisons with matching JSON/YAML relative paths (`--compare-dir`)

It does not require one fixed schema. The normalizer looks for common agent and MCP patterns, including:

- tools: `tools`, `allowed_tools`, `enabledTools`, `toolDefinitions`, …
- permissions/scopes: `permissions`, `scopes`, `allowedScopes`, `capabilities`, …
- models: `model`, `model_name`, `defaultModel`, …
- environment and secret references: `env`, `environment`, `secrets`, `${AWS_ACCESS_KEY_ID}`, …
- MCP servers: `mcpServers`, `mcp_servers`, server lists
- identity/auth metadata: `auth`, `identity`, `provider`, `service_account`, `oauth`, …
- endpoints and hosts: `url`, `endpoint`, `host`, `baseUrl`, `command`, …

### Normalizer profiles (`--normalizer`)

| Profile | Behavior |
| ------- | -------- |
| `auto` _(default)_ | Generic recursive walk plus known framework enrichers |
| `generic` | Schema-agnostic recursive normalization only |
| `openai-agents` | Recognizes `agents` lists with `model`, `tools`, and `handoffs` |
| `claude-desktop` | Emphasizes Claude Desktop-style `mcpServers` |
| `langgraph` | Recognizes simple LangGraph-style `graph.nodes` / `langgraph.nodes` tool and model fields |

## What it detects

At minimum, `agent-scope-diff` reports:

- tools added or removed
- permissions widened, narrowed, or changed
- model changes
- new or removed environment variables and secret references
- identity/auth config changes
- MCP server additions, removals, and endpoint changes
- endpoint or host changes where visible
- config files added or removed under `--compare-dir`

## Severity

Severity is intentionally simple:

- `info`: usually reducing access or changing non-sensitive metadata
- `caution`: read-only access, new secret references, auth/endpoint changes, new MCP servers
- `high`: write/send/delete/admin-like tools or broader permission scopes

This is not a policy engine. It is a review aid that makes access changes obvious. Use `--severity-config` when defaults need project-specific tuning.

## Development

### Setup and tests

```bash
python3 -m pip install -e ".[dev]"
python3 -m unittest discover -s tests -t .
```

CI (`.github/workflows/ci.yml`) runs the same unittest discovery on Python 3.10–3.13 and a CLI smoke test against `fixtures/`. Optional `[dev]` also installs `pytest` 9.0.3 or newer on Python 3.10 and newer; on Python 3.9 the extra installs only PyYAML, because pytest 9 requires Python 3.10+. The project’s `pyproject.toml` sets `testpaths = ["tests"]` if you prefer pytest locally.

There is no separate lint workflow in this repository; keep changes focused and covered by tests. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and [SECURITY.md](SECURITY.md) for vulnerability reporting.

### Project layout

```text
src/agent_scope_diff/
  __init__.py    package version
  cli.py         argument parsing and exit behavior
  parser.py      JSON/YAML loading
  normalize.py   heuristic normalization into a common snapshot
  diff.py        risk-focused diff engine
  render.py      human, JSON, Markdown, SARIF, and GitHub Actions renderers
  compare_dir.py directory comparison
  baseline.py    accepted finding baselines
  severity.py    severity override rules
  models.py      Snapshot and Finding types
fixtures/        sample before/after configs
tests/           parser, normalization, diff, renderer, and feature tests
scripts/         release-check.sh, check-version.py
```

## Releases

Releases are versioned with the PyPI package version and annotated Git tags (`vMAJOR.MINOR.PATCH`). Keep `pyproject.toml` and `src/agent_scope_diff/__init__.py` in sync.

```bash
scripts/release-check.sh
git tag -a v0.1.0 -m "agent-scope-diff v0.1.0"
git push origin main
git push origin v0.1.0
```

Pushing a `v*.*.*` tag (or running the workflow manually) triggers the **Publish** GitHub Actions workflow: it verifies the tag matches the package version, runs tests, builds with `python -m build`, checks artifacts with twine, and uploads to PyPI using the `PYPI_API_TOKEN` repository secret.

See [RELEASE.md](RELEASE.md) for the full checklist and [RELEASE_NOTES.md](RELEASE_NOTES.md) for the current release notes.

## Limitations

- Normalization is heuristic and optimized for common config shapes.
- It does not evaluate runtime behavior, code, or dynamic tool registration.
- It masks sensitive identity values by key name, but input files should still be handled as sensitive.
- It is not a replacement for authorization policy, threat modeling, or code review.

## Future ideas

- More framework-specific normalizers
- Richer SARIF locations when source line mapping is available
- Signed or expiring baselines for stricter review workflows
- Optional organization policy packs while keeping the default CLI lightweight

## License

MIT. See [LICENSE](LICENSE).
