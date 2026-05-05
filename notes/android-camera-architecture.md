# Android Camera 架构笔记

## 基础链路

```text
Camera App
-> Camera2 API
-> CameraService
-> Camera HAL
-> Vendor Camera Stack
-> Kernel Driver / V4L2 / Sensor / ISP
```

## 每层职责

- App：权限、生命周期、预览 Surface、用户交互、request 配置。
- Camera2 API：向 App 暴露标准 camera 设备、session、request、result 接口。
- CameraService：系统服务层，负责权限、设备仲裁、连接 App 与 HAL。
- Camera HAL：厂商实现的标准接口，负责 stream 配置、request/result、buffer 协调。
- Vendor Camera Stack：厂商算法、ISP 控制、3A、sensor 配置等。
- Kernel / Driver：设备节点、sensor、V4L2、mmap buffer、硬件中断与数据流。

## 本周重点

- `CameraManager`
- `CameraDevice`
- `CameraCaptureSession`
- `CaptureRequest`
- `CaptureResult`
- stream / buffer / timestamp
- AE / AF / AWB metadata

