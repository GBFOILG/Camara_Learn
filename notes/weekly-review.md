# 周复盘

## 本周完成

- Day 1：生成 `notes/android-camera-preview-chain.md`，完成 Android Camera 从打开相机到第一帧预览的链路梳理。
- 明确黑屏排查顺序：权限 / openCamera -> Surface -> CaptureSession -> repeating request -> CaptureResult / timestamp -> HAL buffer -> Display 消费。
- 重构学习仓库定位：根据 `notes/current-learning-progress.md`，从 Camera2 入门路线调整为相机底层进阶路线。
- 新增 `notes/advanced-learning-roadmap.md`，把后续主线调整为 AOSP / HAL3 合约 / inflight state / lifecycle / log trace dump / patch review。

## 理解还不扎实的地方

- 后续需要通过 Camera2 demo 或日志样例继续理解 request/result 和 buffer 的真实对应关系。
- 当前真实短板不是基础概念，而是 AOSP / HAL 源码 walkthrough、driver / sensor / ISP 实战层、真实 patch 验证经验。

## 追问题

- `openCamera` 成功后，为什么仍然可能黑屏？
- 如果 `onConfigured()` 成功但没有预览，你下一步看 request、metadata 还是 display？为什么？
- timestamp 连续增长但屏幕黑，说明问题更可能在哪一段链路？
- 一个 HAL patch 如何证明没有破坏 frame / world / buffer / metadata / time 一致性？

## 下周建议

- 不再按入门 Day 2 推进，优先进入 AOSP Camera Framework 关键链路 walkthrough。
- 第一份进阶笔记建议生成 `notes/aosp-camera-framework-walkthrough.md`。
