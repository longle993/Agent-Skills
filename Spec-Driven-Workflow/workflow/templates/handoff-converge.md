# Converge handoff — <feature-id>

**Stage 9** · **Role** `reviewer` · **Output** `docs/features/<feature-id>/converge-report.md`

- Feature ID, checkout, Hard mode, profile, Checklist chat reference, independent Converge chat reference, author or fixing context reference, round number, selected review skill, and `AC-*` and `TC-*` criterion IDs
- Workflow artifact paths and SHA-256 for both business spec versions when present, technical spec, plan, analysis, tasks, approvals, Checklist report, QA lock, and implementation evidence
- Exact authorized feature paths, with before/after hashes and explicit absence for additions and deletions. Record both paths of a rename. Include changed tests and source configuration.
- **Git target** · Round 1 uses the uncommitted feature snapshot and base SHA. Rounds 2–3 use the exact fix commit SHA and its parent. Include the authorized paths and tested manifest.
- Test command, actual exit code and output evidence, and manifest of the files tested. For a fix, include prior report references and hashes, and IDs and status of unresolved findings.

Keep coordination-only artifacts outside the feature diff. Apply the [Converge review rules](../modes/HARD.en.md#converge-review-rules) to scope the inputs, protect sensitive values, and verify any security fix.

## Prompt for an independent review

> Open a separate fresh project chat with this handoff. Review the exact target in the referenced checkout. Verify the review inputs, file-state fingerprints, lock, and actual test outcome for the tested result. Use the required preset for the round and compare the selected Git paths. Verify affected acceptance criteria and prior fixes. Document findings and verification evidence while leaving source, tests, and Git history to the coordinator. Redact sensitive values in findings and evidence. Write the report below.

## Report format

- Status `PASS` or `FAIL`, round, reviewer reference when available, review skill and comparison method, exact targets and reviewed paths, and verified fingerprints.
- Criterion table with tested result, path or other verification evidence, and remaining gaps.
- `CheckTestLock` result and separate test command, exit code, relevant output, and identity of the tested state.
- New findings grouped by type with stable ID, severity, diff location, and return stage. Prior finding IDs with current status and correction evidence. All unresolved `RED FLAG` findings and other blocking findings.

The coordinator archives the report and requests another independent review after corrections if a round remains. Close only on PASS for the exact final state. A failed third round remains FAIL.

Include the [machine-readable closure block](../README.md#check-state-and-closure) for the final evidence. Archive the full report for each completed round.
