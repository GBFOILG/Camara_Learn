# 手机相机底层软件进阶学习仓库

这个仓库用于继续推进手机相机底层软件岗位准备。它不是从零入门仓库，而是基于已经完成的第一轮系统学习，继续向 AOSP / Camera Framework / Camera HAL 源码阅读、日志定位和 patch 风险判断推进。

当前学习基线见：

- [current-learning-progress.md](notes/current-learning-progress.md)

## 当前核心模型

后续所有复杂问题都优先压回五类事实：

```text
frame / world / buffer / metadata / time
```

- `frame`：request / result / buffer / metadata 到底属于哪一帧。
- `world`：该帧属于哪个 session / mode / pipeline generation / camera world。
- `buffer`：图像数据和资源 ownership 是否真实完成。
- `metadata`：系统表达的是 request 意图、applied/effective 事实，还是 result 叙述。
- `time`：request、stats、apply、exposure、result、callback 是否真正对齐。

## 进阶主线

1. AOSP Camera Framework 关键链路源码 walkthrough。
2. HAL3 request / result / notify / buffer return 合约。
3. `configureStreams`、stream combination、pipeline generation。
4. `processCaptureRequest`、inflight frame state、result aggregator。
5. metadata alignment、partial/final result、frame identity。
6. flush / close / recover / reconfigure 的 old world 隔离。
7. ZSL / reprocess / multi-frame capture / multi-camera 的边界问题。
8. 首帧慢、掉帧、capture timeout、metadata 错位、切镜头异常的日志定位。
9. C++ 状态机、回调晚到、buffer ownership、并发生命周期。
10. patch review：保护 frame / world / buffer / metadata / time 一致性。

## 目录结构

```text
.
├── AGENTS.md
├── README.md
├── camera2-demo/
├── cpp-labs/
│   ├── buffer-pool/
│   ├── frame-pipeline/
│   └── thread-queue/
├── debug-labs/
│   ├── crash/
│   ├── deadlock/
│   └── memory-leak/
├── image-labs/
│   ├── bayer-demosaic/
│   └── yuv-rgb/
├── notes/
└── v4l2-labs/
```

## 当前入口

- 先读 [current-learning-progress.md](notes/current-learning-progress.md)，确认不重复基础内容。
- 再读 [advanced-learning-roadmap.md](notes/advanced-learning-roadmap.md)，按进阶主线继续推进。
- 旧的 [week1-camera2-plan.md](notes/week1-camera2-plan.md) 保留为历史入门材料，不再作为当前主路线。

## 每次材料的固定产出

- 本次讨论的问题属于哪类事实：frame / world / buffer / metadata / time。
- 关键链路：控制链、数据链、完成链。
- 关键状态：session、generation、inflight state、buffer ownership、metadata stage。
- 关键证据：log / trace / dump / callback / timestamp。
- 可能风险：旧 world 污染、新旧 generation 混淆、metadata 错帧、buffer late return、callback 晚到。

