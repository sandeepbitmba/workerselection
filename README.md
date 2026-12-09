# Contextual Combinatorial UCB for Adaptive Worker Selection

## Overview

This repository accompanies the research study **“A Contextual Combinatorial Upper Confidence Bound Framework for Adaptive Worker Selection in Crowdsourcing.”**

It presents the experimental implementation and evaluation of **CC-CUCB**, a contextual combinatorial bandit framework designed to select a group of workers adaptively for crowdsourcing tasks.

The proposed approach combines worker-specific contextual reward estimation, confidence-based exploration, top-K worker selection, and semi-bandit feedback updates. Its objective is to improve worker allocation by balancing the estimated performance of workers with the exploration of potentially under-observed workers.

## Key Features

- Worker-specific contextual ridge regression.
- Confidence-ellipsoid exploration bonus.
- Adaptive top-K worker selection.
- Semi-bandit feedback updates for selected workers.
- Explicit handling of unavailable worker–task pairs.
- Comparative evaluation against five online selection baselines.
- Repeated stochastic experiments and statistical comparisons.

## Dataset

The experiments use the **NYT Crowdsourcing Topical Relevance** dataset, specifically the `Pilot_3P-Doc-High` extract.

Dataset characteristics:

| Description | Value |
|---|---:|
| Tasks | 60 |
| Workers | 44 |
| Observed annotations | 900 |
| Eligible observed workers per task | 15 |
| Contextual feature dimension | 12 |
| Workers selected per task (K) | 5 |

The original three-level relevance labels are converted into binary rewards:

- Relevant: 1
- Highly relevant: 1
- Not relevant: 0

Missing worker–task observations are treated as unavailable rather than assigned zero rewards.

**Dataset source:** [NYT Crowdsourcing Topical Relevance – Zenodo](https://zenodo.org/records/1478495)

Users should obtain the dataset from its original source and follow the applicable access and reuse conditions.

## Methodology

CC-CUCB maintains a separate contextual ridge-regression estimator for each worker. At each task decision, the algorithm:

1. Identifies the workers eligible for the current task.
2. Estimates worker-specific rewards using contextual information.
3. Computes an upper confidence score incorporating uncertainty.
4. Selects the top-K workers from the eligible set.
5. Observes the feedback associated with selected workers.
6. Updates the corresponding worker-specific model parameters.

The contextual representation contains an intercept, ten topic indicators, and normalized document length. The ridge regularisation parameter stabilizes estimation in the presence of collinear features.

## Experimental Configuration

| Parameter | Setting |
|---|---:|
| Number of stochastic runs | 30 |
| Random seeds | 2026–2055 |
| Evaluation horizon | 60 task decisions |
| Workers selected per task | 5 |
| Eligible observed workers per task | 15 |
| Context dimension | 12 |
| Ridge regularisation (λ) | 1 |
| Exploration coefficient (α) | 1 |
| Epsilon-greedy parameter (ε) | 0.10 |

The hindsight oracle selects the five highest-reward recorded workers for each task. Its total reward is 285. It serves as a retrospective benchmark and is not an online selection algorithm.

## Algorithms Compared

The experimental evaluation includes six worker-selection methods:

1. Random Selection
2. Upper Confidence Bound (UCB)
3. Epsilon-Greedy
4. Linear Upper Confidence Bound (LinUCB)
5. Contextual Thompson Sampling (Contextual-TS)
6. Contextual Combinatorial UCB (CC-CUCB)

## Experimental Results

The following table reports mean cumulative reward and mean cumulative regret across 30 stochastic runs.

| Algorithm | Mean Reward | Mean Regret |
|---|---:|---:|
| Random | 191.40 | 93.60 |
| UCB | 234.40 | 50.60 |
| Epsilon-Greedy | 236.67 | 48.33 |
| LinUCB | 244.87 | 40.13 |
| Contextual-TS | 243.43 | 41.57 |
| **CC-CUCB** | **237.00** | **48.00** |

### Statistical Evaluation

The Friedman test indicates statistically significant differences among the six methods:

- Friedman χ²(5) = 111.561
- p = 1.91668 × 10⁻²²

Pairwise Wilcoxon signed-rank comparisons with Holm correction indicate that CC-CUCB performs significantly better than Random Selection and UCB. Its difference from Epsilon-Greedy is not statistically significant. LinUCB and Contextual-TS achieve higher mean rewards than CC-CUCB in the current experimental configuration.

These findings demonstrate the feasibility of the proposed worker-specific contextual implementation without establishing its overall superiority.

## Evaluation Metrics

**Cumulative Reward:** Total reward accumulated through worker selections over the evaluation horizon.

**Cumulative Regret:** Difference between the task-wise hindsight oracle reward and the reward obtained by the evaluated algorithm.

**Confidence Intervals:** 95% confidence intervals are calculated from run-level outcomes.

**Statistical Tests:** Friedman and paired Wilcoxon signed-rank tests are used for comparative evaluation, with Holm correction applied to multiple pairwise comparisons.

## Reproducibility

The experimental design uses 30 stochastic runs with random seeds from 2026 to 2055.

For reproducibility:

1. Obtain the dataset from the cited source.
2. Preserve the original worker–task availability structure.
3. Apply the documented contextual feature construction and binary reward mapping.
4. Use the experimental parameters reported above.
5. Execute the implementation and collect run-level outcomes.
6. Recalculate cumulative reward, cumulative regret, confidence intervals, and statistical comparisons.

Refer to the scripts, notebooks, and result files included in this repository for the corresponding implementation and experimental outputs.

## Limitations

The evaluation uses a single fixed dataset extract and a 60-task horizon. The 30 stochastic runs vary task order and algorithmic randomness but do not resample the underlying population. The relevance labels are converted into binary rewards and are not independently adjudicated gold-standard outcomes.

Direct CUCB and C²UCB implementations, a separate CUCB ablation, and a corrected worker-group-size sensitivity experiment are not included in the current experimental execution. No theoretical or empirical sublinear-regret guarantee is claimed.

## Future Research

Future extensions will focus on:

- Implementing direct CUCB and C²UCB comparison methods.
- Conducting controlled ablation studies.
- Evaluating different worker-group sizes.
- Testing the framework on additional crowdsourcing datasets.
- Extending the evaluation horizon.
- Improving computational efficiency through optimized matrix updates.
- Developing a formal regret analysis.

## Citation

If you use this implementation in academic research, please cite the associated research article:


*After publication of the paper

## Repository

GitHub: https://github.com/sandeepbitmba/workerselection/

