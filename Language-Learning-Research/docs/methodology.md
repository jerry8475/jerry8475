# Study design and analysis

[Overview](../README.md) · [Scoring guide](data_dictionary.md) · [Tables](../results/tables.md)

## Sample and research questions

A cross-sectional questionnaire in English and Korean collected 86 responses. Each participant contributes to both group comparisons. Language majors include respondents with a foreign-language-related double major.

| Question | Comparison | Evidence |
| --- | --- | --- |
| RQ1 | HUFS students and graduates vs. respondents from other universities | Tables 1–4 |
| RQ2 | Language majors vs. non-language majors across universities | Tables 1–3 and 5 |
| RQ3 | Relationships among institutional expectations, obligation and pressure within HUFS | Figure 1 and Table 6 |

## How the estimates were calculated

1. **Self-guides.** Average at least four valid answers per five-item scale. The paper reports internal consistency for complete cases. The demonstration covers the six tables. Welch’s independent-samples t-tests compare group means and give 95% confidence intervals for the differences. Reported differences use full precision before rounding.
2. **Learning factors.** Retain a separate denominator for each item. Tables 4B and 5B show the percentage rating each factor 4. Two-sided Mann–Whitney U tests use all four response levels, with tie and continuity corrections. Rank-biserial correlation is calculated as 2U/(n₁n₂) − 1, with positive values favoring the first group.
3. **HUFS items.** For Figure 1, divide responses of 4 or 5 by the number of valid ratings per item to get agreement. For Table 6, retain valid pairs, assign average ranks to ties and compute Spearman’s ρ. Shuffle the second rank vector 9,999 times using seed 20261125 in table order. The two-sided p-value equals (1 + the number of permutations at least as extreme in absolute value) / 10,000.

## Interpretation and scope

Only two language majors attended other universities, and only five HUFS respondents were non-language majors. Group differences cannot be attributed to either grouping variable alone. Interpret individual factor comparisons cautiously given the number of tests. The four-point scale left little room to distinguish highly rated factors. The survey did not measure learning gains or include interviews about how students experience pressure.

## Sources

The three comparison and rating charts use Tables 3, 4A and 5A. The stacked chart reproduces Figure 1 from the [paper](../paper/HUFS_L2_Research_Manuscript.pdf). The [notebook](../notebooks/L2_Motivation_Analysis.ipynb) generates fictional responses with seed 42. Its group counts, missingness and results differ from those in the paper.
