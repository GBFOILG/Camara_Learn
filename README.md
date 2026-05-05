# 手机相机底层软件工程师学习仓库

这个仓库用于系统准备手机相机底层软件岗位。目标不是做一个漂亮项目，而是持续积累相机链路理解、C++/Linux 调试能力、V4L2 buffer 流程、图像格式基础和工程化问题定位方法。

## 学习主线

1. Android Camera2 / Camera HAL 链路
2. C++ / Linux / 多线程 / buffer queue
3. V4L2 / driver 基础
4. 图像格式 / ISP / 3A 基础
5. 相机问题定位训练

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

## 立刻开始

第 1 周从 Camera2 链路开始：

- 阅读 [第 1 周 Android Camera2 学习计划](notes/week1-camera2-plan.md)
- 先完成 Day 1 的链路图和黑屏故障点分析
- 每天把观察结果沉淀到 `notes/`

## 每次实验的固定产出

- 实验目标
- 核心概念
- 实验步骤
- 运行或观察方式
- 关键日志 / metadata / buffer 状态
- 常见错误
- 和真实手机相机链路的对应关系

