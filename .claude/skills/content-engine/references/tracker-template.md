# Deliverables Tracker Template

This template is used by `/ce-setup` to generate the `DELIVERABLES_TRACKER.md` at the workspace root.

---

## Template

```markdown
# Deliverables Tracker

**Workspace**: Content Engine
**Last Updated**: {today}

---

## Projects

| Slug | Organization | Track | Year | Deliverables | Status |
|------|-------------|-------|------|-------------|--------|
| {slug} | {org} | {track} | {year}هـ | 0 | Active |

---

## Summary — {slug}

| Category | Total | Ingested | Draft | Review Passed | Approved | Exported |
|----------|-------|----------|-------|---------------|----------|----------|
| Training Packages (حقائب تدريبية) | 0 | 0 | 0 | 0 | 0 | 0 |
| Reports (تقارير) | 0 | 0 | 0 | 0 | 0 | 0 |
| Plans (خطط) | 0 | 0 | 0 | 0 | 0 | 0 |
| Awareness (توعية) | 0 | 0 | 0 | 0 | 0 | 0 |
| **Total** | **0** | **0** | **0** | **0** | **0** | **0** |

---

## Deliverables — {slug}

| ID | Name (Arabic) | Category | Sub-type | Status | Source | Changes | Updated |
|----|--------------|----------|----------|--------|--------|---------|---------|

*No deliverables yet. Run `/ce-ingest` to start importing existing materials.*

---

## Recent Activity — {slug}

| Date | Event | Deliverable | Details |
|------|-------|-------------|---------|
| {today} | PROJECT_CREATED | — | Project workspace initialized |

*Activity log capped at 30 entries. Oldest entries removed when adding the 31st.*
```

---

## Maintenance Rules

1. **Summary counts** must always match the actual count of deliverables per status
2. **Activity log** capped at 30 entries — remove oldest when adding 31st
3. **New entries** go at the top of the activity log
4. **Every status change** updates: Summary counts + Deliverable row + Activity log entry
5. **Event types**: `INGESTED`, `CREATED`, `UPDATED`, `REVIEWED`, `APPROVED`, `EXPORTED`, `CHANGE_APPLIED`, `PROJECT_CREATED`
