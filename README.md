# Codex History

用于在切换 API key、模型提供商、模型或登录方式后，恢复 Codex Desktop 本地会话历史的显示。

这个 skill 会修复 Codex Desktop 用来判断“哪些会话属于当前 provider/model”的本地元数据。它会让 SQLite 线程数据库、rollout 会话文件和侧边栏索引保持一致，并且在写入前自动创建备份。

## 解决的问题

当 Codex Desktop 本地磁盘上仍然有会话文件，但侧边栏不再显示历史记录时，可以使用这个 skill。它也适用于 provider/model 变更后，会话标题变成原始 ID 的情况。

常见现象：

- Codex Desktop 侧边栏历史为空。
- 修改 `model_provider`、API key、登录方式或模型后，旧会话看不到了。
- `%USERPROFILE%\.codex\sessions` 下有会话文件，但应用内不显示。
- 侧边栏标题显示为原始 ID 或 `Restored <id>`。
- `session_index.jsonl`、`state_5.sqlite` 和 rollout 文件中的会话信息不一致。

## 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    └── codex_history_recovery.py
```

- `SKILL.md`：告诉 Codex 什么时候使用这个 skill，以及恢复流程应该怎么执行。
- `agents/openai.yaml`：提供 Codex Desktop 中展示的名称、简介和默认提示词。
- `scripts/codex_history_recovery.py`：真正执行检查、同步、备份和恢复的命令行脚本。

## 安装方式

将整个目录作为名为 `codex-history` 的 Codex skill 安装。

推荐安装路径：

```text
%USERPROFILE%\.codex\skills\codex-history
```

安装后，可以在 Codex 中显式调用：

```text
$codex-history
```

`agents/openai.yaml` 中也开启了隐式调用，当用户描述“恢复 Codex Desktop 本地历史记录”这类需求时，Codex 可以自动选择这个 skill。

## 常用命令

优先使用 Windows Python 启动器运行：

```powershell
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json status
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json sync
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json backup
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json restore
```

如果 `py` 不可用，可以换成其他 Python 3 可执行文件。

也可以通过 `--codex-home` 指定其他 Codex 数据目录：

```powershell
py -3 ".\scripts\codex_history_recovery.py" --codex-home "C:\path\to\.codex" --json status
```

## 推荐恢复流程

1. 先运行 `status`。
2. 修改任何数据前，先检查输出中的关键数量。
3. 如果 `missing_session_index_entries`、`provider_movable_threads` 或 `model_movable_threads` 大于 0，运行 `sync`。
4. 记录 `sync` 返回的 `backup_path`。
5. 再运行一次 `status`。
6. 如果 Codex Desktop 侧边栏没有立刻刷新，完全退出并重新打开应用。

正常恢复优先使用 `sync`，因为它会在写入前自动创建备份。

## 命令说明

### `status`

读取当前 Codex 配置、数据库、侧边栏索引和 rollout 会话文件。这个命令只读，不会修改数据。

重要字段：

- `current_provider`：从 `%USERPROFILE%\.codex\config.toml` 读取到的当前 provider。
- `current_model`：从 `%USERPROFILE%\.codex\config.toml` 读取到的当前 model；如果配置里没有则为空。
- `total_threads`：`state_5.sqlite` 中的线程数量。
- `indexed_threads`：`session_index.jsonl` 中的索引条目数量。
- `session_file_count`：成功解析到的 rollout 会话文件数量。
- `missing_session_index_entries`：数据库中存在、但侧边栏索引中缺失的线程数量。
- `provider_movable_threads`：数据库里 `model_provider` 和当前 provider 不一致的线程数量。
- `model_movable_threads`：数据库里 `model` 和当前 model 不一致的线程数量。
- `movable_session_threads`：rollout 文件首行元数据和当前 provider/model 不一致的会话数量。
- `backups`：`%USERPROFILE%\.codex\history_sync_backups` 中最近的备份。

通常，健康状态应该接近：

```text
indexed_threads == total_threads == session_file_count
missing_session_index_entries == 0
provider_movable_threads == 0
```

### `sync`

将本地历史同步到当前 provider/model。

它会执行这些操作：

1. 创建 `state_5.sqlite` 的 pre-sync 备份。
2. 快照保存 `session_index.jsonl`。
3. 快照保存每个 rollout 文件第一行的 `session_meta`。
4. 更新数据库线程中的 `model_provider`，如果存在当前 model，也会同步 `model`。
5. 更新 rollout 文件首行元数据。
6. 根据数据库线程重建 `session_index.jsonl`，同时保留只存在于索引中的条目。
7. 返回同步后的最新 `status`。

脚本会对 SQLite 写锁和文件原子替换做重试。如果 Codex Desktop 正在写入，请等当前回复、工具调用或自动保存结束后再重试。

### `backup`

创建手动备份，不修改历史数据。

备份内容包括：

- `state_5.sqlite` 的 SQLite 备份。
- 当前 `session_index.jsonl` 的副本，如果该文件存在。
- rollout 文件首行 `session_meta` 的 JSON 快照。

### `restore`

从已有备份恢复。

默认恢复最新备份：

```powershell
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json restore
```

恢复指定备份：

```powershell
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json restore --backup "C:\Users\you\.codex\history_sync_backups\state_5.sqlite.pre-sync.20260526-135505.bak"
```

恢复前，脚本会先创建一个 `pre-restore` 安全备份。恢复后，它会重新构建侧边栏索引。

## 会读写哪些文件

脚本只在选定的 Codex home 目录中工作，默认是：

```text
%USERPROFILE%\.codex
```

可能读取或写入：

- `config.toml`
- `state_5.sqlite`
- `session_index.jsonl`
- `sessions\**\rollout-*.jsonl`
- `history_sync_backups\*`

对于 rollout 文件，脚本只会修改第一行 `session_meta`。第一行之后的真实对话内容会保持不变。

## 备份格式

备份保存在：

```text
%USERPROFILE%\.codex\history_sync_backups
```

每组备份以数据库备份文件为基础：

```text
state_5.sqlite.<label>.<timestamp>.bak
state_5.sqlite.<label>.<timestamp>.bak.session_index.jsonl
state_5.sqlite.<label>.<timestamp>.bak.session_meta.json
```

当前脚本使用的 label：

- `manual`：由 `backup` 创建。
- `pre-sync`：由 `sync` 写入前创建。
- `pre-restore`：由 `restore` 写入前创建。

## 安全注意事项

- 写入前一定先运行 `status`。
- 恢复历史记录时不要删除会话。
- 普通 provider/model 迁移优先使用 `sync`。
- 保留 `sync` 返回的 `backup_path`，直到确认侧边栏恢复正常。
- 如果写入失败并提示文件或数据库正忙，等 Codex Desktop 当前回复或工具调用结束后再试。
- 如果侧边栏没有刷新，完全退出并重新打开 Codex Desktop。

## 常见问题

### `Could not find model_provider in config.toml`

当前选择的 Codex home 中没有可用的 Codex Desktop 配置。检查 `--codex-home`，或者查看 `%USERPROFILE%\.codex\config.toml`。

### `Missing database file`

没有在当前 Codex home 中找到 `state_5.sqlite`。确认你指向的是正确的 Codex Desktop 数据目录。

### `File is busy and could not be replaced`

Codex Desktop 可能正在占用某个 rollout 文件。等当前会话停止写入后，再运行 `sync`。如果已经发生了部分同步，可以先运行 `status` 查看当前状态。

### 数据库锁等待超时

脚本会重试 SQLite 写入，但 Codex Desktop 正在保存时仍可能占用数据库。等当前回复、工具调用或自动保存结束后再试。

### 数量仍然不一致

用 `status` 判断具体是哪类不一致：

- `missing_session_index_entries > 0`：运行 `sync`。
- `provider_movable_threads > 0`：运行 `sync`。
- `model_movable_threads > 0`：运行 `sync`。
- `session_file_count < total_threads`：可能缺少 rollout 文件，先检查 `sessions` 目录，再决定是否修改数据。

## 开发说明

脚本没有第三方依赖，只使用 Python 标准库。

重要实现点：

- 使用 `sqlite3` 访问 Codex 本地数据库。
- 数据库写入带重试，避免 Codex Desktop 短时间占用导致恢复失败。
- 文件写入使用临时文件和原子替换。
- 修改 rollout 文件时保留原有换行格式，只重写第一行 JSON。
- 当数据库存在 `archived` 字段时，侧边栏索引只从未归档线程重建。
- JSON 输出使用 `ensure_ascii=False`，确保中文路径和标题可读。

本地快速检查：

```powershell
py -3 ".\scripts\codex_history_recovery.py" --json status
```

开发或测试时，建议用 `--codex-home` 指向复制出来的 `.codex` 目录，避免直接操作真实用户数据。
