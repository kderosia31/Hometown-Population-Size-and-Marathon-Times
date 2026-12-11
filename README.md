# The Effects of Hometown Population on Marathon Performance

**DATA 5100: Foundations of Data Science, Final Project**
Kyle DeRosia, Rock Gignac, Jenna Lee

## Research Question

Among U.S. finishers of the 2017 Boston Marathon, are hometown size (Small Town, Mid-Size City, Large City) and age associated with official finish time, after accounting for gender?

## Data

| File | Description |
|---|---|
| `data/marathon_results_2017.csv` | 2017 Boston Marathon results from Kaggle (26,410 runners): age, gender, hometown, checkpoint splits and official finish time |
| `data/marathon_2017_hometown_population.csv` | Hometown population and size group for each runner, joined to the results on `Bib` |

**Hometown population:** each runner's city was matched to a population from GeoNames (cities with 1,000+ people), with 2010 Census ZIP-code populations used as a fallback and for New England towns. Hometowns were grouped as:

- **Small Town:** under 10,000
- **Mid-Size City:** 10,000–99,999
- **Large City:** 100,000+

The analysis uses the 20,611 U.S. runners with a matched hometown.

## How to Run

Open `DATA5100_Final_Project_Notebook.ipynb` in Google Colab or Jupyter and run all cells. The notebook loads both CSVs straight from this repository, so no downloads are needed.

Required packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `statsmodels`, `scikit-learn` (all preinstalled in Colab).

## Methods

1. **Data cleaning:** removed unused columns, converted checkpoint times to durations and merged in hometown population
2. **Exploratory analysis:** pacing by country and finish time by hometown size
3. **Statistical tests:** ANOVA, Kruskal-Wallis and Tukey HSD (hometown size); correlation and age-group comparisons (age); Welch's t-test and Cohen's d (gender); a check for confounding by Massachusetts residence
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
