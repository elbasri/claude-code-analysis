# 05. Tools and permissions | الأدوات والصلاحيات

## العربية

### لماذا طبقة الأدوات مركزية هنا

هذا المشروع ليس مبنيا على مبدأ "نص يدخل ونص يخرج"، بل على مبدأ أن النموذج يتحرك عبر أدوات معرفة تعريفا دقيقا. الملفان `Tool.ts` و `tools.ts` يمثلان العمود الفقري الثاني بعد محرك الجلسة.

### ما الذي يكشفه `Tool.ts`

من بنية هذا الملف يظهر أن الأداة ليست دالة بسيطة، بل كيان منظم يملك أشياء مثل:

1. الاسم والوصف.
2. خطاطة الدخل.
3. سياق الاستدعاء.
4. خصائص القراءة فقط أو التأثير المدمر.
5. فحوص التمكين.
6. مسارات المطابقة الاسمية.
7. علاقات الصلاحيات.

### ما الذي يكشفه `tools.ts`

هذا الملف يجمع الأدوات القاعدية، مع دعم أدوات شرطية مرتبطة بأعلام بناء أو بخصائص البيئة. الأمثلة المستوردة المرصودة تشمل:

- `AgentTool`
- `SkillTool`
- `BashTool`
- `FileEditTool`
- `FileReadTool`
- `FileWriteTool`
- `GlobTool`
- `NotebookEditTool`
- `WebFetchTool`
- `TaskStopTool`
- `BriefTool`
- `TaskOutputTool`
- `WebSearchTool`
- `TodoWriteTool`
- `ExitPlanModeV2Tool`
- `TestingPermissionTool`
- `GrepTool`
- `TungstenTool`
- `AskUserQuestionTool`
- `LSPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- `ToolSearchTool`
- `EnterPlanModeTool`
- `EnterWorktreeTool`
- `ExitWorktreeTool`
- `ConfigTool`
- `TaskCreateTool`
- `TaskGetTool`
- `TaskUpdateTool`
- `TaskListTool`
- `SYNTHETIC_OUTPUT_TOOL_NAME`

حتى عندما لا تكون كل أداة مفعلة في كل بيئة، فإن مجرد وجود هذا السطح يدل على تصميم يجعل الأدوات جزءا أصيلا من العقل التشغيلي للعميل.

### ملامح السطح الأداتي

من القراءة تظهر فئات أداتية واضحة:

1. أدوات ملفات: القراءة، والكتابة، والتحرير، وتحرير الدفاتر.
2. أدوات بحث واستكشاف: الأنماط، والبحث النصي، والويب.
3. أدوات تنفيذ: الصدفة، وباورشيل، وبعض الأدوات الخلفية.
4. أدوات تنظيم: قائمة الأعمال، والخطة، والخروج من نمط الخطة.
5. أدوات تكامل: موارد بروتوكول سياق النموذج، وأدواته، والبحث في الأدوات.
6. أدوات مهام ووكلاء: إنشاء مهمة، وإيقافها، وإرسال رسالة، وإنشاء فرق.

### الصلاحيات والأمان

الشق الأمني ناضج نسبيا داخل الشجرة. ظهرت ملفات كبيرة ومخصصة لأمن أوامر الصدفة، منها:

- `tools/BashTool/bashPermissions.ts`
- `tools/BashTool/bashSecurity.ts`
- `tools/BashTool/readOnlyValidation.ts`
- `tools/PowerShellTool/readOnlyValidation.ts`
- `tools/PowerShellTool/pathValidation.ts`
- `utils/shell/readOnlyCommandValidation.ts`

هذا يكشف أن النظام لا يكتفي بعرض الأدوات على النموذج، بل يحاول تصنيفها وتقييدها والتحقق من أنماطها، خصوصا في الأوامر القادرة على إحداث تغيير فعلي.

### دلالة العلم `--dangerously-skip-permissions`

وجود هذا العلم بالاسم الصريح نفسه مهم جدا؛ لأنه يبين أن تجاوز الصلاحيات عومل بوصفه وضعا خطرا واستثنائيا، لا بوصفه الإعداد الطبيعي.

## English

### Why the tool layer is central here

This project is not built around a simple text-in, text-out model. It is built around a model that acts through explicitly defined tools. `Tool.ts` and `tools.ts` form the second structural spine after the session engine.

### What `Tool.ts` reveals

The structure of this file shows that a tool is not a plain function. It is a structured entity with concepts such as:

1. Name and description.
2. Input schema.
3. Invocation context.
4. Read-only and destructive properties.
5. Enablement checks.
6. Name matching logic.
7. Permission relationships.

### What `tools.ts` reveals

This file assembles the base toolset, including conditional tools gated by build features or environment conditions. Observed imported examples include:

- `AgentTool`
- `SkillTool`
- `BashTool`
- `FileEditTool`
- `FileReadTool`
- `FileWriteTool`
- `GlobTool`
- `NotebookEditTool`
- `WebFetchTool`
- `TaskStopTool`
- `BriefTool`
- `TaskOutputTool`
- `WebSearchTool`
- `TodoWriteTool`
- `ExitPlanModeV2Tool`
- `TestingPermissionTool`
- `GrepTool`
- `TungstenTool`
- `AskUserQuestionTool`
- `LSPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- `ToolSearchTool`
- `EnterPlanModeTool`
- `EnterWorktreeTool`
- `ExitWorktreeTool`
- `ConfigTool`
- `TaskCreateTool`
- `TaskGetTool`
- `TaskUpdateTool`
- `TaskListTool`
- `SYNTHETIC_OUTPUT_TOOL_NAME`

Even if not every tool is enabled in every environment, the existence of this surface shows a design where tools are part of the runtime's first-class operational model.

### Tool-surface categories

The observed code suggests clear tool categories:

1. File tools: read, write, edit, notebook edit.
2. Search and exploration tools: globbing, grep, web fetch, web search.
3. Execution tools: shell, PowerShell, and some background tools.
4. Organizational tools: todo writing, planning mode, worktree entry and exit.
5. Integration tools: MCP resources, MCP reads, tool search.
6. Task and agent tools: task creation, stopping, messaging, and team creation.

### Permissions and safety

The security side is comparatively mature in this tree. Several large files are dedicated to shell safety and permission control, including:

- `tools/BashTool/bashPermissions.ts`
- `tools/BashTool/bashSecurity.ts`
- `tools/BashTool/readOnlyValidation.ts`
- `tools/PowerShellTool/readOnlyValidation.ts`
- `tools/PowerShellTool/pathValidation.ts`
- `utils/shell/readOnlyCommandValidation.ts`

This shows that the system does not merely expose tools to the model. It actively tries to classify, constrain, and validate them, especially for commands capable of making real changes.

### Why `--dangerously-skip-permissions` matters

The existence of this flag under that explicit name is important. It indicates that bypassing permissions is treated as a dangerous exceptional mode rather than the normal operating assumption.
