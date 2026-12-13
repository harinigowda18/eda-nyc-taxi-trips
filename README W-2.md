# Exploratory Data Analysis of NYC Taxi Trips

**AI/ML Internship – Week 2** | Tools: Python, NumPy, Pandas, Matplotlib, Seaborn | Platform: Google Colab

## About the project
A Python-based Exploratory Data Analysis (EDA) project. It loads a real-world dataset, understands its structure, finds and fixes data quality problems, and uses visualisations to find patterns. The findings are summarised in an EDA report.

## Dataset
- **NYC taxi trips, March 2019**: 6,433 rows and 14 columns, from the public [seaborn-data](https://github.com/mwaskom/seaborn-data) repository (a sample of the NYC Taxi & Limousine Commission trip records).
- Numerical columns: passengers, distance, fare, tip, tolls, total.
- Categorical columns: color, payment, pickup_zone, dropoff_zone, pickup_borough, dropoff_borough.
- Date-time columns: pickup, dropoff.
- `nyc_taxi_original.csv` is the original data, `nyc_taxi_cleaned.csv` is the cleaned data (6,367 rows, 18 columns).

## What the notebook does
1. Load the data and understand its structure (shape, data types, summary statistics)
2. Identify missing values, duplicates and invalid values
3. Clean the data and justify every choice (rename columns, fix data types, handle missing values and duplicates, fix invalid values)
4. Detect outliers with the IQR method and box plots, and treat them by capping
5. Compare the dataset before and after cleaning
6. Univariate analysis: histograms, count plots, box plots
7. Bivariate and multivariate analysis: scatter plots, bar plots, correlation matrix, heatmaps
8. A markdown explanation below every visualisation, and a final summary of key findings

## Data cleaning summary
| Item | Before | After |
|---|---|---|
| Rows | 6,433 | 6,367 |
| Missing values | 186 | 0 |
| Duplicate rows | 0 | 0 |
| Trips with 0 passengers | 96 | 0 |
| Trips with 0 distance | 51 | 0 |
| Maximum fare ($) | 150.00 | 27.75 |

## Key findings
- Most trips are short (median about 1.7 miles, $9.50, 11 minutes); all distributions are right-skewed.
- 82.5% of pickups are in Manhattan and 85% of trips are by yellow taxis.
- Fare depends mainly on distance (correlation 0.96) and duration (0.94), not on the number of passengers.
- Queens and the Bronx have the highest average fares; Manhattan has the lowest.
- Tips are recorded only for card payments; green taxis have lower tips mainly because more of their trips are paid in cash.
- Demand peaks at 6 PM and on Fridays, and is lowest in the early morning.

## How to run
1. Open `EDA_NYC_Taxi_Analysis.ipynb` in Google Colab (File → Upload notebook).
2. Run all cells from top to bottom (Runtime → Run all). The dataset is loaded from the internet automatically, so no upload is needed.
3. The cleaned file `nyc_taxi_cleaned.csv` is downloaded at the end, and the charts are saved in the `figures` folder.

## Files
- `EDA_NYC_Taxi_Analysis.ipynb`
- `nyc_taxi_original.csv`
- `nyc_taxi_cleaned.csv`
- `EDA_Report.pdf`
- `README.md`
- Demo video
