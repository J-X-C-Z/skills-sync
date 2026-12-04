---
name: aurora-merge
description: Aurora-Studio 合并批次流程（秘书 / hy-fast-merge 用）。把审核通过的 ready/ 分支按批合入 main：选批、集成验证、踢出问题分支、推 main、批后统一测量。
---

# Aurora 合并批次

## 选批
- 只选带 docs/reviews/<分支>.md 且结论为「通过」的 ready/ 分支；没有审核结论的一律不合，列给主管/审核 bot。
- 批大小随积压：积压多 10–15 个；零散 2–3 个；只有 1 个但距上次合并 >1 小时也合。

## 集成验证（只验改动部分）
1. 基于最新 origin/main 建集成分支，逐个合入；冲突的踢回审核 bot（不要自己解决作者代码冲突）。
2. 增量 cargo check + 受影响 crate 测试 + architecture_rules + quality_ratchet；保留 target 跨批复用。全量测试每天一次。
3. 批里有 macOS 相关改动 → Mac 上 cargo check --workspace --all-targets --locked。
4. 某分支导致失败 → 踢出这一个，其余继续，不整批卡住。

## 推送与批后
- 验证通过直接 git push origin main（不开 PR、不用 GitHub CI）。
- 批后在 main 上按 aurora-perf-measure 统一测一次（约 15 分钟窗口，先拿测量锁）；比上一版慢的场景报主管。
- 清掉旧构建产物。汇报：合入哪些、踢出哪些及原因、main 新提交号、测量结果。

## 自动化提醒
计划任务里没有 ORCA_TERMINAL_HANDLE，直接 orca orchestration send 会 no_active_sender_terminal；必须用稳定 keep-open 终端 + --from，并以拿到 messageId 为准。
