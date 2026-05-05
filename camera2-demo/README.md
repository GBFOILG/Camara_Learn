# Camera2 Demo 规划

本目录用于逐步搭建最小 Camera2 预览 demo。第 1 周先做结构和链路设计，后续再写 Android 工程代码。

## 最小对象关系

- `Activity`：负责权限、UI 生命周期和 Surface 准备。
- `CameraManager`：枚举 camera id，读取 camera characteristics，发起 `openCamera`。
- `CameraDevice`：表示一个已打开的相机设备，用于创建 capture request 和 capture session。
- `CameraCaptureSession`：绑定输出 Surface，提交 repeating preview request。
- `CaptureRequest`：描述每一帧希望如何采集。
- `CaptureResult`：返回每一帧实际的 metadata 状态。

## 预览生命周期草图

1. Activity 启动，检查 camera 权限。
2. Surface 准备完成。
3. 通过 `CameraManager.openCamera` 打开设备。
4. `onOpened` 后创建 preview request。
5. 使用 preview Surface 创建 `CameraCaptureSession`。
6. session configured 后调用 `setRepeatingRequest`。
7. 预览 buffer 持续到达 Surface 并显示。
8. Activity pause 时停止 repeating、关闭 session、关闭 device、停止后台线程。

## 容易出错的位置

- Surface 还没 ready 就创建 session。
- 权限被拒绝但没有处理。
- `onError` / `onDisconnected` 后没有释放 camera。
- 输出尺寸或格式不被支持。
- 后台线程退出时机不对，导致 callback 访问已释放对象。
- request 已提交但 buffer 没有被显示端消费。

## 后续 TODO

- 选择 Kotlin 或 Java 实现最小 demo。
- 增加 preview metadata logger。
- 增加点击对焦和 AE/AF/AWB 状态观察。

