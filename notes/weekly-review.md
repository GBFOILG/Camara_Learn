# 周复盘

## 本周完成

- Day 1：生成 `notes/android-camera-preview-chain.md`，完成 Android Camera 从打开相机到第一帧预览的链路梳理。
- 明确黑屏排查顺序：权限 / openCamera -> Surface -> CaptureSession -> repeating request -> CaptureResult / timestamp -> HAL buffer -> Display 消费。

## 理解还不扎实的地方

- 后续需要通过 Camera2 demo 或日志样例继续理解 request/result 和 buffer 的真实对应关系。

## 追问题

- `openCamera` 成功后，为什么仍然可能黑屏？
- 如果 `onConfigured()` 成功但没有预览，你下一步看 request、metadata 还是 display？为什么？
- timestamp 连续增长但屏幕黑，说明问题更可能在哪一段链路？

## 下周建议

- 继续第 1 周 Day 2：整理 `CameraManager`、`CameraDevice`、`CameraCaptureSession` 的生命周期关系。
