# Ablation sample characteristics

We selected 150 of the [594 tasks](../../../results/migration_run_results_20260624/full_594/repoflow_gpt56_luna_high/results.jsonl) without replacement or stratification using `random.Random(42).sample(sorted(task_ids), 150)` in Python 3.12. The [sampled task IDs](../../../results/migration_run_results_20260624/seed42_150/repoflow_gpt56_luna_high_full/results.jsonl) identify the repository snapshot and directed library pair.

| Grouping | Full benchmark | Sample | Central 95% reference range | Raw p | Holm-adjusted p |
|---|---:|---:|---:|---:|---:|
| Repository snapshots | 151 | 90 | 85–100 | 0.0721 | 0.1442 |
| Directed library pairs | 48 | 35 | 31–40 | 0.4473 | 0.4473 |

The sample covered 90 repository snapshots and 35 directed library pairs, both within the 95% reference ranges for random samples of the same size. We found **no statistically significant imbalance** in either distribution relative to the full benchmark.

We selected these two characteristics for a follow-up analysis after a broader balance check. Holm’s correction applies to the two comparisons shown here.

The reference ranges count distinct groups in 100,000 samples of 150 tasks drawn without replacement. To reproduce the draws, use the [task list](ablation_characteristics.csv) in case-ID order, initialize `rng = random.Random(20261216)` once and repeat `rng.sample(range(594), 150)`. The `sampled` column marks the original sample with 1.

We compared group frequencies in each sample with the full benchmark using total variation distance. The observed distance was matched or exceeded in 7,210 draws for repository snapshots and 44,728 for library pairs. Each raw p-value equals (count + 1) / 100,001.
