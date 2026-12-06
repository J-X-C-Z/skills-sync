---
name: aurora-perf-measure
description: Aurora-Studio 性能测量的正确做法。任何要给出"变快/变慢/帧率/延迟"结论的任务都用它：测量锁范围、合批测、两级照片快测、真实帧口径、A/B 交替、常见假象排查、报告格式。
---

# Aurora 性能测量

## 锁范围
- 只有要操作 Aurora 前台窗口、真实上屏或做性能 A/B 的测量才拿 `C:\aurora-bench\measure.lock`；画质对拍、功能测试、单元测试不拿锁，可并行，也可放 Mac/ws 跑。
- 拿锁后关掉其他 Aurora 窗口，记录刷新率、电源计划（必须“平衡”）、GPU 型号和频率。

## 合批测与两级测
1. 待测分支登记在 `C:\aurora-bench\measure-queue.md`，写清“待测：测什么、通过标准”；真实上屏用 `plan=frame`，照片/导出/解码类用默认 `plan=photo`。
2. `tools/workflow/measure-batch.ps1 -DryRun` 看合批计划；不加 `-DryRun` 会合成一个测试集成分支，只编译一次，并自动二分定位不合格分支。`-UpdateQueue` 回写队列状态。
3. `plan=photo`：先 `memory_replay --switches 4` 快测 1 轮；通过后才跑 `--switches 20` 完整 3 轮。比较 slider/switch/pan 的 P50/P95/P99。
4. `plan=frame`：先 `continuous_slider` 1 轮快测；通过后才跑 `continuous_slider` + `portrait_pan_zoom` 3 轮真实上屏 A/B。
5. 快测不合格直接退回作者，不跑完整；快测只作筛选，不能当最终性能结论。

## 记录与清理
- 默认只存 `summary.md`/`summary.json` 和耗时数字，不存帧画面、截图、大文件；成功轮的 trace/CSV/缓存删除，失败轮保留少量证据。
- 失败或需排查才加 `-KeepArtifacts`，测完删除大文件。
- 正式性能结论必须用真实显示帧（PresentMon 或绑定实际绘制帧的探针）；PresentMon 不可用要标「非真实帧」，只能作辅助。报告写明测量方式、刷新率、电源计划。

## 常见假象
- GPU 空闲降到 P8 → 14–22ms 尾延迟：先预热或剔除首段。
- `compositor_paced_present` 默认开启、DwmFlush 等待 → 帧 P50 42ms 而引擎只 1.8ms。
- 单槽 DisplayPool → 每 3 帧 33–34ms 锯齿。
- 静默回退到 CPU（显存被占）→ 看日志确认走的 GPU 路径。
- 共享纹理覆盖不全（对比、曝光警告、蒙版、图层、人像等走回退路径）→ 分功能测。
