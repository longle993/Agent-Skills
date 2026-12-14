# EYMManagement technical context

Record stack, architecture boundaries, local run and test commands, and technical constraints as the project takes shape. For an application test suite, set `testCommand` and `testPaths` in [workflow.project.json](../../../workflow.project.json). Include shared fixtures and runner configuration that can affect the run.

## Graphify

Graphify is optional for discovering application entry points, callers, dependencies, and tests in Analyze. Use direct source inspection whenever the graph is missing or stale.

1. If you use Graphify, install its CLI with `uv tool install graphifyy` and register it for the active client. Run `graphify install` for Claude Code, `graphify install --platform codex` for Codex, or `graphify cursor install` for Cursor. Review generated instructions before adopting them. [Graphify installation](https://github.com/Graphify-Labs/graphify#install)
2. Build the graph for the relevant source with the installed skill, for example `/graphify <source-directory>` in Claude Code or `$graphify <source-directory>` in Codex. Scope input to relevant source and English technical context. Keep sensitive files, user data, and private review snapshots outside the index. Keep generated `graphify-out/` local by default. [Graphify commands](https://github.com/Graphify-Labs/graphify#common-commands)
3. Confirm the graph describes the current checkout or folder. For Analyze, ask a focused question such as `graphify query "Which callers and tests depend on the component that owns this feature?"`. Verify important paths in source and record confirmed paths in `analysis.md` for Tasks and Implement.

| Situation | Action |
|---|---|
| No usable graph | Inspect source directly. Build a graph if it helps the project. |
| New, edited, renamed, or removed content in the same indexed scope | Use the skill's `--update`. For source changes, the CLI alternative is `graphify update <indexed-directory>`. |
| Graph matches the current file state or changes are outside its scope | Reuse it and verify the relevant source. |
| Scope or exclusions changed substantially, or updating left it inconsistent | Rebuild with the desired scope using the installed skill. Confirm any expected reduction in size before forcing a rebuild. |

After refreshing the graph, query an affected symbol and check that the returned paths match the source. Converge uses the approved criteria and actual test results for the exact tested state. Hard reviews the Git target required for the current round. Fast and Standard may use fingerprinted file snapshots to identify the tested state when Git is unavailable. [Converge review rules](../../../workflow/modes/HARD.en.md#converge-review-rules)

[Vietnamese reference](README.vi.md)
