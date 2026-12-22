# ML paper digest for 2026-12-22

_window: last 1 days; generated at 2026-12-22T17:26:39.393976+00:00_

## Top picks for Blume

- [SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs](https://arxiv.org/abs/2612.35317v1) (score=2, bucket=retrieval_rag, 2026-12-21)

## Retrieval Rag

### [SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs](https://arxiv.org/abs/2612.35317v1)
- id: `http://arxiv.org/abs/2612.35317v1`
- published: 2026-12-21
- authors: Mahmoud Al Ismail, Yangyang R. Xia
- categories: cs.CL, eess.AS
- query: `all:"retrieval augmented generation"`
- blume_score: 2

Retrieval-augmented generation (RAG) extends the factual reach of speech language models
(SpeechLLMs). Recent speech RAG systems search while the user is speaking but always wait for the
result, adding latency even when the model could answer correctly from parametric knowledge. We
propose SPAR, a framework that fine-tunes a streaming SpeechLLM for selective and proactive RAG.
While the user is speaking, the model initiates retrieval as soon as the partial question is
specific enough (proacti...

