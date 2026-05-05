# 相机问题排查模板（进阶版）

## 1. 问题基本信息

- 现象：
- 场景：preview / capture / video / ZSL / reprocess / multi-camera
- 触发动作：open / configure / repeating / capture / flush / close / recover / reconfigure / lens switch / mode switch
- 复现概率：
- 首次异常时间：
- 关联 commit / patch：

## 2. 先归类五类事实

| 事实类型 | 本问题是否相关 | 初步判断 |
| --- | --- | --- |
| Frame |  | request / result / buffer / metadata 是否错帧 |
| World / Generation |  | session / mode / pipeline generation 是否混淆 |
| Buffer |  | ownership / fence / return / starvation / backpressure 是否异常 |
| Metadata |  | request / applied / effective / partial / final 是否错位 |
| Time |  | stats / apply / exposure / result / callback 是否对齐 |

## 3. 链路拆分

### 控制链

- request 是否进入 Framework：
- request 是否进入 HAL：
- HAL translation 是否完成：
- 3A / policy 是否参与：
- applied / effective settings 是否有记录：

### 数据链

- stream 配置：
- buffer 获取：
- sensor / ISP / node 处理：
- buffer return：
- consumer 消费：

### 完成链

- notify / shutter：
- partial result：
- final result：
- output buffer 完成：
- app callback：

## 4. World / Generation 边界

- session id：
- mode：
- pipeline generation：
- logical camera id：
- active physical camera id：
- 是否发生 configure / reconfigure：
- 是否发生 flush / close / recover：
- 是否存在 old world callback 晚到：

## 5. Per-frame Timeline

| frame number | generation | request in | applied | sensor exposure | stats source | buffer done | partial | final | notify | app callback | 异常 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |  |  |

## 6. Buffer 证据

- stream id：
- buffer id / handle：
- acquire fence：
- release fence：
- producer：
- consumer：
- 当前 owner：
- 是否 late return：
- 是否 buffer starvation：
- 是否 backpressure：

## 7. Metadata 证据

- request metadata 来源：
- applied / effective settings 来源：
- partial result：
- final result：
- AE / AF / AWB state：
- exposure / gain / frame duration：
- timestamp：
- active physical camera id：
- crop / zoom：
- 是否来自旧 frame / 旧 generation：

## 8. Log / Trace / Dump

- logcat：
- camera provider / HAL log：
- framework log：
- kernel / driver log：
- trace：
- dumpsys media.camera：
- vendor dump：
- per-frame event table：

## 9. 初步假设

假设 1：

- 断裂事实：
- 最小证据：
- 验证方法：

假设 2：

- 断裂事实：
- 最小证据：
- 验证方法：

假设 3：

- 断裂事实：
- 最小证据：
- 验证方法：

## 10. 最小因果链

用一句话收敛：

> 因为 [哪类事实] 在 [哪个 frame / generation / stage] 发生错位，导致 [哪个完成条件] 没有成立，所以表现为 [现象]。

## 11. 修复与风险

- 修复方向：
- 是否影响 preview：
- 是否影响 capture：
- 是否影响 video：
- 是否影响 ZSL / reprocess：
- 是否影响 multi-camera / lens switch：
- 是否处理 late callback：
- 是否处理 old world / new world 隔离：
- 是否有回退方案：

