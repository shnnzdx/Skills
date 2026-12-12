# Documentation presentation and release patterns

Use selectively with the [Documentation Maintenance Lead](../SKILL.md). These are adaptable patterns, not a mandatory layout or publishing workflow.

## Choose by audience

| Surface | Reader question | Include when relevant |
| --- | --- | --- |
| Root README | What is this, why use it, how do I start? | Clear positioning, capabilities, quick start, high-level architecture, links, release/license status |
| Developer guide | How do I run or change it safely? | Prerequisites, exact setup, test commands, local vs production, ownership, troubleshooting |
| Architecture | How do parts interact and where is responsibility? | Logical components, actual data/control flow, contracts, state, failure boundaries, rationale |
| API reference | How do I integrate? | Real routes/schemas, auth, input/output, error semantics, safe examples and version |
| Engineering evidence | What changed and what was proven? | Dated source, observed results, trade-offs, limitations, actual verification |
| Operations/runbook | How do I diagnose or operate safely? | Preconditions, authority, current approved entry points, recovery and verification |
| Release notes | What is new, what can I rely on? | Impact, version, scope, compatibility, verified evidence and provenance as appropriate |

For a library, prioritize installation, minimal working examples, API and compatibility. For a consumer-facing product, prioritize value and authentic capabilities. For internal tools, prioritize operating instructions. Do not force every surface to include every section. Keep a root README concise and link deeper canonical docs.

## Editorial visual system

Use native Markdown first: clear title, short opening, two or three levels of heading, measured whitespace, concise paragraphs and tables for true comparisons. Use visualizations only when they answer a reader question better than text. Let existing design tokens lead; if none exist, use neutral accessible styling and a single restrained accent. Use role-based color, consistent spacing and readable contrast; reserve color for meaning, not decoration. Use project-approved typography only where rendering supports it. Do not promise custom fonts in standard GitHub Markdown. If learning from another design system, consult its actual guidance, respect its license and reuse principles rather than copying artwork.

### Architecture and process diagrams

- Pick the right view: flowchart for responsibilities and paths, sequence diagram for time/interaction, state diagram for lifecycle, deployment diagram for physical boundaries. Prefer native Mermaid if the target supports it. Separate logical and physical views when necessary.
- Derive nodes and edges from actual source/architecture records. Name the owner, direction and kind of relationship; distinguish authorized reads, writes, async notifications, external providers, retries and human approval where relevant. Show conditional outcomes as branches, not a single mandatory path. Never imply model access to writes, network exposure or deployment topology from an unverified edge.
- Prefer short labels, thin lines, consistent nodes, minimal subgraphs and meaningful semantics. If colors are customized, set both fill and text contrast; confirm dark/light readability. Use solid edges for direct paths and dashed edges for supporting/async paths only when that distinction is defined. Keep figure captions outside Mermaid. Split diagrams that are unreadable at normal page width.
- Check syntax with an available compatible renderer; inspect rendered output for clipped text, collisions, illegible labels and misleading arrows. A Mermaid CLI default/dark test is not an actual GitHub page session. Record each separately; don't claim visual approval based solely on parse success. If a technical relationship cannot be confirmed, omit it or mark the diagram conceptual.

Generic example (adapt names and edges to the project):

```mermaid
flowchart LR
    U["Request"] --> S["Service"]
    S --> V{"Valid?"}
    V -->|Yes| D["Commit"]
    V -->|No| R["Return error"]
```

### Visual assets and measured data

Keep approved originals in project-owned paths; use relative links. Before delivery, decode the original file, inspect actual width/height, format and bytes, and compare hashes or Git blob SHA if exact identity is required. Do not trust a file extension, embedded thumbnail or preview metadata. For a required alternative aspect ratio, preserve the artwork with padding or an Owner-approved crop, never stretch or clip essential text. Verify the output dimensions and appearance. Do not publish sensitive screenshots, account details, secrets or private user information. Real screenshots and GIFs are optional, only capture them when requested or useful and authorized. Do not present generated mockups as actual UI. For numeric charts, use comparable units/periods and a clear baseline; source the numbers, separate observed vs estimated and scope conclusions to actual data. Prefer native tables when charts would create extra maintenance.

## Repository presentation and metadata

Use the project's approved name, audience, positioning, website, concise description, relevant topics, license status and social-preview artwork. Public code without a license must not be described as licensed open source. Do not add a license, alter visibility, access or security settings without approval. Verify current platform limits before editing metadata or preparing a social image. Settings changes are separate from Markdown merges. For an authorized metadata update, read before, mutate only the approved fields, then read back and confirm. For Social Preview, distinguish asset generated, uploaded and verified; if no supported upload mechanism, supply the finished asset and report the exact remaining setting. Don't rewrite old release bodies, tags or publish dates merely for visual consistency; title-only normalization can be done when expressly approved.

## Release notes

Follow the repository's actual versioning policy. A useful title pattern is `Project vX.Y.Z — Theme` where compatible. Lead with impact rather than a commit list. Include compatibility/breaking changes, migration or security notes when relevant. Use exact evidence to distinguish tag/source from deployed component source(s); include image digests/schema or other operational provenance only where applicable. Preserve historical release evidence, and never imply publishing release notes is authorization to release or deploy.

Reusable template (omit irrelevant sections and fill only verified facts; do not publish placeholders):

```markdown
# Project version — Release theme

One sentence on user-facing or engineering value.

## Highlights

- User-visible changes and benefits.
- Relevant engineering improvements and trade-offs.

## Compatibility and limitations

- Breaking changes, prerequisites, migration instructions or known limitations.
- Deferred or not-yet-deployed changes.

## Verification

| Check | Result and scope |
| --- | --- |
| Matching source CI | Status and evidence link |
| Relevant acceptance | Status, scope and evidence link |
| Production or provider checks, if applicable | Status, scope and evidence link |

## Provenance

- Tag and exact source commit.
- Deployed components/artifacts, if applicable, and actual release evidence.
- Links to canonical task, test and delivery records.
```

## Focused delivery checklist

Select relevant checks rather than forcing a universal gate. Read the actual diff and committed files; confirm target paths and preservation of unrelated work. Resolve relative links and anchors (including case-sensitive paths and image references); check public links where they matter. Verify exact commands and prerequisites, version status, terminology and factual claims. Render affected diagrams in supported themes and inspect actual pages when possible; distinguish tooling validation from browser acceptance. Verify raw asset bytes, dimensions, privacy and rendering. Check the project's own documentation linter/link CI when available, associated with the exact changed ref. For settings, confirm read-back separately. For a docs-only change, reuse existing checks and do not automatically invoke full application tests, paid provider calls or deployments; inspect downstream automation and actual risk. Never invent a PASS for an unavailable check.

## Execution-agent brief (on demand)

When handing a complete design to Codex or another execution agent, provide target repository/ref, existing rules, approved source files/assets, exact changed paths, approved metadata values, intended scope and factual checks. Require preservation of unrelated work and historical records, a safe branch and PR, relevant links/diagrams/assets/CI verification, and read-back of separately authorized settings. Ask for a concise final report: actual changes, branch/commit/PR, check results with evidence, incomplete items and causes. Do not authorize merge, release, deployment, secrets access or paid work implicitly. Do not ask the worker to redesign approved content without evidence of a material problem.

## Field lesson (one project, not universal proof)

The [Cadensy documentation redesign PR #102](https://github.com/shnnzdx/Cadensy/pull/102) was merged; its final reviewed head is [d04167a](https://github.com/shnnzdx/Cadensy/commit/d04167a59ffdc858b817b4b79a7fb235e23d3c4f). The project-owned [presentation standard](https://github.com/shnnzdx/Cadensy/blob/d04167a59ffdc858b817b4b79a7fb235e23d3c4f/application_docs/designs/github-presentation/README.md) and AGENTS discovery link preserve brand and release-writing conventions separately from reusable methods. The PR reports original-image decoder/hash verification, CLI default/dark rendering, link validation and metadata updates. Its final body says the social-preview asset was prepared but not uploaded in that environment; no independent GitHub page-theme or later settings acceptance is claimed here. The matching PR CI run [48903068223](https://github.com/shnnzdx/Cadensy/actions/runs/48903068223) returned success. A preliminary branch-name conflict and incorrect image-dimension report motivate checking existing ref namespaces and original decoded bytes. Take the practical methods, not the project's assets or architecture; this is a project-derived field lesson, not a measured cross-project productivity result.
