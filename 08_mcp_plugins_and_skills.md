# 08. MCP, plugins, and skills | بروتوكول سياق النموذج والملحقات والمهارات

## العربية

### بروتوكول سياق النموذج ليس هامشيا

الملف `services/mcp/client.ts` كبير جدا، وهذا وحده يكفي للدلالة على مركزية هذه الطبقة. القراءة المباشرة تكشف دعما لوسائط نقل متعددة، منها النقل المعياري، والنقل عبر الأحداث المرسلة من المخدم، والنقل عبر الويب، والنقل عبر الشبكات. كما تكشف طبقات للتوثيق، وتجديد الرموز، وقراءة الأدوات والموارد، والتعامل مع انتهاء الجلسات، وتخزين المخرجات الكبيرة.

### ماذا يعني ذلك

يعني ذلك أن بروتوكول سياق النموذج هنا ليس مجرد ملحق تجريبي، بل بوابة تمديد رئيسة لقدرات الوكيل.

### الملحقات

الملفات `utils/plugins/pluginLoader.ts` و `utils/plugins/marketplaceManager.ts` من أكبر الملفات في الشجرة، وهذا يبيّن وجود منظومة ملحقات حقيقية تشمل التحميل، والتحقق، وإدارة السوق أو الأسواق، وربما مزامنة بعض البيانات المرتبطة بها.

### المهارات

المجلد `skills/` لا يضم مجرد دعم شكلي، بل يتضمن بنية تحميل، ومهارات مدمجة، ومسارات تتعلق بالمهارات الآتية من بروتوكول سياق النموذج. من المهارات المدمجة المرصودة:

- `batch`: Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktree agents that each open a PR.
- `claude-api`: Build apps with the Claude API or Anthropic SDK.\n
- `claude-in-chrome`: Automates your Chrome browser to interact with web pages - clicking elements, filling forms, capturing screenshots, reading console logs, and navigating sites. Opens pages in new tabs within your existing Chrome session. Requires site-level permissions before executing (configured in the extension).
- `debug`: description not extracted inline
- `keybindings-help`: Use when the user wants to customize keyboard shortcuts, rebind keys, add chord bindings, or modify ~/.claude/keybindings.json. Examples: "rebind ctrl+s", "add a chord shortcut", "change the submit key", "customize keybindings".
- `loop`: Run a prompt or slash command on a recurring interval (e.g. /loop 5m /foo, defaults to 10m)
- `lorem-ipsum`: Generate filler text for long context testing. Specify token count as argument (e.g., /lorem-ipsum 50000). Outputs approximately the requested number of tokens. Ant-only.
- `remember`: Review auto-memory entries and propose promotions to CLAUDE.md, CLAUDE.local.md, or shared memory. Also detects outdated, conflicting, and duplicate entries across memory layers.
- `schedule`: Create, update, list, or run scheduled remote agents (triggers) that execute on a cron schedule.
- `simplify`: Review changed code for reuse, quality, and efficiency, then fix any issues found.
- `skillify`: description not extracted inline
- `stuck`: [ANT-ONLY] Investigate frozen/stuck/slow Claude Code sessions on this machine and post a diagnostic report to #claude-code-feedback.

هذه المهارات تكشف استعمالين مختلفين:

1. استعمال معرفي أو سلوكي، مثل التذكّر، والتبسيط، والتحقق.
2. استعمال تشغيلي، مثل الجدولة، أو إعداد التهيئة، أو بناء تطبيقات على الواجهة البرمجية.

### النتيجة

منظومة التوسعة في هذا المشروع تقوم على ثلاثة أعمدة متكاملة:

1. بروتوكول سياق النموذج للربط الخارجي.
2. الملحقات للقدرات القابلة للتوزيع والتحميل.
3. المهارات للقدرات السلوكية والإجرائية داخل الجلسة.

## English

### MCP is not a side feature

`services/mcp/client.ts` is very large, and that alone is evidence of the centrality of this layer. Direct reading reveals support for multiple transports, including standard I/O, server-sent events, HTTP-style transport, and web-oriented transport patterns. It also shows authentication, token refresh handling, tool and resource enumeration, session-expiry handling, and large-output persistence.

### What that means

It means MCP is not treated here as an experimental add-on. It is a primary extension gateway for agent capabilities.

### Plugins

`utils/plugins/pluginLoader.ts` and `utils/plugins/marketplaceManager.ts` are among the largest files in the tree. This suggests a real plugin system with loading, validation, marketplace handling, and related local state management.

### Skills

The `skills/` directory is more than cosmetic support. It contains loading logic, bundled skills, and paths related to MCP-derived skills. Observed bundled skills include:

- `batch`: Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktree agents that each open a PR.
- `claude-api`: Build apps with the Claude API or Anthropic SDK.\n
- `claude-in-chrome`: Automates your Chrome browser to interact with web pages - clicking elements, filling forms, capturing screenshots, reading console logs, and navigating sites. Opens pages in new tabs within your existing Chrome session. Requires site-level permissions before executing (configured in the extension).
- `debug`: description not extracted inline
- `keybindings-help`: Use when the user wants to customize keyboard shortcuts, rebind keys, add chord bindings, or modify ~/.claude/keybindings.json. Examples: "rebind ctrl+s", "add a chord shortcut", "change the submit key", "customize keybindings".
- `loop`: Run a prompt or slash command on a recurring interval (e.g. /loop 5m /foo, defaults to 10m)
- `lorem-ipsum`: Generate filler text for long context testing. Specify token count as argument (e.g., /lorem-ipsum 50000). Outputs approximately the requested number of tokens. Ant-only.
- `remember`: Review auto-memory entries and propose promotions to CLAUDE.md, CLAUDE.local.md, or shared memory. Also detects outdated, conflicting, and duplicate entries across memory layers.
- `schedule`: Create, update, list, or run scheduled remote agents (triggers) that execute on a cron schedule.
- `simplify`: Review changed code for reuse, quality, and efficiency, then fix any issues found.
- `skillify`: description not extracted inline
- `stuck`: [ANT-ONLY] Investigate frozen/stuck/slow Claude Code sessions on this machine and post a diagnostic report to #claude-code-feedback.

These skills reveal two broad usage styles:

1. Cognitive or behavioral support, such as remembering, simplifying, and verifying.
2. Operational support, such as scheduling, configuration assistance, or building on the API.

### Result

The extension model in this project stands on three mutually reinforcing pillars:

1. MCP for external connectivity.
2. Plugins for distributable and loadable capabilities.
3. Skills for in-session behavioral and operational specialization.
