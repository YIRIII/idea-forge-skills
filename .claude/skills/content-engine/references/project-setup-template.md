# Project Setup Template

This template is used by `/ce-setup` to generate the project workspace's `CLAUDE.md` and folder scaffold.

---

## CLAUDE.md Template

Generate the following `CLAUDE.md` at the workspace root, replacing all `{placeholders}`:

```markdown
# Content Engine Workspace

## Purpose

This workspace manages formal document portfolios for organizational projects. Each project under `projects/` contains its own knowledge base, source materials, and deliverables.

## Active Projects

| Slug | Organization | Track | Year | Status |
|------|-------------|-------|------|--------|
| {slug} | {org_arabic} ({org_english}) | {track_arabic} ({track_english}) | {year}هـ | Active |

## Commands

| Command | Description |
|---------|-------------|
| `/ce-setup` | Add a new project to this workspace |
| `/ce-ingest` | Learn from existing materials (documents, videos) |
| `/ce-terminology` | Manage approved/forbidden terminology |
| `/ce-create` | Generate new deliverables matching learned style |
| `/ce-update` | Apply changes across affected deliverables |
| `/ce-review` | QA check — terminology, style, structure, completeness |
| `/ce-status` | Dashboard view of all deliverables |

## Guidelines

- **Language**: All deliverable content is in formal Arabic unless the project specifies otherwise. Skill files and system comments remain in English.
- **Terminology enforcement**: Every generated or updated deliverable must pass a terminology check against the project's `GLOSSARY.md` before being finalized.
- **Style matching**: All generated content must follow the rules in `STYLE_GUIDE.md`. The goal is output indistinguishable from existing materials.
- **Knowledge base is sacred**: Never overwrite knowledge base files — only append or update entries. Flag conflicts for user resolution.
- **Sub-agent pattern**: Never hold more than one deliverable's full content in context. Use sub-agents that write to files and return summaries.
- **Tracker sync**: Every status change must be reflected in `DELIVERABLES_TRACKER.md` (summary counts + deliverable row + activity).
- **Protected files**: Never delete `CLAUDE.md`, `DELIVERABLES_TRACKER.md`, or any knowledge base file.
- **Arabic quality**: Output must be ministry-level formal Arabic — no colloquial language, proper use of honorifics, Hijri dates, and official titles.

## Folder Structure

```
Content-Engine/
├── CLAUDE.md                    # This file
├── DELIVERABLES_TRACKER.md      # Master tracker
├── projects/
│   └── {slug}/
│       ├── PROJECT.md           # Project metadata
│       ├── CHANGE_LOG.md        # Audit trail
│       ├── knowledge-base/      # Extracted writing DNA
│       │   ├── STYLE_GUIDE.md
│       │   ├── GLOSSARY.md
│       │   ├── DOMAIN_KNOWLEDGE.md
│       │   ├── VIDEO_STYLE.md
│       │   └── content-types/
│       ├── source-materials/    # Last year's content (ingested)
│       ├── change-requests/     # Official + manual changes
│       ├── deliverables/        # This year's output
│       └── exports/             # Final formatted files
```

## Deliverable Lifecycle

| Status | Description |
|--------|-------------|
| `source-ingested` | Existing material ingested and saved |
| `knowledge-extracted` | Style/terminology/structure extracted |
| `pending-changes` | Change requests assigned |
| `updating` | Changes being applied |
| `draft` | Generated/updated, awaiting review |
| `review-passed` | QA passed |
| `review-failed` | QA found issues |
| `approved` | User approved |
| `exported` | Final format exported |
| `new` | Brand new (no source material) |

## ID System

| Category | Prefix | Example |
|----------|--------|---------|
| Training Packages | TP- | TP-001 |
| Reports | RPT- | RPT-001 |
| Plans | PLN- | PLN-001 |
| Awareness | AWR- | AWR-001 |

IDs are sequential per category, never reused.
```

---

## Folder Scaffold

Create these directories (all empty except where README.md is specified):

```
projects/{slug}/
├── PROJECT.md                          # Generated from Step 1.7
├── CHANGE_LOG.md                       # Empty: "# Change Log\n\nNo changes recorded yet."
├── knowledge-base/
│   ├── STYLE_GUIDE.md                  # From style-guide-template.md
│   ├── GLOSSARY.md                     # From glossary-template.md
│   ├── DOMAIN_KNOWLEDGE.md             # From domain-knowledge-template.md
│   ├── VIDEO_STYLE.md                  # From video-style-template.md
│   └── content-types/
│       ├── training-package.md         # From content-type-template.md (filled for training)
│       ├── report.md                   # From content-type-template.md (filled for report)
│       ├── plan.md                     # From content-type-template.md (filled for plan)
│       └── awareness-content.md        # From content-type-template.md (filled for awareness)
├── source-materials/
│   ├── README.md                       # "# Source Materials\n\n## Manifest\n\n| ID | Name | Category | File | Ingested |\n|---|---|---|---|---|\n\nNo materials ingested yet. Run `/ce-ingest` to start."
│   ├── training-packages/              # Empty
│   ├── reports/                        # Empty
│   ├── plans/                          # Empty
│   ├── awareness/                      # Empty
│   └── videos/                         # Empty
├── change-requests/
│   └── README.md                       # "# Change Requests\n\n| ID | Summary | Type | Status | Date |\n|---|---|---|---|---|\n\nNo change requests yet."
├── deliverables/
│   ├── training-packages/              # Empty
│   ├── reports/                        # Empty
│   ├── plans/                          # Empty
│   └── awareness/                      # Empty
└── exports/
    └── README.md                       # "# Exports\n\nFinal formatted outputs for delivery. Use export tools to convert markdown deliverables to Word/PDF."
```
