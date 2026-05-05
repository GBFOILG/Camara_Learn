# 相机问题排查模板

## 1. 基本信息

- 机型：
- 系统版本：
- 相机版本：
- 分支 / commit：
- 问题发生时间：
- 复现概率：
- 是否稳定复现：

## 2. 问题现象

- 黑屏 / 花屏 / 卡顿 / crash / 拍照失败 / 色彩异常 / 对焦失败：
- 用户操作路径：
- 预期结果：
- 实际结果：

## 3. 链路判断

可能涉及层级：

- App
- Camera2 API
- CameraService
- Camera HAL
- Vendor Camera Stack
- ISP / Algorithm
- Kernel Driver
- Sensor
- Display / GPU
- Storage

## 4. 日志和证据

- logcat：
- native crash / tombstone：
- kernel log：
- camera provider log：
- timestamp：
- metadata：
- buffer 状态：
- 最近改动：

## 5. 初步假设

假设 1：

假设 2：

假设 3：

## 6. 验证实验

实验 1：

实验 2：

实验 3：

## 7. 结论

- 根因：
- 修复方案：
- 风险：
- 回退方案：
- 后续跟进：

