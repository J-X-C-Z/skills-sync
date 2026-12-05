---
name: aurora-merge
description: Aurora-Studio 合并批次流程（秘书 / hy-fast-merge 用）。把审核通过的 ready/ 分支按批合入 main：选批、集成验证、踢出问题分支、推 main、批后统一测量。
---

# Aurora 合并批次

## 选批
- 只选带 docs/reviews/<分支>.md 且结论为「通过」的 ready/ 分支；没有审核结论的一律不合，列给主管/审核 bot。
- 批大小随积压：积压多 10–15 个；零散 2–3 个；只有 1 个但距上次合并 >1 小时也合。
- 脚本默认会收全部 ready/ 与 review/；正式合并用 `-Branches` 明确列本批，review/ 只在演练或主管要求时合。

## 集成验证（只验改动部分）
1. 合并只许调用 `tools/workflow/merge-batch.ps1`，禁止手写 git merge / push main 序列。先用 `-DryRun` 看预检结果，再正式跑：
   `powershell -NoProfile -ExecutionPolicy Bypass -File "C:\WorkSpace\Aurora Studio\tools\workflow\merge-batch.ps1" -Branches ready/a,ready/b -Exclude bad/x`
2. 脚本自己完成：merge-tree 预检（冲突列出并跳过）→ 临时 worktree 一次 octopus → 只跑改动 crate 的 cargo check + architecture_rules + quality_ratchet --skip-warnings → 推送 main 并删除已合标记；失败会二分剔除问题分支重试一次。不要把冲突分支丢给作者之前先自己解冲突。
3. 批里有 macOS 相关改动 → 先在 Mac 跑 cargo check --workspace --all-targets --locked，再把同一批加 `-MacChecked` 重跑；否则脚本拒绝推送。
4. 全量 cargo test 由护栏拦截，合并会话不要设 AURORA_FULL_TEST=1；每日全量任务才设。全量 test 不允许 `--test-threads=1`。

## 推送与批后
- 推送由 merge-batch.ps1 完成（带 lease，main 被别人推进则失败重跑），不开 PR、不用 GitHub CI。
- 批后在 main 上按 aurora-perf-measure 统一测一次（约 15 分钟窗口，先拿测量锁）；比上一版慢的场景报主管。
- 汇报直接引用脚本最后一行 summary：result / merged / excluded / already / main / elapsed；再补测量结果。

## 自动化提醒
计划任务里没有 ORCA_TERMINAL_HANDLE，直接 orca orchestration send 会 no_active_sender_terminal；必须用稳定 keep-open 终端 + --from，并以拿到 messageId 为准。
