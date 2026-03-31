# تحليل مستقل لعميل كلود كود الخاص بسطر الأوامر، ولسلوكه التشغيلي، ولمعماريته الوكيلة
# Independent analysis of the Claude Code CLI client, runtime behavior, and agent architecture

## العربية

هذا المستودع دراسة تحليلية غير رسمية لبنية أداة كلود كود من خلال فحص حزمة مصدرية كبيرة احتوت على شجرة `src` الخاصة بالعميل الطرفي. هذا المستودع لا يتضمن أي شفرة مملوكة لأنتروبيك، ولا يعيد توزيع أي مادة مصدرية أصلية؛ بل يقتصر على التحليل، والتفكيك المعماري، والجرد البنيوي، واقتراح مسارات إعادة بناء نظيفة من الصفر.

ما يتضمنه هذا المستودع:

1. قراءة معمارية دقيقة لمسار التشغيل من المدخل حتى حلقة الوكيل.
2. تفكيك لنظام الأدوات، والصلاحيات، والذاكرة، والجلسات، والمهام، والوكلاء الفرعيين.
3. جرد عددي للمجلدات والملفات والخيارات والمهارات والوحدات المرصودة.
4. إحالات موجزة إلى الروابط الرسمية للمشروع الأصلي ووثائقه.
5. اقتراحات عملية للاستفادة البحثية والهندسية من الأفكار من غير إعادة نشر الشفرة الأصلية.

نتيجة الفحص في جملة واحدة:

هذه الشجرة تبدو شجرة كبيرة جدا من عميل كلود كود نفسه داخل الحزمة الموزعة، لا مجرد جزء هامشي، لكنها ليست بالضرورة المستودع الكامل بكل ما يخص البنية الخلفية والخدمات والاختبارات وملفات البناء العليا.

بصمة المصدر المفحوصة:

- عدد الملفات داخل `src`: 1902
- مجموع الأسطر التقريبي: 513237
- الامتدادات المرصودة: `.ts = 1332` و `.tsx = 552` و `.js = 18`
- أكبر الملفات بحسب عدد الأسطر تبدأ بـ `cli/print.ts` و `utils/messages.ts` و `utils/sessionStorage.ts` و `utils/hooks.ts` و `screens/REPL.tsx` و `main.tsx`

خريطة المحتوى:

- الملفات في المجلد الرئيسي: التحليلات الرئيسة الثنائية اللغة.
- `data/` ملفات الجرد العددي المساعدة.
- `references/anthropic-ai-claude-code/` إحالات موجزة إلى المشروع الأصلي ووثائقه الرسمية.
- `notes/` ملاحظات قرائية مكملة.

كيفية القراءة المقترحة:

1. ابدأ بـ `00_scope_and_method.md`
2. ثم `01_source_fingerprint.md`
3. ثم `02_execution_path.md`
4. ثم `03_architecture_map.md`
5. ثم بقية الملفات بحسب المحور الذي يهمك

تنبيه:

- هذا المستودع غير رسمي.
- لا يحتوي على شيفرة أنتروبيك.
- الهدف منه الفهم المعماري والتعليم وبناء أفكار نظيفة.

## English

This repository is an unofficial architectural study of Claude Code based on a large inspected source tree that contained the terminal client's `src` directory. This repository does not include Anthropic source code and does not redistribute proprietary materials. It focuses on analysis, architectural decomposition, structural inventory, and clean-room design directions.

What this repository contains:

1. A precise architectural reading of the execution path from entrypoint to agent loop.
2. A breakdown of tools, permissions, memory, sessions, tasks, and subagents.
3. Quantitative inventories for directories, files, options, skills, and observed modules.
4. Short references to the official upstream package and documentation.
5. Practical directions for learning from the design without republishing the original code.

One-line conclusion:

The inspected tree looks like a very large portion of the Claude Code terminal client shipped inside the distributed package, not a trivial fragment, while still not guaranteeing the complete upstream repository with backend services, full build files, and full test infrastructure.

Inspected source fingerprint:

- Files inside `src`: 1902
- Approximate total lines: 513237
- Observed extensions: `.ts = 1332`, `.tsx = 552`, `.js = 18`
- Largest files by line count begin with `cli/print.ts`, `utils/messages.ts`, `utils/sessionStorage.ts`, `utils/hooks.ts`, `screens/REPL.tsx`, and `main.tsx`

Repository map:

- `` main bilingual analysis documents
- `data/` supporting quantitative inventories
- `references/anthropic-ai-claude-code/` short upstream references and official links
- `notes/` supplementary reading notes

Suggested reading order:

1. `00_scope_and_method.md`
2. `01_source_fingerprint.md`
3. `02_execution_path.md`
4. `03_architecture_map.md`
5. Continue by topic

Notice:

- This repository is unofficial.
- It contains no Anthropic source code.
- Its purpose is architectural understanding, education, and clean-room idea development.

## Maintainer
**Abdennacer Elbasri**
Github: `github.com/elbasri`