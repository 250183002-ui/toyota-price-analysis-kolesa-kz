# toyota-price-analysis-kolesa-kz
# Toyota Price Analysis on Kolesa.kz

## Project Overview

This project analyzes Toyota car listings from Kolesa.kz to explore the factors influencing vehicle prices in Kazakhstan's secondary automotive market.

The project covers the full data analysis pipeline, including web scraping, data cleaning, exploratory data analysis, statistical hypothesis testing, machine learning, and interactive visualization in Power BI.

## Objectives

- Collect Toyota car listing data from Kolesa.kz.
- Explore the factors affecting car prices.
- Analyze relationships between price, mileage, production year, engine volume, and other vehicle characteristics.
- Perform statistical analysis and hypothesis testing.
- Build a machine learning model to predict car prices.
- Present key findings through a Power BI dashboard.

## Dataset

- **Source:** Kolesa.kz
- **Scope:** Toyota car listings in Kazakhstan
- **Records:** 10,000+ listings
- **Target variable:** Price (KZT)

The dataset includes vehicle model, price, production year, body type, engine volume, fuel type, gearbox, mileage, color, and condition.

## Methods & Tools

- Web Scraping — Requests, BeautifulSoup
- Data Cleaning & Preprocessing — Pandas, NumPy
- Exploratory Data Analysis (EDA)
- Statistical Analysis & Hypothesis Testing
- Machine Learning — Random Forest Regressor
- Data Visualization — Matplotlib, Seaborn
- Dashboard Development — Power BI

## Machine Learning

A Random Forest Regressor was used to predict Toyota car prices based on vehicle characteristics.

**Model R²: 0.85**

The model captured important relationships between vehicle specifications and market prices.

## Key Findings

- Production year and body type are important factors associated with car prices.
- Newer vehicles generally have higher prices.
- Mileage is associated with differences in vehicle value.
- Toyota models demonstrate different pricing patterns in the Kazakhstan secondary market.

## Project Files

- `toyota-price-analysis-kolesa-kz.ipynb` — data collection, cleaning, analysis, and modeling.
- `toyota-price-analysis-kolesa-kz_report.pdf` — detailed project report.
- `toyota-price-analysis-kolesa-kz_presentation.pdf` — project presentation.
- `toyota-price-analysis-kolesa-kz_dashboard.pbix` — Power BI dashboard.
- `toyota-price-analysis-kolesa-kz_dataset.csv` — dataset used for analysis.

## Limitations

The dataset reflects listings available at the time of collection rather than completed transactions. Predicted prices should therefore be interpreted as estimates of listing prices, not guaranteed market values.

## Author

Ayazhan Aitzhanova  
BS Statistics and Data Science Student  
Suleyman Demirel University
