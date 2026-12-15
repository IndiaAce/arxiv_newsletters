# ML paper digest for 2026-12-15

_window: last 1 days; generated at 2026-12-15T07:25:45.039846+00:00_

## Top picks for Blume

- [Zero-Shot Logical Reasoning for Arbitrarily Structured Queries on Knowledge Graphs](https://arxiv.org/abs/2612.22311v1) (score=4, bucket=entity_linking_graph, 2026-12-14)
- [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](https://arxiv.org/abs/2612.22469v1) (score=3, bucket=retrieval_rag, 2026-12-14)
- [When Does Structure Earn Its Cost? Graph Paths, Model-Guided Flat Search and the Judge in Multi-Hop Fact-Checking](https://arxiv.org/abs/2612.21944v1) (score=2, bucket=retrieval_rag, 2026-12-14)
- [PI-DANN: Physics-Informed Domain-Adversarial Networks for Zero-Shot Cross-Domain Wi-Fi Sensing](https://arxiv.org/abs/2612.22668v1) (score=1, bucket=domain_adaptation, 2026-12-14)
- [Preference Alignment for Probabilistic Forecasts: The Decision Rule Matters More Than the Objective](https://arxiv.org/abs/2612.22554v1) (score=1, bucket=domain_adaptation, 2026-12-14)
- [FAKAN: Feature-Adaptive KAN with Conflict-Driven Spline Refinement for Domain-Incremental Learning](https://arxiv.org/abs/2612.22438v1) (score=1, bucket=domain_adaptation, 2026-12-14)
- [Lifted Geometry-Aligned GNNs for Max-k-Cut](https://arxiv.org/abs/2612.22340v1) (score=1, bucket=domain_adaptation, 2026-12-14)
- [Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.22116v1) (score=1, bucket=domain_adaptation, 2026-12-14)

## Entity Linking Graph

### [Zero-Shot Logical Reasoning for Arbitrarily Structured Queries on Knowledge Graphs](https://arxiv.org/abs/2612.22311v1)
- id: `http://arxiv.org/abs/2612.22311v1`
- published: 2026-12-14
- authors: Seheon Kim, Jaejun Lee, Joyce Jiyoung Whang
- categories: cs.LG, cs.AI
- query: `all:"knowledge graph" AND all:"construction"`
- blume_score: 4

Real-world complex logical query answering (CLQA) requires reasoning over arbitrarily structured
existential first-order (EFO) queries on unseen knowledge graphs (KGs). However, existing methods
are often restricted to tree-shaped queries or fixed KGs. Moreover, they often rely on link
predictors designed to predict a missing entity for a single triplet, making them suboptimal for
queries involving multiple atoms that form complex structures. We propose VASIL, the first
foundation model for C...


## Domain Adaptation

### [PI-DANN: Physics-Informed Domain-Adversarial Networks for Zero-Shot Cross-Domain Wi-Fi Sensing](https://arxiv.org/abs/2612.22668v1)
- id: `http://arxiv.org/abs/2612.22668v1`
- published: 2026-12-14
- authors: Tianchen Ma, Xuli Chen, Zisheng Gong, Liu Cao, Lyutianyang Zhang, Ming Gan
- categories: eess.SY, cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Device-free human activity recognition (HAR) via Wi-Fi Channel State Information (CSI) is
fundamentally restricted by domain shift. Traditional Unsupervised Domain Adaptation (UDA) and
state-of-the-art statistical models suffer from a fatal Semantic Feature Stripping flaw: in the
aggressive attempt to scrub dominant spatial multipath noise, the networks inadvertently eradicate
the weak, motion-induced Doppler semantics. To overcome this, we propose a Physics-Informed Domain-
Adversarial Neural...

### [Preference Alignment for Probabilistic Forecasts: The Decision Rule Matters More Than the Objective](https://arxiv.org/abs/2612.22554v1)
- id: `http://arxiv.org/abs/2612.22554v1`
- published: 2026-12-14
- authors: Joao Sousa, Roberto Henriques
- categories: stat.ML, cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Preference alignment and decision-focused training are increasingly used to make probabilistic
forecasts serve downstream decisions. We ask when this can help, and whether the alignment objective
matters. In a controlled study on five public benchmarks, with every choice made on validation and a
shared training budget, the answer depends on how the forecast is consumed. A consumer that reads
the forecast at the cost-optimal quantile is served best by a calibrated quantile regressor. A
consume...

### [FAKAN: Feature-Adaptive KAN with Conflict-Driven Spline Refinement for Domain-Incremental Learning](https://arxiv.org/abs/2612.22438v1)
- id: `http://arxiv.org/abs/2612.22438v1`
- published: 2026-12-14
- authors: Shivam Zample, Ashutosh Shrikant Zample, Deepti R Bathula
- categories: cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Domain-incremental learning requires a model to acquire knowledge from a sequence of domains while
retaining performance on previously observed domains. Parameter-efficient prompt-learning methods
reduce the cost of adapting large pretrained vision transformers, but their classifier components
can still face a stability-plasticity trade-off. We study this problem through the lens of additive
spline classifiers and introduce FAKAN, a feature-adaptive Kolmogorov-Arnold network that allocates
ad...

### [Lifted Geometry-Aligned GNNs for Max-k-Cut](https://arxiv.org/abs/2612.22340v1)
- id: `http://arxiv.org/abs/2612.22340v1`
- published: 2026-12-14
- authors: Yeqing Qiu, Ye Xue, Akang Wang, Fan Xu, Ruoyu Sun, Qingjiang Shi, Zhi-Quan Luo
- categories: cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Max-$k$-Cut is a fundamental NP-hard combinatorial optimization problem. Although learning methods
have shown promise, generic architectures often overlook the underlying problem geometry,
potentially limiting generalization, while some approaches require costly instance-specific
adaptation at inference. In this paper, we introduce a family of KL divergences with node-specific
weights for probability simplex relaxation, capturing node heterogeneity in the objective while
respecting the simple...

### [Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.22116v1)
- id: `http://arxiv.org/abs/2612.22116v1`
- published: 2026-12-14
- authors: Shivam Zample, Abhishek Singh Sambyal, Deepti R Bathula
- categories: cs.LG
- query: `all:"adapter" AND all:"transformer"`
- blume_score: 1

Few-shot learning is attractive for medical image classification, where annotations for rare
conditions are scarce. Clinical deployment, however, demands stability as well as plasticity:
adapting to a new diagnostic task must not silently degrade performance on already-validated ones.
We argue that a major source of catastrophic forgetting in gradient-based meta-learning is
structural: the globally coupled weights of MLP adaptation layers cause every task update to perturb
the entire paramete...


## Retrieval Rag

### [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](https://arxiv.org/abs/2612.22469v1)
- id: `http://arxiv.org/abs/2612.22469v1`
- published: 2026-12-14
- authors: Haji Gul, Piotr Koniusz
- categories: cs.LG, cs.AI
- query: `all:"retrieval augmented generation"`
- blume_score: 3

Knowledge graphs (KGs) support many applications, such as question answering, recommendation
systems, and retrieval-augmented generation. However, they often contain semantic noise, which
refers to incorrect but seemingly reasonable facts (triples). Detecting these errors at scale is
difficult because manual verification requires significant time. Although tri-embedding ensembles
such as TREND (Tri-embedding Noise Detection) improve automated detection, they have various
limitations: (i) they...

### [When Does Structure Earn Its Cost? Graph Paths, Model-Guided Flat Search and the Judge in Multi-Hop Fact-Checking](https://arxiv.org/abs/2612.21944v1)
- id: `http://arxiv.org/abs/2612.21944v1`
- published: 2026-12-14
- authors: Martin Pavlíček, Martin Kotyrba, Eva Volná
- categories: cs.IR, cs.CL
- query: `all:"hybrid retrieval"`
- blume_score: 2

A fact-checker can retrieve every passage needed for a claim and still discard a bridge when ranking
passages individually. We compare independent ranking and chain reservation when selecting eight
passages from the same forty candidates. On three held-out fictional worlds of 1,000 passages each,
reserving the best path in a graph extracted from text raises complete multi-hop evidence recovery
from 14.6% to 88.5%. Recovery falls to 57.3% when three fixed rewrites remove familiar relation
cues...

