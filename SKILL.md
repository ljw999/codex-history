---
name: codex-history
description: 当 Codex Desktop 本地对话消失、侧边栏历史为空、标题变成 ID，或切换 API key、model_provider、provider、登录方式、模型后看不到已有本地会话记录时使用。
---

# Codex History

用于在更换 API key、provider、model 或登录方式后，恢复 Codex Desktop 本地历史会话的显示。内置脚本会操作 `%USERPROFILE%\.codex`，写入前自动备份，并让本地会话文件、`state_5.sqlite` 和 `session_index.jsonl` 保持一致。

## 安全规则

1. 修改任何数据前，先运行 `status`，并向用户说明关键数量。
2. 除非用户给出精确会话 ID 并明确要求删除，否则不要删除会话。
3. 恢复历史记录优先使用 `sync`，它会在写入前自动创建备份。
4. 如果标题显示为 `Restored <id>` 或原始 ID，运行 `sync`，让索引从数据库标题重建。
5. 任何写入操作后，再运行一次 `status`，报告 `total_threads`、`indexed_threads`、`session_file_count` 和 `missing_session_index_entries`。
6. 如果侧边栏没有立刻刷新，提醒用户完全退出并重新打开 Codex Desktop。

## 常用命令

优先使用 Windows Python 启动器：

```powershell
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json status
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json sync
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json backup
py -3 "%USERPROFILE%\.codex\skills\codex-history\scripts\codex_history_recovery.py" --json restore
```

如果 `py` 不可用，使用已知 Python 路径，或用 `where python` 查找 Python。

## 如何判断状态

- `missing_session_index_entries > 0`：侧边栏索引不完整，运行 `sync`。
- `provider_movable_threads > 0` 或 `model_movable_threads > 0`：旧会话属于之前的 provider/model，运行 `sync`。
- `indexed_threads == total_threads == session_file_count`：本地历史记录内部数量一致。
- `session_file_count < total_threads`：先检查缺失的 rollout 路径，再决定是否修改。

## 恢复流程

1. 运行 `status`。
2. 如果状态显示有缺失索引或可迁移线程，运行 `sync`。
3. 记录并告知用户返回的 `backup_path` 和变化数量。
4. 再运行一次 `status`。
5. 如果界面仍没有刷新，让用户完全退出并重新打开 Codex Desktop。

## 备份说明

备份保存在 `%USERPROFILE%\.codex\history_sync_backups`。每次 `sync` 的备份都会包含数据库、`session_index.jsonl` 和会话元数据快照。只有当用户明确要求回滚到某个备份时，才使用 `restore --backup <path>`。
