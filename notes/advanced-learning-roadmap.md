# 进阶学习路线

## 定位

当前仓库不再按 Camera2 入门 Day 1 推进，而是从已有第一轮系统学习继续向源码、日志、状态机和 patch 判断推进。

学习基线：

- 已掌握第一轮系统地图。
- 已能用 frame / world / buffer / metadata / time 五类事实拆典型问题。
- 还需要补 AOSP / HAL 源码 walkthrough、真实日志定位、V4L2 / sensor driver 实战边界、ISP / 3A 更深细节和 patch 设计经验。

## 主线 1：AOSP Camera Framework Walkthrough

目标：把已有抽象模型落到公开 AOSP 关键类和调用链上。

重点问题：

- App 的 `openCamera` 如何进入 CameraService。
- CameraService 如何做权限、设备仲裁和 client 管理。
- Capture request 如何从 Framework 排队到 HAL。
- result / notify / buffer return 如何回到 Framework。
- frame number、timestamp、partial result、final result 在 Framework 侧如何组织。

产出：

- `notes/aosp-camera-framework-walkthrough.md`
- `notes/aosp-framework-request-to-inflight.md`（已完成第一段：request 提交到 inflight frame，再到 async result 回填）
- 一张 App -> Framework -> HAL 的 request/result 双向链路图。
- 一张关键类索引表。

## 主线 2：HAL3 合约和 Inflight State

目标：理解 HAL3 不只是接口函数，而是一套 frame 事实一致性合约。

重点问题：

- `configureStreams` 如何定义 stream world。
- `processCaptureRequest` 为什么不是同步拍图。
- HAL 如何维护 inflight request。
- partial result、final result、notify、buffer return 之间有什么时序约束。
- result aggregator 如何避免错帧、漏帧、跨 generation 污染。

产出：

- `notes/hal3-request-result-contract.md`
- `cpp-labs/frame-pipeline/` 中的 inflight state 最小模拟。

## 主线 3：Lifecycle / Flush / Reconfigure

目标：把偶发问题压回 old world / new world 隔离。

重点问题：

- flush 的真实语义：停收、排空、回收、收尾。
- close / recover 后为什么第一帧容易异常。
- reconfigure 后旧 callback 为什么会污染新 session。
- generation / epoch / session id 在工程上解决什么问题。
- late buffer / late metadata / late notify 分别如何处理。

产出：

- `notes/lifecycle-flush-reconfigure.md`
- `debug-labs/` 中构造 flush 后旧回调晚到案例。

## 主线 4：Log / Trace / Dump 定位法

目标：形成可复用的相机问题定位模板。

重点问题：

- 如何按 frame 建 per-frame timeline。
- 如何按 generation 区分 mode switch / lens switch 边界。
- 如何证明 request 已进入、buffer 已完成、metadata 已 final。
- 如何定位 capture timeout 的“完成条件不再成立”。
- log、trace、dump 各自提供什么证据。

产出：

- `notes/camera-debug-checklist.md` 升级为进阶版。
- `notes/per-frame-timeline-template.md`

## 主线 5：V4L2 / Sensor / ISP 补强

目标：补当前能力边界中偏弱的 driver / sensor / ISP 实战层。

重点问题：

- V4L2 capture 的 buffer queue 与 HAL buffer 语义如何对应。
- sensor exposure / gain / frame duration 什么时候生效。
- rolling shutter 如何影响 timestamp 和 flash。
- RAW / YUV / JPEG 不同抓图点能证明什么问题。
- ISP path 差异为什么会导致 preview 正常、capture 异常。

产出：

- `v4l2-labs/` 的 capture 流程伪代码或 demo。
- `notes/sensor-timing-and-frame-identity.md`
- `notes/isp-path-debugging.md`

## 主线 6：Patch Review 训练

目标：从“能解释问题”推进到“能判断修复是否破坏系统一致性”。

重点问题：

- 这个 patch 改的是 frame、world、buffer、metadata、time 中哪一类事实。
- 有没有把 request metadata 当 result fact 复用。
- 有没有跨 generation 复用旧状态。
- 有没有遗漏 late callback / late buffer。
- 有没有只修当前 case，却破坏 preview / capture / video / ZSL 其他路径。

产出：

- `notes/camera-patch-review-checklist.md`
- `debug-labs/` 下构造若干“看似可行但有隐患”的 patch review 案例。

## 当前优先级

P0：

- AOSP Camera Framework 关键链路 walkthrough。
- HAL3 request/result 合约。
- inflight state / result aggregator。
- per-frame timeline 定位模板。

P1：

- lifecycle / flush / reconfigure 旧世界隔离。
- ZSL / reprocess / multi-camera 边界。
- V4L2 buffer queue 和 sensor timing。

P2：

- ISP tuning 参数细节。
- 3A 算法内部数学策略。
- 真实 vendor HAL 平台差异经验。
