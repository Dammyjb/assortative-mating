# Who Marries Whom? Assortative Mating and Household Inequality in the U.S., 1960–2023

**Question:** Do Americans marry people with the same education level, has that changed over 60 years, and does it make household income inequality worse?

**Data:** IPUMS USA Census microdata (1960, 1980, 2000) and the 2023 American Community Survey. Spouses are linked within each household, giving **365,659 opposite-sex married couples** with both spouses aged 25–54. All estimates use survey weights.

*Status: complete (Data Science guided self-learning project, Baylor University, Fall 2026).*

---

## Key findings

### 1. People marry within their education level far more than chance would predict, and the sorting moved to the top

| Year | Couples with the same education | Expected if spouses paired at random | Sorting beyond chance |
|---|---|---|---|
| 1960 | 57.1% | 35.1% | **+22.0 pts** |
| 1980 | 52.1% | 27.6% | **+24.5 pts** |
| 2000 | 54.1% | 29.1% | **+25.0 pts** |
| 2023 | 56.7% | 34.3% | **+22.5 pts** |

Sorting beyond chance rose from 1960 to 2000, then fell back by 2023 to about its 1960 level. What changed is where the matching happens. In 1960 it was mostly couples without a high school diploma marrying each other. In 2023 it is mostly college graduates marrying each other. Among couples with different education levels, the gap also flipped. In 1960 the husband was slightly more often the more educated spouse (22% of couples vs. 21%). In 2023 the wife is, by a wide margin (27% vs. 16%).

![Husband × wife education, 1960 vs. 2023](output/educ_heatmap_1960_2023.png)

![Education matching vs. random pairing](output/Matching_on_Educ.png)

### 2. Who marries whom went from lowering income inequality to raising it

| Year | Gini, actual couples | Gini, random pairing (average of 200 shuffles) | Effect of real pairing |
|---|---|---|---|
| 1960 | 0.314 | 0.319 | −0.004 (more equal) |
| 1980 | 0.299 | 0.304 | −0.005 (more equal) |
| 2000 | 0.385 | 0.376 | +0.010 (less equal) |
| 2023 | 0.405 | 0.387 | +0.018 (less equal) |

In 1960 and 1980, wives of lower-earning men were more likely to work, which helped poorer households catch up. By 2000 and 2023, high earners increasingly marry other high earners, stacking two large incomes in one household. The marriage effect is real but **small**: +0.018 against a total Gini increase of about 0.09 since 1960.

![Real minus random-pairing Gini by year](output/gini_diff_bar.png)

![Gini index: actual vs. random pairing](output/real_gini_vs_random.png)

---

## Method

1. **Spouse linking:** matched each person to their spouse's record within the same household (`YEAR` + `SERIAL` + `SPLOC`), kept one row per couple, and used the husband's person weight as the couple weight.
2. **Sample:** opposite-sex couples (same-sex couples are about 0.2% and appear only in recent years), both spouses 25–54, so most have finished school and haven't retired.
3. **Education:** grouped into four levels: less than high school, high school, some college, and college or more.
4. **Counterfactual "random marriage" market:** randomly reshuffled wives across husbands within each year, keeping each year's education and income distributions fixed. Comparing real couples to shuffled couples separates true sorting from the fact that some groups are simply large.
5. **Permutation tests:** repeated the shuffle 200 times per year for both education and income. In every year, the real value falls outside the full range of shuffled values.
6. **Inequality:** computed a weighted Gini index of household income (husband + wife). Negative incomes from business losses were bottom-coded to zero, the standard treatment for Gini calculations.

**Limitations:** the permutation tests capture randomness from the shuffle only, not sampling uncertainty in the survey. Incomes are in nominal dollars, which does not affect the Gini because the Gini only compares incomes within the same year. Results describe patterns, not causal effects.

## Files

| File | Contents |
|---|---|
| `marriage_analysis.ipynb` | Full analysis: cleaning, education tables, shuffles, Gini index |
| `marriage_analysis.html` | The same notebook with all outputs, viewable in any web browser (no Python needed) |
| `data/marriage_sample.csv` | Not on GitHub (IPUMS terms). The data used in the notebook: a random 10% of households from my IPUMS extract (1.3M rows, both spouses of every couple kept) |
| `output/` | Charts saved by the notebook |
| `DATA_DICTIONARY.md` | IPUMS variables and codes used |

## How to run the notebook

The notebook reads `data/marriage_sample.csv`. That file was included with my class submission but is not on GitHub (see the note on the data below). With the file in place, the only change needed is the file path in the first code cell, which points to the folder on my computer:

```python
data = pd.read_csv("/Users/ayode/Documents/assortative-mating/data/marriage_sample.csv")
```

Change that path to wherever `marriage_sample.csv` is saved on your computer. If the notebook is opened from inside this project folder, the short path works:

```python
data = pd.read_csv("data/marriage_sample.csv")
```

Chart paths (`output/...png`) are already relative to the project folder, so they don't need to change. Then run **Restart and Run All**. The two permutation tests (200 shuffles per year) take a few minutes.

**Packages:** pandas, NumPy, matplotlib, Jupyter.

**Note on the data:** IPUMS terms do not allow public redistribution, so the data is not posted here. It was shared only with my instructor for grading. A free extract with the variables in `DATA_DICTIONARY.md` can be requested at [usa.ipums.org](https://usa.ipums.org).

**Tools:** Python (pandas, NumPy, matplotlib) · Jupyter

**Interpretation:** the 1960–1980 pattern fits Gary Becker's theory of marriage and household specialization, where one spouse focuses on market work and the other on home production. The shift after 1980 is consistent with more dual-earner couples at the top of the education ladder.

**Inspired by:** Greenwood, Guner, Kocharkov & Santos (2014), "Marry Your Like: Assortative Mating and Income Inequality," *American Economic Review*.

**Data citation:** Steven Ruggles, Sarah Flood, Matthew Sobek, et al. *IPUMS USA*. Minneapolis, MN: IPUMS. https://doi.org/10.18128/D010.V15.0
