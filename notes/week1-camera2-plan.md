# 第 1 周 Android Camera2 学习计划

> 状态：历史入门材料。当前真实学习路线已根据 `notes/current-learning-progress.md` 重构为进阶路线，入口见 `notes/advanced-learning-roadmap.md`。本文件仅在需要回看基础链路时使用。

目标：理解 Camera2 基础对象，能画出打开相机到预览出图的链路，能解释 session、request、result、metadata、buffer 和 timestamp 的关系。

## Day 1：画出打开预览链路

### 目标

- 能说清 `Camera App -> Camera2 API -> CameraService -> Camera HAL -> Kernel/Driver/Sensor/ISP` 的边界。
- 能指出黑屏可能发生在哪些层。

### 小实验

在笔记中画出“打开相机到第一帧预览”的链路图。

### 步骤

1. 建立 `notes/android-camera-preview-chain.md`。
2. 按 App、Framework、HAL、Kernel/Driver 四层画链路。
3. 标出 `openCamera`、`onOpened`、`createCaptureSession`、`setRepeatingRequest`、第一帧 buffer 到达。
4. 写出至少 5 个黑屏故障点。

### 检查点

- 你能区分 `CameraDevice` 打开成功和预览真正出图不是一回事。
- 你能说明为什么 session 创建成功后仍可能黑屏。
- 你能说出至少一个 buffer、一个权限、一个 HAL/Driver 相关故障点。

### 学习笔记模板

```markdown
# Android Camera 预览链路

## 实验目标

## 调用链图

## 每层职责

## 黑屏故障点

## 我还不确定的问题
```

## Day 2：理解 Camera2 三个核心对象

### 目标

- 理解 `CameraManager`、`CameraDevice`、`CameraCaptureSession` 的职责边界。
- 知道它们分别在哪些生命周期里创建、使用和释放。

### 小实验

在 `camera2-demo/README.md` 中规划最小 Camera2 demo 的对象关系和生命周期。

### 步骤

1. 写出 Activity 生命周期和 CameraDevice 生命周期的对应关系。
2. 写出打开相机、创建 session、开始预览、停止预览、释放资源的顺序。
3. 列出每一步需要处理的失败回调。

### 检查点

- 你能解释为什么要在后台线程处理 Camera2 回调。
- 你能说明 `onDisconnected` 和 `onError` 后为什么要释放 camera。
- 你能说出 Activity pause 时不释放相机可能导致什么问题。

### 学习笔记模板

```markdown
# Camera2 核心对象

## 实验目标

## CameraManager

## CameraDevice

## CameraCaptureSession

## 生命周期顺序

## 容易出错的位置
```

## Day 3：理解 stream 和 buffer

### 目标

- 理解预览流为什么需要 `Surface`。
- 理解 `ImageReader` 和 preview `Surface` 的区别。
- 初步建立 buffer queue 思维。

### 小实验

画出 preview stream 的 buffer 流向。

### 步骤

1. 在 `notes/android-camera-preview-chain.md` 补充 stream 配置小节。
2. 写出 `SurfaceTexture/TextureView` 或 `SurfaceView` 在预览中的角色。
3. 对比 preview Surface 与 `ImageReader` 输出。
4. 写出 stream 尺寸、格式配置错误可能导致的问题。

### 检查点

- 你能解释为什么没有有效 Surface 时 session 无法正确创建。
- 你能说明 preview buffer 最终被谁消费。
- 你能说出 YUV 输出和显示预览的关系。

### 学习笔记模板

```markdown
# Camera2 Stream 和 Buffer

## 实验目标

## Surface 的作用

## Preview buffer 流向

## ImageReader 与 Preview Surface

## 常见错误
```

## Day 4：理解 CaptureRequest

### 目标

- 理解一次 request 表示“让相机产出什么帧”。
- 区分 single capture 和 repeating request。
- 认识 AE/AF/AWB、exposure、ISO 等常见 request 字段。

### 小实验

设计一个最小预览 request，并列出你会设置或观察的字段。

### 步骤

1. 在 `camera2-demo/README.md` 补充 preview request 配置。
2. 写出 `TEMPLATE_PREVIEW` 的用途。
3. 写出 `setRepeatingRequest` 为什么用于预览。
4. 列出后续 metadata logger 要观察的字段。

### 检查点

- 你能说明 request 和 result 是一前一后的关系。
- 你能解释为什么预览不是只发一次 request。
- 你知道哪些字段由 App 请求，哪些状态要从 result 观察。

### 学习笔记模板

```markdown
# CaptureRequest 观察笔记

## 实验目标

## TEMPLATE_PREVIEW

## repeating request

## 计划观察的 metadata

## 问题定位价值
```

## Day 5：理解 CaptureResult 和 metadata

### 目标

- 理解 `CaptureResult` 是 HAL/ISP 对一帧的状态反馈。
- 知道 AE、AF、AWB、exposure time、ISO、timestamp 的定位价值。

### 小实验

设计 metadata logger 的字段清单和观察场景。

### 步骤

1. 建立 `notes/camera2-metadata-logger-plan.md`。
2. 列出要打印的字段：AE state、AF state、AWB state、exposure time、sensitivity/ISO、frame timestamp。
3. 设计暗光、强光、移动手机、点击对焦点四个观察场景。
4. 写出每个场景预期看到的变化。

### 检查点

- 你能解释 timestamp 不连续可能意味着什么。
- 你能说明 ISO 和 exposure time 在暗光下为什么可能上升。
- 你能说出 AF state 对对焦失败定位的帮助。

### 学习笔记模板

```markdown
# Camera2 Metadata Logger 计划

## 实验目标

## 字段清单

## 观察场景

## 预期变化

## 问题定位价值
```

## Day 6：做一次黑屏排查演练

### 目标

- 从现象拆链路，而不是直接猜原因。
- 形成 App、Framework、HAL、Driver 分层排查习惯。

### 小实验

使用模拟现象“打开相机后 TextureView 黑屏，但没有 crash”做排查。

### 步骤

1. 在 `notes/camera-debug-checklist.md` 填一次黑屏案例。
2. 写出至少 3 个假设。
3. 每个假设配一个验证实验。
4. 标出你需要看哪些日志和 callback。

### 检查点

- 你没有只写“权限问题”一个原因。
- 你能把 session、request、buffer、HAL callback 分开验证。
- 你能说明先看哪条证据，后看哪条证据。

### 学习笔记模板

```markdown
# 黑屏排查演练

## 现象

## 分层判断

## 初步假设

## 验证实验

## 还缺哪些证据
```

## Day 7：周复盘和口述考核

### 目标

- 把一周内容整理成能复述的工程链路。
- 找出还不扎实的点。

### 小实验

更新 `notes/weekly-review.md`，并回答 5 个追问题。

### 步骤

1. 总结本周完成的文件和笔记。
2. 用自己的话复述 Camera2 preview 链路。
3. 写出 5 个还不确定的问题。
4. 回答下面 5 个追问题。

### 追问题

1. 为什么 `openCamera` 成功不代表一定能看到预览？
2. `CameraDevice` 和 `CameraCaptureSession` 的职责边界是什么？
3. `CaptureRequest` 和 `CaptureResult` 的关系是什么？
4. 如果 preview 黑屏，你第一步看什么证据？
5. timestamp 在相机问题定位里有什么价值？

### 学习笔记模板

```markdown
# 第 1 周复盘

## 本周完成

## 我能讲清楚的内容

## 仍不扎实的内容

## 追问题回答

## 下周计划
```
