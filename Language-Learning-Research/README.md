# Language Learning Research

## L2 motivation and perceived learning factors

How do university affiliation and language major status relate to the language learner people hope to become and the obligations they feel? A bilingual survey of 86 participants included 32 respondents from Hankuk University of Foreign Studies (HUFS) and 54 from other universities. The two grouping variables overlap, so the comparisons cannot isolate their independent effects.

[Read the paper (PDF, 27 pages)](paper/HUFS_L2_Research_Manuscript.pdf) · [View the analysis notebook](notebooks/L2_Motivation_Analysis.ipynb)

### Data availability

The questionnaire is included in Appendix I. Participants consented to academic research use. The consent form did not request permission to publish individual records. This repository shares aggregate findings and code that generates synthetic examples. The examples illustrate the methods but cannot reproduce the original estimates.

### Run the analysis

Open [L2_Motivation_Analysis.ipynb](notebooks/L2_Motivation_Analysis.ipynb) in Google Colab and select **Runtime → Run all**. The notebook generates 100 synthetic responses in memory. No file upload is needed. The demonstration produces different numbers from the study.

For a local run, use Python 3.11 in a virtual environment and run these commands from the project folder.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/L2_Motivation_Analysis.ipynb
```

| Tables | Analysis |
| --- | --- |
| 1–3 | Sample composition, Ideal and Ought-to L2 Self scores, and 13 importance ratings |
| 4–5 | Welch’s t-tests with 95% confidence intervals and Mann–Whitney U tests with rank-biserial correlations |
| 6 | Spearman correlations within HUFS with 9,999 two-sided permutations and pairwise deletion |

### Study results for Table 6

The following aggregates come from the original survey. Individual responses and consent records are private.

| Items | Valid pairs | Spearman ρ | Permutation p |
| --- | ---: | ---: | ---: |
| Expectations from others and obligation to improve | 32 | .260 | .1484 |
| Higher expectations relative to other universities and pressure to demonstrate ability | 31 | .379 | .0365 |
| Fear of negative evaluation and pressure to demonstrate ability | 31 | .561 | .0007 |
