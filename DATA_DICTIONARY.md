# Data Dictionary

**Data:** IPUMS USA. Census 1960 (1%), 1980 (5%), 2000 (5%), and the 2023 American Community Survey (1-year).
**Who's included:** only people who are married with their spouse living in the same household (`MARST` = 1).

## Files

| File | What it is |
|---|---|
| `data/marriage_sample.csv` | **My working file.** A random 10% of households from the full extract (1.3M rows). Both spouses of every couple are kept. Raw, not cleaned. |
| `data/usa_00001.csv.gz` | The full IPUMS extract (13M rows, compressed). |
| `marriage_analysis.ipynb` | My analysis notebook. |
## Variables in `marriage_sample.csv`

Each row is **one married person**. Columns ending in `_SP` describe **that person's spouse**.

| Variable | Full name | What it means / codes |
|---|---|---|
| `YEAR` | Census year | 1960, 1980, 2000, 2023 |
| `SERIAL` | Household serial number | ID for the household. Both spouses share the same `SERIAL` (within a year). |
| `PERNUM` | Person number in household | 1, 2, 3… numbers each person within their household |
| `PERWT` | Person weight | How many people in the U.S. population this person represents. Use it to make numbers represent the country. |
| `STATEFIP` | State (FIPS code) | e.g. 24 = Maryland, 48 = Texas |
| `SPLOC` | Spouse's location in household | The `PERNUM` of this person's spouse |
| `RELATE` | Relationship to household head | 1 = head of household, 2 = spouse of head, 3 = child, 4 = child-in-law, 5 = parent, 6 = parent-in-law, 7 = sibling, 8 = sibling-in-law, 9 = grandchild, 10 = other relative, 11 = partner/friend/visitor, 12 = other non-relative |
| `SEX` | Sex | 1 = male, 2 = female |
| `AGE` | Age | In years |
| `MARST` | Marital status | 1 = married, spouse present (everyone in this file) |
| `RACE` | Race | 1 = White, 2 = Black, 3 = American Indian/Alaska Native, 4 = Chinese, 5 = Japanese, 6 = Other Asian or Pacific Islander, 7 = Other race, 8 = Two major races, 9 = Three or more major races |
| `EDUC` | Educational attainment | See table below |
| `INCTOT` | Total personal income | Last year's income from all sources, in dollars **of that year** (not adjusted for inflation). Can be **negative** (business/farm losses). **9999999 = N/A**, not a real income. |
| `AGE_SP` | Spouse's age | Same as `AGE`, for the spouse |
| `RACE_SP` | Spouse's race | Same codes as `RACE` |
| `EDUC_SP` | Spouse's education | Same codes as `EDUC` |
| `INCTOT_SP` | Spouse's total personal income | Same as `INCTOT`, for the spouse |

### `EDUC` codes

| Code | Meaning |
|---|---|
| 0 | N/A or no schooling |
| 1 | Nursery school to grade 4 |
| 2 | Grade 5, 6, 7, or 8 |
| 3 | Grade 9 |
| 4 | Grade 10 |
| 5 | Grade 11 |
| 6 | Grade 12 (includes high school diploma or GED) |
| 7 | 1 year of college |
| 8 | 2 years of college |
| 9 | 3 years of college |
| 10 | 4 years of college |
| 11 | 5+ years of college |

## Citation

Steven Ruggles, Sarah Flood, Matthew Sobek, et al. *IPUMS USA*. Minneapolis, MN: IPUMS. https://doi.org/10.18128/D010.V15.0

(Check the IPUMS website for the exact current version to cite. The official codebook can be downloaded from the extract page.)
