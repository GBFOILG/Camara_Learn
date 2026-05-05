# Android Camera 预览链路

## 实验目标

今天的目标不是写代码，而是建立第一张“相机预览链路地图”：当 App 打开相机并看到第一帧预览时，数据和控制信号大概经过哪些层，每一层负责什么，黑屏问题可能卡在哪里。

你需要记住一个核心判断：

> `openCamera` 成功只代表 App 拿到了一个 camera device 连接，不代表预览 buffer 已经产生，也不代表画面一定能显示。

## 总体调用链图

```text
Camera App
  |
  | 1. 检查权限、准备 Surface、调用 openCamera
  v
Camera2 API
  |
  | 2. 通过 Binder 请求系统 CameraService 打开设备
  v
CameraService
  |
  | 3. 做权限校验、设备占用仲裁、连接 Camera HAL
  v
Camera HAL
  |
  | 4. 配置 stream、接收 request、协调 buffer 和 metadata
  v
Vendor Camera Stack
  |
  | 5. 控制 sensor、ISP、3A、厂商算法和图像处理链路
  v
Kernel Driver / V4L2 / Sensor / ISP
  |
  | 6. 采集原始数据、处理图像、填充 buffer
  v
Camera HAL
  |
  | 7. 返回 capture result 和 filled buffer
  v
CameraService / Camera2 API
  |
  | 8. 回调 metadata，buffer 进入 App 配置的 Surface
  v
Preview Surface / Display
  |
  | 9. Surface 消费 buffer，屏幕显示第一帧预览
  v
用户看到预览画面
```

## 从打开相机到第一帧预览

### 1. App 准备阶段

App 首先要做三件事：

- 申请并确认 camera 权限。
- 准备一个可以接收预览 buffer 的 `Surface`，例如 `SurfaceView`、`TextureView` 或由 `SurfaceTexture` 创建的 `Surface`。
- 选择 camera id，并调用 `CameraManager.openCamera()`。

这里最容易误判的是：权限通过和 `openCamera()` 调用成功只是入口，真正的预览还需要后续 session、request、buffer 全部跑通。

### 2. CameraDevice 打开阶段

`CameraManager.openCamera()` 会通过 Camera2 API 进入系统服务。打开成功后，App 收到：

```text
CameraDevice.StateCallback.onOpened(cameraDevice)
```

这说明 App 已经拿到 `CameraDevice`，可以创建 request 和 session。但此时还没有预览帧，因为还没有告诉相机“输出到哪里”和“持续输出什么”。

关键对象：

- `CameraManager`：负责枚举和打开相机设备。
- `CameraDevice`：表示已经打开的相机连接。
- `StateCallback`：告诉 App 设备打开、断开或出错。

### 3. Stream 配置阶段

App 使用预览 `Surface` 创建 `CameraCaptureSession`：

```text
cameraDevice.createCaptureSession(outputs, callback, handler)
```

这里的 `outputs` 通常至少包含一个 preview Surface。HAL 会根据这些输出流配置内部 pipeline，例如预览尺寸、格式、buffer 数量和处理路径。

如果 stream 配置失败，典型现象可能是：

- `onConfigureFailed()` 被回调。
- session 没有成功创建。
- App 以为相机打开了，但没有地方接收 buffer。

关键对象：

- `CameraCaptureSession`：一次已配置好的采集会话。
- `Surface`：preview buffer 的消费者入口。
- stream configuration：告诉 HAL 输出几路流、每路流的大小和格式。

### 4. Request 提交阶段

session 创建成功后，App 构造预览 request：

```text
CaptureRequest.Builder builder =
    cameraDevice.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW);
builder.addTarget(previewSurface);
session.setRepeatingRequest(builder.build(), captureCallback, handler);
```

`setRepeatingRequest()` 的意思是：持续请求相机产生预览帧。每一帧都可以理解为一次 request/result 对应关系。

关键点：

- `CaptureRequest` 是 App 对某一帧或一串帧的采集要求。
- `TEMPLATE_PREVIEW` 表示这是低延迟、连续预览场景。
- `addTarget(previewSurface)` 表示这路帧要送到哪个 Surface。
- `setRepeatingRequest()` 才会让预览持续产生。

### 5. HAL / Driver 产帧阶段

request 到达 HAL 后，HAL 会协调厂商 camera stack：

- 配置 sensor 曝光、增益、帧率等参数。
- 运行 3A：AE 自动曝光、AF 自动对焦、AWB 自动白平衡。
- 从 driver / V4L2 / sensor / ISP 获取图像数据。
- 将处理后的预览帧填入 buffer。
- 返回对应的 metadata，例如 timestamp、AE/AF/AWB 状态、exposure time、ISO。

这里要建立一个重要认识：App 看到的 preview 不是 sensor 原始数据直接显示，而是经过 HAL、ISP、buffer queue、display 消费链路之后的结果。

### 6. 第一帧显示阶段

当 HAL 填好 buffer 后，buffer 会流向 App 配置的 preview Surface。Surface 被显示系统消费后，用户才真正看到第一帧预览。

所以“第一帧预览出现”至少要求：

- Camera device 打开成功。
- Capture session 创建成功。
- Preview Surface 有效。
- Repeating request 已提交。
- HAL 能产出 buffer。
- Buffer 能被 Surface / display 正常消费。

任何一个环节失败，都可能表现为黑屏。

## 每层职责

| 层级 | 主要职责 | 典型证据 |
| --- | --- | --- |
| App | 权限、生命周期、Surface、request 配置、UI 显示 | App log、callback、Surface 状态 |
| Camera2 API | 提供标准 Java/Kotlin API，管理 `CameraDevice`、session、request/result | Camera2 callback、异常 |
| CameraService | 权限校验、设备占用仲裁、连接 App 与 HAL | logcat 中 CameraService 日志 |
| Camera HAL | stream 配置、request 处理、buffer 协调、metadata 返回 | camera provider / HAL 日志 |
| Vendor Camera Stack | sensor/ISP/3A/算法控制，厂商图像链路 | vendor camera log、3A 状态 |
| Kernel / Driver | 设备节点、sensor 数据、V4L2 buffer、硬件中断 | kernel log、driver log |
| Display / GPU | 消费 preview buffer 并显示 | SurfaceFlinger、display 相关日志 |

## 关键对象关系

```text
CameraManager
  -> openCamera(cameraId)
      -> CameraDevice
          -> createCaptureRequest(TEMPLATE_PREVIEW)
          -> createCaptureSession(previewSurface)
              -> CameraCaptureSession
                  -> setRepeatingRequest(previewRequest)
                      -> CaptureResult metadata callback
                      -> preview buffer to Surface
```

可以这样记：

- `CameraManager`：找相机、开相机。
- `CameraDevice`：代表已经打开的相机设备。
- `CameraCaptureSession`：代表一组已经配置好的输出流。
- `CaptureRequest`：App 想要相机怎么出帧。
- `CaptureResult`：相机实际返回的每帧状态。
- `Surface`：预览 buffer 的出口。

## 5 个常见黑屏故障点

### 故障点 1：权限或生命周期错误

现象：

- `openCamera()` 没有真正执行。
- Activity pause/resume 后相机资源状态混乱。
- App 没有 crash，但预览区域一直黑。

排查：

- 检查 camera 权限是否已授予。
- 检查 `onResume()` 是否打开相机。
- 检查 `onPause()` 是否正确关闭 session、device 和后台线程。
- 看是否收到 `onOpened()`、`onDisconnected()`、`onError()`。

工程判断：

如果连 `onOpened()` 都没有收到，优先看 App 权限、camera id、设备占用和 CameraService 日志。

### 故障点 2：Surface 没有准备好或已经失效

现象：

- `CameraDevice` 打开成功。
- session 创建失败，或者创建成功但没有画面。
- 旋转屏幕、切后台回来后容易复现。

排查：

- `SurfaceView` 是否已经 `surfaceCreated`。
- `TextureView` 是否已经 `isAvailable()`。
- 创建 session 时传入的 `Surface` 是否有效。
- Surface 尺寸是否合理。

工程判断：

相机预览必须有 buffer 消费者。没有有效 Surface，就像相机在生产帧但没有正确的出口。

### 故障点 3：CaptureSession 配置失败

现象：

- 收到 `onConfigureFailed()`。
- 或者没有进入 `onConfigured()`。
- 预览 request 根本没有机会提交。

排查：

- 输出流尺寸是否被 camera characteristics 支持。
- 输出格式是否支持。
- 是否同时配置了过多 stream。
- 是否把 preview Surface、ImageReader Surface 等目标配置错。

工程判断：

如果 session 没创建成功，不要继续怀疑 3A 或 ISP。先把 stream configuration 修好。

### 故障点 4：Repeating request 没有正确提交

现象：

- `onConfigured()` 成功。
- 但没有持续预览。
- metadata callback 很少或没有。

排查：

- 是否调用 `setRepeatingRequest()`。
- request 是否 `addTarget(previewSurface)`。
- 是否误用了只拍一张的 `capture()`。
- 是否提交 request 后马上 close session。

工程判断：

预览是连续帧，不是一次性请求。只创建 session 不提交 repeating request，通常不会有持续画面。

### 故障点 5：HAL / Driver 没有产出有效 buffer

现象：

- App 层流程看起来都成功。
- request 提交了，但没有 frame callback 或 timestamp 不更新。
- HAL/vendor log 中有 stream、sensor、ISP、buffer 错误。

排查：

- 看 HAL 是否收到 request。
- 看是否有 `processCaptureResult` 或类似 result 返回。
- 看 timestamp 是否连续增长。
- 看 driver / sensor / ISP 是否报错。
- 看 buffer acquire/release 是否异常。

工程判断：

当 App callback 链路都正常，但没有有效帧返回时，问题可能进入 HAL、vendor stack、driver 或 sensor 层。

## 补充黑屏故障点

### Display / Surface 消费异常

有时相机已经产出了 buffer，但显示端没有正确消费，也会黑屏。

排查方向：

- SurfaceFlinger 是否有异常。
- TextureView / SurfaceView 是否被遮挡或尺寸为 0。
- UI 层是否把预览 view 盖住。
- buffer 是否送到了错误的 Surface。

### 多 App 抢占相机

另一个 App 或系统服务占用相机时，当前 App 可能打开失败或被断开。

排查方向：

- 是否收到 `onDisconnected()`。
- CameraService 是否提示设备被占用。
- 后台是否有扫码、视频通话、系统相机等进程。

## 排查黑屏的推荐顺序

```text
1. App 是否有权限，是否调用 openCamera
2. 是否收到 CameraDevice.onOpened
3. Surface 是否 ready 且尺寸正常
4. CaptureSession 是否 onConfigured
5. 是否提交 setRepeatingRequest
6. 是否收到 CaptureResult / timestamp 是否增长
7. HAL 是否产出 buffer
8. Surface / Display 是否消费 buffer
```

这个顺序的意义是：先确认上层控制链路，再确认帧数据链路，最后进入 HAL/driver/display 的细分排查。

## 一句话理解

Android Camera 预览不是“打开相机就显示画面”，而是：

> App 准备 Surface，Camera2 打开设备，CameraService 连接 HAL，HAL 配置 stream，App 提交 repeating request，sensor/ISP/HAL 产出 buffer，Surface 消费 buffer，屏幕才显示预览。

## 今天需要记住的 5 个判断

1. `openCamera` 成功不等于预览成功。
2. `CameraDevice` 负责代表设备，`CameraCaptureSession` 负责一组输出流。
3. 没有有效 `Surface`，预览 buffer 没有出口。
4. 预览要用 `setRepeatingRequest()`，不是只发一次 request。
5. 黑屏要按 App、Camera2、CameraService、HAL、Driver、Display 分层排查。

## 给自己的追问

1. 如果 `onOpened()` 收到了，但 `onConfigured()` 没收到，你优先怀疑哪里？
2. 如果 `onConfigured()` 成功，但没有 metadata callback，你会看什么？
3. 如果 timestamp 在增长，但屏幕仍然黑，你会怀疑哪一层？
4. 为什么 preview Surface 和 ImageReader Surface 都可以是输出目标，但用途不同？
5. 如果你只能加 5 行日志，你会分别加在哪 5 个位置？

