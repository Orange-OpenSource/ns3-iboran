# Algorithms

This document lists the built-in algorithms of the dApp and xApp MAC schedulers (see [apps](apps.md)). The dApp algorithm is set with `--dapp_algo_ue_selection` and the xApp algorithm with `--xapp_algo_rbg_bounding` (see [parameters](usage.md#parameters)).

## Variants

Every algorithm has two variants:

| Variant | Name | Behavior |
|---|---|---|
| Standard | `<Algorithm>` | Decides from the reported measurements only |
| Intent-based | `ib<Algorithm>` | Also receives the intent of each link and takes it into account |

A UE is intent-relevant on a link when its content ID matches the intent of that link (see [object IDs and intents](simulation-data.md#object-ids-and-intents)). How an intent-based variant uses the intent depends on the algorithm:

- MAC scheduling algorithms: the candidates are the UEs with data in their buffer, and the intent-based variant keeps the intent-relevant UEs first, then adds the other UEs as long as the demand of all candidates fits the available RBGs

> [!NOTE]
> Learning-based algorithms for the dApp and the xApp are implemented and will be publicly released in an upcoming version.

## dApp UE selection

The dApp algorithms select up to `--k` UEs among the candidates in each TTI or slot. They fall into five families:

- Random and round-robin: baselines without a metric
- Top-k: the *k* UEs with the highest metric
- Greedy: the *k* UEs with the highest metric per RBG demanded
- DP: the UE set with the highest summed metric within the available RBGs, solved as a knapsack problem by dynamic programming

The top-k, greedy and DP families have one algorithm per metric, named `<Family><Metric>`:

| Metric | Top-k | Greedy | DP |
|---|---|---|---|
| CQI | `TopKCqi` | `GreedyCqi` | `DpCqi` |
| Buffer size | `TopKBufferSize` | `GreedyBufferSize` | `DpBufferSize` |
| Proportional fairness | `TopKPropFairness` | `GreedyPropFairness` | `DpPropFairness` |
| Content criticality | `TopKCriticality` | `GreedyCriticality` | `DpCriticality` |
| Multi-criteria, a weighted combination of the four above | `TopKMultiCriteria` | `GreedyMultiCriteria` | `DpMultiCriteria` |

| Algorithm | Name | Description |
|---|---|---|
| Random | `Random` | Selects UEs uniformly at random, seeded by `--rng_run` |
| Round-robin | `RoundRobin` | Selects UEs in circular order |

## xApp RBG bounding

The xApp algorithms set, for each candidate UE, the maximum number of RBGs the dApp may grant it in one TTI or slot. A bound holds until the xApp replaces it.

| Algorithm | Name | Description |
|---|---|---|
| Bypass | `Bypass` | Gives every candidate the full number of available RBGs, so the dApp is not constrained. Baseline. |
| Clamp | `Clamp` | Bounds each candidate to the RBGs its buffer needs |
