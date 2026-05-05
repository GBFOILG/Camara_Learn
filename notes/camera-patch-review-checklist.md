# Camera Patch Review Checklist

## 1. 先判断 patch 改了哪类事实

- Frame：是否改变 request / result / buffer / metadata 的帧归属？
- World：是否跨 session / mode / generation 复用状态？
- Buffer：是否改变 ownership、fence、return、pool、stream mapping？
- Metadata：是否改变 request、applied、effective、partial、final 的语义？
- Time：是否改变 apply delay、callback order、notify、timestamp、completion condition？

## 2. 典型高风险形状

- 直接把 request metadata 复制进 result metadata。
- 用当前 active camera id 覆盖旧 inflight frame 的 physical id。
- flush 后只清 queue，不处理 late callback。
- reconfigure 后复用旧 stream / buffer / stats 状态。
- capture timeout 只延长超时时间，不证明完成条件为什么没成立。
- 只看 buffer done，不看 final metadata 是否完整。
- 只修 preview，不验证 capture / video / ZSL / reprocess。

## 3. Review 必问

1. 这个 patch 保护了 old world 和 new world 的边界吗？
2. late result / late buffer / late notify 到来时行为是什么？
3. frame number 连续但 generation 已切换时会怎样？
4. partial result 和 final result 是否仍满足 HAL3 合约？
5. metadata 描述的是 request 意图，还是真实 applied/effective 事实？
6. buffer ownership 有没有单一明确 owner？
7. 是否可能引入 deadlock、callback re-entry 或 use-after-free？
8. 是否有 log / trace / dump 能证明修复后的事实链？

## 4. 最小验证矩阵

| 场景 | 必看事实 |
| --- | --- |
| preview steady-state | request 节奏、buffer 周转、result 连续性 |
| still capture | capture frame identity、shutter notify、final metadata、JPEG / reprocess 完成 |
| video | frame pacing、buffer late return、consumer backpressure |
| flush / close | old callback 是否被隔离 |
| reconfigure | old stream / new stream 是否混淆 |
| lens switch | active physical id、画面、metadata、3A handover 是否同 generation |
| ZSL | selected frame、metadata、buffer、timestamp 是否同一历史 world |

