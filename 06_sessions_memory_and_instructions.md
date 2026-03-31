# 06. Sessions, memory, and persistent instructions | الجلسات والذاكرة والتعليمات الدائمة

## العربية

### الجلسات ليست حدثا عابرا

وجود ملفات مثل `history.ts` و `utils/sessionStorage.ts` وخيارات مثل `--continue` و `--resume` و `--fork-session` يدل على أن التطبيق صمم على أساس أن الجلسة كيان طويل العمر يمكن استئنافه أو تفريعه أو العودة إليه.

### ما الذي يعنيه هذا معماريا

هذا يعني أن هناك طبقة تخزين واسترجاع وتعريف هوية للجلسات، وأن واجهة الاستخدام لا تبدأ دائما من الصفر. هذا مفيد جدا في أدوات التطوير لأن كثيرا من الأعمال يمتد عبر جلسات متتابعة.

### تعليمات `CLAUDE.md`

الملف `utils/claudemd.ts` من أوضح الملفات دلالة على نضج الرؤية السلوكية للمشروع. فهو يصرح بترتيب تحميل الذاكرة والتعليمات على النحو الآتي:

1. ذاكرة مُدارة عامة.
2. ذاكرة المستخدم العامة.
3. ذاكرة المشروع.
4. الذاكرة المحلية الخاصة بالمشروع.

كما يصرح بأن التحميل يتم بترتيب أولوية يجعل الملفات الأعلى أولوية متأخرة في الإدخال حتى يزداد وزنها النسبي داخل السياق.

### الاكتشاف التصاعدي

التعليمات المشروعية والمحلية تكتشف بالسير من الدليل الحالي صعودا نحو الجذر. هذا يعني أن الموضع الذي تعمل فيه داخل الشجرة يؤثر في التعليمات المحقونة.

### ملفات التعليمات المرصودة

تتضمن المنظومة تحميل أنواع مثل:

- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `.claude/rules/*.md`
- `CLAUDE.local.md`
- ملف المستخدم المنزلي
- ملف الذاكرة المُدارة العامة

### التضمين بواسطة `@`

يدعم هذا النظام تضمين ملفات أخرى داخل ملفات التعليمات عبر صيغة تبدأ بالرمز `@`. وهذه ميزة كبيرة لأنها تسمح بتقسيم التعليمات إلى وحدات صغيرة مرجعية من غير تضخيم الملف الرئيس.

### أمر `/init`

الملف `commands/init.ts` يكشف أن `/init` ليس مجرد مولّد ملف، بل إجراء توجيهي متعدد المراحل. من خلال النص الداخلي يظهر أنه يسعى إلى:

1. سؤال المستخدم عمّا يريد ضبطه.
2. استكشاف المشروع ووثائقه وأدواته وقواعده القائمة.
3. تمييز ما يمكن استخلاصه من الكود نفسه وما يحتاج إلى سؤال.
4. كتابة `CLAUDE.md` و `CLAUDE.local.md` باقتصاد شديد.
5. اقتراح مهارات وخطاطيف مرتبطة بالمشروع.

هذه النقطة وحدها تكشف أن المشروع لا يكتفي بتحميل التعليمات، بل يساعد على بنائها وتنقيحها.

## English

### Sessions are not treated as disposable events

The presence of files such as `history.ts` and `utils/sessionStorage.ts`, together with flags like `--continue`, `--resume`, and `--fork-session`, shows that the runtime is designed around sessions that can be resumed, branched, and revisited.

### Architectural meaning

This implies a storage, identity, and replay layer for sessions. The user experience is therefore not always a fresh start. That is especially valuable in developer tooling, where work often spans multiple connected sessions.

### `CLAUDE.md` instructions

`utils/claudemd.ts` is one of the clearest signs of a mature behavioral architecture. It explicitly defines the instruction-loading order as:

1. Managed global memory.
2. User-global memory.
3. Project memory.
4. Project-local private memory.

It also states that loading happens in a priority-aware order where higher-priority files are loaded later so they receive greater effective attention inside the model context.

### Upward discovery

Project and local instructions are discovered by traversing from the current working directory upward toward the filesystem root. That means the working location inside the tree influences which instructions are injected.

### Observed instruction files

The system includes support for loading forms such as:

- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `.claude/rules/*.md`
- `CLAUDE.local.md`
- a user-home instruction file
- a managed global memory file

### `@` includes

The instruction system supports file inclusion using an `@` directive. This is a substantial feature because it allows instruction modularity without bloating the main instruction file.

### The `/init` command

`commands/init.ts` reveals that `/init` is not just a file generator. It is a multi-phase onboarding procedure. Its internal prompt shows that it tries to:

1. Ask the user what kind of setup they want.
2. Explore the repository, its docs, its tooling, and its existing rules.
3. Distinguish what can be inferred from code versus what requires user input.
4. Write `CLAUDE.md` and `CLAUDE.local.md` in a deliberately minimal style.
5. Propose project-relevant skills and hooks.

That point alone shows that the runtime does not merely consume instructions. It also helps create and refine them.
