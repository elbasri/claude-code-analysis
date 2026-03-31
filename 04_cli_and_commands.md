# 04. CLI and command surface | سطح سطر الأوامر والأوامر

## العربية

### واجهة سطر الأوامر في `main.tsx`

الخيارات المرصودة في ملف التشغيل كثيرة جدا، وهذا بحد ذاته علامة على أن التطبيق ليس غلافا بسيطا. من خلال القراءة ظهر لنا سطح غني يشمل:

1. أوضاع الطباعة غير التفاعلية.
2. صيغ إدخال وإخراج متعددة.
3. تجاوزات صلاحيات مضبوطة بأعلام صريحة.
4. تقييد الأدوات أو توسيعها.
5. تحميل إعدادات إضافية ووكلاء مخصصين وخوادم بروتوكول سياق النموذج.
6. متابعة الجلسات واستئنافها وتفريعها.
7. ضبط النماذج والجهد والتفكير والميزانية.
8. أوضاع شجرات العمل وبيئات التطوير والملحقات.

أمثلة مرصودة من الخيارات:

- `-d, --debug [filter]`: Enable debug mode with optional category filtering (e.g., "api,hooks" or "!1p,!file")
- `--debug-file <path>`: Write debug logs to a specific file path (implicitly enables debug mode)
- `--verbose`: Override verbose mode setting from config
- `-p, --print`: Print response and exit (useful for pipes). Note: The workspace trust dialog is skipped when Claude is run with the -p mode. Only use this flag in directories you trust.
- `--bare`: Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Anthropic auth is strictly ANTHROPIC_API_KEY or apiKeyHelper via --settings (OAuth and keychain are never read). 3P providers (Bedrock/Vertex/Foundry) use their own credentials. Skills still resolve via /skill-name. Explicitly provide context via: --system-prompt[-file], --append-system-prompt[-file], --add-dir (CLAUDE.md dirs), --mcp-config, --settings, --agents, --plugin-dir.
- `--include-hook-events`: Include all hook lifecycle events in the output stream (only works with --output-format=stream-json)
- `--include-partial-messages`: Include partial message chunks as they arrive (only works with --print and --output-format=stream-json)
- `--mcp-debug`: [DEPRECATED. Use --debug instead] Enable MCP debug mode (shows MCP server errors)
- `--dangerously-skip-permissions`: Bypass all permission checks. Recommended only for sandboxes with no internet access.
- `--allow-dangerously-skip-permissions`: Enable bypassing all permission checks as an option, without it being enabled by default. Recommended only for sandboxes with no internet access.
- `--replay-user-messages`: Re-emit user messages from stdin back on stdout for acknowledgment (only works with --input-format=stream-json and --output-format=stream-json)
- `--allowedTools, --allowed-tools <tools...>`: Comma or space-separated list of tool names to allow (e.g. "Bash(git:*) Edit")
- `--tools <tools...>`: Specify the list of available tools from the built-in set. Use "" to disable all tools, "default" to use all tools, or specify tool names (e.g. "Bash,Edit,Read").
- `--disallowedTools, --disallowed-tools <tools...>`: Comma or space-separated list of tool names to deny (e.g. "Bash(git:*) Edit")
- `--mcp-config <configs...>`: Load MCP servers from JSON files or strings (space-separated)
- `-c, --continue`: Continue the most recent conversation in the current directory
- `-r, --resume [value]`: Resume a conversation by session ID, or open interactive picker with optional search term
- `--fork-session`: When resuming, create a new session ID instead of reusing the original (use with --resume or --continue)
- `--from-pr [value]`: Resume a session linked to a PR by PR number/URL, or open interactive picker with optional search term
- `--no-session-persistence`: Disable session persistence - sessions will not be saved to disk and cannot be resumed (only works with --print)
- `--betas <betas...>`: Beta headers to include in API requests (API key users only)
- `--fallback-model <model>`: Enable automatic fallback to specified model when default model is overloaded (only works with --print)
- `--settings <file-or-json>`: Path to a settings JSON file or a JSON string to load additional settings from
- `--add-dir <directories...>`: Additional directories to allow tool access to
- `--ide`: Automatically connect to IDE on startup if exactly one valid IDE is available
- `--strict-mcp-config`: Only use MCP servers from --mcp-config, ignoring all other MCP configurations
- `--session-id <uuid>`: Use a specific session ID for the conversation (must be a valid UUID)
- `-n, --name <name>`: Set a display name for this session (shown in /resume and terminal title)
- `--agents <json>`: JSON object defining custom agents (e.g. \
- `--setting-sources <sources>`: Comma-separated list of setting sources to load (user, project, local).
- `--plugin-dir <path>`: Load plugins from a directory for this session only (repeatable: --plugin-dir A --plugin-dir B)
- `--disable-slash-commands`: Disable all skills
- `--chrome`: Enable Claude in Chrome integration
- `--no-chrome`: Disable Claude in Chrome integration
- `--file <specs...>`: File resources to download at startup. Format: file_id:relative_path (e.g., --file file_abc:doc.txt file_def:img.png)

الجرد الكامل المرصود مخزن في الملف `data/observed_cli_options.csv`.

### وحدات الأوامر المرصودة في `commands.ts`

ملف `commands.ts` يجمع طيفا كبيرا من وحدات الأوامر. هذا لا يعني بالضرورة أن كل أمر ظاهر لكل المستخدمين في كل بناء، لأن بعض الأوامر محكومة بخصائص بناء أو أعلام تفعيل، لكنه يكشف عرضا وظيفيا واسعا جدا.

أمثلة من الوحدات المرصودة:

- `add-dir/index.js`
- `autofix-pr/index.js`
- `backfill-sessions/index.js`
- `btw/index.js`
- `good-claude/index.js`
- `issue/index.js`
- `feedback/index.js`
- `clear/index.js`
- `color/index.js`
- `commit.js`
- `copy/index.js`
- `desktop/index.js`
- `commit-push-pr.js`
- `compact/index.js`
- `config/index.js`
- `context/index.js`
- `cost/index.js`
- `diff/index.js`
- `ctx_viz/index.js`
- `doctor/index.js`
- `memory/index.js`
- `help/index.js`
- `ide/index.js`
- `init.js`
- `init-verifiers.js`
- `keybindings/index.js`
- `login/index.js`
- `logout/index.js`
- `install-github-app/index.js`
- `install-slack-app/index.js`
- `break-cache/index.js`
- `mcp/index.js`
- `mobile/index.js`
- `onboarding/index.js`
- `pr_comments/index.js`
- `release-notes/index.js`
- `rename/index.js`
- `resume/index.js`
- `review.js`
- `session/index.js`
- `share/index.js`
- `skills/index.js`
- `status/index.js`
- `tasks/index.js`
- `teleport/index.js`

من هذا السطح يمكن ملاحظة محاور رئيسة:

1. أوامر جلسة مثل الاستئناف، وإعادة التسمية، والسجل.
2. أوامر تشغيلية مثل الفرق، والفروع، والمهام، والملحقات.
3. أوامر مراجعة وتحليل مثل الكلفة، والسياق، والملخص، والإحصاءات.
4. أوامر إعداد مثل الخطاطيف، والذاكرة، والمفاتيح، والإخراج، والمظهر.
5. أوامر ربط مثل بروتوكول سياق النموذج، والبيئة البعيدة، والتحكم البعيد.

## English

### CLI surface in `main.tsx`

The observed option surface in the main runtime file is very large, which by itself is evidence that the application is not a minimal wrapper. The CLI covers:

1. Non-interactive print modes.
2. Multiple input and output formats.
3. Explicitly named permission bypass and permission control options.
4. Tool restriction and expansion controls.
5. Loading additional settings, custom agents, and MCP servers.
6. Continuing, resuming, and forking sessions.
7. Model, effort, thinking, and budget selection.
8. Worktree, IDE, and plugin-related flows.

Observed examples of options:

- `-d, --debug [filter]`: Enable debug mode with optional category filtering (e.g., "api,hooks" or "!1p,!file")
- `--debug-file <path>`: Write debug logs to a specific file path (implicitly enables debug mode)
- `--verbose`: Override verbose mode setting from config
- `-p, --print`: Print response and exit (useful for pipes). Note: The workspace trust dialog is skipped when Claude is run with the -p mode. Only use this flag in directories you trust.
- `--bare`: Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Anthropic auth is strictly ANTHROPIC_API_KEY or apiKeyHelper via --settings (OAuth and keychain are never read). 3P providers (Bedrock/Vertex/Foundry) use their own credentials. Skills still resolve via /skill-name. Explicitly provide context via: --system-prompt[-file], --append-system-prompt[-file], --add-dir (CLAUDE.md dirs), --mcp-config, --settings, --agents, --plugin-dir.
- `--include-hook-events`: Include all hook lifecycle events in the output stream (only works with --output-format=stream-json)
- `--include-partial-messages`: Include partial message chunks as they arrive (only works with --print and --output-format=stream-json)
- `--mcp-debug`: [DEPRECATED. Use --debug instead] Enable MCP debug mode (shows MCP server errors)
- `--dangerously-skip-permissions`: Bypass all permission checks. Recommended only for sandboxes with no internet access.
- `--allow-dangerously-skip-permissions`: Enable bypassing all permission checks as an option, without it being enabled by default. Recommended only for sandboxes with no internet access.
- `--replay-user-messages`: Re-emit user messages from stdin back on stdout for acknowledgment (only works with --input-format=stream-json and --output-format=stream-json)
- `--allowedTools, --allowed-tools <tools...>`: Comma or space-separated list of tool names to allow (e.g. "Bash(git:*) Edit")
- `--tools <tools...>`: Specify the list of available tools from the built-in set. Use "" to disable all tools, "default" to use all tools, or specify tool names (e.g. "Bash,Edit,Read").
- `--disallowedTools, --disallowed-tools <tools...>`: Comma or space-separated list of tool names to deny (e.g. "Bash(git:*) Edit")
- `--mcp-config <configs...>`: Load MCP servers from JSON files or strings (space-separated)
- `-c, --continue`: Continue the most recent conversation in the current directory
- `-r, --resume [value]`: Resume a conversation by session ID, or open interactive picker with optional search term
- `--fork-session`: When resuming, create a new session ID instead of reusing the original (use with --resume or --continue)
- `--from-pr [value]`: Resume a session linked to a PR by PR number/URL, or open interactive picker with optional search term
- `--no-session-persistence`: Disable session persistence - sessions will not be saved to disk and cannot be resumed (only works with --print)
- `--betas <betas...>`: Beta headers to include in API requests (API key users only)
- `--fallback-model <model>`: Enable automatic fallback to specified model when default model is overloaded (only works with --print)
- `--settings <file-or-json>`: Path to a settings JSON file or a JSON string to load additional settings from
- `--add-dir <directories...>`: Additional directories to allow tool access to
- `--ide`: Automatically connect to IDE on startup if exactly one valid IDE is available
- `--strict-mcp-config`: Only use MCP servers from --mcp-config, ignoring all other MCP configurations
- `--session-id <uuid>`: Use a specific session ID for the conversation (must be a valid UUID)
- `-n, --name <name>`: Set a display name for this session (shown in /resume and terminal title)
- `--agents <json>`: JSON object defining custom agents (e.g. \
- `--setting-sources <sources>`: Comma-separated list of setting sources to load (user, project, local).
- `--plugin-dir <path>`: Load plugins from a directory for this session only (repeatable: --plugin-dir A --plugin-dir B)
- `--disable-slash-commands`: Disable all skills
- `--chrome`: Enable Claude in Chrome integration
- `--no-chrome`: Disable Claude in Chrome integration
- `--file <specs...>`: File resources to download at startup. Format: file_id:relative_path (e.g., --file file_abc:doc.txt file_def:img.png)

The full observed inventory is stored in `data/observed_cli_options.csv`.

### Observed command modules in `commands.ts`

`commands.ts` assembles a broad range of command modules. This does not imply that every command is always exposed in every build, because some are gated by build features or runtime flags, but it clearly reveals a wide operational surface.

Examples of observed modules:

- `add-dir/index.js`
- `autofix-pr/index.js`
- `backfill-sessions/index.js`
- `btw/index.js`
- `good-claude/index.js`
- `issue/index.js`
- `feedback/index.js`
- `clear/index.js`
- `color/index.js`
- `commit.js`
- `copy/index.js`
- `desktop/index.js`
- `commit-push-pr.js`
- `compact/index.js`
- `config/index.js`
- `context/index.js`
- `cost/index.js`
- `diff/index.js`
- `ctx_viz/index.js`
- `doctor/index.js`
- `memory/index.js`
- `help/index.js`
- `ide/index.js`
- `init.js`
- `init-verifiers.js`
- `keybindings/index.js`
- `login/index.js`
- `logout/index.js`
- `install-github-app/index.js`
- `install-slack-app/index.js`
- `break-cache/index.js`
- `mcp/index.js`
- `mobile/index.js`
- `onboarding/index.js`
- `pr_comments/index.js`
- `release-notes/index.js`
- `rename/index.js`
- `resume/index.js`
- `review.js`
- `session/index.js`
- `share/index.js`
- `skills/index.js`
- `status/index.js`
- `tasks/index.js`
- `teleport/index.js`

From this surface we can identify major command categories:

1. Session commands such as resume, rename, and history-related flows.
2. Operational commands such as teams, branches, tasks, and plugins.
3. Review and analysis commands such as cost, context, summary, and stats.
4. Setup commands such as hooks, memory, keybindings, output style, and theme.
5. Integration commands such as MCP, remote environment, and remote control.
