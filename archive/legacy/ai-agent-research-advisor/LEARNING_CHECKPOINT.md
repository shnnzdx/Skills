# AI Agent Teacher — historical learning checkpoint

## Current checkpoint and Agent-first study order — 2026-12-16

The Owner explicitly requested preserving the learning completed so far and prioritizing application-level AI Agent study before returning to lower-level Model Engineering. This supersedes the earlier sequential Phase 02-first scheduling rule, not the Phase 00–11 module identities or historical records.

### Actual Teacher-session coverage

| Phase / Lesson | Topic | Coverage |
| --- | --- | --- |
| 00.01–00.08 | AI Agent Fundamentals | Covered (8/8); mastery not fully assessed |
| 01.01–01.03, 01.04.01–01.04.03 | Earlier Agent Harness lessons | Covered; historical IDs preserved |
| 01.04.04 | Native Middleware & Travel-scoped Harness | Covered |
| 01.05 | Agent Execution Control & Feedback | Covered |
| 01.06 | Agent Observability & Evaluation Feedback | Covered |
| 01.07 | End-to-End Agent Harness & Authority Boundaries | Covered; bounded Phase 01 system-level teaching complete |
| 02.01 | LLM Inference, KV Cache & Prefix Caching | Covered: causal attention and KV reuse, compute vs memory bottlenecks, KV memory scaling, prefix matching, multi-round token amplification, cache vs context efficiency |
| 02.02 | Decoding Strategy & Structured Generation | Covered: greedy/top-k/top-p/beam, renormalization, constrained decoding, grammar/token masking, generation-time vs post-generation validation, schema uncertainty |
| 02.03 | Reasoning Models & Test-time Compute | Deferred; not taught as a dedicated lesson |
| 03–10 | Application-level Agent modules | Dedicated lessons pending; earlier introductory coverage must not be repeated |
| 11 | Advanced Experiments | Optional |

Coverage records teaching, not demonstrated mastery. The Owner's supplied 32-page AI Agent notes are a deduplication baseline when accessible; do not publish the private notes or reproduce their contents in this repository. Earlier coverage includes tokenization/embeddings/attention/QKV, training vs inference, temperature/logits/softmax, context windows, basic reasoning/CoT/ReAct, prefill/decode/TTFT/TPS, structured outputs, basic agent loops and tools, runtime, framework introductions (PydanticAI, LangChain/LangGraph, SDKs), middleware, state, budgets, observability, planning and orchestration patterns. Reuse these as prerequisites, not repeated introductory lessons. Go deeper or skip; if a genuinely necessary gap appears, explain it briefly in the current topic. Do not require retaking a course solely because mastery has not been assessed.

### Effective study sequence (Owner-directed priority; Phase IDs unchanged)

00 → 01 → 02.01–02.02 (already covered) → **03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → resume 02 at 02.03** → 11 (optional, only as needed).

The exact lesson subdivision and order within a module remain a bounded Teacher planning choice, not a new mandatory syllabus. The application-first route is intended to build transferable understanding of Agents rather than chase every project PR. Model-level prerequisites may be explained just in time; remaining Model Engineering is deferred, not cancelled.

| Next order | Module | L3 emphasis beyond prior coverage |
| --- | --- | --- |
| 1 | 03 — Agent Frameworks | How a framework actually drives model/tool execution, state transitions and middleware; compare framework boundaries and choose abstractions on fit, not another framework survey |
| 2 | 04 — Tool Engineering | Agentic Search, tool contracts/protocols, evidence provenance, freshness and uncertainty, tool availability and result semantics |
| 3 | 05 — Context Engineering | Task-relevant evidence selection, working sets, context construction/compression, grounding and retrieval trade-offs |
| 4 | 06 — Memory & State | Run-scoped vs durable state, authoritative records, snapshots, versioning and consistency |
| 5 | 07 — Planning & Reasoning | Adaptive planning/research, candidate selection, hard vs soft constraints, heuristics/solvers, group preference and fairness, repair |
| 6 | 08 — Orchestration | Control flow, workflow/agent hybrids, selective delegation, parallel vs sequential execution |
| 7 | 09 — Reliability & Safety | Independent enforcement, stale evidence/state, permission and failure semantics, bounded execution |
| 8 | 10 — Evaluation | Independent grading, representative cases, baseline/ablation, repeated trials, false completion and diagnosis |
| 9 | 02 — Model Engineering (resume) | 02.03 Reasoning Models & Test-time Compute, remaining model selection/quality/cost/latency topics without repeating 02.01–02.02 |
| Optional | 11 — Advanced Experiments | Only when needed and explicitly chosen |

### Project relevance (dated reference, not a development assignment)

Read the [Planner design](https://github.com/shnnzdx/Cadensy/blob/a985f3bd4b97c3c59db0d7c3bb23539cf425328f/AI_enhanced/next-generation-agent/PLANNER_AGENT_DESIGN.md) and [living engineering record](https://github.com/shnnzdx/Cadensy/blob/a985f3bd4b97c3c59db0d7c3bb23539cf425328f/AI_enhanced/next-generation-agent/README.md) for appropriate examples. The 2026-12-16 repository records LangChain/LangGraph Planner with travel-scoped native middleware rather than wholesale Deep Agents, PA-03A adaptive research/skeleton/draft and PA-03B heuristic/CP-SAT optimization with independent validation. [PR #122](https://github.com/shnnzdx/Cadensy/pull/122) is merged. Group utility/fairness (PA-03C) and systematic adaptive repair (PA-03D) are subsequent design topics, not claims of completed capabilities. The documented offline v5 result is 12/16 on frozen synthetic research, not proof of live-provider quality. These are repository-record and PR-status observations, not a full source audit or deployment verification. Recheck current source for later implementation-specific claims.

**Next lesson: 03.01 — Agent Framework Execution Mechanics (LangChain/LangGraph).** Trace how a model ToolCall becomes a tool execution and ToolMessage, updates graph state, selects the next node/termination, and interacts with framework middleware; compare the same responsibilities in PydanticAI only where useful. Do not repeat definitions of Agent Loop, Node, Edge, State, Middleware, or a general framework survey. Target independent L3 explanation and application, not framework source internals or a coding task.

## Confirmed checkpoint (2026-12-14; Owner confirmed 2026-12-15)

The Owner confirmed the following previously reported Teacher-session coverage on 2026-12-15. This is a dated learning record, not a claim of demonstrated mastery or independently audited lesson transcripts.

| Phase | Coverage | Status |
| --- | --- | --- |
| 00 — AI Agent Fundamentals | 8/8 lessons | Covered; mastery not fully assessed |
| 01 — Agent Harness Engineering | 01.01–01.03 and 01.04.01–01.04.03 | Covered; mastery not fully assessed |
| 01 — next lesson | 01.04.04 Native Middleware & Travel-scoped Harness | Next recorded lesson; verify against the latest actual Teacher session |

Sources: earlier Teacher-session progress summary as reported in the conversation, explicitly confirmed by the Owner; [original advisor §3 and §7](SKILL.md). Section 3 originally places Model Engineering at Phase 01. Section 7 records the subsequent Cadensy-aligned Phase 01 Agent Harness Engineering direction and model engineering/evaluation as cross-phase concerns. Preserve both historical records and existing lesson IDs; do not infer that the originally planned Model Engineering phase has been completed.

## Approved curriculum — Owner confirmed 2026-12-15

The Owner adopted the revised Phase 00–11 learning path and Spiral Learning approach on 2026-12-15. This is the canonical module map for the Owner's ongoing Teacher sessions (the effective study order is updated in the 2026-12-16 checkpoint above); the original advisor's §3 and §7 remain intact as historical references. Keep existing Phase 00/01 lesson identifiers and actual coverage. Model Engineering moves to Phase 02; it is not marked completed.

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

Use Phase 01 as a bounded system-level introduction. Historically, the plan was to finish its necessary remaining lessons at L3, then proceed to Phase 02 Model Engineering. Phase 01 is now covered; follow the 2026-12-16 Agent-first scheduling update above rather than following every new Cadensy development task. Model engineering, evaluation, security and basic observability may appear throughout when necessary; their dedicated phases consolidate understanding without duplicating complete courses. If a prerequisite is missing, explain only what is necessary and return to the active topic. Default to L3; deeper implementation or research is optional by request.

**Course order follows the knowledge system; examples follow the project; learning depth follows the Owner's capability goals.** Do not make study follow project delivery speed or turn each optimization into homework. Retain the complete map but pursue only the current bounded lesson. Do not generate a new parallel curriculum, interview question bank or mandatory review schedule.

### Resume the current lesson

The 2026-12-15 historical next lesson was **01.04.04 Native Middleware & Travel-scoped Harness**; it and later lessons are now covered as recorded above. The current next lesson is **03.01 — Agent Framework Execution Mechanics (LangChain/LangGraph)**; Model Engineering resumes later at 02.03. Check for newer actual Teacher-session progress before resuming. Previously covered lessons are not proof of mastery; use brief prerequisite recall only when useful.

The curriculum is approved, but subsequent changes require explicit Owner agreement. Follow the [active Teacher Skill](../../../skills/ai-agent-research-advisor/teacher/SKILL.md) for teaching methods and role boundaries. The original historical advisor remains unmodified.
