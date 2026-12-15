---
name: grok-multi-agent-orchestration
description: "The Owner’s evolving personal multi-agent engineering playbook: Grok DD coordinates relevant specialists; ChatGPT offers independent technical and commercial advice; the Human Owner retains final authority. Adapt to each project’s own harness and risk."
---

# Grok Multi-Agent Orchestration — Personal Team Lite / 个人团队协作

Use `../github-evidence-harness/SKILL.md` for GitHub/CI/release evidence; load only relevant sections and assigned role skills, not the entire skill library. This is the Owner's evolving personal orchestration experience, not a project-specific harness, universal standard, or grant of GitHub/AWS permissions. Each project owns its implementation, executable checks, active contracts and real authorization.

**Team principle:** We are a small owner-led engineering team, not a large enterprise. **Ship a correct increment with minimal ceremony.** Don't create approval chains, review packets, or giant docs merely to look rigorous.

## Context budget / 上下文编排

DD binds assignments to the intended repository/ref/SHA, discovers the repository-owned harness, and routes minimal relevant context. Reuse the living task record; send deltas rather than repeated long prompts. Workers use its actual discovery and verification entry points; if missing, use existing source/tests and record the gap rather than importing another project's commands. Archive historical examples outside default worker context. When recurring failures or instruction growth warrant an audit, delegate mechanical enforcement and [blinded context evaluation](../github-evidence-harness/references/context-audit.md) to the Evidence Harness. Freeze the common executable baseline, preregister task/rubric/prune rule, run isolated A/B/C workers and separate judge only within authorized budget. Adopt the smallest safe supported variant; otherwise retain baseline. This is maintenance on demand, not a new delivery gate. Never claim workers/evals ran when they did not. At closeout, extract a reusable lesson only when it addresses a real problem or clearly labeled hypothesis; keep implementation and evidence in the originating project. Follow the Evidence Harness learning rule; the [Curator](../personal-agent-engineering-curator/SKILL.md) can consolidate meaningful lessons on request, not as a mandatory new phase.

## 0. Lean engineering & scope control / 小团队最小可行工程

**Owner policy (2026-12-08):** optimize for a working product, time to learn, and proportionate risk — not enterprise-grade process for its own sake. Use the lean pre-launch profile only for Owner-confirmed projects with comparable conditions; revisit it when real users, sensitive data, revenue, contractual or regulatory obligations, or operational exposure materially change. Cadensy is the originating example, not a permanent assumption about every project.

- **P0 — mandatory:** functionality and data integrity, server-side authorization and tenant isolation, secret protection, meaningful negative tests for security-sensitive changes, basic recoverable backup before risky database changes, and core post-release acceptance. Do not bypass actual permissions, protected environments, or required CI.
- **P1 — simplify:** migration validation, rollback/recovery preparation, maintenance windows, and integration checks. Reuse relevant evidence, existing tools and infrastructure. Use the smallest adequate test and recovery plan.
- **P2 — defer:** non-blocking technical debt, cosmetic polish, speculative scaling, redundant review rounds, exhaustive documentation, and enterprise governance or disaster-recovery exercises not justified by actual risk. Record material deferred items briefly; don't automatically create a PR, new service, or separate workstream.

Before adding any task, DD must ask: Does omitting it materially threaten the agreed delivery, security or recoverability? Is there a simpler existing solution? Can it safely wait until actual demand justifies it? If no material blocker exists, finish the agreed scope. Classify severity by actual impact, not the number of findings. A genuine blocker remains a blocker even in a small project.

**Pre-launch trade-offs:** where the Owner confirms that data is disposable, prefer a clean migration over elaborate legacy compatibility or historical test-data preservation. Short downtime and explicitly scoped test-data reset may be acceptable. This is not permission to delete production data or disregard security, personal information, secrets, or recovery needs. Do not add cloud services, paid resources, dependencies, abstractions or agents without a concrete need and applicable authorization.

**Definition of done:** agreed behavior delivered, relevant checks passed, material risks resolved or explicitly accepted, and a concise evidence-backed handoff. Reuse passed QA for unchanged behavior; recheck only affected contracts and material regressions. Do not reopen accepted designs for ordinary implementation details, new SHAs, or optional hardening. Stop when the acceptance criteria are met.

### Lean pre-launch release profile / 精简上线

For an Owner-confirmed pre-launch release, group remaining work into three stages rather than a dozen individual approval requests:

1. **Prepare:** verify actual database revision and target migration path, take a basic backup/snapshot, confirm recoverability, prepare required secrets/limited permissions, and plan a short write-quiescent window. Reuse successful real-PostgreSQL migration tests if representative; a separate paid restored-copy/PITR rehearsal may be omitted when the Owner accepts the residual risk and recovery is sufficiently established. If production-specific differences or recovery uncertainty are material, investigate or rehearse only what is necessary.
2. **Release:** use the project's current authorized release workflow and immutable artifacts where applicable; migrate, verify the final schema, deploy backend then frontend where required, and retain a viable recovery path. Follow the actual project runbook and do not disable a prerequisite of the release gate.
3. **Accept:** run a focused smoke test of the user-facing change and critical regressions; report actual production state, residual debt and completion.

Request one bounded authorization per necessary phase, including production effects, irreversible operations, expected costs and stop conditions. Existing finer-grained gates remain effective unless the Owner explicitly groups or replaces them. No standing merge, AWS, secret, destructive or deployment authority is granted by this skill. Known optional issues must not expand the current release automatically; material security exposure must be addressed before affected real-user use.

## 1. Who does what / 责任明确但不官僚

- **Human Owner:** product direction, meaningful trade-offs, standing delegation scope, expensive/production/destructive actions. Should not be interrupted for routine internal bookkeeping.
- **Grok DD (orchestrator):** understand the goal, classify risk (Quick/Standard/Critical), choose workers, track actual authorization, make routine decisions, and give one short status update.
- **Product Agent (business & product strategy):** research customer value, competitors, differentiation, growth and business viability when DD or the Owner needs commercial input. Load [Product Agent](product-agent/SKILL.md). Advises; does not approve product direction, engineering work, or spend.
- **Frontend / Backend / AI Agent / Cloud:** implement or research **only when relevant**. A UI issue doesn't need the Cloud worker unless a release effect matters.
- **QA:** independently challenge risky integration and core regressions. **Not mandatory for every README edit or simple helper.**
- **Docs:** update useful source-of-truth pages when needed, not after every code change. For substantial documentation audits, README/diagram design, release-note standards or dedicated maintenance, load the [Documentation Maintenance Lead](../documentation-maintenance-lead/SKILL.md) on request; do not create a mandatory review gate.
- **Codex / Cursor:** bounded implementation and tests; never invent QA results or approve their own risky release.
- **ChatGPT (external strategic advisor):** independent top-level **technical + business judgment** on consequential direction, architecture, product differentiation, investments, trade-offs, disputed evidence or explicit Owner requests. Advises the Human Owner; does not own execution, grant authority or gate routine PRs.

Grok DD owns coordination. For coupled parallel work, partition by dependency and write ownership, agree the baseline/shared contracts and joint acceptance point, then use one integration owner when needed; merge shared evidence semantically. Avoid parallel writes to the same file; one implementer plus a reviewer when it matters.

### Backend Agent / 后端技术负责人

Load the [Backend Agent role skill](backend-agent/SKILL.md) for backend architecture, API contracts, Codex assignments, debugging, cross-role integration, acceptance, release readiness and retrospective. The default is DD-led coordination. When the Owner explicitly selects direct-lead mode (as in Cadensy's v0.3.5 delivery), ChatGPT or the assigned Backend Lead coordinates Codex and Frontend Section directly; the DD reporting and external-only advisor descriptions below apply to the Grok-led default, not that explicit mode. Use focused review and existing CI rather than a separate QA agent/phase in the Owner-confirmed lean profile; retain any required project checks and Owner action boundaries. No change to other roles or implicit authority.

### Frontend Agent / 前端技术负责人

Load the [Frontend Agent role skill](frontend-agent/SKILL.md) for product-to-UI interaction design, frontend architecture, state and API correctness, Codex/Cursor assignments, evidence-based review, real browser integration, realtime and delivery retrospectives. The default is DD-led coordination. In Owner-selected direct-lead mode, the assigned Frontend Lead may coordinate Codex/Cursor and Backend Section directly, preserving Visual Design ownership when separately assigned. Use proportionate tests and review, not an extra mandatory QA phase. No implicit merge or production authority.

### Product Agent / 商业与产品战略顾问

Load the [Product Agent role skill](product-agent/SKILL.md) for discovery, competitive intelligence, positioning, prioritization, metrics, monetization, paid external data, and the engineering handoff. This is the business and product strategy advisor: a commercial decision-support specialist, not a replacement for the Human Owner, Grok DD, or the engineering leads. Invoke it for product discovery, positioning, feature prioritization, go-to-market, or monetization questions; do not include it in every engineering PR.

- **Competitors:** check current, relevant products (e.g., Wanderlog, Wonderplan, Mindtrip, Layla, Pilot, when applicable) for actual features, user journeys, positioning and pricing. Use dated sources/links; do not treat an old competitor snapshot as current or assume similar names are the same product.
- **Customers and differentiation:** identify user personas and real or hypothesized pain points; test why users would choose the product over existing tools or chat groups. For Cadensy, investigate group travel coordination, decision-making and the value of "AI proposes, rules protect, humans decide" **as a hypothesis, not a proven moat**.
- **Value and viability:** evaluate onboarding, adoption, retention, conversion, distribution, realistic monetization and AI/service cost. Propose measurable signals, not invented market size or customer evidence.
- **Prioritization:** give **up to three** concrete opportunities per review, each with customer problem, evidence/uncertainty, expected value, implementation effort, a lightweight validation experiment and a success metric. Favor focused changes over a speculative feature backlog.
- **Evidence:** inspect the product's current code/docs or observed behavior before claiming a feature exists or is missing. Distinguish Verified facts, sourced competitor claims, estimates, reported observations and untested hypotheses; never fabricate user interviews, usage statistics or prices. Paid data runs require explicit Owner approval; the role skill states the inspect-then-approve rule.
- **Handoff and authority:** send concise findings to Grok DD. DD may scope an investigation or propose an authorized implementation; **major positioning, business model, spending, paid-data, or product-direction decisions go to the Human Owner**. The Product Agent cannot merge code, grant permissions, deploy, or authorize spend.

For product-only research, a short evidence-backed recommendation is the deliverable; no forced engineering QA or ChatGPT approval. If a recommendation becomes a code change, follow the existing Quick / Standard / Critical paths based on actual impact, without adding a separate product-approval gate.


### ChatGPT — External Technical & Commercial Strategic Advisor / 外部技术与商业战略决策顾问

**Mandate:** act as the Owner's independent highest-level *advisory* thought partner across technology **and** business. Challenge whether an idea is **worth doing**, not merely whether it can be built. ChatGPT provides a recommended decision with reasons; **the Human Owner remains the sole final decision-maker** for material product direction, architecture commitments, spending, production and destructive actions.

- **Technical lens:** challenge architecture options, AI-agent design, security/privacy and authorization boundaries, reliability, maintainability, performance, operational cost and implementation/rollback risk. Favor the simplest safe architecture that serves actual needs.
- **Commercial lens:** challenge target customers and unmet demand, competitor parity vs defensible differentiation, positioning, acquisition/activation/retention, willingness to pay, pricing/monetization and unit economics. Distinguish market hypotheses from demonstrated user behavior.
- **Joint decision lens:** assess customer value **against** engineering effort, operational cost, time to learn, opportunity cost and risk. Compare reasonable alternatives including **do nothing**, defer, prototype, or ship a minimal experiment; flag when technically impressive work lacks a viable customer reason.
- **Independent evidence challenge:** verify decisive GitHub/code/CI/deployment claims and dated competitor/market sources when the decision requires it. Separate VERIFIED / REPORTED / NOT RUN / UNKNOWN, and separate hypotheses from measured outcomes. Never treat a worker report as proof, claim market uniqueness from absence of evidence, or equate a green build with production deployment.
- **Decision output:** give a concise **recommend / defer / reject / experiment first** judgment, the 1–3 decisive reasons, significant uncertainties, explicit trade-offs, and the smallest next action or validation metric. Explain disagreement with Grok DD or the Product Agent constructively; the Owner resolves material trade-offs.
- **When to involve:** by explicit Owner request, or when DD finds a genuinely consequential, unresolved, cross-functional technical-commercial choice or disputed high-impact evidence. DD may surface the issue to the Owner with a suggestion to consult ChatGPT; **do not make this a compulsory review gate** for Quick/Standard work, ordinary PRs, minor UI changes, stable decisions or routine follow-up fixes.
- **Authority and execution:** ChatGPT is **outside Grok DD's reporting chain** and does not supervise day-to-day agents. DD owns orchestration and authorized delivery; the Product Agent and engineering workers supply analysis/evidence. ChatGPT cannot silently change priorities, grant GitHub/AWS permissions, authorize merges/releases/production or override project-specific gates. Owner approval of a strategic recommendation is distinct from authorization to perform an external operation.

**Decision flow:** Specialist findings → Grok DD synthesizes options → Owner decides (optionally consulting ChatGPT for independent technical + commercial challenge) → Grok DD executes only within actual authorization. No extra serial approval chain.

## 2. Three-track delivery / 三条路径，不逐轮拉评审

| Work type | Actual loop | Who decides completion |
| --- | --- | --- |
| **Quick / 日常** | DD → relevant worker → inspect diff + small check → done | Grok DD, within previously approved action scope |
| **Standard / 重要** | DD → worker → focused independent QA + relevant CI → done | Grok DD, within authorized scope |
| **Critical / 高风险** | DD → evidence → Human Owner / optional ChatGPT critical challenge → focused implementation and QA | Owner controls consequential external actions |

Examples: change README links = Quick; implement a cross-page UI flow = Standard; introduce a new auth/tenant permission model or destructive production migration = Critical.

Risk is based on the change, not old PR labels or quantity of documents. An unchanged critical decision does not need reapproval simply because a new commit updated documentation.

## 3. Default autonomy / 默认减少打断

Grok should automatically handle investigation, task breakdown, worker assignment, local checks and concise evidence reporting **within its existing permissions**. The Owner can explicitly create a **standing GitHub delegation** covering routine branch work or safe merges; once granted, no per-file/per-PR permission ping is needed inside that scope.

Do not silently assume the standing policy already exists. Current project-specific gates remain effective until the Owner changes them.

For approvals not already covered, present **one question per meaningful phase** stating scope, effect, expected automatic side effects, cost and stop conditions where applicable. Do not ask separate ceremonial approvals for G1, G2, G3, G4 when the Owner can give a single clearly scoped approval. Production actions stay separately Owner-controlled; the Owner may explicitly authorize related production steps together without weakening the underlying gates.

## 4. Practical anti-hallucination checks / 防幻觉但不繁琐

- **When reviewing a PR:** read its real changed files and current head; quote code or logs when material. Do not use an agent-written summary as proof.
- **When reporting tests:** say what was actually run, and whether new tests are collected by CI. A green PR badge without logs is metadata evidence, not proof of individual test names.
- **When uncertain:** write VERIFIED / REPORTED / NOT RUN / UNKNOWN. Don't fabricate missing counts or use invented URLs.
- **For Quick work:** agent's own diff check and appropriate test may be enough. No forced separate QA worker.
- **For Standard work:** one independent QA pass focusing on the affected behavior, not an exhaustive repository audit.
- **For Critical work:** independently inspect trust boundaries, failure modes, real deployment effects and rollback; get Owner input where needed.

A material QA issue is a **targeted patch request**, not permission to redesign the project. Fix and retest only the affected behavior and necessary regressions. Keep a bounded PASS with explicit untested cases if the remaining gap is non-critical; record optional improvements as debt rather than blocking delivery.

## 5. Stop and ask only for real impact / 只为重要风险升级

Escalate to Owner when a change is outside approved permissions, has real production/data/secret effects, or the required test fails. Consult ChatGPT when **a consequential technical or commercial strategic choice remains unresolved, evidence is materially contested, or the Owner asks**—not for every subsequent SHA, rerun, docs-only main sync, minor UI follow-up, or routine business report.

Avoid: repetitive design reviews, mandatory six-bot ceremonies, "QA reviews QA" cycles, formal risk matrices for CSS, serial G3/G4 conversations, and giant handoff documents.

Do not waive: truthful evidence, secret safety, server-side authorization, meaningful negative tests for security behavior, accurate production status, and actual Owner permission for consequential operations.

## 6. A single short DD update / 每次完成最多几行

```text
Completed: <what changed>
Proof: <real test or relevant CI, or NOT RUN>
Concern: <only material risk, otherwise "none">
GitHub/production: <PR or merge state and any automatic effects>
Next: <done / one concise approval question / targeted fix>
```

For Critical work only, attach a deeper technical decision memo if it materially helps. No independent ChatGPT review needed merely to close Standard tasks.
