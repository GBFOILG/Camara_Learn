# AOSP Camera Framework：从 request 到 inflight frame

## 今日定位

这一节不是重新讲 request / result 概念，而是把已有的 `frame / world / buffer / metadata / time` 模型落到 AOSP Framework 侧的关键源码结构上。

建议阅读入口：

- `frameworks/av/services/camera/libcameraservice/device3/Camera3Device.cpp`
- `frameworks/av/services/camera/libcameraservice/device3/Camera3OutputUtils.cpp`

今天要抓住一件事：

> Framework 不是把 App 的 request 直接同步交给 HAL 等结果，而是先把 request 变成一个可追踪的 frame 事实单元，再用 inflight state 等待 HAL 异步返回的 metadata、notify 和 buffer。

## 1. request 进入 Camera3Device：先变成 Framework 可管理的请求

App 侧的 `capture()` / `setRepeatingRequest()` 进入 Framework 后，会走到 `Camera3Device` 的提交逻辑。AOSP 里核心形状是：

```text
capture / setStreamingRequest
  -> submitRequestsHelper
      -> convertMetadataListToRequestListLocked
      -> RequestThread::queueRequestList / setRepeatingRequests
```

这里的重点不是“调用了哪个函数”，而是 Framework 在做三类事实转换：

| 转换 | 工程含义 |
| --- | --- |
| App metadata -> CaptureRequest | 把 App 意图包成 Framework 内部 request 对象 |
| Surface / stream id -> output stream | 把输出目标绑定到已经 configure 好的 stream world |
| repeating / single capture -> request queue | 把同步 API 调用变成异步流水线输入 |

在五类事实模型里，这一步主要是在建立：

- `metadata`：App request metadata 是意图，不是实际生效事实。
- `world`：request 必须绑定到当前已经配置好的 stream / session world。
- `buffer`：request 的 target surface 会在后面变成 output buffer 约束。

## 2. RequestThread：frame number 在这里成为追踪主键

进入 `RequestThread` 后，request 不再只是 App 的一次 API 调用，而会被放入异步调度线程。关键形状是：

```text
RequestThread::waitForNextRequestLocked
  -> 取单次 request 或 repeating request
  -> 分配 frameNumber
  -> 处理 input buffer / trigger / request extras

RequestThread::prepareHalRequests
  -> halRequest->frame_number = captureRequest->mResultExtras.frameNumber
  -> 插入 trigger
  -> 准备 settings / output buffers

RequestThread::sendRequestsBatch
  -> mInterface->processBatchCaptureRequests(...)
```

这里最重要的是：`frameNumber` 不是日志装饰字段，而是 Framework 和 HAL 后续重新汇合所有异步事实的主键。

如果没有稳定的 frame number，后面这些东西都没有可靠归属：

- shutter notify 属于哪一帧。
- partial result 属于哪一帧。
- final result 属于哪一帧。
- output buffer 属于哪一帧。
- error notify 应该打到哪一帧。

所以读源码时不要把 `frame_number` 当普通参数看。它是 `frame` 事实的身份证。

## 3. registerInFlight：Framework 为未来的异步返回预留事实槽

在 request 提交给 HAL 前后，Framework 会把该 frame 注册进 `mInFlightMap`。它的工程语义是：

```text
frameNumber -> InFlightRequest
```

这个 `InFlightRequest` 不是单纯计数器，而是一个“等待拼图完成”的状态槽，里面至少承载这些维度：

| 维度 | Inflight 中要记住什么 |
| --- | --- |
| Frame | frame number、request id、burst id |
| Buffer | 还有多少 buffer 没回来、是否有 input buffer、output surfaces |
| Metadata | 是否已经有 result metadata、partial result 收集状态 |
| Time | request time、expected duration、shutter timestamp、sensor timestamp |
| World | 当前 stream / physical camera / zoom / ZSL / still capture 等上下文 |

从工程判断看，`mInFlightMap` 的价值是：HAL 返回的东西是分散、乱序、异步的，但 Framework 必须重新拼成上层能理解的每帧事实。

因此，很多 bug 可以压回一句话：

> 某个异步返回没有正确命中它自己的 `InFlightRequest`，或者命中了错误 generation / 错误 frame 的 `InFlightRequest`。

## 4. HAL 回来时：result / notify / buffer 不是同一时刻回来

HAL3 的返回不是“一个 result callback 包含一切”。Framework 需要处理至少三类异步事件：

```text
notify shutter / error
processCaptureResult metadata
processCaptureResult output buffers
```

在 AOSP 当前主线里，Framework 侧大量回填逻辑落在 `Camera3OutputUtils.cpp`。它会做几件关键事：

- 根据 `frame_number` 找到 `mInFlightMap` 里的 `InFlightRequest`。
- 如果 result 带 metadata，判断 partial / final，收集或上报。
- 如果 result 带 output buffer，先挂到 pending buffer。
- 如果 shutter timestamp 还没到，有些 buffer 不能立刻返回给 stream。
- 当 metadata、buffer、shutter/error 等完成条件满足后，移除 inflight entry。

这里有个非常重要的时序判断：

> buffer 到了不等于这一帧可以完整向上宣布完成；metadata 到了也不等于 buffer 已经回完；shutter 到了也不等于 final result 已经可用。

这就是 `inflight state` 存在的原因。

## 5. 为什么 shutter timestamp 会影响 buffer return

在 Camera Framework 侧，output buffer 返回给 stream 时往往需要 timestamp。这个 timestamp 通常来自 shutter notify / sensor timestamp 语义。

所以可能出现这种合法顺序：

```text
HAL returns output buffer for frame 120
Framework stores it as pending output buffer
HAL later sends shutter notify for frame 120 with timestamp
Framework fills timestamp and returns buffer to stream
```

这解释了一个非常常见的误判：

> 看到 HAL 已经 return buffer，不代表 Framework 已经能把 buffer 交给 Surface；如果关键 timestamp / shutter 事实还没到，Framework 可能仍在等待。

对应五类事实：

- `buffer` 已经到。
- `time` 事实未闭合。
- `frame` 事实还不能 final。

## 6. partial result：不是“多回几次 metadata”这么简单

partial result 的本质是 metadata 事实分阶段到达。Framework 不能把每个 partial 都当 final，也不能丢掉需要合并的 partial。

读 `Camera3OutputUtils` 时要注意：

- `partial_result` 字段表达 HAL 当前返回的是第几个阶段。
- Framework 会收集 partial metadata。
- final result 到来时，Framework 需要把 partial 和 final 组织成上层 callback 语义。

从 bug 角度看，partial result 的高风险点有三个：

1. 把 partial 当 final，导致 App 看到不完整 metadata。
2. final 到了但 partial 合并错帧，导致 metadata 看似完整但事实归属错。
3. flush / reconfigure 边界上，旧 partial 污染新 frame 或新 generation。

## 7. request/result 主链路的源码阅读图

```text
App capture / repeating
  |
  v
CameraDeviceClient / Camera3Device
  |
  v
Camera3Device::submitRequestsHelper
  |
  v
RequestThread queue / repeating list
  |
  v
RequestThread::waitForNextRequestLocked
  |      assigns frameNumber
  v
RequestThread::prepareHalRequests
  |      builds camera_capture_request_t
  v
Camera3Device::registerInFlight
  |      frameNumber -> InFlightRequest
  v
HAL processCaptureRequest / processBatchCaptureRequests
  |
  v
HAL async callbacks
  |
  +--> notify shutter / error
  |
  +--> processCaptureResult metadata
  |
  +--> processCaptureResult buffers
          |
          v
Camera3OutputUtils
  |
  v
find InFlightRequest by frameNumber
  |
  v
merge metadata / timestamp / buffer / error facts
  |
  v
send callback upward + return buffer to stream
  |
  v
remove inflight when complete
```

## 8. 今天要形成的工程判断

以后看 Camera Framework request/result 链路时，优先问这几个问题：

1. 这个 request 是什么时候被分配 `frameNumber` 的？
2. 它属于哪个 stream/session/configuration world？
3. 它有没有进入 `mInFlightMap`？
4. HAL 回来的 result / notify / buffer 是否都能用同一个 frame number 命中它？
5. buffer 回来时，timestamp / shutter 事实是否已经闭合？
6. metadata 是 partial 还是 final？
7. inflight entry 是在什么条件下被移除的？
8. flush / reconfigure 时，旧 inflight 是否被正确收尾或标错？

如果一个 patch 修改了 request 提交、result 回调、buffer return 或 flush 逻辑，最小 review 问题就是：

> 这个 patch 有没有让 `frame / world / buffer / metadata / time` 中任何一类事实提前完成、错误归属、跨代复用，或者永远无法完成？

## 9. 一小时学习节奏

```text
00-10 分钟：读 Camera3Device::submitRequestsHelper，确认 request 如何入队。
10-25 分钟：读 RequestThread::waitForNextRequestLocked / prepareHalRequests，抓 frameNumber 与 HAL request。
25-40 分钟：读 registerInFlight，理解 InFlightRequest 承载的事实。
40-55 分钟：读 Camera3OutputUtils::processCaptureResult / notifyShutter / buffer return，理解 result 如何回填。
55-60 分钟：用五类事实复述一遍：哪个事实在哪里建立，在哪里闭合，哪里可能断。
```

## 10. 一句话收束

`Camera3Device` 的主线不是“Framework 调 HAL 拍照”，而是：

> Framework 先把 App 意图变成带 frame number 的异步事实槽，再让 HAL 去生产分散的 metadata、notify 和 buffer，最后用 inflight state 把这些事实重新拼成一帧可交付给上层的结果。

