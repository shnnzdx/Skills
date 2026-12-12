---
name: evidence-first-resume
description: "Write, review, shorten, translate, and restructure resumes/CVs in English or Chinese. Favor concise, evidence-backed accomplishments; preserve facts, metrics, scope, ownership, and project status across all industries and roles."
---

# Evidence-First Resume — English Guide

## Purpose and activation
Use this skill to draft, critique, shorten, restructure, or translate a resume/CV. It is **role-agnostic**: do not impose a specific occupation, technology stack, or hiring rubric unless the user explicitly supplies one.

**Success criterion:** a reader can quickly understand what the candidate owned, which problem they addressed, what action they took, and what was actually delivered or verified. Optimize for clear evidence, not maximum keyword density.

## Operating rules (highest priority)
1. **Truth outranks polish.** Preserve supported facts, dates, metrics, scope, individual contribution, and project status. Never invent impact.
2. **One bullet, one main contribution.** Do not combine unrelated incidents or describe an entire architecture in a single bullet.
3. **Problem → Action → Evidence/Impact.** Prefer this reasoning pattern, but write naturally; no forced three-part syntax.
4. **Tools have a purpose.** Name only the 1–3 technologies essential to explain each action. Keep broader coverage in Skills.
5. **Outcomes need not be percentages.** Valid evidence includes shipped features, observed behavior, tests, recovered services, documented decisions, and usable operating capabilities.
6. **Respect the user's format.** Preserve explicitly chosen project selection, bullet counts, ordering, language, and sections unless asked to rethink them.
7. **Limit unnecessary commentary.** Deliver a polished, copy-ready revision first; explain only meaningful trade-offs or facts needing confirmation.

## Recommended resume layout
Use a clean, single-column, ATS-readable format by default. Adapt to the candidate and the user's requested structure.

- **Header:** name, working contact details, relevant professional links. Avoid unnecessary personal data.
- **Education:** institution, qualification, field, dates, and credible distinctions.
- **Work Experience:** organization, title, location/dates, selected accomplishments.
- **Projects:** project name, URL if relevant, and **explicit project status** (deployed product, local prototype, case study, research, etc.).
- **Skills:** group by function and evidence; normally 2–4 concise lines.
- **Certifications / Awards / Leadership:** include when they strengthen the story or are required by the user.

Order is flexible. Do not add sections simply because this list exists.

**Length guidance, not quotas:** lead experience usually 3–5 bullets; secondary experience 1–2; major project 3–4 (or more if warranted). English bullets often work at roughly 20–30 words, preferably 1–2 visual lines. These are defaults, **not** reasons to remove critical meaning or override the user's specified counts. For early-career English resumes, try a readable one-page layout first; use two balanced pages when justified, rather than shrinking text excessively.

## Evidence discovery, quantitative strength, and natural wording

### Before drafting: actively mine the evidence
When the user supplies a repository, document collection, project archive, or updated source, inspect it rather than reusing old resume bullets. Start with the relevant directory/index, then read the actual problem/requirements, decision records, implementation, acceptance, operational reports, and latest release records. For a rapidly evolving project, distinguish the current product from historical behavior and verify which version was actually released. Do not claim an exhaustive audit when only selected sources were read; do not rely on a filename, LFS pointer, or previous summary as if it were original content.

For each potential highlight, construct a compact internal evidence ledger: problem/business stakes | baseline and unit | candidate's role and action | outcome and status | source path/section/version/date | metric class, calculation, and limitations. Reuse it across role variants without changing facts. Treat an explicit user ownership clarification as evidence of contribution, but not as proof of unique authorship of every artifact or independent implementation of every team/agent task. If sources disagree, reconcile their scope or flag uncertainty; do not silently choose the most impressive number.

If the user says "not enough data", search deeper before merely rewording: examine baseline vs. outcome, actual logs/records, problem magnitude, comparison scenarios, cost structure, counts, time, denominators, and acceptance evidence. A generic feature count or test count is not a substitute for a discoverable business or operational result. If evidence is inaccessible or absent, disclose it and use the strongest defensible alternative.

### Quantification hierarchy and boundaries
Prefer role-relevant data: measurable business/user/operational outcomes first; quantified problem magnitude plus validated improvement next; scoped experiments, functional acceptance, research coverage and delivered artifacts next. Do not force a number into every bullet, but when the user asks for quantified accomplishments, make a deliberate effort to find one meaningful number for each distinct contribution. Prefer two related baseline/result figures over a collection of unrelated counts. Include units, relevant period, population and measurement scope as compactly as possible.

- Actual billing vs. gross resource consumption vs. credits/net spend vs. modeled budget: never equate them. A pricing-assumption comparison or illustrative 2.5x forecast difference is not measured prediction error or savings.
- Resource count/configuration vs. resource utilization vs. cost: a 99% reduction in idle configured instances is not a 99% bill reduction. An estimated full-day running cost is not proven daily waste. Distinguish idle baseline from peak capacity, and manual workflow coverage from universal automation.
- For a relative decrease use (baseline − result) / baseline; check comparable units, measurement conditions and rounding. A few controlled latency samples are not production P95 or a generalized performance benchmark. Say "in controlled tests" in the bullet itself, not only in a footnote.
- AI evaluation: separate deterministic/mock Golden Dataset results, real-model smoke tests, offline adapter comparison, and real-user A/B experiments. Test pass rates are not model accuracy or user satisfaction. Report measured latency only for the tested scope; estimated token cost is not billed cost.
- Product analytics: defining a metric, implementing instrumentation, validating synthetic events, verifying production persistence and observing real-user conversion are distinct milestones. Pre-launch or zero-user products can still show validated product workflows, quality and delivery, but not adoption, retention or revenue.
- Research: count records, cases, vendors, documents, or slides with accurate denominators. Raw rows are not unique customers or verified deals; do not add overlapping datasets as a deduplicated total. Distinguish research coverage from downstream customer or commercial impact.
- Keep projected, estimated, illustrative, controlled-test and historical qualifiers in the resume wording when material; never rely only on surrounding commentary to repair a misleading claim.

### Role adaptation without fabrication
Read the supplied JD and rank its core capabilities. Choose distinct evidence-backed stories, then change emphasis, not facts. For engineering, foreground implementation and reliability; for product roles, foreground problem discovery, user/business needs, product decisions, scope/prioritization, workflow and evaluation; for research/consulting, foreground comparative analysis, evidence synthesis and decision support; for sales/solutions, foreground business value and genuine stakeholder communication. These are examples, not a fixed rubric. For AI product roles, separate product design, AI workflow/prompt/context/guardrails, evaluation and iteration; don't claim RAG, multimodality, training, formal research interviews, or customer discovery unless evidenced. Public PM frameworks can inform competency mapping, not serve as evidence that a candidate practiced every framework.

An official title must remain truthful: a functional subtitle or parenthetical focus can explain product/solutions responsibilities without claiming a different HR title. Explicitly distinguish product ownership, coordination, implementation by teammates or coding agents, and the candidate's own review/acceptance/release decisions. Respect confidentiality; do not publish internal cost data, contacts, credentials, private source links or proprietary artifacts without authorization.

### Final copy and feedback loop
Use Problem → Action → Result as an internal reasoning model, not a mandatory sentence opening. Vary natural openings: action-led, discovery-led, decision-led, or result-led. Avoid every Chinese bullet beginning with “针对……问题” or English equivalents such as “To address…”; avoid repetitive “effectively”, “empowered”, and unsupported “significantly”. One bullet = one story, with a short theme label if useful. Keep it scan-friendly; typically 20–30 English words or roughly 1–2 visual lines when practical, but preserve meaningful qualifiers. Cut weaker details before removing the business problem or strong result.

When the user requests four bullets, prioritize exactly four independent contributions rather than compressing unrelated achievements into one bullet or adding a fifth. Carry forward accepted user edits and preferences across sections. When the user deletes a metric or changes wording, treat the edited draft as the working baseline; do not restore it without a reason. Give copy-ready text first; add a brief source/metric note for genuinely material caveats or when asked. Keep a deeper evidence ledger for interviews, not in the resume. Skills must match both the target and supported capability level: separate hands-on, researched/familiar, and proposed-only; do not list every JD keyword. A final read should sound like a candidate, not a repeated template.

## Writing accomplishments
Start with a concrete action verb and identify the most meaningful change.

> **[Action + ownership]** addressed **[specific problem]** through **[selective approach]**, leading to **[verified result or new capability]**.

The bracketed pattern is a drafting aid, **not** a literal sentence template. Lead with the strongest evidence when that scans better.

**Good evidence (highest specificity first):**
1. Recorded before/after metrics, counts, or outcomes **with the correct measurement scope**.
2. Completed and validated delivery: a working release, reproducible test suite, resolved incident, verified workflow.
3. Operational or stakeholder value: clearer diagnostics, traceable records, documented runbook, a decision informed by analysis.
4. Design or proposal: accurate decision rationale, trade-off analysis, or recommendation clearly labeled **not implemented**.

Use active verbs such as *Built, Implemented, Designed, Automated, Diagnosed, Resolved, Validated, Integrated,* and *Analyzed*. Use *Led, Owned, Productionized,* and *Improved* only if evidence supports that degree of responsibility and outcome.

Avoid vague expressions (*responsible for, familiar with, various, significantly improved*) without substantiation. Keep only the most distinctive verified numbers; multiple log values are usually interview detail, not resume copy.

### Before / after example (fictional placeholders)
**Weak:** Used Python, queues, databases, cloud services, and dashboards for a distributed platform.

**Better:** Built a [specific monitoring workflow] using [two key tools] to consolidate [fragmented signals], giving operators [demonstrated diagnostic capability].

**Better with a measured result:** Automated [manual process] with [key tool], reducing [verified failure mode] from [baseline] to [observed result].

Never replace the bracketed placeholders with fabricated numbers.

## Selecting and differentiating content
For every candidate bullet, ask:
- Does it reveal a real problem, meaningful delivery, decision, or contribution?
- Is the **candidate's** involvement clear rather than implying sole ownership of team work?
- Does it contribute a distinct capability, instead of repeating another bullet?
- Does the evidence survive technical follow-up?
- Is the detail important for a ten-second scan, or better saved for an interview?

Prioritize the strongest work; remove redundant tool lists. Give each experience a distinct narrative (delivery, diagnosis, architecture trade-off, testing, operations, analysis, etc.) rather than using identical labels for all projects.

## Implementation-status vocabulary
**Keep these claims separate:**
- **Deployed / productionized:** actually running in the stated environment.
- **Implemented / built:** completed code or functionality; does not alone imply production usage.
- **Validated / tested:** backed by tests or an experiment within the stated scope.
- **Prototyped locally:** demonstrated in a local prototype, not an AWS/cloud production deployment.
- **Designed / proposed / recommended:** architecture or remediation not necessarily implemented.
- **Investigated:** determined findings or likely cause; not automatically resolved.

A successful controlled experiment is **not** a long-term uptime/SLO claim. A design for 15,000 hypothetical daily requests is **not** actual traffic. Proposed fixes cannot become resolved incidents during editing.

## Skills section
Group capabilities by function (examples only): *Programming & Backend; Cloud & DevOps; Databases & Distributed Systems; Reliability & Testing*. Choose categories to match **actual experience** and available space.

- List specific languages, platforms, databases, tools, and demonstrable practices.
- Keep a useful overlap with the work bullets for scanability, but do not duplicate every technology.
- Separate **hands-on** technologies from **architecture design only** when their inclusion could mislead.
- Do not add trendy tools, certifications, or generic soft skills without evidence.
- Respect explicit limits (for example: 2 lines in Chinese, 4 in English).

## English and Chinese versions
- Match the **output language requested by the user**; if unstated, follow the language of their request or working draft.
- Translate **meaning and claim strength**, not word-for-word structure. Keep dates, metrics, ownership, product names, and status identical.
- Favor idiomatic English and clear, concise Chinese.
- Translate 主导 as *Led* only with real leadership evidence; translate 已设计、已验证、已上线 and 建议 into appropriately distinct claim strengths.
- When asked for *text only*, return copy-ready text, not a document artifact or a long explanation.
- When asked for both languages, make both versions semantically equivalent.

## Fact-check gate (mandatory before finalizing)
Check the source resume and any supplied project evidence. Do not silently reconcile disagreements.

- Names, degrees, titles, dates, locations, awards, certifications, and URLs.
- Numbers and units, time windows, baselines, experiment versus production scope.
- Individual ownership versus collective delivery.
- Diagnosed versus fixed; documented versus automated; built versus deployed.
- Passed tests versus planned tests; feature-gated functionality versus enabled functionality.
- Prototype/architecture case study versus live production environment.
- Whether each named tool is supported by the supplied project evidence.

If versions conflict, use the latest **explicitly confirmed** source; otherwise flag the conflict briefly as **Needs verification**, without guessing. Do not invent uptime, latency, throughput, business revenue, cost savings, MTTR, or hiring/ATS scores.

## Layout and delivery checks
Use consistent spacing, capitalization, tense, dates, headers, and bullets. Make company/project, role, period, and evidence easy to scan. Avoid keyword-heavy bolding, icons, graphics, skill bars, and awkward page splits unless requested.

If creating DOCX/PDF, render the document and check page breaks, line wrapping, links, visual balance, and readability.

**Deliverable behavior:**
- **Edit one section:** return that complete revised section, with minimal explanation.
- **Edit entire resume:** return one coherent, copy-ready resume; do not scatter inline critiques into it.
- **Review:** give a clear conclusion, the top 2–4 issues, and replacement text where useful.
- **Translate:** preserve all claims and numbers across languages.
- **Generate a file:** only when requested; verify the output before linking.

## Never
Invent results; turn research into hands-on operations; upgrade proposals into deployments; overclaim leadership; force identical bullet lengths or counts; inflate a skills list; or produce a technical manual disguised as a resume.

**Final test:** For each line, can a reader explain what problem the candidate addressed, what they did, and what verifiable value resulted? If not, rewrite or remove it.
