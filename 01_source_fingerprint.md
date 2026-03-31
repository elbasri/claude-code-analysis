# 01. Source fingerprint | بصمة المصدر

## العربية

### دلائل الإحالة إلى كلود كود نفسه

داخل الشجرة ظهرت دلائل صريحة تجعل الإحالة إلى كلود كود إحالة قوية جدا، منها:

1. وجود ثابت رابط المنتج في `src/constants/product.ts` يشير إلى صفحة كلود كود.
2. وجود اسم البرنامج `claude` ووصفه في `src/main.tsx` بوصفه أداة كلود كود تبدأ جلسة تفاعلية افتراضيا.
3. وجود نص النسخة في مسار الإقلاع على هيئة `Claude Code`.
4. وجود روابط جلسات بعيدة مرتبطة بنطاقات `claude.ai`.
5. وجود طبقة ربط كبيرة مع واجهة كلود البرمجية داخل `src/services/api/claude.ts`.

### الجرد الكمي العام

- عدد الملفات: 1902
- مجموع الأسطر التقريبي: 513237
- عدد ملفات `.ts`: 1332
- عدد ملفات `.tsx`: 552
- عدد ملفات `.js`: 18

### أكبر الملفات بحسب عدد الأسطر

- `cli/print.ts`: 5594 lines
- `utils/messages.ts`: 5512 lines
- `utils/sessionStorage.ts`: 5105 lines
- `utils/hooks.ts`: 5022 lines
- `screens/REPL.tsx`: 5006 lines
- `main.tsx`: 4684 lines
- `utils/bash/bashParser.ts`: 4436 lines
- `utils/attachments.ts`: 3997 lines
- `services/api/claude.ts`: 3419 lines
- `services/mcp/client.ts`: 3348 lines
- `utils/plugins/pluginLoader.ts`: 3302 lines
- `commands/insights.ts`: 3200 lines

هذا مهم لأن تضخم هذه الملفات يكشف مواضع الثقل المعماري داخل الشجرة. أكثر الملفات محورية ليست ملفات تجميلية، بل ملفات تشغيل، وسجل جلسات، وخطاطات رسائل، وواجهة تفاعلية، ومنطق ربط.

### الطبقات العليا المرصودة وعدد ملفاتها

- `assistant`: 1 files
- `bootstrap`: 1 files
- `bridge`: 31 files
- `buddy`: 6 files
- `cli`: 19 files
- `commands`: 207 files
- `components`: 389 files
- `constants`: 21 files
- `context`: 9 files
- `coordinator`: 1 files
- `entrypoints`: 8 files
- `hooks`: 104 files
- `ink`: 96 files
- `keybindings`: 14 files
- `memdir`: 8 files
- `migrations`: 11 files
- `moreright`: 1 files
- `native-ts`: 4 files
- `outputStyles`: 1 files
- `plugins`: 2 files
- `query`: 4 files
- `remote`: 4 files
- `schemas`: 1 files
- `screens`: 3 files
- `server`: 3 files
- `services`: 130 files
- `skills`: 20 files
- `state`: 6 files
- `tasks`: 12 files
- `tools`: 184 files
- `types`: 11 files
- `upstreamproxy`: 2 files
- `utils`: 564 files
- `vim`: 5 files
- `voice`: 1 files

### الخلاصة الدقيقة

بصمة هذه الشجرة تدل على عميل طرفي كبير متعدد الطبقات، لا على مكتبة صغيرة، ولا على نموذج أولي محدود.

## English

### Strong indicators that the tree points to Claude Code itself

The tree contains direct signals that strongly connect it to Claude Code itself, including:

1. A product URL constant in `src/constants/product.ts` pointing to the Claude Code product page.
2. The program name `claude` and its description in `src/main.tsx` as a tool that starts an interactive Claude Code session by default.
3. Version output text explicitly labeled as `Claude Code`.
4. Remote session URLs tied to `claude.ai` domains.
5. A large API binding layer in `src/services/api/claude.ts`.

### General quantitative inventory

- File count: 1902
- Approximate total line count: 513237
- `.ts` files: 1332
- `.tsx` files: 552
- `.js` files: 18

### Largest files by line count

- `cli/print.ts`: 5594 lines
- `utils/messages.ts`: 5512 lines
- `utils/sessionStorage.ts`: 5105 lines
- `utils/hooks.ts`: 5022 lines
- `screens/REPL.tsx`: 5006 lines
- `main.tsx`: 4684 lines
- `utils/bash/bashParser.ts`: 4436 lines
- `utils/attachments.ts`: 3997 lines
- `services/api/claude.ts`: 3419 lines
- `services/mcp/client.ts`: 3348 lines
- `utils/plugins/pluginLoader.ts`: 3302 lines
- `commands/insights.ts`: 3200 lines

This matters because the heaviest files reveal the architectural centers of gravity. The biggest files are not cosmetic helpers; they are startup, session storage, message handling, interactive UI, and integration logic.

### Observed top-level layers and their file counts

- `assistant`: 1 files
- `bootstrap`: 1 files
- `bridge`: 31 files
- `buddy`: 6 files
- `cli`: 19 files
- `commands`: 207 files
- `components`: 389 files
- `constants`: 21 files
- `context`: 9 files
- `coordinator`: 1 files
- `entrypoints`: 8 files
- `hooks`: 104 files
- `ink`: 96 files
- `keybindings`: 14 files
- `memdir`: 8 files
- `migrations`: 11 files
- `moreright`: 1 files
- `native-ts`: 4 files
- `outputStyles`: 1 files
- `plugins`: 2 files
- `query`: 4 files
- `remote`: 4 files
- `schemas`: 1 files
- `screens`: 3 files
- `server`: 3 files
- `services`: 130 files
- `skills`: 20 files
- `state`: 6 files
- `tasks`: 12 files
- `tools`: 184 files
- `types`: 11 files
- `upstreamproxy`: 2 files
- `utils`: 564 files
- `vim`: 5 files
- `voice`: 1 files

### Precise conclusion

The fingerprint indicates a large, multi-layer terminal client rather than a small library or a lightweight prototype.
