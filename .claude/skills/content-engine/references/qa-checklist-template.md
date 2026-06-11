# QA Checklist Template

This checklist is used by `/ce-review` to perform quality assurance on deliverables. Sub-agents receive this checklist and evaluate each item.

---

## QA Report Structure

Write the QA report to `deliverables/{category}/{ID}-{slug}/QA-REPORT.md`:

```markdown
# تقرير ضمان الجودة — QA Report

**المُخرَج**: {ID} — {Name Arabic}
**الفئة**: {Category Arabic}
**تاريخ المراجعة**: {today}
**الحالة**: {PASS / WARNING / FAIL}

---

## الملخص

| الفحص | النتيجة | المشكلات |
|-------|---------|---------|
| المصطلحات | {✅/⚠️/❌} | {عدد المشكلات أو —} |
| الأسلوب | {✅/⚠️/❌} | {عدد أو —} |
| الهيكل | {✅/⚠️/❌} | {عدد أو —} |
| المراجع التبادلية | {✅/⚠️/❌} | {عدد أو —} |
| الاكتمال | {✅/⚠️/❌} | {عدد أو —} |
| جودة اللغة العربية | {✅/⚠️/❌} | {عدد أو —} |

**النتيجة الإجمالية**: {PASS / WARNING / FAIL}

---

## 1. فحص المصطلحات (Terminology Check)

### المصطلحات الممنوعة المستخدمة
| الملف | السطر | المصطلح الممنوع | البديل المعتمد |
|-------|-------|---------------|--------------|

### المصطلحات المعتمدة المفقودة
| الملف | السياق | المصطلح المستخدم | المصطلح المعتمد |
|-------|--------|----------------|--------------|

### الاختصارات غير المعرّفة
| الملف | السطر | الاختصار | ملاحظة |
|-------|-------|---------|--------|

---

## 2. فحص الأسلوب (Style Check)

### انحرافات عن دليل الأسلوب
| القاعدة | الملف | السطر | المُلاحَظ | المطلوب |
|---------|-------|-------|---------|---------|

### ملاحظات النبرة والرسمية
{ملاحظات عامة عن مستوى الرسمية}

---

## 3. فحص الهيكل (Structure Check)

### الأقسام المطلوبة المفقودة
| القسم | الحالة | ملاحظة |
|-------|--------|--------|

### انحرافات عن المخطط الهيكلي
| الانحراف | الوصف | التأثير |
|---------|-------|--------|

---

## 4. فحص المراجع التبادلية (Cross-Reference Check)

### مراجع غير صالحة
| الملف | المرجع | المشكلة |
|-------|--------|---------|

---

## 5. فحص الاكتمال (Completeness Check)

### المستندات الفرعية
| المستند | الحالة | عدد الكلمات | الحد الأدنى |
|---------|--------|-----------|-----------|

### العناصر النائبة (Placeholders)
| الملف | السطر | النص النائب |
|-------|-------|-----------|

---

## 6. فحص جودة اللغة العربية (Arabic Quality Check)

### ألفاظ عامية
| الملف | السطر | اللفظ العامي | البديل الفصيح |
|-------|-------|------------|-------------|

### أخطاء نحوية / إملائية
| الملف | السطر | الخطأ | التصحيح |
|-------|-------|-------|---------|

### ملاحظات عامة
{ملاحظات عن مستوى اللغة العربية}

---

## التوصيات

### إصلاحات مطلوبة (يجب إصلاحها قبل الاعتماد)
1. {إصلاح 1}
2. {إصلاح 2}

### تحسينات مقترحة (اختيارية)
1. {تحسين 1}
2. {تحسين 2}

### إصلاحات تلقائية متاحة
{عدد} إصلاحات يمكن تطبيقها تلقائياً. تشغيل: `/ce-review fix {ID}`
```

---

## Scoring Rules

### Per-Check Scoring

| Result | Criteria |
|--------|---------|
| ✅ PASS | Zero issues found |
| ⚠️ WARNING | Minor issues only (informal phrase, missing optional section, style nitpick) |
| ❌ FAIL | Critical issues (forbidden terms used, required sections missing, placeholder text remaining) |

### Overall Scoring

| Overall | Criteria |
|---------|---------|
| PASS | All checks pass |
| WARNING | At least one WARNING, no FAILs |
| FAIL | At least one FAIL |

### Auto-Fix Rules

The following issue types can be auto-fixed:
1. **Forbidden term replacement** — simple term swap (only when replacement is unambiguous)
2. **Acronym expansion** — add full form on first use
3. **Date format correction** — standardize to Hijri format

The following CANNOT be auto-fixed (require manual review):
1. **Style issues** — tone and formality adjustments need human judgment
2. **Structural changes** — section reordering or additions
3. **Content issues** — missing content, inaccurate cross-references
4. **Context-dependent terminology** — terms that change meaning by context
