# 09. Strengths, risks, and architectural judgment | مواطن القوة والمخاطر والحكم المعماري

## العربية

### مواطن القوة

1. وجود تصور معماري متماسك لا يختزل النظام في الواجهة.
2. جعل الأدوات كيانات من الدرجة الأولى لا ملحقات ثانوية.
3. صرامة نسبية في ملف الصلاحيات والأمن، خصوصا في أوامر الصدفة.
4. نضج واضح في طبقة التعليمات والذاكرة المشروعية والشخصية.
5. دعم جدي لبروتوكول سياق النموذج والتوسعة الخارجية.
6. وجود بنية مهام ووكلاء فرعيين وجلسات بعيدة.
7. اقتران مباشر بسياقات تطوير حقيقية مثل شجرات العمل و `tmux`.

### المخاطر أو نقاط الثقل

1. تضخم بعض الملفات المركزية إلى أحجام كبيرة جدا، مثل `main.tsx` و `screens/REPL.tsx` و `services/api/claude.ts`.
2. كثرة الفروع الشرطية المرتبطة بأعلام بناء وخصائص بيئية، مما يزيد العبء الإدراكي على من يحاول صيانة الشفرة.
3. تركز مسؤوليات متعددة في ملفات قليلة، وهو ما قد يجعل الفصل المعماري أقل صفاء من الناحية النظرية.
4. غياب الجذر الكامل للمستودع في المادة المفحوصة يمنع الحسم في بعض جوانب البناء والاختبار.

### الحكم المعماري النهائي

الحكم الأدق عندي هو الآتي:

هذا ليس تطبيقا بسيطا ولا مجرد غلاف لمحادثة مع نموذج. إنه بيئة تشغيل لوكيل برمجي داخل المحطة، يجمع بين محرك جلسة مستمرة، وطبقة أدوات، وصلاحيات، وذاكرة تعليمات، ومهام، ووكلاء فرعيين، وتكامل مع بروتوكول سياق النموذج، وجلسات بعيدة، وواجهة تفاعلية ثقيلة.

## English

### Strengths

1. A coherent architecture that does not collapse everything into the UI.
2. Tools are treated as first-class entities rather than secondary add-ons.
3. Relative seriousness in permission and security handling, especially for shell execution.
4. Clear maturity in instruction loading and project versus personal memory design.
5. Strong support for MCP and external extensibility.
6. Real task, subagent, and remote-session structure.
7. Direct connection to real developer workflows such as worktrees and `tmux`.

### Risks and weight points

1. Some central files are extremely large, including `main.tsx`, `screens/REPL.tsx`, and `services/api/claude.ts`.
2. There are many conditional branches tied to build features and environment flags, which raises maintenance complexity.
3. Multiple responsibilities are concentrated in a few central files, reducing architectural clarity.
4. The absence of the full repository root prevents complete certainty on build and testing aspects.

### Final architectural judgment

The most precise judgment is this:

This is not a simple application and not merely a wrapper around a chat model. It is a runtime environment for a coding agent inside the terminal, combining a persistent session engine, a tool layer, permissions, instruction memory, tasks, subagents, MCP integration, remote-session support, and a heavy interactive interface.
