# The Effects of Hometown Population on Marathon Performance

**DATA 5100: Foundations of Data Science, Final Project**
Kyle DeRosia, Rock Gignac, Jenna Lee

## Problem

Endurance performance depends heavily on aerobic fitness, which improves with regular physical activity, and people in urban areas are more likely to meet aerobic exercise recommendations than people in rural areas. That raises the question of whether where a runner comes from is linked to how fast they run. This project uses results from the 2017 Boston Marathon to test whether runners from larger hometowns finish faster than runners from smaller ones, and how any hometown effect compares with two well-known factors, age and gender.

**Research question:** Among U.S. finishers of the 2017 Boston Marathon, are hometown size (Small Town, Mid-Size City, Large City) and age associated with official finish time, after accounting for gender?

## Repository Contents

| Path | Description |
|---|---|
| `code/DATA5100_Final_Project_Notebook_FINAL.ipynb` | Full analysis notebook: data cleaning, merge with hometown population, exploratory analysis, statistical tests, multiple regression and conclusion |
| `code/build_hometown_population.py` | Script that builds `marathon_2017_hometown_population.csv` by matching each runner's hometown to a population (sources listed in the script and under References) |
| `data/marathon_results_2017.csv` | 2017 Boston Marathon results from Kaggle (26,410 runners): age, gender, hometown, checkpoint splits and official finish time |
| `data/marathon_2017_hometown_population.csv` | Hometown, population, size bucket and population source for each runner, joined to the results on `Bib` |
| `data/final_marathon_df.csv` | Final analysis dataset exported by the notebook: 20,611 U.S. runners with a matched hometown |
| `communications/FinalProjectPresentation.pdf` | Final presentation slide deck |
| `communications/DATA 5100 - Project Outline Final.pdf` | Project outline |
| `reports/DATA 5100 - Project Problem Statement.docx` | Project problem statement |
| `requirements.txt` | Python packages needed to run the notebook |
| `LICENSE` | MIT License |

## Data

**Race results:** the 2017 Boston Marathon results come from Kaggle and were originally published by the Boston Athletic Association.

**Hometown population:** each runner's city was matched to a population from GeoNames (cities with 1,000+ people), with 2010 Census ZIP-code populations used as a fallback and for New England towns, where GeoNames often lists the village rather than the town. Neighborhoods were rolled up to their city (e.g. Dorchester to Boston). Hometowns were grouped as:

- **Small Town:** under 10,000
- **Mid-Size City:** 10,000–99,999
- **Large City:** 100,000+

The analysis uses the 20,611 U.S. runners with a matched hometown.

## How to Run

**Analysis notebook:** open `code/DATA5100_Final_Project_Notebook_FINAL.ipynb` in Google Colab or Jupyter and run all cells. The notebook loads both CSVs straight from this repository's GitHub URLs, so no downloads are needed. To run from a local copy instead, change `url` and `pop_url` in the notebook to the paths of the two files in `data/`.

Required packages are listed in `requirements.txt` (all preinstalled in Colab): `pip install -r requirements.txt`

**Rebuilding the hometown population file (optional):** `marathon_2017_hometown_population.csv` is already in `data/`. To rebuild it, download the GeoNames and ZIP-code files listed at the top of `code/build_hometown_population.py`, set the paths in the script, and run `python build_hometown_population.py` from the `code/` folder.

## Methods

1. **Data cleaning:** removed unused columns, converted checkpoint times to durations and merged in hometown population
2. **Exploratory analysis:** pacing by country and finish time by hometown size
3. **Statistical tests:** ANOVA, Kruskal-Wallis and Tukey HSD (hometown size); correlation and age-group comparisons (age); Welch's t-test, Mann-Whitney U and Cohen's d (gender); a check for confounding by Massachusetts residence
4. **Multiple regression:** finish time on hometown size, age + age², gender and Massachusetts residence, with robust (HC3) standard errors

## Key Findings

- **Gender:** men finished about 25 minutes faster than women, holding other factors constant.
- **Age:** finish times were flat through the late 30s and then slowed steadily; runners 70+ averaged about 63 minutes slower than runners 18–34.
- **Hometown size:** the raw data showed an 11-minute gap between hometown groups, but most of it came from Massachusetts runners (many enter through charity or local programs without a qualifying time), who were overrepresented in Mid-Size Cities. After accounting for age, gender and Massachusetts residence, Large City runners were only about 2 minutes faster than Small Town runners, and hometown size explained about 0.1% of the variation in finish time.

**Conclusion:** age and gender are strongly associated with marathon finish time; hometown size is not, in any practical sense.

## Limitations

- Observational data: results show associations, not causes.
- Boston requires most runners to qualify, so results may not apply to other marathons.
- The data has no flag for charity entrants, so Massachusetts residence stands in for them.
- Hometown populations are mostly from around 2010, and population alone can't separate a suburb from a standalone city of the same size.

## References

**Data**
- Boston Marathon 2015–2017 results. Kaggle. https://www.kaggle.com/datasets/rojour/boston-results (originally from the Boston Athletic Association's official results)
- GeoNames geographical database (CC BY 4.0). https://www.geonames.org, accessed through the `all-the-cities` package: https://github.com/zeke/all-the-cities
- U.S. Census Bureau, 2010 Census ZIP Code Tabulation Area populations, accessed through the `uszipcode` package: https://github.com/MacHu-GWU/uszipcode-project

**Background literature**
- Abildso, C. G., Daily, S. M., Umstattd Meyer, M. R., Perry, C. K., & Eyler, A. (2023). Prevalence of meeting aerobic, muscle-strengthening, and combined physical activity guidelines during leisure time among adults, by rural-urban classification and region — United States, 2020. *Morbidity and Mortality Weekly Report, 72*(4). https://www.cdc.gov/mmwr/volumes/72/wr/mm7204a1.htm
- Nikolaidis, P. T., & Knechtle, B. (2023).
- Tao et al. (2024).

**Software**
- pandas, NumPy, Matplotlib, SciPy, statsmodels and scikit-learn (Python open-source libraries)
