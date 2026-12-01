# Benchmark results

25 questions · generator = MODEL_STRONG (`claude-sonnet-5`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 6.89 | 1.0 | 2001 / 71 | 0.0047 | 0 |
| flat | 86% | 93% | 5.87 | 1.0 | 2478 / 51 | 0.0055 | 0 |
| agentic | 92% | 92% | 19.51 | 2.5 | 6104 / 154 | 0.0056 | 0 |
| wiki | 72% | 98% | 5.84 | 1.0 | 3351 / 54 | 0.0072 | 0 |
| graph | 74% | 88% | 5.85 | 1.0 | 4144 / 43 | 0.0087 | 0 |
| hybrid | 88% | 98% | 6.61 | 1.0 | 4438 / 51 | 0.0094 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 100% | 25% | 75% | 75% |
| conflict (n=1) | 50% | 0% | 50% | 100% | 50% | 0% |
| cross_component (n=3) | 33% | 100% | 100% | 67% | 67% | 100% |
| multi_hop (n=4) | 62% | 88% | 100% | 88% | 38% | 100% |
| single_hop (n=13) | 15% | 96% | 96% | 77% | 85% | 88% |
| unanswerable (n=2) | 50% | 50% | 50% | 50% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 397886 / 54419 | 1789.0 | 0.4746 |
| graph | 110 | 251399 / 71487 | 1938.0 | 1.2177 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q03 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.0 | 0.5 | 1.0 | 0.5 | 0.0 |
| q12 | single_hop | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q14 | cross_component | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q18 | multi_hop | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 | 1.0 |
| q19 | single_hop | 0.5 | 1.0 | 0.5 | 0.0 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
