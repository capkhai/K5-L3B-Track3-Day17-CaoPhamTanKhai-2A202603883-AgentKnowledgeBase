# Benchmark results

25 questions · generator = MODEL_STRONG (`anthropic/claude-haiku-5.5`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0.1 / 0.5 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 8% | 0% | 3.89 | 1.0 | 80 / 417 | 0.0002 | 0 |
| flat | 90% | 93% | 1.95 | 1.0 | 1587 / 260 | 0.0003 | 0 |
| agentic | 88% | 92% | 4.46 | 2.3 | 3450 / 530 | 0.0006 | 0 |
| wiki | 40% | 44% | 2.32 | 1.0 | 4316 / 291 | 0.0006 | 0 |
| graph | 70% | 61% | 2.20 | 1.0 | 3766 / 294 | 0.0005 | 0 |
| hybrid | 82% | 92% | 2.55 | 1.0 | 4092 / 343 | 0.0006 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 75% | 75% | 50% | 75% |
| conflict (n=1) | 0% | 0% | 0% | 50% | 0% | 0% |
| cross_component (n=3) | 0% | 100% | 83% | 17% | 67% | 67% |
| multi_hop (n=4) | 25% | 88% | 75% | 38% | 62% | 75% |
| single_hop (n=13) | 0% | 96% | 100% | 31% | 77% | 92% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 21 | 54673 / 56011 | 239.0 | 0.0335 |
| graph | 105 | 176195 / 130280 | 607.4 | 0.0828 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q04 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 0.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.0 | 0.0 | 0.5 | 0.0 | 0.0 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 0.5 | 1.0 | 0.5 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 0.5 | 0.5 | 0.0 | 0.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 0.5 | 0.5 |
| q17 | multi_hop | 0.5 | 1.0 | 0.5 | 0.5 | 0.0 | 0.5 |
| q18 | multi_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q19 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 0.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
