# 03. Architecture map | الخريطة المعمارية

## العربية

يمكن قراءة الشجرة على هيئة طبقات وظيفية كبرى.

### الطبقة 1: المداخل والتشغيل

- `entrypoints/`
- `main.tsx`
- `setup.ts`

هذه الطبقة تضبط الإقلاع، والخيارات، والتهيئة العامة، وتقرر أي مسار تنفيذي سيسلكه التطبيق.

### الطبقة 2: المحرك الجلسي والحلقة المحاورية

- `QueryEngine.ts`
- `query.ts`
- `query/`
- `history.ts`
- `state/`

هذه الطبقة هي التي تحول البرنامج من واجهة أوامر إلى جلسة مستمرة ذات ذاكرة ورسائل وحالات توقف واستئناف.

### الطبقة 3: الواجهة والمحطة التفاعلية

- `screens/`
- `components/`
- `ink/`
- `interactiveHelpers.tsx`
- `replLauncher.tsx`

هنا نجد العرض التفاعلي، وإدارة المحطة، ووسائط الإدخال، والمكوّنات المرئية، والحوارات.

### الطبقة 4: الأدوات والقدرات التنفيذية

- `Tool.ts`
- `tools.ts`
- `tools/`

هذه الطبقة هي التي تجعل النموذج قادرا على القراءة والكتابة والتعديل والبحث والتعامل مع الطرفية والموارد الخارجية.

### الطبقة 5: الأوامر والمهارات

- `commands.ts`
- `commands/`
- `skills/`

هنا يتشكل السطح العملي الذي يراه المستخدم داخل الجلسة: أوامر الشَّرطة المائلة، والمهارات المدمجة، وتحميل المهارات من المسارات.

### الطبقة 6: الخدمات الخارجية والتكامل

- `services/`
- `services/api/`
- `services/mcp/`
- `plugins/`
- `bridge/`
- `remote/`

هذه الطبقة تصل البرنامج بالواجهة البرمجية، وبروتوكول سياق النموذج، والجلسات البعيدة، وبعض أنماط الإدارة الخارجية.

### الطبقة 7: الذاكرة والتعليمات والسياق

- `memdir/`
- `context/`
- `context.ts`
- `projectOnboardingState.ts`
- `utils/claudemd.ts`

هذه الطبقة تختص بتحميل التعليمات الدائمة والمشروعية والشخصية، وتحديد ما يجب إدخاله إلى كل جلسة من ذاكرة وتعليمات.

### الطبقة 8: المهام والوكلاء الفرعيون

- `Task.ts`
- `tasks.ts`
- `tasks/`
- `assistant/`
- `buddy/`

هذه الطبقة تكشف أن المشروع يدعم مهاما خلفية ووكلاء آخرين أو زملاء عمل، لا مجرد وكيل واحد بسيط.

### الجرد العددي للمجلدات العليا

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

### قراءة موجزة للعمارة

العمارة ليست أحادية المحور. إنها عمارة تتوزع بين:

1. محرك جلسي.
2. طبقة أدوات.
3. واجهة تفاعلية.
4. خدمات مزوّد وربط.
5. ذاكرة وتعليمات.
6. مهام ووكلاء فرعيين.

## English

The tree can be read as a set of major functional layers.

### Layer 1: entrypoints and runtime startup

- `entrypoints/`
- `main.tsx`
- `setup.ts`

This layer handles startup, flag parsing, general initialization, and route selection.

### Layer 2: session engine and conversational loop

- `QueryEngine.ts`
- `query.ts`
- `query/`
- `history.ts`
- `state/`

This is the layer that turns the program from a command wrapper into a persistent conversational runtime with memory, replay, and session continuation.

### Layer 3: interface and interactive terminal surface

- `screens/`
- `components/`
- `ink/`
- `interactiveHelpers.tsx`
- `replLauncher.tsx`

This layer contains rendering, terminal interaction, input handling, visual components, and UI dialogs.

### Layer 4: tools and execution capabilities

- `Tool.ts`
- `tools.ts`
- `tools/`

This is the layer that gives the model the ability to read, write, edit, search, run shell commands, and interact with external resources.

### Layer 5: commands and skills

- `commands.ts`
- `commands/`
- `skills/`

Here the user-facing operational surface is assembled: slash commands, bundled skills, and dynamically loaded skills.

### Layer 6: external services and integration

- `services/`
- `services/api/`
- `services/mcp/`
- `plugins/`
- `bridge/`
- `remote/`

This layer connects the runtime to the model API, MCP, remote sessions, and external operational modes.

### Layer 7: memory, instructions, and contextual loading

- `memdir/`
- `context/`
- `context.ts`
- `projectOnboardingState.ts`
- `utils/claudemd.ts`

This layer is responsible for loading persistent, project-level, and personal instructions into each session.

### Layer 8: tasks and subagents

- `Task.ts`
- `tasks.ts`
- `tasks/`
- `assistant/`
- `buddy/`

This layer reveals support for background tasks, delegated agents, and teammate-like execution, not just a single foreground assistant.

### Quantitative map of top-level directories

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

### Condensed architectural reading

The architecture is not single-axis. It distributes responsibility across:

1. A session engine.
2. A tool layer.
3. An interactive UI.
4. Provider and integration services.
5. Memory and instruction loading.
6. Tasks and subordinate agents.
