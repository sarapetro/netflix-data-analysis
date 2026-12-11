<div align="center">
<img src="assets/portfolio-banner.svg" alt="Netflix — Beyond the Screen" width="100%">

**Understanding the evolution of streaming content.**

![Python](https://img.shields.io/badge/Python-5B2A86?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-BB2879?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-5B2A86?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-BB2879?style=for-the-badge)
![EDA](https://img.shields.io/badge/Exploratory_Data_Analysis-5B2A86?style=for-the-badge)

[Notebook](Project_2_One_page_one_finding_%28Netflix%29.ipynb) · [Project Poster](Poster_Netflix_.pdf) · [Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows) · [Original group project](https://github.com/NigelXheri/netflix-dataset-exploration-project)

</div>

---

## 01 / Research Question

How did Netflix's catalogue additions evolve, and when did the content mix change?

This collaborative data analytics project investigates the historical Netflix Movies and TV Shows dataset through data profiling, cleaning, exploratory visualizations and the evaluation of three predefined hypotheses.

The snapshot ends on **25 September 2021**. It describes historical catalogue entries and additions, not Netflix's present catalogue, audience behavior, or business strategy.

## 02 / Dataset

| Titles | Movies | TV shows |
| :---: | :---: | :---: |
| **8,807** | **6,131 (69.6%)** | **2,676 (30.4%)** |

Source: [Netflix Movies and TV Shows — Kaggle (shivamb)](https://www.kaggle.com/datasets/shivamb/netflix-shows).

## 03 / Analytical Workflow

```mermaid
flowchart TD
 A[Load and profile] --> B[Define three hypotheses]
 B --> C[Clean and validate]
 C --> D[Exploratory data analysis]
 D --> E[Compare historical periods]
 E --> F[Investigate data quality issues]
 F --> G[Findings and limitations]
 classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
 classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
 class A,B,C plum
 class D,E,F,G pink
```

The original data are preserved. Dates are parsed, whitespace is cleaned and multi-valued country and category fields are split for analysis. Comparisons use year of addition, rather than release year. The notebook retains all 8,807 unique titles and uses appropriate subsets for individual questions.

## 04 / Three Hypotheses

The notebook compares additions in **2017–2018** (2,837 titles) and **2019–2020** (3,895 titles). Shares rather than raw counts distinguish changes in mix from growth in additions.

| Hypothesis | 2017–2018 | 2019–2020 | Descriptive verdict |
| --- | ---: | ---: | --- |
| TV share increased | 26.8% | 30.5% | Supported |
| Non-US-only share increased | 60.0% | 53.6% | Not supported |
| Category mix changed | — | — | Supported |

The verdicts describe observed differences; they are not formal statistical significance tests.

### H1 / Movies versus TV shows

The TV share increased by 3.7 percentage points between comparison windows, although the yearly trend was not monotonic.

<div align="center"><img src="assets/hypothesis-35.png" width="90%" alt="Original notebook figure for TV share comparison"></div>

### H2 / International content

Among titles with known production countries, the non-US-only share fell by 6.4 percentage points. The denominators are 2,653 and 3,629 respectively; 450 titles with missing country information are excluded from this comparison.

<div align="center"><img src="assets/hypothesis-37.png" width="90%" alt="Original notebook international content analysis"></div>

### H3 / Content categories

| Category | 2017–2018 | 2019–2020 |
| --- | ---: | ---: |
| International Movies | 37.5% | 30.4% |
| Documentaries | 13.1% | 7.9% |
| Comedies | 16.7% | 21.5% |
| Children & Family Movies | 5.7% | 8.1% |
| Romantic Movies | 6.0% | 8.3% |
| Dramas | 29.0% | 28.2% |

<div align="center"><img src="assets/hypothesis-39.png" width="90%" alt="Original notebook category comparison"></div>

Tags can overlap within one title. They do not independently establish licensing or commissioning decisions.

## 05 / Data Quality Matters

| Issue | Evidence | Analytical implication |
| --- | --- | --- |
| Release year is not addition year | 412 titles predate Netflix's founding | Use addition dates to examine catalogue additions |
| Misplaced duration values | 3 records contain minutes in the rating column | Validate column contents before analysis |
| Structural missingness | Director missing for 91.4% of TV shows vs 3.1% of movies | Avoid treating director-based analysis as representative of the whole catalogue |

## 06 / Key Finding

The notebook identifies a change around 2018–2019. Recorded annual additions peaked in 2019 at 2,016 titles. Later additions had a higher TV share and a higher US-linked share, while international-movie and documentary tags lost share relative to comedies and family movies.

The data support a historical change in the observed mix of additions. They cannot establish Netflix's full corporate strategy, what subscribers watched, which titles were removed, or whether titles were Netflix Originals.

## 07 / Project Poster

<div align="center">
<a href="Poster_Netflix_.pdf"><img src="poster.jpeg" alt="Original Netflix project poster" width="90%"></a>
<p><em>Original collaborative research poster — click to open the PDF.</em></p>
</div>

## 08 / Explore and Reproduce

Open the [executed notebook](Project_2_One_page_one_finding_%28Netflix%29.ipynb) to inspect the code and saved figures.

To rerun locally, download `netflix_titles.csv` from the linked Kaggle dataset and place it beside the notebook.

```bash
python -m pip install pandas numpy matplotlib jupyterlab
jupyter lab
```

The original CSV is not included in this repository. The analysis has not been rerun for this portfolio copy.

## 09 / Research Limitations

- The snapshot ends on September 25, 2021; 2021 is partial.
- Additions do not reconstruct the catalogue available in each historical year, because removals are missing.
- Country metadata is incomplete and category tags can mix geography and genre.
- The dataset does not reliably identify Netflix Originals.
- No viewing hours, revenue or production spending are available.

---

## 10 / Project Authors

**Isela Zhuga · Nigel Xherimeja · Sara Petro**

Collaborative Netflix catalogue analysis. This repository is a personal portfolio copy of the [original group project](https://github.com/NigelXheri/netflix-dataset-exploration-project). The original notebook and poster are preserved.

<div align="center">

### BEYOND THE SCREEN

*Turning catalogue data into meaningful insights.*

**Portfolio by Sara Petro**

</div>
