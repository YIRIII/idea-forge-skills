# Idea Forge

A standalone, Claude Code–powered system that turns rough project ideas into investment-ready Business Requirements Documents (BRDs) and actionable Product Requirements Documents (PRDs) — using real web research and structured templates.

**Pipeline:**

```
New Idea → Research → Initial BRD → [Customer Validation] → [Domain Research]
→ Business Research → Supporting Systems → Marketing Strategy → Tech Research
→ Pricing Strategy → Constraint Validation → [Risk Assessment] → PRD → Final BRD
```

Stages in `[brackets]` are optional — the pipeline works without them.

## What's in here

- `.claude/skills/` — 25 skills implementing the full pipeline (brainstorm, brd-generator, business-research, tech-research, pricing-strategy, prd-generator, presentation-generator, and more).
- `CLAUDE.md` — project instructions: lifecycle statuses, folder structure, tracker rules, and research-rigor guidelines. **Read this first** — it defines how the skills behave.
- `IDEAS_TRACKER.md` — the master pipeline dashboard (starts empty).
- `KNOWN-ISSUES.md` — recurring issues and workarounds.

## Getting started

1. **Requirements:** [Claude Code](https://claude.com/claude-code) installed and authenticated. Web search is used heavily for research, so run in an environment where it's available.
2. Clone this repo and open it with Claude Code:
   ```bash
   git clone https://github.com/YIRIII/idea-forge-skills.git
   cd idea-forge-skills
   claude
   ```
3. Capture your first idea, then walk the pipeline:
   ```
   /new-idea
   /brd-generator
   /business-research
   /supporting-systems
   /marketing-strategy
   /tech-research
   /pricing-strategy
   /constraint-validation
   /prd-generator
   ```
   Or run `/help-project-skills` inside Claude Code to see every available command.

## Notes

- Each idea lives under `ideas/<slug>/` and progresses through statuses tracked in `IDEAS_TRACKER.md`.
- The skills enforce real, cited research — no fabricated market data. See the research-rigor section in `CLAUDE.md`.
- The `merge-to-main` / branch conventions in `CLAUDE.md` describe a multi-contributor setup; adapt or ignore them for solo use.
