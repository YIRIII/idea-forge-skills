# Change Request Template

This template is used by `/ce-update` to structure change requests before applying them across deliverables.

---

## Template

```markdown
# طلب تغيير: CR-{NNN} — {عنوان موجز}

| الحقل | القيمة |
|-------|--------|
| الرقم المرجعي | CR-{NNN} |
| المصدر | {تعميم رسمي / تحليل ذاتي / توجيه إداري} |
| التاريخ | {التاريخ الهجري}هـ |
| نوع التغيير | {مصطلحات / إجراءات / هيكلي / بيانات / سياسات / إضافة / حذف} |
| الأولوية | {عالية / متوسطة / منخفضة} |
| الحالة | {معلق / قيد التنفيذ / مكتمل} |

---

## الملخص
{وصف واضح ومختصر لما تغيّر}

---

## التفاصيل

### ما كان سابقاً
{الوضع القديم}

### ما أصبح عليه
{الوضع الجديد}

### السبب
{لماذا حدث هذا التغيير — مرجع التعميم أو القرار}

---

## النطاق المتأثر

### الفئات المتأثرة
- [ ] الحقائب التدريبية
- [ ] التقارير
- [ ] الخطط
- [ ] المحتوى التوعوي

### المخرجات المتأثرة (يُحدد بعد تحليل الأثر)

| المُخرَج | عدد المراجع | نوع التعديل المطلوب |
|---------|------------|-------------------|

---

## تحليل الأثر

**أجراه**: {المحرك — المستخدم / النظام}
**تاريخ التحليل**: {التاريخ}

### النتائج
{ملخص تحليل الأثر — كم مخرج متأثر وكيف}

---

## سجل التطبيق

| المُخرَج | الإجراء | التاريخ | الحالة |
|---------|--------|---------|--------|

---

## ملاحظات
{أي ملاحظات إضافية}
```

---

## Change Types Reference

| Type | Arabic | Description | Typical Handling |
|------|--------|-------------|-----------------|
| Terminology | مصطلحات | Term renamed, added, or deprecated | Search-replace + contextual rewrite |
| Procedure | إجراءات | Process step added, changed, or removed | Rewrite affected sections |
| Structure | هيكلي | Document format or section order changed | Restructure document |
| Data | بيانات | Statistics, numbers, or dates updated | Replace data points, update derived text |
| Policy | سياسات | New regulation or policy change | Add compliance sections, update references |
| Addition | إضافة | New content area or topic | Add new sections/documents |
| Removal | حذف | Content area deprecated or removed | Remove sections, update cross-references |
