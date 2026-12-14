# Hard workflow

Start with the smallest feature that has an observable outcome. Coordinate the work from one chat and save stage outputs under `docs/features/<feature-id>/`. Use the ticket ID when available and preserve its case, for example `CIR-12345`. Otherwise use a slug. IDs start with an ASCII letter or digit and may continue with ASCII letters, digits, or hyphens.

Use the workflow wrapper for the active [runtime profile](../PROFILES.md). The [skill registry](../SKILLS.md) maps each stage to an existing skill. Use a Git checkout for Converge. Afterwards covers authorized publication and cleanup after the nine stages.

## Stages

| Stage | Owner and skills | Exit evidence |
|---|---|---|
| 1. Specify | `specification` and user | Aligned English and Vietnamese business specs document actors, scope, business rules, examples, and numbered acceptance criteria. |
| 2. Clarify | `specification` and user with `grilling` or `grill-me` | Resolve material ambiguity and obtain explicit user approval of the canonical English business spec. Present the aligned Vietnamese translation and record the exact reviewed candidate with `RecordBusiness`. |
| 3. Plan | Coordinator and `tech-lead` with `pstack:architect` | English `spec.technical.en.md` and `plan.en.md` traceable to the approved business spec, with aligned Vietnamese reference copies. Obtain explicit approval of that exact pair from a Tech Lead who did not author it. |
| 4. Analyze | Coordinator with `pstack:blast-radius` | `analysis.md` traces acceptance criteria through specs and plan to entry points, callers, dependencies, data, and tests. Verify consequential paths in the source. Use Graphify when a current local graph is available and inspect source directly when it is unavailable. |
| 5. Tasks | Coordinator with `principle-sequence-verifiable-units` | `tasks.md` lists ordered, independently verifiable units with dependencies, planned paths, criterion IDs, and verification. Roughly 400 changed lines per PR is a planning guide. Size the unit to preserve coherence and reviewability. |
| 6. Checklist | Independent `qa-test-engineer` | A passing `checklist-report.md` verifies exact inputs, coverage, and test intent in the first fresh project chat. Each proposed test guards a decision, rule, state transition, or failure path that affects behavior. Drop tests that only assert presence, duplicate coverage, or mirror implementation. |
| 7. Test | Test-writing agent and `qa-test-engineer` with `pstack:tdd` | Review the executable tests, criterion mapping, exact test command, actual outcome, and expected failures for new behavior. When an existing correct behavior passes, document that result and why. Record the approved QA lock with `LockTests`. |
| 8. Implement | `senior-dev` with `pstack:poteto-mode` | Implement the approved units. Run `CheckTestLock` before and after, execute the configured command, and record the exact tested state, command, exit code, relevant output, and changed paths in `implementation-evidence.md`. |
| 9. Converge | Independent `reviewer` with `code-review` at medium or `thermo-nuclear-review` | `converge-report.md` identifies the exact reviewed diff and tested state, rechecks each affected criterion, and resolves blocking findings with evidence from the second fresh project chat. Route `VMM-` and `SEC-` tickets, migrations, and public API changes to `thermo-nuclear-review`. |

## Stage skill boundaries

The workflow scopes every invoked skill to its current stage and exit evidence. A skill's default sequence ends at the next workflow gate. Use the active profile's model and effort for skill-dispatched participants where the client supports selection.

- Plan uses `pstack:architect` for the technical spec and plan. Stop after producing design artifacts and obtaining independent Tech Lead approval. Scaffolding, production code, and commits are outside Plan.
- Tasks uses `principle-sequence-verifiable-units` to order and describe work. Task descriptions and verification plans are the deliverables at this stage.
- Test uses `pstack:tdd` to write executable tests and capture expected red evidence or the actual evidence available for an already-correct behavior. Stop before production fixes and wait for independent QA approval of the test lock.
- Implement uses `pstack:poteto-mode` within the approved scope and QA lock. Stop when implementation evidence is ready for independent Converge. Publication and cleanup belong to Afterwards.
- The author or fixing context cannot approve its own Plan, test baseline, Checklist, or Converge result. Keep the relevant approver or reviewer context independent.

## Approval and language

Maintain English canonical specs, technical plans, other technical records, handoffs, and reports. Produce the Vietnamese business spec for user approval and keep it aligned with the canonical English business spec, including criterion IDs and decisions. Freeze the exact pair for review and keep the fingerprints with the approval. If either version changes, align the pair and request a new approval. The Vietnamese quick start and overview are references for people.

Run the corresponding `Preview` for the candidate and attach its digest to the request. Use a real reference to the user response, Tech Lead decision, or QA decision after explicit approval of the candidate. Pending approval blocks dependent work. SHA-256 binds records to content. The coordinator verifies who approved the candidate using the conversation or trusted approval system and records the exact reference. Write feature tests and production code only after the business and plan approvals and a passing Checklist. Before implementation, verify the current approvals and the QA lock.

## Handoffs and rework

1. Use the [Checklist handoff](../templates/handoff-checklist.md) and [Converge handoff](../templates/handoff-converge.md). Record project-relative paths and SHA-256 for the exact reviewed artifacts. Keep the inputs stable during review.
2. Open two distinct fresh project chats for Checklist and Converge, each initialized only with its frozen handoff. A subagent in the coordinating chat does not satisfy either gate. When a fresh project chat is unavailable, provide the handoff and report BLOCKED. The participant verifies the inputs and writes the report into the checkout. Record the fresh reviewer context and the author or fixing context so the coordinator can check their independence.
3. Resolve business questions at stage 2, technical questions at stage 3, analysis gaps at stage 4, task gaps at stage 5, test gaps at stage 7, and implementation defects at stage 8. Rerun the affected gates in order. Refresh any handoff whose inputs have changed.

## Test lock

Configure the exact `testCommand` and stable `testPaths` for tests, fixtures, helpers, and runner configuration. Use the [setup guide](../README.md#checks-and-audit-records) to configure exclusions for generated output. QA checks that the selected scope and command cover the suite, reviews the evidence, and approves the candidate before the coordinator runs `LockTests`. Only QA approves a replacement. Return to stage 7 to change locked inputs and use a fresh decision, updated evidence, and a reason. The verifier archives the previous lock.

`CheckTestLock` validates the fingerprinted inputs. Execute the locked test command separately and capture the actual exit code and relevant output. Log which source state was tested before and after the run. Capture a failure and its expected cause for red evidence. Green evidence requires a successful test run for that same reviewed state.

## Converge review rules

### Capture the baseline before stage 7

By the end of Tasks, list the authorized paths across tests, production source, and configuration in the [workflow scope block](../README.md#check-state-and-closure). Capture their original file state before writing tests or changing production code. Record project-relative paths, SHA-256 for existing files, and explicit absence for planned additions. Track deletions as present before and absent after. Record both paths for each rename. If scope expands, return to Tasks and capture the original state of each newly approved path before editing it. For a feature already in progress, recover missing originals from a trusted source such as an existing revision or a verified backup. Hold review of any affected scope whose original state cannot be recovered.

Keep the handoff, manifests, verification evidence, and review reports under the feature directory. List those workflow artifacts separately from the feature paths. Exclude unrelated work from the review. If a feature path also holds unrelated changes, use a trustworthy baseline that preserves those changes or isolate the work safely under the host and repository worktree conventions.

### Review in a Git project

- **Three rounds per feature.** The initial review is round 1. The coordinator records the round number and archives each completed report as `converge-round-<n>.md` before replacing `converge-report.md`. A new chat or returning to an earlier step preserves the count. A failed third round remains `FAIL`, marked `review limit reached`. Escalate unresolved blocking IDs to the user for a decision. Closure requires a `PASS`.

- **Round 1 uses `/review` → `Review uncommitted changes`.** Run it in the feature checkout with the submitted feature changes still uncommitted. Verify that the staged, unstaged, and untracked changes contain only the intended review scope. Save the base SHA and a fingerprinted snapshot of the reviewed diff.

- **Rounds 2 and 3 use `/review` → `Review a commit`.** Wait for the fix to be committed and select the exact fix SHA from the handoff. Review that commit's diff against its parent. Keep the fix commit focused on the new changes addressing the previous review. Never commit exposed sensitive data to create a baseline. If the current client lacks the preset, use the interactive Codex CLI in the same Git checkout. If the Git base, review scope, or fix commit is unavailable, pause and tell the user what is missing.

Verify the exact tested state against the approved path list. Include untracked additions and compare resulting file hashes to the test evidence. Preserve a reconstructable copy of the exact reviewed inputs in trusted Git objects or a protected local snapshot.

### Handle sensitive review evidence

Check patches and evidence for secrets and identifying data before saving or sharing them. Removed lines in a fix diff may expose the original value. Keep reportable evidence redacted and identify the exact local before/after states by path and digest. Preserve sensitive originals only in an access-controlled local location if authorized and essential to independent verification. Keep sensitive originals out of shareable workflow artifacts and commits. Verify the removal or redaction before publication.

### Run the review and converge

- Check the approval and lock fingerprints and verify the exact review target. Run or independently verify the configured test command and actual result for that state. The reviewer writes findings and the verdict, leaving source, tests, and Git history to the coordinator. Read surrounding code for context and record newly introduced defects on the selected path diff.
- Group new findings by type, such as Security, Correctness, Regression, Test Coverage, and Performance. Include stable ID, severity, diff location, evidence, and stage to revisit. Carry prior findings by ID and status, including verified fixes, reopened issues, and unresolved blocking IDs. Archive each report as `converge-round-<n>.md` before updating `converge-report.md`.
- Mark exposure of user data, IDs or GUIDs, emails, tokens, credentials, query-string URLs, stack traces, or raw backend text in user-facing errors or logs as a Security `RED FLAG`. Redact sensitive values in every report, log excerpt, and shareable diff. A red flag blocks `PASS` until its correction is verified.
- Continue focused correction and review within scope and the three-round limit. Preserve the count on rework, escalation, and resume. Escalate an unresolved scope decision or dependency to the user. A feature closes only with `PASS` for the exact final state and all blocking findings resolved. Apply the [closure integrity check](../README.md#check-state-and-closure) to the completed current report and verify the provenance of its evidence.

## Afterwards

Use `commit-push` and `clean` only for authorized publication and cleanup. Compare intended paths to the approved review state and inspect them for sensitive data before staging or pushing. Keep coordination files out of the source diff, preserve unrelated work, and remove only feature-owned temporary files or worktrees whose removal will preserve pending work.

[Vietnamese quick reference](../WORKFLOW.vi.md)
