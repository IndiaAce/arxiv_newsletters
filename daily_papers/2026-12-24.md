# ML paper digest for 2026-12-24

_window: last 1 days; generated at 2026-12-24T17:05:41.427415+00:00_

## Top picks for Blume

- [Marlin: Recurrent KV Memory for Looped Language Models](https://arxiv.org/abs/2612.39723v1) (score=1, bucket=domain_adaptation, 2026-12-23)

## Domain Adaptation

### [Marlin: Recurrent KV Memory for Looped Language Models](https://arxiv.org/abs/2612.39723v1)
- id: `http://arxiv.org/abs/2612.39723v1`
- published: 2026-12-23
- authors: Konstantinos Sarantinos, Gregory Sarantinos
- categories: cs.CL, cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0%
accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems
from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-
place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We
introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1
projects hidden s...

