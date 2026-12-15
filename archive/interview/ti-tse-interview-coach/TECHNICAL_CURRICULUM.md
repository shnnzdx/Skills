# TI TSE — Technical Curriculum V2.0 / 技术专项冲刺

This track is interview-question-driven, not an electronics engineering course. It complements the existing sales, motivation, behavioral, situational and mock interview curriculum; it does not replace those modules. Target: a technical sales candidate with broad industry, product, customer-system and business literacy, not an IC designer.

## Scope and teaching contract
- Budget: 260 minutes across three days (100 + 90 + 70). 18 P0 lessons, 2 P1 if time permits; 15 minutes final review. P2: advanced device physics, circuit derivation, PCB layout, detailed converter control and signal-integrity calculations, deferred until after interview.
- Prioritize reported interview themes: semiconductor/industry knowledge, materials, TI products and competitors, battery materials; questions about materials may arise from a candidate's own background, not a universal hiring rubric.
- Five parts per lesson or grouped unit: Overview; Key Knowledge; TI & Business Application; Interview Questions & Answers; Knowledge Summary. 3–5 key concepts, representative examples and essential follow-ups; default spoken answers 60–90 seconds, English followed immediately by corresponding Chinese paragraph. Shorter answers for narrow questions. Avoid repeating fundamentals already taught.
- Default one lesson at a time; if the learner requests an entire unit, deliver all its lessons together, combine shared overview, answers and summary where appropriate. Keep separate numbering per unit, prefixed TECH-Uxx-Lxx to avoid collision with the original general curriculum.
- For each product: what it is, what it does, where used, why important, what customers care about. 1–2 official TI examples per relevant category, no invented specifications, prices, customer adoption, or sales results.
- For industry trends, financial results, market share, strategy, or policy, verify dated official/authoritative sources. Distinguish actual products from hypothetical systems, facts from inference, and mature process from obsolete technology. No unsupported personal semiconductor experience or confidential candidate details in public files.
- Prefer cloud/AI infrastructure examples when relevant, while preserving automotive and industrial coverage. Include battery materials vs battery-management semiconductors; do not imply TI manufactures battery materials. No repeated sales frameworks or behavioral scripts here.
- Track NOT STARTED / IN PROGRESS / PRACTICED / READY; READY requires independent oral explanation, not reading alone.

## TECH-U01 — Semiconductor Industry Overview (50 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | 半导体、芯片与 IC；主要芯片分类、代表企业和应用 | P0 |
| 02 | 产业链、IDM、Fabless、Foundry、OSAT；代表企业与商业模式 | P0 |
| 03 | Si、Ge、GaAs、SiC、GaN；光刻胶、晶圆、电子特气、CMP、封装材料；制造、良率与制程取舍 | P0 |
| 04 | AI、汽车电动化、工业智能化、先进封装、国产替代、供应链、周期性和竞争壁垒 | P0 |

## TECH-U02 — TI Company & Competition (50 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | TI 历史、商业模式、核心业务、客户与市场 | P0 |
| 02 | IDM、300mm 制造战略、成本与供应优势及资本开支取舍 | P0 |
| 03 | ADI、Infineon、ST、NXP、onsemi、MPS、Renesas 等；按产品与应用比较 | P0 |

## TECH-U03 — TI Products & Essential Technologies (50 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | Analog、Digital、Mixed-Signal | P0 |
| 02 | Power Management：LDO、Buck、Boost、Power Switch、Power Stage；必要的电压、电流、功率概念 | P0 |
| 03 | Signal Chain：Op Amp、ADC、DAC、Comparator、Interface | P0 |
| 04 | Embedded Processing：MCU、MPU、DSP、Processor | P0 |

## TECH-U04 — AI, Cloud & Data Center (40 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | CPU、GPU、ASIC、FPGA、HBM；AI 芯片产业 | P0 |
| 02 | Cloud 到物理服务器；计算、存储、网络、供电、散热和监测 | P0 |
| 03 | TI 数据中心产品布局、能效、可靠性与 TCO；假设客户系统与设计机会 | P0 |

## TECH-U05 — Automotive, Battery & Industrial Applications (35 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | 电池原理与材料：LFP、NCM/NCA、石墨、硅基负极、电解液、隔膜、固态与钠离子；性能、安全、成本取舍 | P0 |
| 02 | EV、BMS、ADAS、SiC/GaN 及 TI 汽车半导体应用 | P0 |
| 03 | 工业自动化、PLC、机器人、传感器、电机控制及其他市场 | P1 |

## TECH-U06 — Semiconductor Technical Sales Knowledge (20 min)
| Lesson | Topic | Priority |
|---|---|---|
| 01 | BOM、PCB、Datasheet、Reference Design、EVM | P0 |
| 02 | Design-in、Design-win、Mass Production、Revenue；非 TI 内部流程定义 | P0 |
| 03 | 产品初步选型、竞品比较、系统价值、FAE 协作与承诺边界 | P1 |

## Oral acceptance question bank (32)
- Industry (8): What is a semiconductor? Chip categories? Value chain? IDM vs Fabless? Semiconductor materials? Si vs SiC vs GaN? Is smaller process always better? Industry trends?
- TI (11): What do you know about TI? Main businesses? Advantages? Competitors? TI vs ADI? Why 300mm? Examples of products? Analog vs Digital? Power management? Signal chain? MCU?
- AI/cloud (4): CPU/GPU/ASIC/FPGA differences? AI server architecture? TI opportunities? Power efficiency and business value?
- Battery/automotive/industrial (6): Battery materials? LFP vs ternary? Solid-state? BMS? TI in EVs? Industrial robot chips?
- Technical sales (3): BOM and datasheet? Design-in vs Design-win? Customer selection factors?

## Official starting sources
- https://www.ti.com/
- https://investor.ti.com/
- https://www.ti.com/en-us/design-development/educational-resources/video/series/precision-labs
- https://www.ti.com/en-us/applications/data-center
- https://careers.ti.com/en/sites/CX/jobs/preview/25011558/ (exact JD may be unavailable)
- https://www.semiconductors.org/
- https://www.wsts.org/
- https://www.iea.org/
- See [Evidence-First S&B Interview](../../evidence-first-sb-interview/SKILL.md) and [Awesome Sales Engineering](https://github.com/vladar107/awesome-sales-engineer) for evidence and complementary sales principles.

Day 1 TECH-U01 + U02 (100 min); Day 2 TECH-U03 + U04 (90 min); Day 3 TECH-U05 + U06 + final review (70 min). The optional P1 lessons fit within their unit budgets only if the P0 oral targets are met. 
