# How to Use Idea Forge

A quick guide to using these skills in your own projects with Claude Code.

## 1. Setup (one minute)

1. Install and authenticate [Claude Code](https://claude.com/claude-code).
2. Clone this repo and open it:
   ```bash
   git clone https://github.com/YIRIII/idea-forge-skills.git
   cd idea-forge-skills
   claude
   ```
3. The skills live in `.claude/skills/` and are picked up automatically. Type `/help-project-skills` to list them.

> The skills only work from inside this folder (or a copy of it), because they depend on `CLAUDE.md` and the folder conventions. To use them in a different project, copy `.claude/skills/` **and** `CLAUDE.md` into that project's root.

## 2. The two pipelines

Idea Forge has two stages of value — **figure out what to build**, then **build it**.

### A. Research pipeline — idea → BRD → PRD

Run these in order. Each reads the previous stage's output. Bracketed steps are optional.

```
/new-idea              # capture the idea (form or interactive)
/brd-generator         # web research → Initial Business Requirements Doc
[/customer-validation] # optional: surveys, interview scripts, assumption map
[/domain-research]     # optional: research core methodology/algorithms
/business-research     # per-feature competitive analysis + prioritization  (required)
/supporting-systems    # admin, auth, billing, etc. — build vs buy + costs
/marketing-strategy    # GTM, channel mix, CAC estimates
/tech-research         # exhaustive technical options per capability
/pricing-strategy      # tiers, unit economics, revenue projections
/constraint-validation # check all choices together satisfy hard requirements
[/risk-assessment]     # optional: risk register + go/no-go
/prd-generator         # Product Requirements Doc + Final BRD
/presentation-generator# optional: bilingual HTML pitch deck
```

Output lands in `ideas/<your-idea-slug>/` (IDEA.md, BRD.md, PRD.md, research folders).

**Tip:** Not sure which idea to pursue? Start with `/brainstorm` to generate, score, and rank several ideas, then hand the winner to `/new-idea`.

### B. Implementation pipeline — PRD → working code

Once an idea has a PRD, switch to your *actual code project* and use the `pipeline` skill to build it:

```
/pipeline plan ../idea-forge-skills/ideas/<slug>   # turn the research into a build plan
/pipeline                                          # implement the next step
/pipeline status                                   # see where you are
/pipeline continue                                 # keep going across sessions
```

## 3. Rules of thumb

- **Run stages in order.** Each skill expects the previous one's status (tracked in `IDEAS_TRACKER.md`).
- **Required path:** brd-generator → business-research → tech-research → prd-generator. Everything else is optional but recommended.
- **Real research only.** The skills enforce cited, sourced data — no fabricated market numbers. Run where web search is available.
- **One idea per folder.** Each idea gets a unique slug under `ideas/`.
- **The tracker is the dashboard.** `IDEAS_TRACKER.md` always reflects every idea's current stage.

## 4. Where to look

| File | What it is |
|------|------------|
| `CLAUDE.md` | Full project rules: statuses, folder structure, research rigor. Read this first. |
| `IDEAS_TRACKER.md` | Live pipeline dashboard for all your ideas. |
| `.claude/skills/<name>/SKILL.md` | The instructions for each individual skill. |
| `KNOWN-ISSUES.md` | Recurring issues and workarounds. |
