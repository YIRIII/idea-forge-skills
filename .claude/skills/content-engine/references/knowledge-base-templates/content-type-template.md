# Content Type Blueprint Template

This template is used to initialize content type blueprints in `knowledge-base/content-types/`. Create one file per category, customizing the category-specific sections.

---

## Initial Content

```markdown
# مخطط هيكلي — {Category Arabic} ({Category English})

**Project**: {slug}
**Last Updated**: {today}
**Documents Analyzed**: 0

This blueprint defines the structural pattern for {category} deliverables. It is learned from source materials via `/ce-ingest` and used by `/ce-create` to generate structurally consistent output.

---

## Sub-Documents

*Components that make up a complete {category} deliverable.*

| Sub-document | Arabic Name | Required | Typical Length | Description |
|-------------|-----------|----------|---------------|-------------|
```

### For Training Packages (حقائب تدريبية):

```markdown
| presentation.md | العرض التقديمي | Yes | 20-40 slides | Slide content for the training session |
| trainer-guide.md | دليل المدرب | Yes | 15-30 pages | Instructor manual with delivery notes |
| trainee-guide.md | دليل المتدرب | Yes | 10-20 pages | Participant workbook |
| scenarios.md | السيناريوهات التدريبية | Yes | 5-15 pages | Practice scenarios and case studies |
| assessment.md | أدوات التقييم | Yes | 5-10 pages | Pre/post tests, evaluation forms |
| handouts.md | المطبوعات والملاحق | No | varies | Supporting materials, quick reference cards |
```

### For Reports (تقارير):

```markdown
| report.md | التقرير | Yes | 10-30 pages | Complete report document |

Sub-types with different structures:
- Operational Report (تقرير تشغيلي)
- Analytical Report (تقرير تحليلي)
- Impact Report (تقرير أثر التدريب)
- Readiness Report (تقرير الجاهزية)
```

### For Plans (خطط):

```markdown
| plan.md | الخطة | Yes | 10-25 pages | Complete plan document |

Sub-types with different structures:
- Operational Plan (خطة تشغيلية)
- Training Plan (خطة تدريبية)
- Execution Plan (خطة تنفيذية)
- Evaluation Plan (خطة تقييم)
```

### For Awareness Content (محتوى توعوي):

```markdown
| awareness-plan.md | خطة التوعية | No | 5-15 pages | Awareness campaign plan |
| infographic-script.md | سيناريو انفوجرافيك | No | 1-3 pages | Static infographic content script |
| motion-graphic-script.md | سيناريو موشن جرافيك | No | 2-5 pages | Animated video narration script |
| text-content.md | المحتوى النصي | No | varies | Social media posts, announcements, articles |
```

---

Continue the blueprint with these sections (populated by `/ce-ingest`):

```markdown
---

## Section Sequence

*The standard order of sections in this content type, with Arabic headings.*

| # | Section Heading (Arabic) | Purpose | Required | Typical Length |
|---|------------------------|---------|----------|---------------|

*Not yet populated — will be learned from source materials.*

---

## Section Details

*Detailed description of what goes in each section.*

### {Section Heading}
- **Purpose**: {what this section contains}
- **Content type**: {prose / bullets / table / mixed}
- **Typical length**: {word count range}
- **Key elements**: {what must be included}
- **Example opening**: {representative first sentence}

---

## Structural Variations

*Different structures observed for the same content type (e.g., operational report vs analytical report).*

| Variation | When Used | Sections Different | Source |
|-----------|----------|-------------------|--------|

---

## Formatting Conventions

*Category-specific formatting rules.*

| Convention | Description | Example | Source |
|------------|------------|---------|--------|

---

## Cross-References

*How this content type references other deliverables.*

| References To | Relationship | Example |
|--------------|-------------|---------|

---

## Analysis History

*Track which documents contributed to this blueprint.*

| Document ID | Name | Date Analyzed | Observations Added |
|------------|------|--------------|-------------------|
```
