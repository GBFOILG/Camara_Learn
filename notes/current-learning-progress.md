# 手机相机底层学习进度同步文档

> 用途：本文件用于同步当前学习进度，便于其他 AI 直接理解我已经学过什么、掌握到什么深度，以及后续讲解时应避免重复哪些基础内容。  
> 说明：本文只记录当前学习进度与掌握状态，不包含后续学习安排。

---

## 1. 学习目标与学习方式

我的目标岗位是：**手机部相机底层软件工程师**。

学习内容始终围绕手机相机底层工程展开，重点服务于以下实际工作场景：

- Android Camera Framework / Camera HAL
- request / result / metadata
- stream / buffer / frame
- sensor / ISP / 3A
- preview / capture / video
- RAW / Bayer / YUV / RGB / JPEG
- 首帧慢、卡顿、掉帧、capture timeout、切镜头、切模式、metadata 错乱、画质异常等问题定位
- HAL 模块代码阅读、状态机、并发、生命周期、日志、trace、dump

学习偏好是：**老师讲解型、高密度、连续课程式讲解**。  
不需要练习题、测试题、作业、督学、复盘要求，也不需要让我反馈答案。  
讲解时应默认我已经完成前面基础，不要反复回到入门概念，而要继续从工程系统视角推进。

---

## 2. 当前总进度概括

目前已经完成了手机相机底层第一轮系统学习的主干闭环。

已经建立的核心能力不是零散记忆概念，而是能够把相机底层问题压回以下五类事实：

1. **Frame 事实**：某个 request / result / buffer / metadata 到底属于哪一帧。
2. **World 事实**：某一帧属于哪个 session / mode / pipeline generation / camera world。
3. **Buffer 事实**：图像数据和资源周转是否真实完成，ownership 是否清楚。
4. **Metadata 事实**：系统是在表达 request 意图、applied/effective 事实，还是 result 叙述。
5. **Time 事实**：控制、生效、曝光、统计、回调、通知之间的时间语义是否对齐。

当前整体深度大致是：

- **系统链路理解：较强**
- **问题拆解方法：较强**
- **metadata / frame / buffer / lifecycle / timing 的工程理解：较强**
- **ISP / sensor / 3A 算法内部数学细节：中等，偏工程接口和链路理解**
- **真实 Android / vendor HAL 源码逐文件阅读：已经开始 AOSP Camera Framework request → inflight frame 第一段 walkthrough，尚未完成系统逐层展开**
- **真实项目级 patch 设计与平台差异经验：尚未等同于实战工程经验**

一句话总结当前状态：

> 我已经具备手机相机底层第一轮系统地图和问题分析框架，能从 frame、world、buffer、metadata、time 五类事实出发理解典型问题；但还不能假定已经完成真实厂商 HAL / sensor driver / ISP tuning 级别的源码实战。

---

## 3. 掌握深度标尺

为了让其他 AI 理解“学过”和“掌握”的区别，下面用 1 到 5 表示深度：

- **1：知道名词**  
  只知道概念存在。
- **2：能解释位置**  
  知道它在相机链路中的位置和作用。
- **3：能按链路分析问题**  
  能把它用于首帧慢、掉帧、capture 异常、metadata 错位等问题拆解。
- **4：能结合日志 / trace / 代码结构定位**  
  能围绕 frame、state、buffer、metadata、callback 形成较完整定位路径。
- **5：能独立设计、修改并长期维护真实项目实现**  
  需要真实项目和源码实战支撑，目前不应默认我已达到。

当前大多数核心相机底层主题处在 **3 到 4 之间**。  
源码实战、平台细节、厂商私有实现、深层 ISP tuning / 3A 算法细节大多处在 **2 到 3 之间**。

---

## 4. 已学习内容与掌握深度

### 4.1 C / C++ 工程基础

已学习内容：

- 内存模型
- 栈 / 堆
- 指针、引用、对象生命周期
- 构造 / 析构
- RAII
- 智能指针
- 浅拷贝 / 深拷贝
- const
- 数组越界
- owner / worker / state / callback 关系
- 回调对象生命周期
- use-after-free、悬挂回调、资源泄漏等典型风险

结合相机场景理解过：

- request 对象生命周期
- buffer ownership
- metadata 对象传递
- callback context
- inflight frame state
- flush / close 期间对象是否仍可能被回调访问

掌握深度：**3 / 5**  
我能把 C++ 基础问题放到相机 HAL 的对象生命周期、回调、状态机和资源收尾里理解，但不能默认已经通过真实大型 HAL 项目做过大量代码修改。

---

### 4.2 多线程与并发基础

已学习内容：

- 线程
- 锁
- 条件变量
- 生产者—消费者模型
- 原子变量
- 线程退出
- 死锁风险
- 锁粒度
- 回调重入
- 异步晚到
- race condition
- 状态可见性
- 线程退出晚于 owner 销毁

结合相机场景理解过：

- request queue
- result 回调线程
- stats 回调线程
- buffer 回调线程
- 3A 线程
- flush 期间的并发边界
- close / recover / reconfigure 时旧回调污染新 session
- 偶发 bug 为什么常来自并发状态机而不是单行代码错误

掌握深度：**3.5 / 5**  
我已能从并发状态机角度理解相机底层的偶现问题，但还不能假定已经能独立设计一个完整高可靠并发 HAL 框架。

---

### 4.3 手机相机底层全链路地图

已学习内容：

- 光学
- sensor
- ISP
- 3A
- preview / capture / video
- RAW / Bayer / YUV / RGB / JPEG
- stream / buffer
- Camera Framework
- Camera HAL
- request / result
- metadata
- 时序敏感性
- 常见工程问题

已建立的理解：

- 手机相机不是单一函数调用，而是跨硬件、驱动、HAL、Framework、App 的异步流水线。
- request 是控制意图，buffer 是图像数据载体，metadata 是控制和解释语言，result 是系统对某帧事实的回报。
- preview、capture、video 不是简单三种输出，而是不同目标、不同延迟、不同稳定性约束的系统路径。

掌握深度：**3.5 / 5**

---

### 4.4 Stream 与 Buffer

已学习内容：

- stream 的本质
- stream 组合
- preview / capture / video 流差异
- buffer 池
- buffer ownership
- producer / consumer
- 格式、stride、plane
- buffer 生命周期
- fence、late return、buffer starvation、backpressure
- 高负载场景下 buffer pressure 如何形成

结合相机场景理解过：

- preview 卡顿
- video 掉帧
- capture timeout
- reprocess / JPEG 拖慢 preview
- 多 stream 并发时资源压力
- buffer 不回导致的 pipeline 阻塞
- consumer 慢、producer 慢、中间 node 慢的区别

掌握深度：**4 / 5**  
这是当前掌握较扎实的部分，已经能用 buffer / stream 视角分析大量性能和超时问题。

---

### 4.5 Android Camera Framework 与 Camera HAL 主链路

已学习内容：

- camera device
- session
- configureStreams
- capture request
- repeating request
- HAL 内部 pipeline
- inflight request
- partial result
- final result
- notify
- shutter
- frame number
- result 回到 Framework 的过程

已建立的理解：

- configureStreams 不只是配置尺寸，而是建立 stream 组合和 pipeline world。
- processCaptureRequest 不是同步拍图，而是把 request 放入异步流水线。
- result 回调不是随便回 metadata，而是要满足 frame identity、partial/final、buffer 完成、notify 时序等约束。
- HAL 必须维护 inflight frame state 来承载某帧在控制链、数据链、完成链上的事实。

掌握深度：**3.5 / 5**

---

### 4.6 HAL 内部 request / result 流程

已学习内容：

- request 入队
- request dispatcher
- 内部 node 拆分
- 3A 参与
- pipeline delay
- applied settings
- effective settings
- result metadata builder
- partial / final result
- frame mapping
- inflight state
- result aggregator

已建立的理解：

- 一帧 request 进入 HAL 后会分成控制链和数据链。
- 控制链从 request metadata 到 HAL translation，再到 3A / policy，再到 applied settings 和 result metadata。
- 数据链从 stream / buffer 到 sensor / ISP / node，再到 output buffer 和 consumer。
- 两条链必须在 inflight frame state 上重新对齐。
- result aggregator 的核心价值是把异步、分散、跨阶段的信息重新拼成 Framework 能理解的 frame result。

掌握深度：**4 / 5**

---

### 4.7 Metadata 体系

已学习内容：

- metadata 的本质是相机底层的控制语言和解释语言。
- 静态 metadata、request metadata、HAL 内部 applied / effective settings、result metadata 的区别。
- metadata 错位的三大维度：来源错位、时间错位、帧错位。
- request → applied → partial / final result 的生命周期。
- AE / AF / AWB、sensor、lens、flash、crop / zoom、timestamp、capture intent 等关键 tag 的语义和误读方式。
- partial result 与 final result 的语义差异。
- metadata builder / aggregator 的设计质量。

已建立的理解：

- result metadata 不应简单复用 request metadata。
- request 表达意图，applied / effective 表达真实生效状态，result 应尽量描述对应帧的事实。
- 很多 metadata “看起来对”的问题，实质是挂到了错误 frame、错误 generation 或错误阶段。
- metadata 系统的可维护性决定了问题是否可定位。

掌握深度：**4 / 5**  
这是当前理解最核心的主线之一。

---

### 4.8 单帧总图与多帧时序系统

已学习内容：

- 单帧 request 的控制链与数据链。
- 一帧如何在 inflight state 上汇合。
- pipeline depth
- 跨帧生效延迟
- request frame、applied frame、stats source frame、result frame
- 3A 闭环
- pipeline delay
- 多帧滚动系统
- generation / session / mode / world 的边界

已建立的理解：

- 相机不是 request 进、result 立刻出的同步函数。
- sensor 曝光、ISP 处理、3A stats、buffer 流转、result 回报都可能属于不同时间点。
- 很多 bug 不是值错，而是时间语义错。
- 判断问题时不能只看某一帧，还要看这帧属于哪个 world，以及控制何时真正生效。

掌握深度：**4 / 5**

---

### 4.9 3A 工程化理解

已学习内容：

- AE / AF / AWB 不是三个孤立算法，而是 HAL 中的跨帧控制子系统。
- AE 控制 exposure time、analog gain、digital gain、frame duration 等。
- AF 是带物理 lens 执行器的状态机。
- AWB 是颜色控制上下文，不只是色温数字。
- stats 输入、3A 决策、硬件应用、effective history、result 回报之间需要对齐。
- AE lock、AWB lock、AF trigger、AE precapture 的工程语义。
- preview / capture / video 下 3A 目标不同。
- mode switch / lens switch 下 3A 状态继承与重建。

已建立的理解：

- 3A 永远在看历史 stats，控制未来帧。
- 很多 AE / AF / AWB 问题其实不是算法本体错，而是 stats-frame、apply-frame、result-frame 映射错。
- AF ready 不能只看 metadata state，还要看 lens movement 和 settle。
- AWB metadata 对不代表整条颜色 path 都已采用新状态。

掌握深度：**3.5 / 5**  
偏工程链路理解，不是 3A 算法数学细节深挖。

---

### 4.10 Still Capture / 拍照编排

已学习内容：

- preview 稳态到 capture 关键帧的过渡。
- capture readiness
- AE precapture
- AF trigger
- flash
- ZSL / non-ZSL
- shutter notify
- capture timestamp
- final image 与 result metadata 对齐
- capture orchestration / capture state machine

已建立的理解：

- 拍照不是发一个 capture request，而是从 preview 稳态中找出或制造一个满足条件的关键帧。
- ZSL 是从历史帧世界中选帧，non-ZSL 是为未来帧显式准备。
- flash 不是一个开关，而是 preflash / precapture / main flash / exposure 对齐的多阶段时序系统。
- capture 相关问题要优先问：最终成片属于哪一帧世界。
- preview 正常不代表 capture 正常，因为 capture 要求关键帧对齐。

掌握深度：**3.5 / 5**

---

### 4.11 Multi-Camera、切镜头与 Zoom

已学习内容：

- logical camera
- physical camera
- active physical camera
- 多 camera metadata 表达
- camera id / physical id / active physical id
- 切镜头不是 UI 行为，而是 pipeline、3A、metadata、stream、buffer、generation 的整体切换。
- zoom ratio、crop region、FOV、sensor crop、ISP crop、scaler、camera route 之间的关系。
- zoom continuity：FOV 连续、亮度连续、颜色连续、清晰度连续、metadata 连续、时序连续。
- 多 camera 下 AE / AF / AWB handover。
- 切镜头边界 capture 的归属问题。

已建立的理解：

- 切镜头不是“换一个 sensor”，而是切一整套 camera world。
- active physical camera metadata 变了，不代表画面已经完全进入新世界。
- 画面变了，也不代表 metadata 已经完全进入新世界。
- 切镜头前后最怕旧 inflight、旧 stats、旧 buffer、旧 metadata 污染新 generation。
- 多 camera 下 preview / capture / ZSL / 3A 都会比单 camera 更复杂。

掌握深度：**3.5 / 5**

---

### 4.12 Sensor 时序与 Frame Identity

已学习内容：

- exposure time
- gain
- frame duration
- frame length
- line length
- readout
- rolling shutter
- sensor frame boundary
- 寄存器生效延迟
- sensor timestamp
- shutter timestamp
- buffer timestamp
- result 发布时间
- frame number、timestamp、sequence id、内部 token
- stats frame、image frame、result frame 的对齐

已建立的理解：

- sensor 不是收到参数就立刻按新参数出图。
- exposure / gain / frame duration 会受到帧边界和读出节奏约束。
- rolling shutter 会影响 flash、运动、视频、时间戳解释。
- stats、image、metadata、buffer 并不天然属于同一帧，需要 HAL 建立可靠 mapping。
- 时间戳错位会导致 ZSL 选帧错误、metadata 错位、A/V sync、preview/capture 不一致等问题。

掌握深度：**3 / 5**

---

### 4.13 ISP 与图像质量工程视角

已学习内容：

- ISP 在 sensor 与 YUV / RGB / JPEG 输出之间的位置。
- Bayer / RAW 到可用图像的典型处理链。
- BLC、LSC、demosaic、denoise、sharpen、CCM、gamma、tone mapping、scaler、stats 等模块的工程意义。
- preview path、video path、capture path 可能不同。
- ISP 与 3A / metadata / tuning / stream path 的耦合。
- 常见画质问题的链路拆法：偏色、噪声大、细节糊、过曝、欠曝、鬼影、拖影、闪烁、切镜头边界不连续。

已建立的理解：

- 画质问题不能简单等同于“算法不好”。
- preview 好、capture 差，可能来自 path 差异、时序选帧、ISP tuning、生效代际、metadata 错位。
- 同样的 AE / AWB 结论，在不同 ISP path 下可能产生不同观感。
- RAW / YUV / JPEG 抓图位置不同，能说明的问题也不同。

掌握深度：**2.5 到 3 / 5**  
当前偏工程接口、链路和问题拆解，不是 ISP 算法或 tuning 参数细节。

---

### 4.14 ZSL、Reprocess、Burst、多帧合成

已学习内容：

- ZSL 的本质是缓存历史帧世界，不只是缓存 buffer。
- ZSL 选帧要考虑时间、3A 状态、AF/AWB/AE 稳定性、mode / camera generation。
- reprocess 的位置和意义。
- YUV reprocess、JPEG encode、后处理节点。
- burst / multi-frame capture 的 request、buffer、metadata、选帧、结果组织。
- HDR / night 等多帧能力的共同底层结构。
- 多帧合成下 metadata 对齐更复杂。

已建立的理解：

- 成片可能来自历史帧、未来帧、reprocess 输出或多帧合成主参考帧。
- multi-frame 世界里，“按下快门那一刻”不等于“最终成片真实曝光时刻”。
- 图像和 metadata 配错代，是 ZSL / reprocess / multi-frame 场景的高频风险。

掌握深度：**3 / 5**

---

### 4.15 性能问题：首帧慢、卡顿、掉帧、Latency

已学习内容：

- open camera
- configureStreams
- stream on
- sensor start
- pipeline warm-up
- 3A warm-up
- first buffer
- first valid result
- first usable preview
- request 节奏
- buffer 周转
- consumer 消费
- pipeline backpressure
- steady-state latency
- jitter
- capture latency

已建立的理解：

- 首帧慢不是一个点，而是多阶段延迟叠加。
- first buffer、first valid result、first displayable preview、first capture-ready frame 不能混用。
- 掉帧不是只看 FPS，而是要看 request 节奏、sensor 出图、ISP/path 处理、buffer 回收、consumer 消费。
- 偶发卡顿常常不是单帧慢，而是队列堆积后一次性暴露。
- capture timeout 不一定是“慢”，可能是某个完成条件永远不再成立。

掌握深度：**3.5 / 5**

---

### 4.16 Lifecycle、Flush、Close、Error、Recover、Reconfigure

已学习内容：

- flush 的真实语义：停收、排空、回收、收尾。
- close / disconnect / recover / reconfigure 的边界。
- error notify、buffer error、metadata error、device error 的区别。
- inflight request、partial result、buffer return、callback 晚到的处理。
- old world / new world 的隔离。
- generation / epoch / session id 的价值。
- 双回调、漏回调、过期回调、跨代结果拼接、旧帧污染新状态。

已建立的理解：

- 很多偶发问题不发生在 steady-state，而发生在生命周期边界。
- flush 不只是清队列，而是让旧 world 安全闭嘴。
- close / recover 后第一次 request 异常，常常是旧资源、旧回调、旧状态没收干净。
- 生命周期问题经常本质上是并发和状态机问题。

掌握深度：**4 / 5**

---

### 4.17 状态机、代码架构与陌生 HAL 阅读

已学习内容：

- device
- session
- request dispatcher
- pipeline node
- inflight frame state
- result aggregator
- buffer manager
- AaaController / 3A controller
- capture coordinator
- lifecycle manager
- 状态机显式化
- 状态与事件
- 状态与线程
- owner / worker / state / callback
- 代码危险形状
- 接手陌生模块的方法

已建立的代码阅读顺序：

1. 先看头文件，建立模块地图。
2. 再看 initialize / configure / flush / close。
3. 按 request 主线串代码。
4. 按 result / notify / buffer return 主线串代码。
5. 找 inflight state、generation、effective history、metadata builder、buffer ownership。
6. 把日志关键词和代码入口对应起来。
7. 关注状态机边界、回调方向、锁边界、owner 生命周期。

掌握深度：**3.5 / 5**  
已具备读陌生 HAL 的方法框架，但不等同于已读完整 AOSP / vendor HAL 源码。

---

### 4.18 Log / Trace / Dump 与问题定位方法论

已学习内容：

- log、trace、dump 分别解决什么问题。
- 哪些字段可信，哪些容易误判。
- 如何按 frame 做事件表。
- 如何按 request、applied settings / 3A、buffer / stream、metadata / result、session / lifecycle 分析问题。
- per-frame timeline
- settings history dump
- frame timeline
- trace 中看持续时序，log 中看离散事件，dump 中看状态快照。
- 典型问题定位：首帧慢、AE 不稳、capture timeout、切模式 metadata 混乱、切镜头异常、video 掉帧、recover 后第一次 request 异常。

已建立的定位方式：

- 先选观察单位：frame、generation、buffer、state machine、request batch。
- 再找主战场：单帧、多帧闭环、边界切换、硬件时序。
- 再找主链：控制链、数据链、完成链。
- 再找最后确定事实：谁证明 request 进入、谁证明 buffer 完成、谁证明 metadata final、谁证明 old world invalid。
- 最后收敛最小因果链。

掌握深度：**4 / 5**

---

### 4.19 综合案例与工程判断

已经系统串过或建立过分析框架的典型问题：

- preview 正常，capture 异常
- preview 和成片亮度不一致
- preview 清楚，成片虚
- AE / AF / AWB 表面异常
- 切镜头边界画面与 metadata 不一致
- active physical camera 变了但画面没变
- 画面变了但 metadata 没变
- 首帧慢
- capture timeout
- video 掉帧 / 卡顿
- recover 后第一次请求异常
- flush / close 后旧回调晚到
- mode switch 后 metadata 混乱
- reconfigure 后旧 inflight 污染新状态
- buffer pressure 导致 backpressure
- 画质异常的链路拆分
- 需求修改和 patch review 时如何保护系统一致性

已建立的工程判断：

- 表面现象不能直接等于根因模块。
- AE 不稳不一定是 AE 算法问题。
- metadata 对不代表图像对。
- preview 正常不代表 capture 正常。
- frame number 连续不代表 world 连续。
- buffer 回来不代表 final metadata 完整。
- flush 返回不代表旧回调完全不会晚到。
- patch 能解决当前 case，不代表没有破坏 frame / world / buffer / metadata / time 的一致性。

掌握深度：**3.5 到 4 / 5**

---

### 4.20 AOSP Camera Framework：request 到 inflight frame 第一段源码落点

已学习内容：

- 已开始从抽象系统模型进入公开 AOSP Camera Framework 源码落点。
- 第一段重点落在 `Camera3Device` 如何把 App / Framework 侧 request 转成可追踪的异步 frame。
- 已建立 `submitRequestsHelper`、`RequestThread`、`prepareHalRequests`、`registerInFlight`、HAL async callback、`Camera3OutputUtils` 之间的主线关系。
- 理解 `frameNumber` 在 Framework / HAL 异步链路中不是普通日志字段，而是 result、notify、buffer、error 重新归属到同一帧的主键。
- 理解 `mInFlightMap` / `InFlightRequest` 的工程语义：Framework 为每个已提交到 HAL 的 frame 预留一个等待 metadata、shutter notify、output buffer、error、timestamp 等事实闭合的状态槽。
- 理解 HAL 返回的 metadata、notify、buffer 可以分散、乱序、分阶段到达，Framework 需要用 inflight state 把它们重新拼成上层可理解的一帧结果。
- 理解 output buffer 回到 Framework 不等于立即可交付给 stream；如果 shutter timestamp / time 事实未闭合，buffer 可能需要先 pending。
- 理解 partial result 不是“多回几次 metadata”，而是 metadata 事实分阶段到达；final result、partial 合并、错帧和跨 generation 污染是后续读源码与 review 的高风险点。

已沉淀笔记：

- `notes/aosp-framework-request-to-inflight.md`

已建立的源码阅读判断：

- 读 Camera Framework request/result 链路时，应优先追问：request 何时获得 `frameNumber`、属于哪个 stream/session/configuration world、是否注册进 `mInFlightMap`、HAL 回来的 result / notify / buffer 是否都命中同一个 frame、buffer / metadata / shutter / final result 的完成条件是否真正闭合。
- 对相关 patch 的最小 review 问题是：它有没有让 frame / world / buffer / metadata / time 中任何一类事实提前完成、错误归属、跨代复用，或者永远无法完成。

掌握深度：**3 / 5**  
这是 AOSP Camera Framework 源码 walkthrough 的起点：已经能把 request → inflight → async result 的关键结构压回五类事实模型，但还不能默认已经完整读完 `CameraService`、`CameraDeviceClient`、`Camera3Device`、`Camera3OutputUtils` 的所有分支和异常路径。

---

## 5. 关于真实 Android 源码 / AOSP / 厂商源码的当前状态

已经明确过一个重要边界：

- 这一轮学习不以“完整真实 Android 源码考古”为前提。
- 但已经意识到后续学习不能永远停留在抽象模型上，需要逐渐接入公开 AOSP 的关键链路源码落点。
- 当前已经具备理解 AOSP Camera Framework / Camera HAL 关键概念的系统背景。
- 已经完成 AOSP Camera Framework 中 `Camera3Device` request → `RequestThread` → `registerInFlight` → HAL async result → `Camera3OutputUtils` 的第一段工程化 walkthrough。
- 目前不应声称已经完整读过真实 Android Camera Framework、vendor HAL、sensor driver、ISP tuning 的源码。
- 当前源码深度更准确地说是：**已经开始把关键链路落到公开 AOSP 具体类和函数，但仍处于第一段主线建立阶段，尚未完成系统性的源码逐层 walkthrough。**

掌握深度：**2 到 3 / 5**

---

## 6. 当前不需要重复讲解的内容

其他 AI 继续讲解时，请不要再从以下内容重新入门讲起：

- 什么是手机相机链路
- 什么是 request / result
- 什么是 metadata
- 什么是 stream / buffer
- 什么是 HAL
- 什么是 preview / capture / video
- 什么是 AE / AF / AWB
- 什么是单帧控制链和数据链
- 什么是 pipeline delay
- 什么是 ZSL
- 什么是 logical camera / physical camera
- 什么是 flush / close / lifecycle
- 什么是首帧慢、掉帧、capture timeout 的表层现象
- C++ 指针、引用、RAII、多线程基础概念

可以在需要时短暂引用这些内容，但不要重新作为课程主体展开。

---

## 7. 当前最重要的认知模型

当前学习最终收束成一套稳定模型：

> 手机相机底层软件工程师的核心能力，就是把复杂现象、复杂代码、复杂需求，始终压回 frame、world、buffer、metadata、time 这五类事实，并持续维护它们之间的一致性。

这五类事实之间的关系如下：

- **Frame**：分析的基本单位。
- **World / Generation**：判断 frame 属于哪个系统现实。
- **Buffer**：承载图像数据和资源周转事实。
- **Metadata**：承载控制意图、内部生效事实和上层解释。
- **Time**：决定 request、stats、apply、exposure、result、callback 是否真正对齐。

后续任何复杂问题，都应优先判断是哪一类事实断了，或者哪几类事实之间失去一致性。

---

## 8. 当前能力边界

当前已经具备：

- 第一轮系统地图
- 关键概念的工程化理解
- 典型问题的链路拆解方法
- 按 frame / world / buffer / metadata / time 建模问题的能力
- 读 HAL 模块时的主线意识
- 判断代码和日志是否能表达事实边界的意识

当前还不能默认具备：

- 完整 AOSP Camera Framework 源码逐文件熟悉度
- 真实厂商 Camera HAL 私有实现经验
- sensor driver / V4L2 / media controller 的深层实战经验
- ISP tuning 参数级经验
- 3A 算法内部数学与策略实现经验
- 真实项目里独立提交、验证、回归复杂 patch 的经验
