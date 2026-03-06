# AI-Driven Restaurant Analytics System

Python-based analytics for restaurant performance and customer demand patterns. Includes data preprocessing pipelines, predictive demand forecasting (scikit-learn), and structured analysis with visualizations (Matplotlib, Seaborn). Raw data is converted into actionable business insights.

**Tech stack:** Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

## What this project does

- Loads and cleans restaurant dataset (orders, revenue, date, day of week, special events).
- Evaluates restaurant performance: total orders, revenue, average order value.
- Analyzes demand patterns: by day of week and special events.
- Preprocessing pipeline: deduplication, sorting, derived features (e.g. revenue per order).
- Predictive model: Random Forest regressor for daily order volume (demand forecasting).
- Visualizations: performance bars, demand by day, time series, predicted vs actual.

## Project structure

```
RestaurantAnalytics/
  data/
    sample_restaurant_data.csv   # Sample dataset
  notebooks/
    restaurant_analytics.ipynb   # Full analysis and model
  requirements.txt
  README.md
```

## How to run

```bash
cd RestaurantAnalytics
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/restaurant_analytics.ipynb` and run all cells. The notebook uses the sample data in `data/sample_restaurant_data.csv`.

## Pushing to GitHub

1. Move the project out of any parent repo (e.g. out of AIPoweredDashboard) so it stands alone:
   ```bash
   mv /Users/deekshasatish/AIPoweredDashboard/RestaurantAnalytics /Users/deekshasatish/RestaurantAnalytics
   ```

2. Create a new repository on GitHub (e.g. `RestaurantAnalytics` or `AI-Restaurant-Analytics`). Do not add a README.

3. From the project folder:
   ```bash
   cd /Users/deekshasatish/RestaurantAnalytics
   git init
   git add .
   git commit -m "Initial commit: AI-Driven Restaurant Analytics System"
   git remote add origin https://github.com/deekshaasatish/RestaurantAnalytics.git
   git branch -M main
   git push -u origin main
   ```
   Replace `RestaurantAnalytics` in the URL with your actual repo name. Use a Personal Access Token as password if prompted.

## License

MIT
