# Idea Forge

## Purpose

Idea Forge is a standalone project idea management system that captures, researches, analyzes, and documents project ideas through a structured pipeline:

**New Idea → Research → Initial BRD → [Customer Validation] → [Domain Research] → Business Research → Supporting Systems → Marketing Strategy → Tech Research → Pricing Strategy → Constraint Validation → [Risk Assessment] → PRD → Final BRD**

Stages in [brackets] are optional — the pipeline works without them.

It transforms rough ideas into investment-ready Business Requirements Documents (BRDs) and actionable Product Requirements Documents (PRDs) using real market research and structured templates. The BRD goes through two phases: an Initial BRD created during market research, and a Final BRD updated after technical research and PRD generation to reflect all findings.

## Idea Lifecycle

Each idea progresses through the following statuses:

| Status | Description |
|---|---|
| `new` | Idea captured, awaiting research |
| `researching` | Web research and market analysis in progress |
| `brd-draft` | BRD is being generated |
| `brd-complete` | Initial BRD finalized with research data |
| `customer-validation` | *(optional)* Customer validation artifacts being generated |
| `customer-validation-complete` | *(optional)* Assumption map, surveys, interview scripts, and scorecard ready |
| `domain-research` | *(optional)* Domain-specific methodology research in progress |
| `domain-research-complete` | *(optional)* Domain methodology taxonomy, approach comparisons, and recommendations finalized |
| `business-research` | Per-feature competitive analysis, impact assessment, and feature prioritization in progress |
| `business-research-complete` | Business analysis and feature prioritization finalized |
| `supporting-systems` | Supporting systems detection and research in progress |
| `supporting-systems-complete` | Supporting systems analysis finalized |
| `marketing-strategy` | Marketing strategy and GTM research in progress |
| `marketing-strategy-complete` | Marketing strategy analysis finalized |
| `tech-research` | Technical options research in progress |
| `tech-research-complete` | All capability analyses finalized |
| `pricing-research` | Pricing strategy research in progress |
| `pricing-research-complete` | Pricing strategy analysis finalized |
| `constraint-validation` | Combined feasibility validation in progress |
| `constraint-validation-complete` | Constraint register, feasibility matrix, and verdict finalized |
| `risk-assessment` | *(optional)* Structured risk identification and mitigation planning in progress |
| `risk-assessment-complete` | *(optional)* Risk register, mitigation plans, and go/no-go recommendation finalized |
| `prd-draft` | PRD is being generated from BRD |
| `prd-complete` | PRD + Final BRD finalized, idea fully documented |
| `on-hold` | Paused for later consideration |
| `archived` | No longer actively pursued |

## Slash Commands

| Command | Description |
|---|---|
| `/brainstorm` | Generate, score, and rank ideas for any context (hackathons, startups, side projects) using dynamic KPIs, then hand off the winner to the pipeline |
| `/new-idea` | Capture a new project idea via HTML intake form or interactively, with follow-up questionnaires if needed |
| `/brd-generator` | Research an idea and generate a Business Requirements Document |
| `/customer-validation` | *(optional)* Generate assumption maps, survey templates, interview scripts, and validation scorecards |
| `/domain-research` | *(optional)* Research domain-specific methodologies, algorithms, or strategies critical to the idea's success |
| `/business-research` | Conduct per-feature competitive analysis, impact assessment, and feature prioritization (mandatory before tech research) |
| `/supporting-systems` | Detect and research supporting systems (admin, RBAC, billing, etc.) with build-vs-buy analysis and cost estimation |
| `/marketing-strategy` | Generate a research-backed marketing strategy with GTM approach, channel mix, and CAC estimation |
| `/tech-research` | Conduct exhaustive technical options research for each capability identified in the BRD |
| `/pricing-strategy` | Generate a research-backed pricing strategy with competitive intelligence, tier design, and unit economics |
| `/constraint-validation` | Validate that combined technical options, costs, and capacity satisfy all hard BRD requirements |
| `/risk-assessment` | *(optional)* Identify, score, and mitigate risks across 8 categories with a go/no-go recommendation |
| `/prd-generator` | Generate a PRD and Final BRD from completed technical and pricing research |
| `/presentation-generator` | Generate a professional, interactive, bilingual HTML pitch presentation from a BRD/PRD |
| `/research-citations` | Research any topic with scientific rigor — standalone or as methodology referenced by other skills |
| `/merge-to-main` | Safely merge a contributor's branch into main — NEVER use raw `git merge` between branches |

## Folder Structure

```
idea-forge/
├── CLAUDE.md                  # This file — project instructions
├── IDEAS_TRACKER.md           # Master tracker for all ideas
├── brainstorm/
│   ├── BRAINSTORM_TRACKER.md  # Main brainstorm dashboard — all concepts
│   └── <concept-slug>/
│       ├── CONCEPT_DASHBOARD.md   # KPIs, scoring matrix, rankings, recommendation
│       └── <idea-slug>/
│           └── IDEA_BRIEF.md      # Idea description, research, KPI scores
├── ideas/
│   └── <slug>/
│       ├── IDEA.md            # Idea capture document
│       ├── BUDGET_CONTEXT.md  # Budget envelope, tiers & sanity thresholds (computed once, read by all skills)
│       ├── RESEARCH.md        # Raw research notes (used by all stages)
│       ├── CUSTOMER_VALIDATION/      # (optional) Customer validation artifacts
│       │   ├── README.md              #   Validation dashboard + desk research summary
│       │   ├── 01-assumption-map.md   #   Every BRD assumption categorized & prioritized
│       │   ├── 02-survey-template.md  #   Ready-to-deploy customer survey
│       │   ├── 03-interview-script.md #   Semi-structured interview guide
│       │   ├── 04-competitor-user-research.md  #   What real users say about competitors
│       │   └── 05-validation-scorecard.md      #   Pre/post-validation scoring
│       ├── DOMAIN_RESEARCH/          # (optional) Domain methodology research folder
│       │   ├── README.md              #   Progress tracker + taxonomy + executive summary + recommendations
│       │   └── NN-topic-name.md       #   Per-topic domain research files
│       ├── BUSINESS_RESEARCH/       # Business research folder
│       │   ├── README.md            #   Progress tracker + scoring + strategy
│       │   └── NN-feature-name.md   #   Per-feature competitive analysis
│       ├── BRD.md             # Final BRD (updated after PRD with technical findings)
│       ├── PRD.md             # Product Requirements Document
│       ├── PRESENTATION-*.html # Pitch presentations (per audience type)
│       ├── preparation/           # Working/intermediate files
│       │   ├── INITIAL-BRD.md     #   Initial BRD (from /brd-generator)
│       │   ├── BRD-REPORT.html    #   HTML report version (if generated)
│       │   └── follow-up-N.html   #   Follow-up questionnaires (if needed)
│       ├── SUPPORTING_SYSTEMS/        # Supporting systems analysis folder
│       │   ├── README.md              #   Progress tracker + priority classification + cost impact
│       │   └── NN-system-name.md      #   Per-system analysis files
│       ├── MARKETING_STRATEGY/        # Marketing strategy analysis folder
│       │   ├── README.md              #   Progress tracker + GTM strategy + CAC estimates
│       │   └── NN-phase.md            #   Per-phase analysis files (5 phases)
│       ├── TECHNICAL_OPTIONS/     # Technical options analysis folder
│       │   ├── README.md          #   Research progress tracker + executive summary & strategy overview
│       │   └── NN-capability.md   #   Per-capability analysis files
│       ├── PRICING_STRATEGY/      # Pricing strategy analysis folder
│       │   ├── README.md          #   Progress tracker + executive summary + strategy
│       │   └── NN-phase.md        #   Per-phase analysis files (5 phases)
│       ├── CONSTRAINT_VALIDATION/    # Combined feasibility validation folder
│       │   ├── README.md            #   Constraint register + feasibility matrix + verdict
│       │   └── NN-category.md       #   Per-category validation files (4 categories)
│       └── RISK_ASSESSMENT/       # (optional) Risk assessment folder
│           ├── README.md          #   Risk register + heat map + go/no-go recommendation
│           └── NN-category.md     #   Per-category risk analysis files (8 categories)
├── evaluations/                   # Pipeline evaluation runs (from /pipeline-evaluator)
│   └── eval-YYYY-MM-DD-NNNN/     #   Each run: config, scorecards, report, citation verification
└── .claude/
    └── skills/
        ├── brainstorm/
        │   ├── SKILL.md
        │   └── references/
        │       └── brainstorm-template.md     # Dashboard & idea brief templates
        ├── new-idea/
        │   ├── SKILL.md
        │   └── references/
        │       └── idea-intake-form.html  # HTML intake form
        ├── brd-generator/
        │   ├── SKILL.md
        │   └── references/
        │       └── brd-template.md
        ├── customer-validation/
        │   ├── SKILL.md
        │   └── references/
        │       └── customer-validation-template.md  # Validation artifacts template
        ├── domain-research/
        │   ├── SKILL.md
        │   └── references/
        │       └── domain-research-template.md  # Domain research output template
        ├── business-research/
        │   ├── SKILL.md
        │   └── references/
        │       └── business-analysis-template.md  # Business analysis template
        ├── supporting-systems/
        │   ├── SKILL.md
        │   └── references/
        │       └── supporting-systems-template.md  # Supporting systems analysis template
        ├── marketing-strategy/
        │   ├── SKILL.md
        │   └── references/
        │       └── marketing-strategy-template.md  # Marketing strategy analysis template
        ├── tech-research/
        │   ├── SKILL.md
        │   └── references/
        │       └── technical-options-template.md   # Options analysis template
        ├── pricing-strategy/
        │   ├── SKILL.md
        │   └── references/
        │       └── pricing-strategy-template.md   # Pricing strategy analysis template
        ├── constraint-validation/
        │   ├── SKILL.md
        │   └── references/
        │       └── constraint-validation-template.md  # Constraint register & feasibility template
        ├── risk-assessment/
        │   ├── SKILL.md
        │   └── references/
        │       └── risk-assessment-template.md    # Risk register & mitigation template
        ├── prd-generator/
        │   ├── SKILL.md
        │   └── references/
        │       └── prd-template.md
        ├── presentation-generator/
        │   ├── SKILL.md
        │   └── references/
        │       ├── presentation-template.md       # HTML presentation structure & patterns
        │       ├── audience-profiles.md           # Audience adaptation profiles
        │       └── notebooklm-prompts.md          # Audience-tailored prompts for NotebookLM artifacts
        ├── budget-assessment/
        │   ├── SKILL.md                           # Shared budget methodology (referenced by all research skills)
        │   └── references/
        │       └── allocation-benchmarks.md       # Industry budget allocation benchmarks by stage
        ├── options-rating-matrix/
        │   └── SKILL.md                           # Shared methodology for comparing options (referenced by all research skills)
        └── research-citations/
            ├── SKILL.md                           # Research methodology & standalone slash command
            └── references/
                ├── research-template.md           # Structured fact entry template for RESEARCH.md
                └── citation-checklist.md          # Pre-publication verification checklist
```

## HTML Intake Form

The project includes an HTML idea intake form (`.claude/skills/new-idea/references/idea-intake-form.html`) that can be opened in any browser. The form collects structured idea details and generates formatted text output that can be pasted directly into Claude Code.

**Flow**: Open form in browser → Fill out fields → Click "Generate Output" → Copy → Paste into Claude Code → Agent processes it automatically.

When a pasted form response has gaps, the agent generates targeted follow-up HTML questionnaires saved to the idea's `preparation/` folder. This loop continues until there's enough detail to produce a quality BRD.

## Guidelines

- **Protected files — NEVER delete**: The following files are critical and must NEVER be deleted, moved, or overwritten with empty content: `IDEAS_TRACKER.md`, `CLAUDE.md`. These are protected by a git pre-commit hook as a safety net, but agents must not attempt deletion in the first place.
- **Unique slugs**: Every idea must have a unique, URL-friendly slug (lowercase, hyphens, no spaces). The slug is the folder name under `ideas/`.
- **Always update the tracker**: Any status change, BRD creation, or PRD creation must be reflected in `IDEAS_TRACKER.md`.
- **Use real research data**: BRDs must contain actual market data, competitor analysis, and specific numbers gathered through web research — not placeholders or fabricated statistics.
- **PRDs reference BRDs**: Every PRD must be derived from its corresponding BRD. Business requirements, success criteria, and market context should flow from the BRD into the PRD.
- **Technical options use real research**: The Technical Options Analysis must contain actual vendor pricing, SDK capabilities, benchmark data, and case studies gathered through exhaustive web research — not fabricated numbers. When vendor pricing requires "contact sales," note this explicitly and provide industry estimates with clear attribution. Research **all viable options** in the market, not a preset number.
- **Presentations use source data only**: Every fact, number, and claim in generated presentations must have an inline citation tracing back to source documents (BRD, PRD, RESEARCH). No fabrication — inaccuracies shown to partners, investors, or government officials can cause serious issues.
- **Presentations are bilingual by default**: Generated presentations use Arabic (primary) and English with a language toggle, unless the user specifies otherwise.
- **Research rigor**: All research follows the methodology in `.claude/skills/research-citations/SKILL.md`. Every statistic must have: exact source quote, year, geographic scope, source URL verified to contain the data, and access date. Key claims (TAM, fatalities, market size) require 2+ independent sources. Derived figures must show their calculation. Secondary sources must be noted with "as cited in."
- **Context management**: Long-running skills follow the context management protocol at `~/.claude/skills/context-management/SKILL.md`. When context runs low during multi-step tasks, the agent saves progress and drafts a continuation prompt for seamless handoff to a new session.
- **Domain research is optional but recommended for methodology-dependent ideas**: `/domain-research` can run between `/brd-generator` and `/business-research` to investigate domain-specific methodologies, algorithms, or strategies that the idea's success critically depends on. `/brd-generator` detects and flags when domain research is needed (Step 2.7). When domain research exists, ALL downstream skills read `DOMAIN_RESEARCH/README.md` for context — domain findings inform feature prioritization, technical capability selection, marketing positioning, pricing, and more. The pipeline works without it, but skipping it for ideas like algorithmic trading bots, medical diagnostic tools, or routing platforms risks building the wrong core approach. `/business-research` accepts `brd-complete`, `customer-validation-complete`, and `domain-research-complete` status.
- **Customer validation is optional**: `/customer-validation` can run between `/brd-generator` and `/business-research` to generate assumption maps, survey templates, interview scripts, and validation scorecards. It includes desk research (competitor user reviews, forum analysis) but the primary value is giving the user tools to run actual surveys and interviews. The pipeline works without it — `/business-research` accepts `brd-complete` and `customer-validation-complete` status. When customer validation exists, downstream skills should read `CUSTOMER_VALIDATION/README.md` for additional context.
- **Constraint validation catches combined failures**: `/constraint-validation` runs after `/pricing-strategy` to verify that all selected options together satisfy hard BRD requirements. Individual options may score well in isolation, but combined effects (cumulative latency, total cost, tech stack conflicts, aggregate dev effort) can breach hard constraints. The skill produces a constraint register with PASS/WARNING/FAIL verdicts, a feasibility matrix showing each option's contribution, and a remediation roadmap for violations. Verdict is PASS (proceed), CONDITIONAL PASS (proceed with adjustments), or FAIL (must resolve before PRD). `/constraint-validation` requires minimum `tech-research-complete` status; it works best with pricing and supporting systems data available. It can run on any idea that has `TECHNICAL_OPTIONS/` files — including older ideas without re-running upstream skills.
- **Risk assessment is optional**: `/risk-assessment` can run between `/constraint-validation` and `/prd-generator` to produce a structured risk register across 8 categories (market, customer, competitive, technical, financial, operational, regulatory, reputational) with a go/no-go recommendation. The pipeline works without it — `/prd-generator` accepts `constraint-validation-complete`, `pricing-research-complete`, and `risk-assessment-complete` status. When risk assessment exists, `/prd-generator` should incorporate findings into the PRD's risk sections.
- **Business research is mandatory**: `/business-research` must run between `/brd-generator` (or `/domain-research`) and `/tech-research`. It produces `BUSINESS_RESEARCH/` (per-feature competitive analysis files + README with scoring, prioritization, and strategy). This prevents wasted technical research on low-value features. `/tech-research` accepts `brd-complete` and `business-research-complete` status for backward compatibility, but new ideas should go through the full pipeline: [domain research] → business research → supporting systems → marketing strategy → tech research.
- **Supporting systems research is recommended**: `/supporting-systems` should run between `/business-research` and `/marketing-strategy`. It detects admin dashboards, RBAC, billing, and other infrastructure systems, researching build-vs-buy options and costs. Results feed into tech research (implementation) and pricing strategy (cost impact on unit economics). `/marketing-strategy` and `/tech-research` accept `business-research-complete` status for backward compatibility.
- **Marketing strategy uses real data**: The Marketing Strategy Analysis must contain actual competitor marketing data, real CAC benchmarks from published studies, and sourced channel performance data. Every CAC estimate must show its derivation and benchmark sources.
- **Pricing research uses real data**: The Pricing Strategy Analysis must contain actual competitor pricing (from pricing pages, not estimates), real conversion rate and churn benchmarks (from published studies), and sourced WTP signals. Revenue projections must clearly distinguish sourced assumptions from estimates. Every projection assumption must be traceable.
- **Sub-agent context pattern**: Research skills (`/business-research`, `/supporting-systems`, `/marketing-strategy`, `/tech-research`, `/pricing-strategy`, `/constraint-validation`, `/risk-assessment`) use sub-agents that write full research directly to files and return only structured summaries (~500 tokens each) to the main agent. The main agent never holds all research data in context simultaneously. This prevents burst context growth that causes data loss during auto-compaction.
- **BRD two-phase flow**: The `/brd-generator` creates an Initial BRD at `preparation/INITIAL-BRD.md`. The `/prd-generator` creates the Final BRD at `BRD.md` (idea root) as its last step, incorporating technical findings, business analysis, and PRD decisions. Presentations read the Final BRD.
- **Brainstorm before pipeline**: For exploratory contexts (hackathons, new domains, open-ended ideation), use `/brainstorm` first to generate and rank ideas before committing one to the full pipeline via `/new-idea`. The brainstorm tracker (`brainstorm/BRAINSTORM_TRACKER.md`) and per-concept dashboards are separate from `IDEAS_TRACKER.md` — an idea only enters the Ideas Tracker when it's handed off to `/new-idea`.
- **Brainstorm research rigor**: Quick validation research during brainstorming follows `/research-citations` methodology. Every factual claim (competitor existence, market data, technical feasibility) must be sourced. No fabricated validation.
- **Budget assessment is shared**: The budget assessment methodology (`.claude/skills/budget-assessment/SKILL.md`) is a shared skill referenced by all research skills that involve cost recommendations. `BUDGET_CONTEXT.md` is created by `/brd-generator` as a preliminary version (using ramp-aware revenue projections), then refined by `/marketing-strategy` into a validated version (using revenue bridge from channel capacity analysis). All other downstream skills (`/supporting-systems`, `/tech-research`, `/pricing-strategy`, `/prd-generator`) read this file rather than creating it. The budget context stores the funding stage, budget envelope across three tiers (Bootstrap/Growth/Scale), and cost sanity thresholds.
- **Revenue projections use ramp modeling**: BRD revenue projections must use bottom-up unit economics with month-by-month ramp curves — not steady-state assumptions from day one. A new business doesn't launch at Month 12 capacity. Year 1 revenue = sum of 12 monthly values (cumulative), not Month 12 MRR × 12 (run rate). Both metrics are shown, clearly labeled. Downstream skills (budget assessment, pricing strategy, marketing strategy) must use **cumulative** revenue for Year 1 calculations. Running `/brd-generator` on an idea past `brd-complete` triggers recalculation mode, which compares ramp-aware projections against existing values and recommends re-running downstream skills if the deviation exceeds 30%.
- **Challenge assumed approaches**: Research skills must not blindly adopt the idea owner's stated method, technology, or approach. If the owner says "use 3D printing" or "build with blockchain," the skills must research whether that approach is actually optimal. `/brd-generator` validates the approach during research (step 2.5 — Approach Validation), and `/tech-research` sub-agents compare the assumed approach against alternatives at each capability level. When better alternatives exist, they are flagged with evidence (community sentiment, practitioner feedback, cost/quality comparisons). The goal is informed decision-making, not compliance with potentially uninformed assumptions.
- **Archive, don't delete**: Ideas that are no longer pursued should be moved to `archived` status, never deleted. This preserves research and decision history.

## Tracker Maintenance

`IDEAS_TRACKER.md` is the single-glance pipeline dashboard. It has three sections: **Pipeline Summary** (counts per status), **Ideas Pipeline** (main table), and **Recent Activity** (event log). All three sections must stay in sync.

- **ID system**: Every idea gets a unique `IF-<contributor>-XXX` ID (contributor code + zero-padded number, e.g., `IF-H-001`). Each contributor has a single-letter code assigned in the **Contributors** table below. IDs are sequential **per contributor** — Hamza's ideas are `IF-H-001`, `IF-H-002`, etc., and Yousef's are `IF-Y-001`, `IF-Y-002`, etc. IDs are assigned by `/new-idea` and never reused.

### Contributors

| Code | Name | Branch |
|------|------|--------|
| `H` | Hamza | `hamza` |
| `Y` | Yousef | `yousef` |
- **Pipeline Summary**: Must always reflect the actual count of ideas per status. When any idea changes status, decrement the old count and increment the new one.
- **Activity log**: Capped at 20 entries. When adding the 21st, remove the oldest (last row). New entries go at the top.
- **Manual status changes**: When manually moving an idea to `on-hold` or `archived` (outside of a skill), update all three sections — the Pipeline Summary counts, the idea's row in the table, and add an activity log entry (`ON_HOLD` or `ARCHIVED` event).

## Branch & Merge Safety

**CRITICAL — NEVER run `git merge hamza`, `git merge yousef`, or any raw `git merge` between contributor branches and `main`.** Contributor branches have the other contributor's ideas intentionally deleted. A raw merge would carry that deletion history into main and **destroy the other contributor's work**.

Instead, always use `/merge-to-main` which selectively copies new/changed idea content without carrying deletion history. If the user asks to merge branches or you detect a `git merge` command targeting a contributor branch, **STOP and redirect to `/merge-to-main`**.

### Branch Structure

| Branch | Purpose | Contents |
|--------|---------|----------|
| `main` | Combined portfolio — all contributors' ideas | Everything |
| `hamza` | Hamza's working branch | Hamza's ideas only + all skills/infrastructure |
| `yousef` | Yousef's working branch | Yousef's ideas only + all skills/infrastructure |
