# Agent Skills — Personal Team Workflows

Reusable skills for a small AI-assisted engineering team, plus evidence-first resumes and interviews.

**默认：少流程、重结果、证据真实。** 按任务选用可用的 AI 工具；不是每个 PR 都需要独立 QA、ChatGPT 复审或多级审批。只有有实际风险的工作才加审查强度。

## Human-centered learning / 以人为中心的学习

- **One human learning thread.** Choose one bounded active topic, define the depth/stop condition, teach prerequisites only as needed, then consolidate before moving on. Related nonessential material can wait. AI workers may operate independently within authorization; the Owner does not have to absorb every result.
- **Depth by purpose.** L1 awareness; L2 mechanism; L3 application/trade-offs and independent explanation (default for interview learning); L4 engineering design/verification; L5 research. Higher depth is not universally better. Do not infer mastery from a generated artifact or a completed implementation.
- **Understanding and retrieval.** First principles, a worked example, one relevant application, then a brief independent explanation or prediction; correct actual gaps. Respect requests to stop or use a different format. No mandatory exams, daily quotas or homework.
- **Two tracks, a narrow bridge.** Delivery may progress while systematic learning follows its own sequence. Architect batches related decisions, gives a plain-language overview and owns technical analysis/evidence within actual access; the Owner needs enough understanding of material risks and consequences for meaningful authorization, not to verify every technical claim. At meaningful closure optionally surface at most one transferable concept or existing case; do not interrupt the Teacher topic or make learning a delivery gate. No mandatory study of every change. No new task merely because a related idea exists.
- **Batched co-design.** Discuss product preferences and meaningful trade-offs together using concrete alternatives; consolidate related choices and revisit only unresolved material issues. Delegate routine evidence-driven technical analysis and verification within existing permissions. Do not confuse a technically valid recommendation with the Owner's desired product behavior.
- **Attention and quota.** Limit handoffs and repeated research, use repository evidence/deltas, surface only decision-relevant findings. Allow a task and the day's learning to end. Do not make rest conditional on productivity.

Evidence informing this policy (not a universal proof): [Anthropic, AI assistance and coding skills, Jan 2026](https://www.anthropic.com/research/AI-assistance-coding-skills) — small randomized task, immediate comprehension and exploratory interaction patterns; [Simon Willison, Linear walkthroughs](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/) — practitioner technique; [worked examples and retrieval practice](https://www.sciencedirect.com/science/article/pii/S0959475225001203). Apply as a lightweight pilot rather than build a new harness.

## Skills

| Skill | Entry | Purpose |
| --- | --- | --- |
| **Documentation Maintenance Lead / 通用文档维护负责人** | [`skills/documentation-maintenance-lead/SKILL.md`](skills/documentation-maintenance-lead/SKILL.md) | Cross-project documentation audit, README and architecture design, release notes, metadata, durable standards and evidence-backed delivery |
| **Faithful Content Renderer / 忠实内容呈现** | [`skills/faithful-content-renderer/SKILL.md`](skills/faithful-content-renderer/SKILL.md) | Verbatim user text in ordinary webpage-style Markdown; formatting only by default, summarization only with explicit double-quoted instruction |
| **Personal Agent Engineering Curator / 个人工程经验维护** | [`skills/personal-agent-engineering-curator/SKILL.md`](skills/personal-agent-engineering-curator/SKILL.md) | Resume the Curator role in a new session; distill project evidence, maintain Skills, and advise on project-owned harnesses |
| **AI Agent Teacher (L3)** | [`skills/ai-agent-research-advisor/teacher/SKILL.md`](skills/ai-agent-research-advisor/teacher/SKILL.md) | One active learning topic, foundations, application and independent explanation |
| **AI Agent Researcher (L5)** | [`skills/ai-agent-research-advisor/researcher/SKILL.md`](skills/ai-agent-research-advisor/researcher/SKILL.md) | On-demand research for a concrete project decision |
| **AI Agent Architect (L4, pilot)** | [`skills/ai-agent-research-advisor/architect/SKILL.md`](skills/ai-agent-research-advisor/architect/SKILL.md) | Engineering problem, options, co-design, verification, reflection |
| **AI Agent Advisor / 学习与工程顾问** | [`skills/ai-agent-research-advisor/`](skills/ai-agent-research-advisor/) | Shared parent for three independent roles; not a fourth role |
| **GitHub Evidence Harness — Lite** | [`skills/github-evidence-harness/SKILL.md`](skills/github-evidence-harness/SKILL.md) | Quick / Standard / Critical review, real GitHub evidence, simple action boundaries |
| **Backend Agent / 后端技术负责人** | [`skills/grok-multi-agent-orchestration/backend-agent/SKILL.md`](skills/grok-multi-agent-orchestration/backend-agent/SKILL.md) | Backend architecture, direct Codex coordination (when Owner-selected), API handoff, debugging, evidence, lean release and interview archive |
| **Frontend Agent / 前端技术负责人** | [`skills/grok-multi-agent-orchestration/frontend-agent/SKILL.md`](skills/grok-multi-agent-orchestration/frontend-agent/SKILL.md) | Interaction design, frontend architecture, API/state correctness, Codex/Cursor coordination, browser acceptance and retrospectives |
| **Product Agent / 商业与产品战略顾问** | [`skills/grok-multi-agent-orchestration/product-agent/SKILL.md`](skills/grok-multi-agent-orchestration/product-agent/SKILL.md) | Discovery, competitive intelligence, positioning, prioritization, metrics, and monetization; advises only |
| **Evidence-First Resume / 结果导向简历** | [`skills/evidence-first-resume/SKILL.md`](skills/evidence-first-resume/SKILL.md) | Bilingual, role-agnostic, evidence-backed resume writing |
| **Resume — English** | [`skills/evidence-first-resume/SKILL.en.md`](skills/evidence-first-resume/SKILL.en.md) | English guide |
| **S&B Interview / 情景与行为面试** | [`skills/evidence-first-sb-interview/SKILL.md`](skills/evidence-first-sb-interview/SKILL.md) | Verified behavioral and situational interview preparation |
| **Algorithm Interview Coach / 算法刷题教练** | [`skills/algorithm-interview-coach/SKILL.md`](skills/algorithm-interview-coach/SKILL.md) | NeetCode/LeetCode: staged explanation, Python basics, comprehension checks, independent coding, hint-first reviews, optional Notion archive |

[Interview English guide](skills/evidence-first-sb-interview/SKILL.en.md) · [Story bank template](skills/evidence-first-sb-interview/STORY_BANK_TEMPLATE.md) · [Interview README](skills/evidence-first-sb-interview/README.md)

## Engineering — three levels / 个人项目的审查强度

| Level | Typical work | Default workflow |
| --- | --- | --- |
| **Quick** | Docs, small CSS/copy, isolated safe tests | Worker checks diff and relevant test → task owner closes; **no mandatory QA** |
| **Standard** | Feature, cross-file state/API integration | Worker → **one targeted independent QA** → task owner closes |
| **Critical** | Auth, privacy, cross-tenant isolation, destructive data or risky production changes | Human Owner + targeted QA; **ChatGPT only for material critical architecture/security questions** |

Only use the checks needed for this change. Report real evidence, not a stack of artifacts. Don't request repeated reviews for unchanged executable code after a docs-only branch sync.

**Permissions are separate from review.** The Owner can grant a scoped standing delegation for routine GitHub changes, which removes repeated asks; this README does not itself grant it. A merge might auto-publish an image, so request approval for the combined effect **once** if not already delegated. Production/deletion/secrets require explicit Owner permission. Existing Cadensy restrictions remain until explicitly changed.

## How to use / 使用方法

**Development tools:** Use relevant [Evidence Harness](skills/github-evidence-harness/SKILL.md) sections. Select one executor and use existing repo state; do not assume shared chat or automatic orchestration.

**Skills maintenance / new session:** Load the [Personal Agent Engineering Curator](skills/personal-agent-engineering-curator/SKILL.md) and provide the relevant project/task/PR or new engineering question. The repository, not the old chat, is the durable source of experience. Invoke only when useful; this is not a delivery gate.

**AI Agent learning / research / design:** Load only [Teacher](skills/ai-agent-research-advisor/teacher/SKILL.md), [Researcher](skills/ai-agent-research-advisor/researcher/SKILL.md) or [Architect](skills/ai-agent-research-advisor/architect/SKILL.md) for the current task. The [parent directory](skills/ai-agent-research-advisor/) holds the three independent roles; load only the one needed.

**Documentation maintenance / new session:** Load the [Documentation Maintenance Lead](skills/documentation-maintenance-lead/SKILL.md) and provide the target repository, document or PR. Reuse project-owned documentation and brand conventions; consult presentation and release patterns on demand. This role is not a mandatory delivery gate.

**Resume:** Load the standalone [bilingual Resume Skill](skills/evidence-first-resume/SKILL.md) or [English guide](skills/evidence-first-resume/SKILL.en.md) with the candidate's evidence and requested language/length. The former root-level duplicates were removed; these `skills/evidence-first-resume/` files are the canonical sources.

**Interviews:** Load the S&B Skill; default to mastering one evidence-backed reasoning chain at a time. Keep fact, inference and hypothetical answers distinct.

**Algorithm practice:** Load the Algorithm Interview Coach Skill; teach one method at a time and review independent code with hints before showing a full correction.

Algorithm teaching examples: [Valid Sudoku complete walkthrough](skills/algorithm-interview-coach/examples/VALID_SUDOKU_FULL_WALKTHROUGH.md) · [Top K Frequent Elements complete walkthrough](skills/algorithm-interview-coach/examples/TOP_K_FREQUENT_ELEMENTS_FULL_WALKTHROUGH.md) · [Reusable session template](skills/algorithm-interview-coach/templates/PROBLEM_SESSION_TEMPLATE.md).

## Archive

[Archived interview coaches and historical role instructions](archive/README.md) are preserved for reference, not active defaults.

## Boundaries

This public repo contains no secrets, tokens or personal resumes. These skills do not alter any GitHub protection rule, AWS setting, existing authorization, or historical acceptance result.

**Default operating principle:** Quick work moves quickly. Important work gets relevant QA. Critical work gets deliberate judgment—not a bigger bureaucracy.
