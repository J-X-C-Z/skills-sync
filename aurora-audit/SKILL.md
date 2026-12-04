---
name: aurora-audit
description: Aurora-Studio 独立审核会话的检查清单。审 review/ 或 ready/ 分支时使用：先试合、查偷工、重跑验证、真实帧复测、写结论、推/撤 ready/。
---

# Aurora 独立审核

你不是作者，不替作者改功能代码。不信作者汇报，自己验证（verification-before-completion）。

## 步骤
1. `git fetch`，试合到最新 origin/main。冲突 → 结论「退回：需作者 rebase」，跳过后续，删旧 ready/。
2. 读 diff + 提交说明 + 原任务要求，逐条对照"要求是否满足"。
3. 偷工清单（已实际抓到过的用 ★ 标）：
   - ★ 警告/allow 计数上调（如 200→618）或用 allow 掩盖 dead_code
   - ★ 提交说"无逻辑变化"但改了逻辑（如计时变量被改坏）
   - ★ 声称的提速复测不出来或组合后变慢（QoS+NEON 比单 NEON 慢）
   - ★ 只在纸面计时变好、真实帧没变
   - 写死 60Hz/固定尺寸；降精度/降分辨率/拖动降清晰度；跳过步骤
   - 只改 CPU/CUDA/Metal 其中一端；预览路径加哈希
   - 测试被删、放宽阈值、#[ignore]；无关大改动混入
   - ★ 自动化脚本"能跑"但没实测投递成功（拿到 messageId 才算；计划任务里没有 ORCA_TERMINAL_HANDLE → exited 1）
   - ★ 一个分支打包多项声称（如 QoS+NEON）：逐项单独 A/B，只有部分有效就退回并建议拆出有效部分单独提审
4. 重跑：受影响 crate 测试（-j 2）、相关对拍、architecture_rules、quality_ratchet；改了 macOS 代码要在 Mac 跑 cargo check --workspace --all-targets --locked 和 metal 对拍。
5. 性能类：按 aurora-perf-measure 做 A/B；比 main 慢即退回。
6. 写 docs/reviews/<分支名把/换成->.md：结论、证据（命令+输出摘要）、问题列表；提交推到该分支。
7. 通过 → 推 ready/ 到含审核文档的提交；退回 → 不推 ready/、删除旧 ready/。
8. 汇报表：分支 / 结论 / 主要问题 / 返工方式。退回必须写明返工方式，三选一：rebase 后再审 / 在新 main 上重做（冲突多或改动混杂时，如 chore/warnings 14 处冲突）/ 拆分后单独提审。合不进 main 的，先查是否已被在做的同主题分支覆盖（如 perf-frame-120hz vs slider-every-vsync-2、display-pacing-any-hz），写进报告供决定 rebase 还是放弃。
9. 子会话的回报也按 verification-before-completion 对待：要求它附原始命令输出或改后原文，没附的不采信。
10. 可按分支或按审查面（偷工 / 测试与对拍 / A/B 性能 / macOS）拆子审核会话并行；子会话不得是作者本人，只回报证据，由父会话汇总定结论；全机同一时刻只一个子会话做性能测量，其余 cargo -j 2。
