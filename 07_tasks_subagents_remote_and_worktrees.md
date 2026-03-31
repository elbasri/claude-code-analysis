# 07. Tasks, subagents, remote control, and worktrees | المهام والوكلاء الفرعيون والتحكم البعيد وشجرات العمل

## العربية

### دلالة نوع المهمة في `Task.ts`

من أوضح الملفات التي تكشف نزعة المشروع إلى التعدد الوكيلي الملف `Task.ts`. هذا الملف يعرّف أنواع مهام مثل:

1. `local_bash`
2. `local_agent`
3. `remote_agent`
4. `in_process_teammate`
5. `local_workflow`
6. `monitor_mcp`
7. `dream`

هذه القائمة وحدها كافية لإثبات أن النظام لا يفكر في التنفيذ بوصفه عملية واحدة أمامية فقط.

### ماذا تعني هذه الأنواع

- هناك أوامر صدفية محلية.
- هناك وكيل محلي يعمل بوصفه مهمة مستقلة.
- هناك وكيل بعيد.
- هناك زميل داخل العملية نفسها.
- هناك سير عمل محلي.
- هناك مراقبة مرتبطة ببروتوكول سياق النموذج.
- وهناك نوع آخر ذي دلالة استكشافية أو خاصة باسم `dream`.

### الجلسات البعيدة والجسر

المجلد `bridge/` كبير نسبيا، وملف `bridge/bridgeMain.ts` من الملفات الثقيلة. من الإقلاع السريع في `entrypoints/cli.tsx` يتبين أن التحكم البعيد والجسر مساران معتبران، لا مجرد إضافات هامشية.

وجود خيارات مثل:

- `remote-control`
- `remote`
- `bridge`
- `sync`
- `teleport`

يدل على أن العميل صمم ليعمل داخل منظومة هجينة تجمع البيئة المحلية مع بيئة بعيدة أو جلسات بعيدة تدار عبر جسر.

### شجرات العمل و `tmux`

`setup.ts` يبين دعما صريحا لإنشاء شجرات عمل جديدة وربطها بجلسات `tmux`. هذا يدل على أن الأداة مصممة لتطوير البرمجيات الفعلي داخل مستودعات حية، مع إمكان عزل الجلسة في شجرة عمل مستقلة.

### لماذا هذا مهم

هذه الطبقات تجعل المشروع أقرب إلى منصة تشغيل هندسي، لا إلى مجرد برنامج محادثة. الوكيل هنا يمكن أن يعيش داخل مهام، ويتفرع، ويشتغل محليا أو عن بعد، ويقترن ببنية تطوير حقيقية.

## English

### What task types in `Task.ts` reveal

One of the clearest files showing the runtime's multi-agent orientation is `Task.ts`. It defines task types such as:

1. `local_bash`
2. `local_agent`
3. `remote_agent`
4. `in_process_teammate`
5. `local_workflow`
6. `monitor_mcp`
7. `dream`

This list alone is enough to show that execution is not modeled as a single foreground interaction.

### What these types imply

- Local shell execution exists as a task class.
- A local agent can run as its own task.
- A remote agent can exist as a separate task type.
- Teammate-like execution can happen within the same process.
- Local workflows are explicitly recognized.
- MCP-linked monitoring exists as a task concept.
- There is also a distinct `dream` category with exploratory or special semantics.

### Remote sessions and the bridge layer

The `bridge/` directory is substantial, and `bridge/bridgeMain.ts` is one of the heavier files. The fast-path routing in `entrypoints/cli.tsx` makes it clear that remote control and bridge mode are first-class execution paths rather than fringe add-ons.

The presence of entry strings such as:

- `remote-control`
- `remote`
- `bridge`
- `sync`
- `teleport`

suggests a hybrid design in which the local terminal client can participate in remote-session or remote-control flows mediated by a bridge layer.

### Worktrees and `tmux`

`setup.ts` explicitly supports creating new worktrees and associating them with `tmux` sessions. This is a strong sign that the tool was designed for real software development inside live repositories, with optional session isolation in dedicated worktrees.

### Why this matters

These layers make the project look more like an engineering runtime platform than a simple chat application. The agent can live inside tasks, branch into delegated work, run locally or remotely, and attach to real development infrastructure.
