# Statistical tests for the open-source benchmark

## Success rates (Fig. 3)

RepoFlow succeeded on 372 of the [594 tasks](data/full_594_accuracy_bar.csv). We paired [final outcomes](data/full_594_validation_details.csv) by task ID and used two-sided exact McNemar tests with Holm adjustment across four comparisons. Each row compares one baseline with RepoFlow. The lead equals the difference between the two “only” counts divided by 594 and multiplied by 100.

| Baseline | Both succeeded | RepoFlow only | Baseline only | Both failed | Lead (percentage points) | Holm-adjusted p |
|---|---:|---:|---:|---:|---:|---:|
| SWE-agent | 243 | 129 | 32 | 190 | 16.33 | 5.243 × 10⁻¹⁵ |
| LLM-GT | 154 | 218 | 14 | 208 | 34.34 | 6.227 × 10⁻⁴⁸ |
| MigrateLib | 148 | 224 | 12 | 210 | 35.69 | 2.691 × 10⁻⁵¹ |
| PIG | 75 | 297 | 4 | 218 | 49.33 | 6.672 × 10⁻⁸² |

RepoFlow’s success rate exceeded each baseline’s by **at least 16.33 percentage points**. All four differences remained **statistically significant** after Holm adjustment.

## Run-to-run stability (Fig. 6)

The [three runs](data/subset_150_variation_accuracy_bar.csv) succeeded on 94, 93 and 95 of the same 150 tasks (62.67%, 62.00% and 63.33%). All three [agreed](data/subset_150_variation_venn.csv) on 141 tasks (94%). They all succeeded on 90 and all failed on 51.

An exact conditional Cochran’s Q test found no significant difference in marginal success rates (Q = 0.667, p = 0.9131). Holding each task’s success count fixed, 17,973 of the 19,683 possible run assignments for the nine mixed outcomes yielded a Q statistic at least as large as the observed value.

RepoFlow performed consistently across the three runs despite LLM stochasticity. Success rates varied by just **1.33 percentage points**, and all three runs agreed on **94% of tasks**.
