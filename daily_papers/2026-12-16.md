# ML paper digest for 2026-12-16

_window: last 1 days; generated at 2026-12-16T04:40:45.156525+00:00_

## Top picks for Blume

- [Differentially Private Learning with Correlated-Noise Mechanisms and Dynamic Clipping](https://arxiv.org/abs/2612.24363v1) (score=1, bucket=domain_adaptation, 2026-12-15)
- [Where Does More Computation Help? Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers](https://arxiv.org/abs/2612.23966v1) (score=1, bucket=domain_adaptation, 2026-12-15)
- [Factorized Fast Memories for Linearizing Vision Transformers](https://arxiv.org/abs/2612.23861v1) (score=1, bucket=domain_adaptation, 2026-12-15)

## Domain Adaptation

### [Differentially Private Learning with Correlated-Noise Mechanisms and Dynamic Clipping](https://arxiv.org/abs/2612.24363v1)
- id: `http://arxiv.org/abs/2612.24363v1`
- published: 2026-12-15
- authors: Mohammed Ayalew Belay, Brian Estadimas Arfeto, Hsuan-Yin Lin, Eirik Rosnes
- categories: cs.LG, cs.AI
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Differentially private model training faces utility degradation due to gradient clipping and noise
injection. Two complementary remedies have largely been studied in isolation. The first uses
temporally correlated noise, typically through matrix-factorization mechanisms, so that noise can
partially cancel across training steps. The second employs dynamic clipping, adapting the clipping
threshold over the course of training. However, matrix-factorization mechanisms generally assume
fixed sensi...

### [Where Does More Computation Help? Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers](https://arxiv.org/abs/2612.23966v1)
- id: `http://arxiv.org/abs/2612.23966v1`
- published: 2026-12-15
- authors: Kaiqi Chen, Min Deng
- categories: cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Geospatial forecasting models increasingly account for spatial heterogeneity through location-
specific representations, spatial dependencies, and model parameters, yet typically apply the same
computational depth to all locations. Do different geographical locations benefit from different
amounts of computation? Inspired by recent advances in large language models, we develop two looped
Transformer architectures for geospatial forecasting, Mid-Loop and Tail-Loop, which repeatedly
execute the ...

### [Factorized Fast Memories for Linearizing Vision Transformers](https://arxiv.org/abs/2612.23861v1)
- id: `http://arxiv.org/abs/2612.23861v1`
- published: 2026-12-15
- authors: Yuxin Mao, Yuting He, Zhen Qin, Jinxing Zhou, Yuchao Dai, Yonghong Tian
- categories: cs.CV, cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Linearizing pretrained Vision Transformers into test-time training (TTT) layers replaces softmax
attention with fast memories updated on the current image. A single fast memory superimposes the
associations of all patches, so queries from different regions retrieve similar responses, while
replicating complete fast learners repeats feature adaptation for every copy. Since the adapted
feature map describes the whole image, we propose Factorized Fast Memories (FFM), which factorize a
fast learn...

