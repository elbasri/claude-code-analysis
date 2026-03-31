# 02. Execution path | مسار التنفيذ

## العربية

أهم شيء لفهم هذا المشروع هو أن جوهره ليس الواجهة فقط، بل دورة تشغيل كاملة تبدأ بالمدخل ثم تنتقل إلى التهيئة ثم إلى محرك الجلسة ثم إلى حلقة الوكيل.

### 1. المدخل الأولي

المدخل الأوضح هو `src/entrypoints/cli.tsx`.

هذا الملف لا يقوم بإقلاع ثقيل مباشر منذ السطر الأول، بل يبني عدة مسارات سريعة قبل تحميل بقيّة النظام، ومنها:

1. مسار طباعة النسخة.
2. مسارات خاصة ببعض أوضاع التكامل مع المتصفح.
3. مسار التحكم البعيد والجسر.
4. مسار الأوضاع الخلفية والجلسات المنفصلة.
5. مسارات خاصة بالمهام القالبية وبعض الوظائف الداخلية.

هذه البنية تدل على حرص واضح على تقليل تحميل الوحدات في المسارات السريعة.

### 2. ملف التشغيل المركزي

بعد المدخل يأتي `src/main.tsx` بوصفه الملف التنفيذي المركزي. هذا الملف كبير جدا لأنه يجمع عدة مسؤوليات في نقطة واحدة، منها:

1. تعريف واجهة سطر الأوامر.
2. تحليل الخيارات والمعاملات.
3. تحميل الإعدادات.
4. تشغيل التهيئة العامة.
5. اختيار نمط الجلسة: تفاعلي أو غير تفاعلي.
6. إعداد الأدوات، والعملاء الخارجيين، والوكلاء، والمهارات.
7. إسناد التنفيذ إلى الحلقة المحاورية.

### 3. التهيئة السابقة للجلسة

الملف `src/setup.ts` يمثل طبقة تهيئة عملية، وليس مجرد ملف إعدادات ساكنة. من خلاله يظهر أن النظام يقوم بأمور مثل:

1. التحقق من نسخة بيئة التشغيل.
2. تعيين معرف الجلسة.
3. تهيئة خادم التراسل المحلي عند الحاجة.
4. أخذ لقطات أوضاع الوكلاء الزملاء في بعض الأوضاع.
5. استعادة نسخ احتياطية لبعض إعدادات الطرفية إذا انقطع إعداد سابق.
6. ضبط دليل العمل.
7. التقاط صورة ثابتة لإعدادات الخطاطيف.
8. التعامل مع أوضاع شجرات العمل و `tmux`.

### 4. محرك الجلسة

القلب المفهومي الأول هو `src/QueryEngine.ts`.

هذا الملف يصرح صراحة بأن هناك محركا واحدا لكل محادثة، وأن كل نداء `submitMessage()` يبدأ دورا جديدا داخل المحادثة نفسها، مع بقاء الحالة عبر الأدوار. وهذا يبيّن أن التطبيق لا يعمل بمنطق "طلب معزول ثم خروج"، بل بمنطق جلسة مستمرة ذات ذاكرة حالة.

المحرك يحفظ ويجمع أشياء مثل:

1. الرسائل المتراكمة.
2. استخدام الواجهة البرمجية وكلفتها.
3. كاش قراءة الملفات.
4. حالات رفض الصلاحيات.
5. مداخلات الذاكرة والتعليمات.
6. إعدادات التفكير والمخرجات المنظَّمة.

### 5. الحلقة المحاورية

القلب المفهومي الثاني هو `src/query.ts`.

هذا الملف هو حلقة الوكيل الفعلية. وظيفته ليست استدعاء النموذج مرة واحدة فقط، بل إدارة دورة متكررة على هيئة:

1. إرسال الرسائل والسياق.
2. استقبال الاستجابة المتدفقة.
3. التقاط طلبات الأدوات.
4. تنفيذ الأدوات.
5. إعادة نتائج الأدوات إلى النموذج.
6. تكرار الدورة حتى يصل الدور إلى حالة التوقف.

من طبيعة هذا الملف يتبين أن التطبيق وكيل تنفيذي حقيقي، لا مجرد واجهة دردشة.

### 6. طبقة الربط مع المزود

الملف `src/services/api/claude.ts` هو طبقة التحدث مع المزود. وهو يتعامل مع أمور مثل:

1. الرسائل وأشكالها.
2. استخدام الأدوات.
3. الكلفة والاستهلاك.
4. أنماط التفكير.
5. المخرجات المنظَّمة.
6. رؤوس الطلبات والخصائص التجريبية.

### 7. الواجهة التفاعلية

الملف `src/screens/REPL.tsx` يمثل واجهة المحطة التفاعلية. تضخمه الشديد يدل على أن الواجهة ليست مجرد صندوق إدخال وإخراج، بل بيئة عمل كاملة تتضمن العرض، والتنقل، والإشعارات، وأوضاع الجلسة، وبعض الحوارات الداخلية.

## English

The single most important point for understanding this project is that its core is not just the interface. It is a full execution cycle that begins at the entrypoint, moves through setup, enters a session engine, and then runs an agent loop.

### 1. Initial entrypoint

The clearest entrypoint is `src/entrypoints/cli.tsx`.

This file does not immediately load the entire system. Instead, it provides several fast paths before the heavy startup sequence, including:

1. Version printing.
2. Browser-related integration paths.
3. Remote-control and bridge paths.
4. Background-session and detached-session paths.
5. Template-job and internal operational paths.

This structure strongly suggests deliberate module-load minimization for fast paths.

### 2. Central runtime file

After the entrypoint, `src/main.tsx` acts as the central runtime file. It is very large because it concentrates multiple responsibilities, including:

1. Defining the CLI interface.
2. Parsing flags and arguments.
3. Loading settings.
4. Running general setup.
5. Choosing interactive versus non-interactive execution.
6. Preparing tools, external clients, agents, and skills.
7. Dispatching execution into the conversational loop.

### 3. Pre-session setup

`src/setup.ts` is an operational setup layer rather than a passive config file. It handles tasks such as:

1. Checking the runtime version.
2. Setting the session identifier.
3. Starting local messaging services when needed.
4. Capturing teammate-mode snapshots in some modes.
5. Restoring terminal-related backups after interrupted setup.
6. Setting the working directory.
7. Capturing a hooks-configuration snapshot.
8. Handling worktree and `tmux` setup flows.

### 4. Session engine

The first conceptual core is `src/QueryEngine.ts`.

This file explicitly states that there is one engine per conversation, and that each `submitMessage()` call starts a new turn within the same conversation while preserving state across turns. That means the application is not built as a stateless request-response wrapper. It is built as a persistent session machine.

The engine tracks and combines things such as:

1. Accumulated messages.
2. API usage and cost.
3. File-read caches.
4. Permission denial states.
5. Memory and instruction injections.
6. Thinking and structured-output settings.

### 5. Conversational loop

The second conceptual core is `src/query.ts`.

This file is the real agent loop. Its role is not to call the model once and print a reply. Instead, it manages a repeated cycle:

1. Send messages and context.
2. Receive streaming output.
3. Detect tool requests.
4. Execute tools.
5. Feed tool results back to the model.
6. Repeat until the turn reaches a stopping condition.

This is the behavior of a real execution-oriented coding agent rather than a thin chat wrapper.

### 6. Provider integration layer

`src/services/api/claude.ts` is the provider-facing integration layer. It deals with:

1. Message payloads and formats.
2. Tool invocation handling.
3. Cost and usage accounting.
4. Thinking modes.
5. Structured output.
6. Request headers and experimental features.

### 7. Interactive UI layer

`src/screens/REPL.tsx` is the interactive terminal interface. Its size strongly suggests that the interface is not a minimal prompt box. It is a full interaction environment with rendering, navigation, notifications, session modes, and internal dialogs.
