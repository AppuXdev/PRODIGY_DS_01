# Task 1: Population Distribution Visualization

Visualizing the distribution of world population using World Bank data.

## Dataset
- **Source**: World Bank Open Data - Total Population (SP.POP.TOTL)
- **Link**: https://data.worldbank.org/indicator/SP.POP.TOTL
- **Coverage**: 1960-2023, 266 countries/regions
- **Cleaned**: Filtered to 211 sovereign countries for 2023

## Objective
Create a bar chart or histogram to visualize the distribution of a continuous variable as required by Task 1.

## Files
- `Task1_Population_Distribution.ipynb` - Jupyter notebook with analysis and plots
- `API_SP.POP.TOTL_DS2_en_csv_v2_58.csv` - Raw World Bank dataset

## Visualizations
1. **Bar Chart**: Top 15 countries by 2023 population
2. **Histogram**: Distribution of all 211 country populations with KDE curve

## Key Insights
- India (1.438B) surpassed China (1.410B) in 2023
- Highly right-skewed distribution: only 15 countries >100M
- Median population << Mean due to outliers
- 75% of countries have populations below 30M

## Tech Stack
`Python` `Pandas` `Matplotlib` `Seaborn` `Jupyter Notebook`

## How to Run
1. Clone repo
2. Install: `pip install pandas matplotlib seaborn jupyter`
3. Run notebook: `jupyter notebook
4. country.ipynb` or country.py
