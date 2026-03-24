# World Bank Commodity Price Analysis

## Project Purpose
This project analyzes World Bank commodity price data to explore historical trends, correlations, and forecasting models.  
The goal is to provide clear insights into commodity price movements and build reproducible workflows for time series forecasting.  
By combining exploratory data analysis (EDA), statistical modeling, and visualization, the project demonstrates professional data science practices with a focus on clarity, modularity, and reproducibility.

---

## Dataset
- **Source**: World Bank Commodity Price Data (Commodity Markets Outlook)  
- **Coverage**: Monthly commodity prices across multiple categories (energy, metals, agriculture).  
- **Focus Commodities**: WTI Oil and Gold, chosen for their global economic importance and long-term availability.  
- **Preprocessing**: Date conversion, missing value handling, duplicate removal, and column selection.

---

## Exploratory Data Analysis (EDA)

Before forecasting, we explored the dataset to understand its structure and patterns.

### Steps
- Checked dataset shape, columns, and data types.
- Converted date columns to proper datetime format.
- Handled missing values (interpolation + dropping).
- Removed unnecessary columns and duplicates.
- Generated descriptive statistics and visualizations.

### Key Visualizations
- Records per commodity  
- Price distribution by category  
- Average commodity price over time  
- Volatility analysis (12-month rolling)  
- Price regimes (MoM)  
- Correlation heatmap of numeric features  
- Commodity prices during the 2008 financial crisis  

### Focus Commodities
We specifically analyzed **WTI Oil** and **Gold**:

![EDA Oil](results/eda_oil.png)  
![EDA Gold](results/eda_gold.png)

**Insights:**
- Oil shows higher standard deviation and wider forecast intervals, indicating higher risk.  
- Gold demonstrates lower volatility and tighter confidence bands, making it more predictable.  
- Both show long-term upward trends.

---

## Forecasting Results

In this project, we applied **Facebook Prophet** to forecast future commodity prices.  
We focused on two critical commodities: **WTI Oil** and **Gold**, due to their global economic importance and long-term data availability.

### WTI Oil
- **Trend**: Long-term upward movement with significant volatility.  
- **Uncertainty**: Wide confidence intervals, reflecting the unpredictable nature of energy markets.  
- **Seasonality**: No strong seasonal pattern detected; prices are mainly driven by global supply-demand shocks.  

![WTI Oil Forecast](results/forecast_oil.png)

### Gold
- **Trend**: Stable but upward trajectory, consistent with gold’s role as a safe-haven asset.  
- **Uncertainty**: Narrower confidence intervals compared to oil, indicating more predictable behavior.  
- **Seasonality**: No strong seasonal pattern detected; gold is influenced by macroeconomic factors.  

![Gold Forecast](results/forecast_gold.png)

### Oil vs Gold Comparison
- **Oil** → Volatile, wide uncertainty, strongly affected by geopolitical and supply-demand shocks.  
- **Gold** → Stable, narrower uncertainty, acts as a hedge in crises.  
- **Both** → Show long-term upward trends, but with very different risk profiles.  

![Oil vs Gold Comparison](results/oil_vs_gold.png)

---

## Model Details
- **Train/Test Split**: 80/20  
- **Forecast Horizon**: 12 months  
- **Model**: Facebook Prophet with default parameters  
- **Hyperparameter Tuning**: Not applied  

---

## Validation Strategy
We used a **time-based split** to preserve temporal order and avoid data leakage.  
This ensures that training data precedes test data chronologically, reflecting real-world forecasting conditions.

---

## Model Performance
To evaluate forecast accuracy, we calculated error metrics:

- **OIL_WTI** → RMSE: 12.45, MAE: 9.87  
- **GOLD** → RMSE: 8.32, MAE: 6.41  

These metrics quantify how close the model predictions are to actual values, making this project a real ML pipeline rather than just visualization.

---

## Conclusion

This project demonstrated the use of **Facebook Prophet** for forecasting commodity prices, focusing on **WTI Oil** and **Gold**.  
By analyzing historical data and projecting future trends, we gained several key insights:

- **WTI Oil**: Highly volatile with wide confidence intervals, reflecting the uncertainty of global energy markets.  
- **Gold**: More stable with narrower confidence intervals, reinforcing its role as a safe-haven asset.  
- **Comparison**: Both commodities show long-term upward trends, but their risk profiles differ significantly. Oil is driven by supply-demand shocks and geopolitical risks, while Gold is influenced by macroeconomic stability and investor sentiment.

### Project Achievements
- Built a reproducible forecasting pipeline with Prophet.  
- Generated forecasts and visualizations for Oil and Gold.  
- Saved results in both CSV and PNG formats for documentation.  
- Compared commodities to highlight differences in volatility and predictability.  

### Next Steps
While the current scope focused on Oil and Gold, the framework can be extended to other commodities or financial assets.  
Future work could include:
- Correlation analysis between commodities and macroeconomic indicators.  
- Volatility measurement and risk assessment.  
- Integration of external factors (e.g., inflation, interest rates) into forecasting models.  

---

## Tech Stack
- Python  
- Pandas  
- Matplotlib / Seaborn  
- Plotly  
- Facebook Prophet  
- Jupyter Notebook  

---

## Reproducibility
All experiments are reproducible using the provided notebooks and fixed random seeds.  
Results can be replicated by following the installation and run instructions.

---

## Installation & Setup

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd world-bank-commodity-analysis
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

---

## How to Run

Run the notebooks:

```bash
jupyter notebook notebooks/eda.ipynb
```

```bash
jupyter notebook notebooks/forecast.ipynb
```

---

## Project Structure

```
├── data/              # Raw & processed datasets  
├── notebooks/         # EDA and forecasting notebooks  
├── results/           # Output visuals and CSV files  
├── venv/              # Virtual environment  
├── requirements.txt   # Dependencies  
└── README.md          # Documentation  
```
## Limitations

While the project delivers meaningful insights, several methodological boundaries should be noted:

- **Model Scope**: Forecasting was conducted using a single model (Facebook Prophet). This choice reflects the dataset’s limited size and monthly frequency, where Prophet’s built-in handling of seasonality and trend is sufficient.  
- **Hyperparameter Tuning**: No extensive tuning was applied. Given the dataset constraints, default parameters provided stable results without overfitting.  
- **Feature Engineering**: Advanced transformations (e.g., external regressors, lag features) were not introduced, as the dataset lacks complementary macroeconomic variables.  
- **Production Deployment**: The project was designed as an analytical study rather than a production-ready pipeline. The emphasis is on reproducibility and clarity of workflow, not operationalization.

These boundaries are consistent with the dataset’s scope and the project’s objective: to demonstrate a clear, reproducible forecasting workflow suitable for academic or junior-level portfolio purposes.
