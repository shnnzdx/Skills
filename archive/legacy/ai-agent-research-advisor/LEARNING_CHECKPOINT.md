# AI Agent Teacher — historical learning checkpoint

## Confirmed checkpoint (2026-12-14; Owner confirmed 2026-12-15)

The Owner confirmed the following previously reported Teacher-session coverage on 2026-12-15. This is a dated learning record, not a claim of demonstrated mastery or independently audited lesson transcripts.

| Phase | Coverage | Status |
| --- | --- | --- |
| 00 — AI Agent Fundamentals | 8/8 lessons | Covered; mastery not fully assessed |
| 01 — Agent Harness Engineering | 01.01–01.03 and 01.04.01–01.04.03 | Covered; mastery not fully assessed |
| 01 — next lesson | 01.04.04 Native Middleware & Travel-scoped Harness | Next recorded lesson; verify against the latest actual Teacher session |

Sources: earlier Teacher-session progress summary as reported in the conversation, explicitly confirmed by the Owner; [original advisor §3 and §7](SKILL.md). Section 3 originally places Model Engineering at Phase 01. Section 7 records the subsequent Cadensy-aligned Phase 01 Agent Harness Engineering direction and model engineering/evaluation as cross-phase concerns. Preserve both historical records and existing lesson IDs; do not infer that the originally planned Model Engineering phase has been completed.

## Approved curriculum — Owner confirmed 2026-12-15

The Owner adopted the revised Phase 00–11 learning path and Spiral Learning approach on 2026-12-15. This is the canonical course map for the Owner's ongoing Teacher sessions; the original advisor's §3 and §7 remain intact as historical references. Keep existing Phase 00/01 lesson identifiers and actual coverage. Model Engineering moves to Phase 02; it is not marked completed.

### Complete learning path

| Phase | Module | Learning objective and scope | Historical §3 phase |
| --- | --- | --- | --- |
| **Stage I — System-level understanding** | | | |
| 00 | AI Agent Fundamentals + architecture review | LLM, chatbot, workflow, agent, instructions, tools, state, environment, execution loop, termination and feedback; understand a representative request end to end. | 00 |
| 01 | Agent Harness Engineering | Understand how a complete agent system is organized, executed and controlled: runtime, middleware, context, tools, planning, memory/state, budgets, safety, feedback and evaluation. Establish responsibilities, mechanisms and trade-offs at system level; distinguish application, development and evaluation harnesses. | Added in later §7 direction |
| **Stage II — Core technical foundations** | | | |
| 02 | Model Engineering | Inference, tokens and context windows, structured outputs, reasoning, model/provider selection, quality, cost and latency. | 01 |
| 03 | Agent Frameworks | PydanticAI, LangGraph, plain code and relevant SDKs; runtime, state and tool abstractions, framework selection and when not to use a framework. | 02 |
| 04 | Tool Engineering | Function calling, typed contracts, MCP vs direct APIs, trustworthy retrieval, freshness/provenance, provider adapters, timeout, caching and rate limits. | 03 |
| 05 | Context Engineering | Instructions, task state, scoped retrieval, context selection, compression, context budgets, grounding and RAG where a real retrieval problem exists. | 04 |
| 06 | Memory & State | Conversation history vs authoritative application state, short/long-term memory, privacy, persistence, concurrency and staleness; vector databases only when justified. | 05 |
| **Stage III — Complex agent system design** | | | |
| 07 | Planning & Reasoning | Task decomposition, constrained search, ReAct-style loops, deterministic rules/heuristics, optional solvers and group preference/fairness modeling. | 06 |
| 08 | Orchestration | Deterministic workflows, routing, parallel tasks, evaluators and selective multi-agent; distinguish application-time agents from development-time coding agents. | 07 |
| 09 | Reliability & Safety | Grounding, prompt injection, tool permissions, error recovery, execution budgets, human confirmation and failure modes. | 08 |
| 10 | Evaluation | Representative tasks, independent graders, repeated trials, baseline/ablation, real vs fake provider evidence and failure diagnosis. | 09 |
| **Stage IV — Optional advanced topics** | | | |
| 11 | Advanced Experiments (optional) | Proactive monitoring, dynamic replanning, adaptive retrieval and other advanced techniques only when useful. | 10 |

### Spiral Learning / 螺旋式学习

Maintain one active learning topic, not multiple parallel courses. Revisit concepts at progressively greater depth when the curriculum reaches their dedicated module, without repeating the entire earlier lesson.

For example, Context is introduced in Phase 00, its system responsibility is understood in Phase 01, and its mechanisms, application and trade-offs are explored systematically in Phase 05. The Architect explains only the context decisions necessary for actual Cadensy work; the Researcher investigates advanced methods on demand. Their outputs do not automatically become new Teacher lessons.

Use Phase 01 as a bounded system-level introduction. Finish its necessary remaining lessons at L3, then proceed to Phase 02 Model Engineering rather than following every new Cadensy development task. Model engineering, evaluation, security and basic observability may appear throughout when necessary; their dedicated phases consolidate understanding without duplicating complete courses. If a prerequisite is missing, explain only what is necessary and return to the active topic. Default to L3; deeper implementation or research is optional by request.

**Course order follows the knowledge system; examples follow the project; learning depth follows the Owner's capability goals.** Do not make study follow project delivery speed or turn each optimization into homework. Retain the complete map but pursue only the current bounded lesson. Do not generate a new parallel curriculum, interview question bank or mandatory review schedule.

### Resume the current lesson

The last Owner-confirmed recorded next lesson is **01.04.04 Native Middleware & Travel-scoped Harness**. Check the actual Teacher session for any newer lesson record before resuming. Previously covered lessons are not proof of mastery; use brief prerequisite recall only when useful. This record does not certify the number of remaining Harness lessons.

The curriculum is approved, but subsequent changes require explicit Owner agreement. Follow the [active Teacher Skill](../../../skills/ai-agent-research-advisor/teacher/SKILL.md) for teaching methods and role boundaries. The original historical advisor remains unmodified.
