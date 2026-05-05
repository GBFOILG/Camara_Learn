# Per-frame Timeline 模板

用途：把相机问题从表层现象压回 frame / world / buffer / metadata / time 五类事实。

## 1. 问题入口

- 现象：
- 场景：preview / capture / video / ZSL / reprocess / multi-camera
- 触发动作：open / configure / repeating / capture / flush / close / recover / reconfigure / lens switch / mode switch
- 复现概率：

## 2. World / Generation

- session id：
- mode：
- pipeline generation：
- logical camera id：
- active physical camera id：
- stream combination：
- 是否处在切换边界：

## 3. Frame Timeline

| frame number | request in | applied settings | sensor exposure | stats source | buffer done | partial result | final result | notify/shutter | callback to app | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |  |

## 4. Buffer 事实

- stream id：
- buffer id / handle：
- acquire fence：
- release fence：
- producer：
- consumer：
- ownership 当前属于谁：
- 是否 late return：
- 是否 starvation / backpressure：

## 5. Metadata 事实

- request metadata 来源：
- applied / effective settings 来源：
- partial result 内容：
- final result 内容：
- 是否复用了旧 frame / 旧 generation 的状态：
- timestamp / exposure / gain / 3A state 是否对齐：

## 6. Time 事实

- request 提交时间：
- sensor start / exposure 时间：
- ISP / node 完成时间：
- buffer return 时间：
- result 发布时间：
- app callback 时间：
- display / encode / jpeg 完成时间：

## 7. 最小因果链

用一句话收敛：

> 因为 [哪类事实] 在 [哪个 frame / generation / stage] 发生错位，导致 [哪个完成条件] 没有成立，所以表现为 [现象]。

