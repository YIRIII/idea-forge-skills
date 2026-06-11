# Glossary Template

Initialize this file as the project's `GLOSSARY.md`. It stores approved and forbidden terminology with enforcement rules.

---

## Initial Content

```markdown
# مسرد المصطلحات — Terminology Glossary

**Project**: {slug}
**Last Updated**: {today}
**Total Terms**: 0 approved, 0 forbidden

This file is read by every `/ce-create`, `/ce-update`, and `/ce-review` command. All output must comply with these rules.

---

## Approved Terms (المصطلحات المعتمدة)

*Official terms that MUST be used in all deliverables.*

| Term (Arabic) | Context | Replaces | Source | Notes |
|---------------|---------|----------|--------|-------|

---

## Forbidden Terms (المصطلحات الممنوعة)

*Terms that must NEVER appear in any deliverable.*

| Forbidden Term | Reason | Use Instead | Source |
|----------------|--------|-------------|--------|

---

## Acronyms & Abbreviations (الاختصارات)

*Official abbreviations and their full forms. Expand on first use in every document.*

| Abbreviation | Full Form (Arabic) | Full Form (English) | Source |
|-------------|-------------------|-------------------|--------|

---

## Contextual Rules (قواعد سياقية)

*Terms that change based on context — formal addressing, date formatting, etc.*

| Rule | Context | Example | Source |
|------|---------|---------|--------|

---

## Honorifics & Titles (الألقاب والمسميات)

*Official titles and how to address stakeholders in documents.*

| Title | Usage | Example |
|-------|-------|---------|
| سعادة | Before director-level and above | سعادة المدير العام |
| معالي | Before minister-level | معالي الوزير |
| صاحب السمو | Before prince-level | صاحب السمو الملكي |

---

## Pending Review (بانتظار المراجعة)

*Terms auto-detected during `/ce-ingest` that haven't been reviewed yet. Run `/ce-terminology review` to process.*

| Term | Found In | Context | Date |
|------|----------|---------|------|

*No pending terms.*
```
