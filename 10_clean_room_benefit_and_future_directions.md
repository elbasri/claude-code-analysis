# 10. Clean-room benefit and future directions | مسارات الاستفادة النظيفة واتجاهات التطوير

## العربية

### كيف نستفيد من هذه القراءة من غير إعادة نشر الشفرة

أكثر ما يمكن أخذه من هذه الشجرة ليس الأسطر نفسها، بل الأفكار المعمارية التي تقف وراءها. المسار الأنظف هو بناء إعادة تصور نظيفة من الصفر مستفيدة من المبادئ الآتية:

1. محرك جلسة واحد لكل محادثة مع حالة مستمرة.
2. حلقة وكيل تعيد إدخال نتائج الأدوات إلى النموذج.
3. طبقة أدوات موحدة ذات تعريفات صريحة وصلاحيات مضبوطة.
4. طبقة تعليمات وذاكرة ذات تحميل هرمي واضح.
5. دعم مهام خلفية ووكلاء مفوضين عند الحاجة.
6. تكامل معياري مع بروتوكول سياق النموذج.
7. واجهة محطة لا تختزل التجربة في صندوق نص.

### خارطة طريق عملية لبناء بديل نظيف

1. مرحلة أولى: بناء نواة محرك الجلسة والحلقة.
2. مرحلة ثانية: بناء سجل أدوات صغير للقراءة والبحث والتحرير.
3. مرحلة ثالثة: إضافة طبقة صلاحيات صريحة قابلة للتوسيع.
4. مرحلة رابعة: إدخال نظام تعليمات مشروعية وشخصية شبيه بفكرة `CLAUDE.md` لكن بتصميمك الخاص.
5. مرحلة خامسة: دعم بروتوكول سياق النموذج.
6. مرحلة سادسة: إضافة مهام خلفية ووكلاء فرعيين.
7. مرحلة سابعة: صقل واجهة المحطة والربط ببيئات التطوير.

### ما الذي يستحق التقليد وما الذي يستحق الحذر

يستحق التقليد:

- التفريق بين المحرك والواجهة.
- جعل الأدوات والصلاحيات محورين أساسيين.
- تحميل التعليمات على طبقات واضحة.
- دمج الجلسات والاستئناف بوصفهما جزءا بنيويا.

ويستحق الحذر:

- تضخم الملفات المركزية.
- الإفراط في ربط المنطق بأعلام بناء كثيرة.
- تحميل طبقات كثيرة داخل ملفات مفردة.

## English

### How to benefit without republishing the code

The most valuable thing to take from this tree is not the literal lines, but the architectural ideas behind them. The cleanest path is a clean-room redesign that learns from principles such as:

1. One session engine per conversation with persistent state.
2. An agent loop that feeds tool results back into the model.
3. A unified tool layer with explicit definitions and controlled permissions.
4. A hierarchical memory and instruction-loading system.
5. Support for background tasks and delegated agents when needed.
6. Modular MCP integration.
7. A terminal interface that is more than a text box.

### Practical roadmap for a clean rebuild

1. Phase 1: build the session engine core and the agent loop.
2. Phase 2: build a small tool registry for reading, searching, and editing.
3. Phase 3: add an explicit and extensible permission layer.
4. Phase 4: add a project and personal instruction system inspired by the role of `CLAUDE.md`, but implemented in your own design.
5. Phase 5: add MCP support.
6. Phase 6: add background tasks and delegated subagents.
7. Phase 7: refine the terminal UI and IDE connectivity.

### What is worth imitating and what deserves caution

Worth imitating:

- Separating the session engine from the interface.
- Treating tools and permissions as central system axes.
- Loading instructions through clear priority layers.
- Treating session persistence and resume as structural features.

Worth handling cautiously:

- Central file bloat.
- Overuse of build-flag branching.
- Too many responsibilities inside a few heavyweight modules.
