---
name: cross-tool-engineering-workflow
description: "Manual, vendor-neutral handoff and delivery workflow across ChatGPT, Grok, Antigravity and Codex using existing Git repository evidence, minimal context and usage-budget awareness."
---

# Cross-tool engineering workflow / 跨工具研发协作 (pilot)

Different products, accounts and chats do not share state automatically. Never claim another tool was invoked, synchronized, reviewed, or tested without evidence. Do not introduce a mandatory orchestrator, multi-agent API, external memory service or paid calls. The Owner may switch executors when availability or quota changes.

## Default
- One task, one active implementation owner. ChatGPT or another advisor can help reason and draft a bounded prompt; choose Grok, Antigravity or Codex for actual execution based on capabilities/access/quota. No fixed brand hierarchy. A second model only for a material independent review or blocker, not every task. No duplicate full-codebase research or repeated context dumps.
- The existing project repository is the shared engineering state: AGENTS.md for durable instructions; the existing active task/decision record for current state; branch + exact SHA + diff + test evidence for implementation. Reuse these files; do not create a new tracker or force a new document per task. Keep private notes/secrets outside public repos. Codex and Antigravity support AGENTS.md; for tools without repository access, supply only the relevant excerpt and evidence. Shared files are a manual contract, not automatic chat synchronization.
- Start from current actual ref, verify source and working tree; never assume another tool's local uncommitted edits are available. If working across machines/workspaces, commit and push only within authorization, or explicitly supply a patch. Avoid parallel edits to the same paths; partition independent work only if useful.
- Transfer a compact handoff, ideally under 150 words plus evidence links: goal + non-goals; repo/ref/SHA; relevant paths and agreed decision; done/verified vs not run; exact next action; permission/stop conditions. Receiver reads relevant sources rather than replaying transcript. At close report changed paths, evidence, remaining blocker if any, and stop.
- Human attention: present only real decisions/blockers; batch related questions; park nonurgent findings without creating tasks. No automatic next phase. Keep safety, data integrity, privacy, authorization and proportional tests; follow [Evidence Harness](../github-evidence-harness/SKILL.md). Existing project permissions, branch protections and production/paid/destructive rules remain unchanged. This skill grants no permission.
- Quota: prefer a single capable executor for a bounded task, use shorter delta prompts and pinned source links, avoid repeated high-effort reviews; if quota is exhausted, stop or hand off once. Do not promise savings or infer a plan's limits. No extra calls merely to synchronize.

Example prompt: "Continue TASK-ID in REPO at SHA on BRANCH. Read AGENTS.md and the existing task record PATH, then inspect only the relevant code. Goal: X; non-goals: Y. Prior verified evidence: LINK. Do Z; run targeted checks, update the existing record, and stop. No merge/deploy/spend unless authorized."

References: [AGENTS.md](https://agents.md/), [Codex instructions](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide), [Antigravity instructions](https://antigravity.google/docs/learn/prompting/). Verify tool-specific behavior for the installed version. These sources document instruction conventions, not cross-product shared memory.
