# Ice Video Game Sales Analysis

## Overview
This project analyzes historical video game sales and review data to support Ice's 2017 advertising and campaign strategy. It uses a 2016 game sales dataset to explore platform performance, genre trends, regional markets, review impact, and hypothesis testing.

## Goals
- Inspect and clean game sales data
- Convert and standardize release year and score columns
- Analyze sales trends by year, platform, genre, and region
- Evaluate review scores and ESRB rating impact on sales
- Perform hypothesis tests on user score differences across platforms and genres
- Produce business insights for Ice's campaign planning

## Dataset
The notebook reads data from:
- `/datasets/games.csv`

The dataset contains video game titles, platforms, release years, genres, user/critic scores, sales by region, and ratings.

## Key Project Steps
1. Load and explore the dataset using `pandas`
2. Clean and prepare data:
   - normalize column names
   - convert `year_of_release` and `user_score` values
   - handle missing and `tbd` values
   - derive total sales and filter relevant years
3. Analyze sales trends:
   - game release counts by year
   - platform sales over time
   - top platforms and genres
   - regional performance for NA, EU, and JP
4. Review score analysis:
   - correlate user and critic scores with global sales
   - compare performance across platforms and genres
5. Hypothesis testing using `scipy`
6. Summarize findings and campaign recommendations

## Running the Notebook
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the notebook:
   - `Ice Video Game project.ipynb`
3. Run cells sequentially to reproduce the analysis and visualizations.

## Dependencies
The notebook uses the following Python libraries:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scipy`
- `jupyter`

## Notes
- The dataset path in the notebook is currently set to `/datasets/games.csv`.
- The analysis focuses on the 2012-2016 timeframe as the most relevant era for predicting 2017 results.
- Conclusions include platform and genre recommendations for Ice's marketing strategy.
