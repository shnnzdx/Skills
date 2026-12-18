---
name: github-evidence-harness
description: "Personal, evolving agent-engineering experience: reusable GitHub evidence, executable verification and proportionate delivery practices for owner-led projects. Use each target repository’s own harness, contracts, CI and authorization."
---

# GitHub Evidence Harness — Personal Team Lite / 个人团队轻量版

**Use for:** GitHub development, PR review, CI evidence and release decisions in a small owner-led AI team.

**Goal:** Move quickly without inventing evidence. **Do not copy big-company approval procedures into everyday personal-project work.** A short, verified result is better than repeated 20-page reviews.

This skill is the Owner's evolving personal engineering experience, not a universal standard, a project harness, or GitHub/AWS authorization. Each repository owns its architecture, Feature Map, CLI, fixtures, tests, CI, runbooks and actual permissions. Reuse the method, not another project's implementation or historical release gates. Inspect the target repository's current contract first.

## Context ROI / 上下文收益（按需）

For instruction sprawl or recurring failures, use [the context audit protocol](references/context-audit.md) and its executable inventory/score helper. Convert enforceable claims to verified tests/types/lints before deleting prose; judge remaining text with isolated blinded ablations. No fabricated evals, automatic deletion or new routine PR gate. Keep human archives and existing authorization intact.

## 0. Proportionate evidence and scope / 按实际风险验收

Follow the [lean engineering and scope-control policy](../grok-multi-agent-orchestration/SKILL.md#0-lean-engineering--scope-control--小团队最小可行工程). Use the lean pre-launch profile only when the Owner confirms the target project's conditions. Reassess when actual users, sensitive data, operational exposure or obligations materially change.

- **P0 — required:** evidence for agreed functionality, authorization/tenant isolation, secret safety, data integrity, recoverability before risky migrations, and core release acceptance. Required CI, branch protection and real authorization remain in force.
- **P1 — simplify:** use the smallest adequate targeted tests, migration checks, recovery plan and operational evidence; reuse trustworthy existing results and infrastructure.
- **P2 — defer:** optional hardening, redundant reviews, cosmetic issues, speculative scaling and enterprise-level governance not justified by actual risk. Record significant debt briefly, without automatically creating another PR, review cycle or cloud resource.

Judge findings by their actual consequences. A finding's existence or label alone does not mandate a new workstream. Block only material failures, unmet agreed acceptance criteria, inadequate recovery, serious security/data risks or unauthorized actions. Resolve or explicitly accept material residual risk with the Owner where appropriate; optional improvements should not delay delivery. Do not treat a real security exposure as harmless merely because the project is small.

For confirmed disposable pre-launch test data, prefer the simplest authorized clean migration rather than complex legacy preservation. Short downtime and scoped reset may be acceptable; no implied permission to delete data, expose secrets or weaken access control.

## 1. Default: choose the lightest review / 默认用最轻的流程

| Level | Typical changes | Review / completion | ChatGPT |
| --- | --- | --- | --- |
| **Quick / 日常** | README, links, docs, small CSS/copy changes, isolated low-risk unit tests, simple refactors without contract changes | Implementer checks diff and relevant test; Grok DD accepts. **No mandatory separate QA or formal design document.** | No |
| **Standard / 重要** | Cross-file UI/state changes, bounded new features, API behavior not affecting authentication, multi-module integrations | Worker implements → independent QA verifies **affected behavior and key regressions once** → DD decides. | No by default |
| **Critical / 高风险** | Authentication/permissions, cross-trip/tenant isolation, privacy/secrets, destructive migrations, irreversible data changes, serious security findings, production deployment or expensive cloud changes | Owner decides risk and release; targeted independent QA and rollback evidence. ChatGPT can challenge **material new** architecture/security decisions. | Only for material critical issues or owner request |

**Risk is about consequences**, not number of lines or number of PR commits. Grok DD can reclassify work when new evidence changes the risk. A trivial docs-only sync does not become Critical just because its branch has an old Critical review history.

### Do not confuse three separate questions

1. **Is the change correct?** Appropriate review/tests for its risk level.
2. **Is the change authorized?** Use the permission scope the Owner already granted.
3. **What happens after merge?** A merge may automatically publish ECR/package artifacts even if no ECS deployment occurs.

Don't turn these three questions into three repeated conversations. Put any needed approval in **one concise Owner request**, including automatic downstream effects.

## 2. Evidence without paperwork / 不制造形式主义

For Quick tasks, the minimum is:

- Name the changed files and describe what changed.
- Actually inspect the diff and run the relevant check **if one exists**. State `NOT RUN` when no test was run; don't invent coverage.
- Make a short final report. No mandatory QA bot, multi-agent meeting, SHA matrix, acceptance spreadsheet, archival bundle, or new design revision.

For Standard tasks:

- Bind verification to the requested repository/ref and exact SHA before interpreting findings; inspect the actual changed tree, run targeted tests and required CI checks. If the checkout differs, use an authorized clean isolated worktree rather than overwrite dirty work. A missing tool on an old branch is not a current-project defect.
- Use an **independent QA worker once** to check the risky behavior and main negative case. Small unrelated edits do not restart full QA.
- If a new test was meant to run in CI, confirm that the CI command collects it; a green badge alone isn't proof.
- If material tests fail, fix the specific defect, rerun the affected tests and necessary regressions, then close. Don't create cascading "rev5.1 / rev5.2 / rev5.3" approval cycles. Reuse verified evidence for unchanged behavior; do not require full independent QA again for every patch or SHA.

For Critical tasks:

- Pin exact base/head SHAs; inspect auth/data boundary and real code, test the material negative cases, assess rollback, state missing E2E or production evidence.
- Involve ChatGPT **once per genuinely new disputed architectural/security decision** when needed; don't force it to reapprove code that was proven unchanged.
- A new head from docs-only main sync does **not** require a new critical architecture review if executable blobs are unchanged; record that fact and relevant CI.

### Minimum viable acceptance / 最小验收证据

Before asking for more evidence, identify the specific decision it will change. Do not require a new audit, evidence packet, repeated test run or separate reviewer simply to increase confidence in an already verified unchanged contract. For an integration branch, check the actual changed tree and relevant dependencies, not every historical PR independently.

At release time, distinguish the application source SHA, release-tooling SHA (if separate), immutable artifact digests, migration result and deployed state. Reuse prior evidence only when its assumptions and affected code still match; never silently rebind release evidence to a newer commit. A successful workflow may contain skipped jobs: inspect the material job/step result before claiming publication, migration or deployment.

Completion means agreed behavior delivered, required checks passed, material findings resolved or explicitly accepted, and a short truthful status report. Stop once the agreed acceptance criteria are satisfied.

### Four honest labels suffice

**VERIFIED:** personally read source/diff/log or ran the check.  
**REPORTED:** another agent's claim not independently reproduced.  
**NOT RUN:** test or operation was not executed.  
**UNKNOWN:** missing/inaccessible evidence.

Use exact commit SHAs on a PR or release summary; there's no need to print SHAs in every design chat or small status ping. For published test counts, use a run log or reproducible local result, not guesswork. If CI logs are 403, write `UNKNOWN` for the transcript; don't repeatedly block routine work when verified local checks and the Owner's policy allow proceeding. If exact CI test-name proof is an acceptance criterion for that task, obtain it or explicitly note that criterion remains unmet.

For mixed model and program execution, reconcile the summary with the runtime budget ledger. Separate requested, blocked, charged and external operations. Count outputs where they are actually installed, including automatic writes. A missing model tool event alone cannot establish that no output exists. For a policy-related block, compare the authorized template with the exact request built at the boundary using sanitized fixtures. Test a legitimate overlap and an unauthorized extension together.

**Never equate:** code written with merged; CI green with all tests executed; ECR built with ECS deployed; static grep with browser E2E; proposal with implemented production behavior.

## 3. Permissions: simple in daily conversation / 日常不逐项报 G0–G5

The **Owner may grant standing delegation** for a named repository and path/workflow class. Under such a grant, Grok DD can handle routine planning, local edits, tests, branches, PRs and permitted merges **without asking again for every file, SHA or small PR**. Verify the scope before acting.

Without a grant, do not assume permission to push, merge or change infrastructure merely because this skill says "Quick". A skill is never its own authorization.

Use three practical boundaries in everyday reports:

- **Work:** read, edit, run local checks and prepare a branch, within the established task/agent authorization.
- **Publish:** push/PR/merge and **any automatically triggered image or package publication**. Ask once for the combined effect if not covered by standing policy.
- **Production:** deployment, production flag/secret changes, database migrations, destructive operations, or real cloud expenditure. Explicit Owner authorization, regardless of test results.

**Compatibility with prior Cadensy gates:** G0=read; G1=local implementation; G2=push/PR; G3=merge; G4=artifact publication; G5=production. They remain enforceable for work already restricted. **This update neither retroactively grants G3/G4/G5 nor reopens blocked PRs.** A future Owner decision can deliberately replace the old per-task policy with a precise standing delegation; record that scope once.

### Optional standing-delegation template (NOT automatically approved)

```text
Repo: <owner/repo>
Grok may autonomously: <local changes, push/PR, and/or merge>
Allowed scope: <safe paths/branches/change classes>
Required checks: <relevant tests / named CI>
Downstream effects explicitly covered: <e.g. preview/ECR build only, or none>
Excluded: <auth, privacy, secrets, DB migration, production changes>
Stop and ask the Owner when: <...>
Expires/review date (optional): <...>
```

Do not fill this with imagined approval. A standing grant covers only what the Owner actually chose. For a specific release, the Owner may instead explicitly group related actions into a bounded phase authorization; state scope, automatic effects, cost, irreversible effects and stop conditions once. Preserve all existing gates until explicitly changed. Do not invent a separate approval for each routine step inside that authorized phase.

## 4. Team loop / 不必每轮都拉齐所有机器人

**Quick:** DD assigns one worker → worker checks its change → DD closes.  
**Standard:** DD assigns worker → QA checks affected behavior → DD closes.  
**Critical:** DD gathers focused evidence → Owner/optional ChatGPT resolves the critical decision → scoped implementation and QA.

Do not summon Frontend, Backend, Cloud, QA, Docs and ChatGPT for a tiny change. Documentation is optional unless it answers a future operational question.

When an issue is found, return **one targeted fix request**. Prefer preserving prior validated results for unchanged areas. After two unsuccessful focused attempts or a genuinely ambiguous safety question, DD escalates; don't produce endless packets.

## 5. Real stop signs / 真正要停的情况

Stop and ask before crossing unauthorized boundaries, exposing credentials or PII, bypassing auth/tenant separation, running destructive migrations, changing a production secret/flag/deployment, ignoring a material failing regression, violating branch protection, or discovering an unreviewed side effect.

After an uncertain state-changing failure, stop blind retries; inspect actual side effects, data state and writer/artifact compatibility before an authorized retry or rollback. Unknown or incompatible state requires safe containment and diagnosis, not recovery inferred from a workflow exit code.

Do **not** block a routine PR solely because a browser E2E wasn't run, a docs-only SHA changed, QA couldn't fetch every log, or a cosmetic issue remains—unless that specific proof is essential to the change's safety or an explicitly accepted requirement.

## 6. Lean pre-launch release evidence / 精简上线验收

For Owner-confirmed pre-launch projects, follow three stages using their current protected release workflows:

| Phase | Minimum useful evidence |
| --- | --- |
| **Prepare** | Actual database revision and target chain; basic recoverable backup/snapshot; representative migration test results; required secret/limited permissions and a short write-quiescent maintenance plan. |
| **Release** | Approved source/tooling and image digests; actual migration outcome and final schema; backend and frontend deployment outcomes in the required order; viable recovery path. |
| **Accept** | Focused smoke tests for the delivered user flow and material regressions, actual production state, any accepted residual debt. |

When release tooling changes, verify representative external response/configuration shapes and the actual executable entrypoints inside built artifacts before production mutation. Application CI or a successful build alone does not prove deployment behavior; use project-owned executable checks proportional to the changed boundary.

A separate paid restored-copy/PITR rehearsal is not automatically mandatory if representative real-database migration tests already passed, recovery is sufficiently established and the Owner accepts residual risk. Investigate or rehearse when production-specific differences or recovery uncertainty materially matter. Never describe an omitted rehearsal as executed or a backup as a tested restore. Preserve the target project's active release prerequisites, approval, evidence-binding and fail-closed checks; do not bypass them to reduce ceremony or revive retired workflows.

Bundle related approval requests by phase where the Owner explicitly permits it. Do not create new infrastructure, security workstreams, PRs or full QA cycles solely to satisfy an enterprise-style checklist. Material real-user security exposure must be addressed before affected real-user use.

## 7. Learn from real work / 个人经验沉淀

Use the target project's own harness first: discover → targeted checks → real runtime when needed → diagnose → repair → reverify. Prefer architecture, typed interfaces, negative tests and CI over new reminders. Distinguish product defects, harness defects, environment blockers and obsolete findings; keep release acceptance separate from a new local test result.

Extract only transferable practices after real use: record problem, root cause, smallest intervention, observed evidence, applicability and limitations. Mark untested ideas as candidates; do not claim token savings, browser success or causal benefit without evidence. Promote generic helpers only when reuse is justified; keep project-specific code, commands and historical records in their owning repository. No required second project or big retrospective to capture a useful lesson. See [personal experience notes (on demand)](references/personal-engineering-experience.md). For cross-project review or Skills maintenance, invoke the [Curator](../personal-agent-engineering-curator/SKILL.md) only on request.

## 8. Final output / 最终汇报保持四行左右

```text
Changed: <one-sentence behavior + files or PR>
Checked: <actual test/CI result, or NOT RUN>
Risk: Quick / Standard / Critical; any genuine remaining blocker
Status: <PR/merge/deploy state> | Next: <one action or "done">
```

Add SHA and deeper evidence links **when a PR, release, or risk actually needs them**. Default to a small honest update, not an audit dossier.
