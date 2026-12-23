# Language learning, expectations and motivation

**Da Won Joo · Hankuk University of Foreign Studies (HUFS) · Research manuscript, 2026**

[한국어](README.ko.md) · [Paper (PDF, 27 pages)](paper/HUFS_L2_Research_Manuscript.pdf) · [Tables 1–6](results/tables.md) · [Open in Colab](https://colab.research.google.com/github/jerry8475/jerry8475/blob/main/Language-Learning-Research/notebooks/L2_Motivation_Analysis.ipynb)

Do students who sense high expectations for their language skills also feel pressure to prove themselves? Among 32 HUFS students and graduates, **31 perceived expectations of proficiency, while 15 felt pressure to demonstrate it**. The survey asked about these experiences separately.

![Distribution of agreement on six HUFS items. Agreement was 96.9% for perceived expectations and 46.9% for pressure to demonstrate proficiency.](figures/expectations.png)

*Figure 1 from the paper. Each bar uses valid ratings for that question, ranging from 30 to 32.*

Concern about negative evaluation was associated with greater pressure to demonstrate proficiency (Spearman ρ = .561, 31 pairs, permutation p = .0007). For expectations and obligation to improve, the evidence was less conclusive (ρ = .260, 32 pairs, p = .1484).

## Aspirations and obligations

The bilingual survey included 86 respondents. The **Ideal L2 Self** describes the language user a learner hopes to become. The **Ought-to L2 Self** reflects the abilities a learner feels expected to develop.

| Comparison | Ideal L2 Self | Ought-to L2 Self |
| --- | ---: | ---: |
| HUFS (32) vs. other universities (54) | −0.14 | +0.40 |
| Language majors (29) vs. other majors (57) | −0.13 | +0.50 |

Differences are first group minus second on a five-point scale. Group sizes show membership. Two respondents lacked valid Ideal L2 Self scores. The intervals below show more uncertainty about group differences in aspirations than in perceived obligations.

![HUFS minus other universities. Ideal −0.14, 95% CI −0.52 to 0.23. Ought-to +0.40, 0.03 to 0.76.](figures/affiliation.png)

![Language majors minus non-language majors. Ideal −0.13, 95% CI −0.53 to 0.27. Ought-to +0.50, 0.15 to 0.84.](figures/major.png)

**Interpretation matters.** Of the 29 language majors, 27 attended HUFS. These comparisons cannot isolate the independent contributions of university affiliation and major.

## What do learners value?

Motivation and interest tied with regular study and practice at 3.94 out of 4. The survey measured perceived importance. It did not measure how much each factor improved proficiency.

![Mean importance ratings for 13 factors, from 3.15 for social support to 3.94 for the two highest-rated factors.](figures/factors.png)

## Explore the analysis

[Methods](docs/methodology.md) · [Questionnaire](docs/questionnaire.md) · [Variable and scoring guide](docs/data_dictionary.md) · [Notebook](notebooks/L2_Motivation_Analysis.ipynb)

The charts and tables use study aggregates. Q36 covered academic research use and did not request permission to publish individual responses. The [Colab demo](https://colab.research.google.com/github/jerry8475/jerry8475/blob/main/Language-Learning-Research/notebooks/L2_Motivation_Analysis.ipynb) generates **100 synthetic records** in memory. Select **Runtime → Run all**. No upload is required. The demonstration illustrates the calculations and produces different estimates.

For local use, run these commands in a Python 3.11 virtual environment from the project folder.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/L2_Motivation_Analysis.ipynb
```
