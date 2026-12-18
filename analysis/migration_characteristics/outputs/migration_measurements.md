# Migration measurements on the 594 open-source tasks

## Tokens and API calls

RepoFlow solved **97 more tasks** than SWE-agent across the [594-task benchmark](../../figures/outputs/data/full_594_accuracy_bar.csv). On the [41 tasks all five methods solved](pairwise_usage.csv), RepoFlow used **72.7% fewer tokens** (12,100,827 vs. 44,277,840) and **44.2% fewer API calls** (712 vs. 1,277) than SWE-agent.

Success rates cover all 594 tasks. Mean and median token and API call counts are per migration on the 41 tasks all five methods solved.

| Method | Successful migrations (594 tasks) | Mean tokens | Median tokens | Mean API calls | Median API calls |
|---|---:|---:|---:|---:|---:|
| RepoFlow | **372 (62.63%)** | 295,142.12 | 278,027 | 17.37 | 17 |
| SWE-agent | 275 (46.30%) | 1,079,947.32 | 957,492 | 31.15 | 28 |
| LLM-GT | 168 (28.28%) | **6,549.49** | 4,343 | **1.12** | **1** |
| MigrateLib | 160 (26.94%) | 6,568.80 | **4,120** | **1.12** | **1** |
| PIG | 79 (13.30%) | 7,810.85 | 5,528 | 2.88 | 2 |

## Testing, profiling and trace collection

Across all repository sizes, regression testing, dynamic profiling and trace collection together accounted for a median of **8.82%** of RepoFlow’s runtime over [372 successful migrations](profiling_runtime.csv) from 114 repository snapshots.
