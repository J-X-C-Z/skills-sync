---
name: aurora-worker
description: Aurora-Studio 作者会话的工作流程。接到 Aurora 开发/优化/修复任务时从头到尾按此执行：开工查重、找根因、常推 WIP、完成前验证、提审前 rebase、汇报格式。
---

# Aurora 作者会话流程

规则全文在 C:\aurora-bench\RULES.md（Mac：~/WorkSpace/AURORA-RULES.md），本 skill 是执行顺序，冲突以 RULES.md 为准。

## 1. 开工前（5 分钟内）
- `git fetch`；`git ls-remote origin | grep <主题词>`，再查 docs/performance、docs/reviews 有没有同主题分支/报告。有就接着做，汇报里写明关系。
- 确认基于最新 origin/main 开分支。

## 2. 先找根因再改（详见 systematic-debugging skill）
- 先复现、先测量，拿到证据再动手；连续 2 次修不好就回到根因分析，不要叠补丁。
- 性能问题先确认不是 GPU 降频（P8）、电源计划、窗口抢焦点、测量口径造成的假象。

## 3. 红线（违反即审核退回）
- 不降精度、不降分辨率、拖动不降清晰度、不跳步骤；导出与停下后的预览必须与原来一致（对拍阈值内）。
- 预览路径不算哈希；不写死 60Hz 等硬件参数。
- 像素算法改动 CPU / CUDA / Metal 三端同步并跑对拍。
- 不放宽、删除、#[ignore] 测试；不靠 allow 压警告；提交说明必须如实（说"无逻辑变化"就真的没有）。

## 4. 过程中
- 每个可编译的小步：提交并推 wip/<分支>（`tools/workflow/wip-push.ps1`）。Orca 崩溃会清空工作目录。
- 编译 `cargo -j 2`，测试只跑受影响 crate；独立 CARGO_TARGET_DIR，结束时清掉。
- 要操作 Aurora 前台或测性能：先拿测量锁（`tools/workflow/measure-lock.ps1`），关掉其他 Aurora 窗口。

## 5. 完成前验证（详见 verification-before-completion skill）
- 声称"通过/变快/修好"前，必须在本轮重新跑过命令并看到输出。
- 性能：真实帧口径（PresentMon/绑定实际绘制帧），与 main 同时段 A/B 交替 ≥3 轮；比 main 慢就不提审，汇报写明。

## 6. 提审
- `tools/workflow/pre-review.ps1`：rebase 到最新 origin/main → 受影响测试 + architecture_rules + quality_ratchet → 推 review/<分支>。不推 ready/（那是审核者的事）。

## 7. 汇报（中文，简短）
改了什么 / 声称的效果（带数字和测量方式）/ 怎么验证的 / 风险与未做的。中断后被叫"继续"时先 git status，工作区丢了就回报 WORKSPACE_LOST。
