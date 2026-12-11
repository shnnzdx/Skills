# Personal Agent Engineering — experience notes (read on demand)

This is a dated personal learning record, not active project policy. The Skills repository holds reusable methods and generic helpers; the originating project owns its executable harness, feature definitions, tests, operational state and evidence. Do not load this record for routine tasks.

## Extraction rule

Capture useful lessons during ordinary development; no requirement to wait until a harness is complete. Label proposed approaches as candidates; promote a practice after an observed problem and relevant verification, and record limitations. Extract a generic executable helper only when a stable portable interface and concrete reuse justify it. Revalidate on a different stack or project before generalizing results. Keep source links/pins and distinguish direct verification, reported execution, NOT RUN and UNKNOWN. No claims of performance, token savings or statistical improvement without measurements.

## Cadensy — first project-owned harness and real-use trial (2026-12-10)

- Source: [Harness V1 PR #87](https://github.com/shnnzdx/Cadensy/pull/87), [merged harness record](https://github.com/shnnzdx/Cadensy/blob/0386394762d23284f6cf673ef4415bc66c317f0b/application_docs/tasks/agent-native-engineering-harness/README.md), [Main CI](https://github.com/shnnzdx/Cadensy/actions/runs/48656759614).
- VERIFIED via repository/Actions review: project-owned Feature Map and CLI, dedicated harness CI step and successful merge. The root instructions became a discovery entry point; existing characterization tests retained the session/navigation/Plan boundaries. File-size reduction is not proof of token or quality improvement.
- Real-use trial at [10133287](https://github.com/shnnzdx/Cadensy/commit/101332877ab5a0e5c06c32b834bcf7f2234fa0c8): an independent agent initially verified a diverged historical checkout; comparison against the intended main exposed obsolete findings and an apparent missing harness. After pinning current main, the agent REPORTED successful feature discovery, validation, environment checks and targeted contracts. Transferable lesson: bind task to exact repository/ref/SHA; distinguish history from active code; preserve dirty work in a separate checkout.
- The same trial REPORTED a Windows PowerShell/Python quoting failure before browser launch. Source inspection confirmed both database-create and cleanup paths used inline Python `-c`. Candidate fix: remove fragile cross-language quoting, preserve local disposable DB ownership guards and test actual creation/cleanup and browser behavior. Fix and browser rerun are NOT RUN for purposes of this record; do not call the runtime proven.
- Context ROI tool self-tests are separate from real A/B/C instruction ablation, which is NOT RUN. Independent trial is directional evidence of usefulness, not a controlled productivity or token-saving result.
- Product release and local harness acceptance are separate: the [V0.4 release workflow](https://github.com/shnnzdx/Cadensy/actions/runs/48707561767) completed successfully; the later local runtime blocker does not itself demonstrate a production product defect. Current operational details belong to [Cadensy's V0.4 record](https://github.com/shnnzdx/Cadensy/blob/101332877ab5a0e5c06c32b834bcf7f2234fa0c8/application_docs/tasks/lean-architecture-v040/README.md).

## Earlier Cadensy cases — historical examples only

- Invite Path Trip A vs Header Trip B was a **real critical isolation issue**, worth targeted independent review.
- The UI later showed Trip B while the POST targeted A: fix the **specific display bug**, not the entire navigation architecture.
- New tests initially weren't collected by CI: check the actual test entry when adding tests.
- A docs-only main sync changed SHA but not executable code: revalidate relevant metadata, **reuse prior code QA**, don't ask ChatGPT to repeat the same architectural review.
- A frontend merge may automatically publish ECR while ECS production deployment remains separate: mention both effects in one approval request.

- Option C illustrates the cost of scope creep: a bounded invite bug grew into lifecycle changes, schema migration and release hardening. Once the agreed feature and material safety checks pass, move to release instead of reopening the design for every optional finding.
- A CI tooling relocation is not docs-only just because its purpose is repository organization. Check executable dependencies, path compatibility, integrity pins and relevant CI; do not repeat unrelated product QA or automatically republish unchanged runtime artifacts.

Historical names (including Option C and Gate M) describe their original context; do not revive superseded controls. Consult the active project contract.
