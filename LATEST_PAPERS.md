# ML paper digest for 2026-12-29

_window: last 1 days; generated at 2026-12-29T17:46:55.571494+00:00_

## Top picks for Blume

- [Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](https://arxiv.org/abs/2612.45303v1) (score=4, bucket=entity_linking_graph, 2026-12-28)
- [Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG](https://arxiv.org/abs/2612.45247v1) (score=3, bucket=retrieval_rag, 2026-12-28)

## Entity Linking Graph

### [Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](https://arxiv.org/abs/2612.45303v1)
- id: `http://arxiv.org/abs/2612.45303v1`
- published: 2026-12-28
- authors: Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy
- categories: cs.AI, cs.CL, cs.IR
- query: `all:"entity linking"`
- blume_score: 4

In multi-hop question answering, an agent must combine facts from different passages to answer a
user's question. As the agent builds a world model from these passages, its predictions can
influence which facts it records. Greater agreement between predictions and recorded facts may
therefore reflect better anticipation or more selective evidence acquisition. We introduce Q-PAIR, a
framework for learning symbolic world models from successive documents. As a language model builds a
knowledge g...


## Retrieval Rag

### [Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG](https://arxiv.org/abs/2612.45247v1)
- id: `http://arxiv.org/abs/2612.45247v1`
- published: 2026-12-28
- authors: Marawan Yakout, Tannistha Maiti
- categories: physics.geo-ph, cs.AI, cs.LG
- query: `all:"retrieval augmented generation"`
- blume_score: 3

We measure where the response time of a hybrid retrieval-augmented generation (RAG) system goes, and
reduce it. Moqtarineen, whose name means coupled or linked together in Arabic, is a high-performance
Rust engine that routes each question to vector retrieval, to SQL analytics behind a pluggable
backend, or to both, followed by a cross-check of the document's claim against the data. On a
geoscience corpus, retrieval takes 7.33 ms on average and a complete answer 880 to 1,076 ms. Under
1% of l...

