---
name: evidence-first-resume
description: "Write, review, shorten, translate, and restructure resumes/CVs in English or Chinese. Favor concise, evidence-backed accomplishments; preserve facts, metrics, scope, ownership, and project status across all industries and roles."
---

# Evidence-First Resume / 结果导向简历

A bilingual, role-agnostic agent skill. **Language rule:** Respond in the user's requested language; if unstated, follow the language of their prompt or working resume. Use the same factual evidence and claim strength in English and Chinese.

> **Core:** Problem → Action → Evidence/Impact. Keep real achievements visible without turning a resume into a tool inventory.

**Quick execution checklist / 快速执行检查**
1. Read the candidate's actual source materials; separate fact from assumption. / 先读事实来源。
2. Respect specified scope, sections, bullet counts, and language. / 尊重用户格式。
3. Give each bullet one distinct contribution and only essential technologies. / 一条一重点。
4. Describe confirmed outcome or verified capability, not invented improvement. / 只写可证实结果。
5. Separate deployed, implemented, tested, prototyped, designed, and proposed. / 区分实施状态。
6. Deliver copy-ready text first; keep commentary short. / 成品优先，解释简短。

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

## Concise, copy-ready resume writing (all roles)
This skill is a **general resume-writing skill**, not a template for any particular job family. First understand the candidate's actual background, source evidence, target audience (if specified), and writing preferences. Choose the strongest supported contributions, then express them in clear, compact language. Tailor the emphasis to a supplied job description only when requested; never overwrite the candidate's real experience to imitate that role.

**Practical drafting workflow:** read evidence → identify personal ownership, problems, actions and verified results → select distinct highlights → draft → shorten repeated wording and excessive tool names → check numbers, dates and status → return a complete, copy-ready section. One bullet should communicate one core contribution. Prefer clear results, demonstrable capabilities or delivered artifacts over generic responsibilities; do not force metrics where none exist.

**Adaptive format:** A readable experience entry typically has organization/project, actual role, location or context, dates, and a small set of bullets. For Chinese entries, short **bold theme labels followed by a colon** can improve scannability; for English entries, strong action-led bullets may read better. Preserve the user's chosen style. Four bullets are appropriate when specifically requested or when a user approves that format, but they are **not mandatory across all resumes**. A short Skills section can group capabilities in a few compact functional lines. Do not add filler solely to satisfy a count.

**Brevity and continuity:** Once the user approves a tone, length and presentation, carry them through the remaining sections. If the user asks for the next section or a short revision, deliver the polished text first with little or no explanation. Offer detailed critique, multiple options, a scoring rubric, a table or interview coaching only when specifically useful or requested.

**Evidence gate:** Retain correct ownership, chronology, scope and the difference between researched, designed, recommended, tested, implemented and deployed. Internal collaboration is not automatically customer engagement; an investigation is not a fix; a projection is not realized savings. These are universal accuracy rules, not signals to prioritize any one profession.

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

---

# Evidence-First Resume — 中文指南

## 使用场景与目标
用于编写、审阅、精简、重组、翻译各类简历（Resume/CV），**不预设特定岗位**。只有用户明确提出目标岗位或职位描述时，才针对性调整关键词与内容顺序。

目标是让读者快速看懂：**候选人负责了什么、解决了什么问题、采取了什么行动、实际交付或验证了什么结果。** 重证据，不堆名词。

## 最高优先级原则
1. **真实高于润色。** 保留可证实的日期、数字、项目范围、个人贡献及实施状态，不虚构任何结果。
2. **一条 Bullet 一项主要贡献。** 不把无关事故或整份架构说明塞进同一条。
3. **Problem → Action → Evidence/Impact。** 这是思考框架，不要求机械三段式。
4. **工具服务于问题。** 每条正文尽量只写 1–3 个关键工具，其他技能放入 Skills。
5. **结果不一定是百分比。** 已上线功能、验证测试、事故恢复、可追溯记录、可复用诊断流程都可能是有效成果。
6. **尊重用户约束。** 项目取舍、条数、顺序、语言、章节已有明确要求时，不擅自修改。
7. **先给可直接使用的成品。** 少做与请求无关的长篇解释，有事实冲突时简短标注。

## 通用精简简历写作模式（适用于所有岗位）
本技能专注于**写好简历**，不绑定技术、销售、咨询或任何特定职业。先理解候选人的真实经历、原始材料、目标岗位（如有）及用户偏好的表达风格；从实际贡献中筛选亮点，再用简洁、专业、可核实的文字表达。只有用户提出岗位或 JD 时才有针对性地调整重点，**不为了贴合 JD 而改写事实**。

**实际写作流程：** 阅读经历及证据 → 区分个人贡献与团队成果 → 找到每段经历最有价值且不重复的贡献 → 按“背景/问题—行动—真实结果或交付”形成 Bullet → 删去冗余技术名词与套话 → 核对数字、日期和实施状态 → 直接交付可复制正文。这个流程是思考依据，最终句子应自然流畅，不必写成机械三段式。

**推荐呈现方式（可根据用户要求调整）：**

```markdown
### [公司／项目名称]｜[真实职位／角色]
*[地点或项目性质｜起止时间]*

- **[能力主题]：** [核心行动]，[可验证的交付或结果]。
- **[能力主题]：** [解决的问题和具体贡献]，[实际价值]。
- **[能力主题]：** [与前面不同的贡献]，[可追问的证据]。
- **[能力主题]：** [另一项真实亮点]，[具体结果]。
```

**格式与篇幅：**
- 四条 Bullet 是**用户要求四条、或已认可该样式时**的优先格式，不是所有经历必须凑四条。未给出条数时，根据经历重要性、证据和版面灵活采用约 2–5 条；证据不足不凑数，用户指定数量时尊重其要求。
- 中文可以用 **简短加粗主题 + 全角冒号** 提高可读性；但不是所有岗位、语种或版式都必须使用。英文可用动作动词直接起句。
- 每条围绕一项不同贡献，兼顾问题、本人行动、交付或价值；内容精炼但保留有辨识度的事实和必要数字。篇幅依用户喜好、经历复杂度和版面调整，不强制统一字数或行数。
- 技能栏按相关能力分组，一般用 2–4 条简洁短句或短行即可；类别来自真实能力与目标用途，不固定为任何专业领域。
- 公司／项目、角色、地点及日期按真实资料填写。信息不明或不同来源冲突时简短标注待核实，不填入猜测。
- 尽量直接输出**一段完整、可复制的成稿**。用户只说“下一段”“缩短”“优化技术能力”等时，默认继续当前认可的风格，不附带大段分析、多版本、评分表或无关提问；如有关键事实风险，可附一句说明。
- 用户要求评估、对照、深度解释、多风格候选稿、文件制作时，再提供对应内容，不以“精简”为由忽略明确请求。

**岗位适配的通用原则：**
- 不同岗位重视的能力各异；依据招聘信息和真实证据调整**亮点选择、关键词、排序与表达重点**，不要机械替换岗位名称或编造履历。
- 可以展示技术能力、研究分析、执行交付、领导协作、运营管理、创意或客户沟通等任何有材料支持的贡献；不预设哪一种能力更重要。
- 区分个人主导、参与、支持、研究、设计、验证、上线；将内部团队协作与外部客户交付区分开，将预测收益与真实成果区分开。
- 减少“负责、熟悉、参与多个项目、显著提升”等空泛词；有强证据用具体行动和结果，缺少量化数据时如实写交付、验证或决策价值，绝不杜撰 KPI。
- 上述示例是**格式占位符**，不能作为真实经历直接填充。用户明确采用其他格式时，以用户要求为准。

## 内容结构与篇幅
默认采用简洁单栏、ATS 易解析的结构，视用户原稿调整顺序：

- **姓名与联系方式**：姓名、邮箱、电话、重要职业链接。
- **教育经历**：学校、学位/专业、时间、已核实的 GPA 或荣誉。
- **工作经历**：公司、职位、时间/地点、精选成果 Bullet。
- **项目经历**：项目名称、链接和项目类型，明确区分生产系统、本地原型、架构案例、研究。
- **Skills**：按实际能力用途分成通常 2–4 行。
- **证书 / 奖项 / 领导经历**：按重要性和篇幅安排，不强制出现。

默认参考：核心工作 3–5 条，次要经历 1–2 条，核心项目 3–4 条。英文 Bullet 常以 20–30 词、视觉上 1–2 行为目标；中文同样尽量保持 1–2 行。**这不是硬性规定，不能凌驾于真实含义和用户指定条数之上。**

早期职业阶段优先尝试可读的一页英文简历；内容确实丰富时用视觉均衡的两页，不靠缩小字体硬塞。

## 深度证据挖掘、量化成果与自然表达

### 先找证据，再写简历
用户提供 GitHub 仓库、文档目录、项目记录或更新后的材料时，应先查看目录/索引，再读实际需求、决策、实施、验收、运营及最新发布记录，不能只复用旧简历或记忆。对快速迭代项目，区分历史与现行行为，核实对应版本是否真正上线。只读了相关文件就如实说明，不称已全面审计；文件名、LFS 指针、旧摘要不能代替原文。

每条候选贡献内部建立简明证据账本：业务问题及规模｜基线和单位｜本人角色与行动｜结果及实施状态｜来源路径/章节/版本/日期｜指标类型、计算与限制。不同岗位版本共享事实，只改变重点。用户明确确认本人贡献可作为归属证据，但不能因此把团队或编码 Agent 的所有执行都称为本人独立手写。来源冲突时区分口径或标注待核实，不能挑最大的数字。

用户反馈“数据太少”时，必须优先回到材料深挖：问题有多大、原先与后来差多少、为什么不一致、时间/成本/数量/分母、实际日志、对比场景及验收记录，而非只换措辞。测试数、功能数不能替代原本可找到的业务或运营成果。无法读取或确无数据时，说明限制，改用最强可证实的交付证据。

### 量化数据的优先级与边界
优先选择与目标岗位相关的真实业务、用户或运营结果；其次是量化问题规模与已验证改善；再其次是限定范围的实验、功能验收、研究覆盖规模及交付物。用户要求量化时，主动为每条独立贡献寻找有意义的数字，不强制凑数。优先保留相互关联的基线与结果，而不是堆不相关统计。尽可能简明注明单位、时间范围、样本及测量场景。

- 实际账单、抵扣前资源消耗、Credits、净支出、预算模型是不同口径。算例中2.5倍的预测差异不是实测误差或节省金额。
- 实例配置数量、资源利用率、实际费用分别计算。空闲实例配置减少99%不等于账单下降99%；全天运行成本估算不等于实际每日浪费。区分峰值与空闲基线、手动触发流程与全部任务自动化。
- 降幅=(基线−结果)/基线，核对单位、可比条件和四舍五入。少量受控延迟样本不是生产 P95 或普遍性能提升。重要限定词（如“受控测试中”）须写进正文，不只放在事后说明。
- AI 评估：确定性/Mock Golden Dataset、真实模型冒烟、离线框架 A/B、真实用户 A/B 分开。测试通过率不等于模型准确率或满意度；实测延迟仅适用于对应场景；估算 Token 成本不等于账单。
- 产品数据：定义指标、实现埋点、合成数据验证、生产持久化验证、真实用户转化是不同里程碑。无真实用户的项目可写产品闭环、质量验证、上线，不虚构增长、留存或收入。
- 咨询及市场研究：记录数、案例数、厂商数、报告页数按实际单位统计；非空行不等于独立客户或中标项目；重叠数据集不能称为已去重合计。研究规模不等于已产生商业收益。
- 预计、估算、演示算例、受控实验及历史口径等重要限制必须保留在简历正文，不能仅靠正文后的解释纠正夸大表述。

### 岗位适配与责任归属
先拆解 JD 的核心能力，再从事实账本选择不同故事，而非机械替换标题和关键词。工程侧重实施和可靠性；产品侧重需求/痛点、产品判断、功能范围与优先级、工作流、评估及迭代；咨询研究侧重横向比较、信息综合和决策支持；销售/解决方案侧重商业价值与真实沟通。以上只是示例，不绑定岗位。AI PM 可以突出 Prompt、Workflow、上下文、工具调用、人机协作及评估，但未实践的 RAG、多模态、模型训练、用户访谈等不得写成实际成果。外部产品管理方法论可用于能力拆解，不是候选人做过全部方法的证据。

正式职位名称必须真实；可用括号说明实际职能方向，不把内部工作职能直接冒充 HR 职位。区分本人产品决策、组织协调、审查验收与团队/编码 Agent 的具体执行。对内部成本、客户信息、私有仓库及专有资料保持保密，不擅自公开；不写入凭证或私人联系方式等无关敏感数据。

### 成稿自然度与反馈继承
“起因—过程—结果”是内部思考结构，不是每条固定句式。交替使用行动、发现、决策、结果等自然开头，避免每条都以“针对……问题”起句，避免堆砌“赋能、显著提升、有效推动”等没有证据的套话。一条 Bullet 只讲一件事情；必要时短主题加粗。尽量让人快速扫读，英文通常20–30词、视觉1–2行，中文同样紧凑；先删弱细节而非关键事实、结果或必要限定。

用户要求四条就严格筛选四项独立贡献，不将无关工作硬塞在一起或另加第五条。延续已经认可的语气、长度和排版；用户手动删除的指标、改过的措辞以编辑后草稿为准，不无故恢复。先交付完整可复制文本，再按需附简短证据/口径说明；完整证据账本留作面试深挖。Skills 按岗位能力和真实掌握程度分组，区分实操、研究/了解、仅方案设计，不盲目覆盖 JD。最终通读，确保像自然的候选人表达，而非流水线模板。

## Bullet 写法
参考表达：

> **[动作/承担责任]** 针对 **[具体问题]** 使用 **[最关键方案]** 完成 **[交付]**，形成 **[有证据的结果或能力]**。

按照实际情况自然组织，不强制每条以问题开头。优先保留最能让人记住的动词、具体产物与可信数字。

**证据优先级：**
1. 真实测量的前后变化或完成数，并写清测量范围。
2. 已交付且验证的功能、测试、部署或故障修复。
3. 实际运营价值：监控可追溯、排障更明确、支持决策等。
4. 架构设计与修复建议，必须标明尚未实施的状态。

谨慎使用“主导”“解决”“显著提升”“生产化”等强表述；只在证据支持时使用。没有性能百分比就写已验证的实际能力，**绝不编造数字**。

**示例（仅模板，不代表任何真实经历）：**

不佳：使用 Python、队列、数据库、云服务和仪表板维护分布式平台。

更好：基于[两个关键工具]构建[具体监控流程]，整合[分散信号]，使运营人员能够[已验证的诊断能力]。

如果没有已测量的提升，不应为了强化表达杜撰“降低 40%”等指标。

## 内容取舍与去重
逐条判断：是否有真实问题或有价值的交付？个人职责是否准确？是否与同一项目的其他 Bullet 重复？是否能经受技术追问？是否值得在快速浏览时看到？

优先选择能说明**交付、故障诊断、设计取舍、测试验证、运营结果**的不同贡献。重复技术名词可移至 Skills；过细的实现留到面试。

## 实施状态必须区分
- **Deployed/生产部署**：系统确实在指定环境运行。
- **Implemented/已实现**：功能或代码已完成，不等于上线。
- **Validated/已验证**：在明确的实验/测试范围内验证。
- **Local prototype/本地原型**：本地验证，不等于云上生产。
- **Designed/Proposed/Recommended/设计或建议**：没有自然推导成已实现。
- **Investigated/已调查**：得到故障发现，不自动等于已修复。

受控实验的成功率不能说成长期系统可用性；假设负载不能说成真实用户流量；功能开关默认关闭的代码不能写成已在生产全面启用。

## Skills 写法
按能力用途分类，如 Programming & Backend、Cloud & DevOps、Databases & Distributed Systems、Reliability & Testing；根据实际经历选择名称，不绑定岗位。

只写有事实支撑的语言、平台、数据库、工具与技能。关键技术在正文与 Skills 可以适度重复，但不要把每个名词都重复一遍。把仅用于架构设计、未部署的技术标注为 **Architecture Design** 等，不冒充实操经验。

用户要求两行就压缩为两行；允许英文版比中文版略展开，但必须遵守当次明确要求。

## 中英文转换
遵循用户请求的语言；未说明时参考用户本次语言或当前草稿。**优先保持事实与语气强度等价，而非逐字翻译。**

所有技术名称、数字、日期、职责范围和项目实施状态要一致。中文“主导”只有在事实支持时译为 *Led*；“已设计 / 已验证 / 已上线 / 建议”需对应不同英文动词。要求“直接输出文字”就给可复制稿，不擅自创建文件。

## 真实性终检（必须）
核对姓名、学校、日期、职位、证书、奖项、链接；数字、单位、测量范围；个人/团队贡献；排查/修复区别；已实现/已部署区别；已执行测试/计划测试区别；原型/生产环境区别。

如果多个版本的数字互相冲突，以用户**最新明确确认**的事实为准；否则标记“待核实”，**不擅自猜测**。不编造运行时间、成本、吞吐、可用性、MTTR、收益或 ATS 分数。

## 排版、质量检查和交付
单栏、层级清晰、日期格式统一、少量有意义的加粗。避免把项目标题与第一条拆页、第一页挤满而第二页留白、字体过小、装饰性图标或技能进度条。若生成 DOCX/PDF，应渲染检查分页、换行、链接及可读性。

- **只改一块内容**：直接输出完整修改稿，解释尽量简短。
- **整份简历**：输出连贯可复制版本，不在成品中穿插评论。
- **评价**：明确结论、最重要的 2–4 个问题及可替换文字。
- **翻译**：中英两版事实完全对应。
- **文件交付**：仅用户要求时创建，并验证成品。

**最终标准：每一行都能帮助读者回答——解决了什么问题、采取了什么行动、产出了什么可验证的价值。**
