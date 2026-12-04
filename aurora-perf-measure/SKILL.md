---
name: aurora-perf-measure
description: Aurora-Studio 性能测量的正确做法。任何要给出"变快/变慢/帧率/延迟"结论的任务都用它：真实帧口径、测量锁、A/B 交替、常见假象排查、报告格式。
---

# Aurora 性能测量

## 为什么
之前多次"纸面指标很好、实际拖动卡"：内部计时只算了引擎耗时，没算等 vsync / DwmFlush / 单槽显示池造成的锯齿；探针测的是"全局最新输入"而不是实际画出来的那一帧。

## 口径
- 主指标：实际显示帧间隔（PresentMon ETW，需管理员；守护脚本 C:\aurora-bench\frame-pacing-results\scripts\pm-daemon.ps1）或绑定到实际绘制帧的探针。内部计时只作拆解。
- 交互目标：120Hz 下拖动类每帧 P95≤8ms、P99≤12ms（不含 vsync 等待）；同时报告显示帧间隔 P50/P95/P99/最大值。
- 场景至少覆盖：拖曝光滑块、100% 放大与平移、连续切图、打开文件夹、人像、导出。

## 流程
1. 拿锁：`tools/workflow/measure-lock.ps1 acquire <会话名>`；关掉其他 Aurora 窗口（会抢焦点导致回放失败）。
2. 环境：平衡电源计划（禁止切高性能）；记录刷新率（按实际显示器，不假设 60Hz）、GPU 型号与是否降频、分辨率。
3. A/B：base(main) 与新版交替 ≥3 轮，同一输入同一窗口大小；用 `tools/workflow/real-frame-measure.ps1`。
4. 释放锁。

## 常见假象
- GPU 空闲降到 P8 → 14–32ms 尾延迟：先预热或剔除首段。
- compositor_paced_present 默认关、DwmFlush 等待 → 帧 P50 42ms 而引擎只 1.8ms。
- 单槽 DisplayPool → 每 3 帧 33–44ms 锯齿。
- 静默回退到 CPU（显存被占）→ 看日志确认走的 GPU 路径。
- 共享纹理覆盖不全（对比、曝光警告、蒙版、图层、人像等走回退路径）→ 分功能测。

## 报告格式
| 场景 | 口径 | 刷新率 | main P50/P95/P99 | 新版 P50/P95/P99 | 变化 |
注明 PresentMon 是否可用；不可用标「非真实帧」，不能作为通过依据。
