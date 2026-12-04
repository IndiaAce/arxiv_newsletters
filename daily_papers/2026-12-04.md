# ML paper digest for 2026-12-04

_window: last 1 days; generated at 2026-12-04T18:49:24.505712+00:00_

## Top picks for Blume

- [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276v1) (score=1, bucket=domain_adaptation, 2026-12-03)

## Domain Adaptation

### [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276v1)
- id: `http://arxiv.org/abs/2612.06276v1`
- published: 2026-12-03
- authors: Aviv Bick, Arshia Afzal, Roger Waleffe, Aakash Lahoti, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro, Eric P. Xing, Albert Gu
- categories: cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Softmax and linear attention sit at opposite ends of a memory tradeoff because they compare tokens
with different kernels. The former uses an exponential kernel and caches every token, growing memory
linearly with length; the latter uses a linear kernel, which factorizes so that the past compresses
into a fixed-size recurrent state, at the cost of limited recall. In both cases the kernel is fixed,
so neither adapts computation or memory to the input. We introduce Attention Routing Kernels (Ar...

