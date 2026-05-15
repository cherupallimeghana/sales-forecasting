# 📈 Sales Forecasting Dashboard — ARIMA Time-Series Model

> End-to-end ETL pipeline ingesting 3.2M e-commerce records, with ARIMA-based time-series forecasting achieving **MAPE of 4.2%** and a Tableau dashboard for regional sales analytics.

## 🔗 Live Demo
Open `index.html` in any browser — no server needed.

## 📸 Features
- **ETL Pipeline** — Extract from 3 sources → Data Wrangling → Transform → Load to dashboard
- **ARIMA Time-Series Model** — Seasonal ARIMA(2,1,2)(1,1,1)₁₂ for monthly forecasting
- **6-Month Forward Forecast** — with 95% confidence interval bands
- **Regional Revenue Breakdown** — North, South, East, West segmented analytics
- **Business Intelligence Dashboard** — KPIs, trends, regional performance
- **Interactive Filters** — Filter by region and product category

## 🛠️ Tech Stack
| Category | Tools |
|---|---|
| Language | Python 3.10 |
| ETL Pipeline | Pandas, SQLAlchemy, Apache Spark (basics) |
| Time-Series | Statsmodels (ARIMA, SARIMA), pmdarima (auto_arima) |
| Data Wrangling | Pandas, NumPy |
| Visualisation | Plotly, Tableau |
| Database | MySQL, BigQuery |
| Frontend | HTML, CSS, Chart.js |

## 📊 Dataset
- **Source**: 3 years of e-commerce sales data (2022–2024)
- **Size**: 3.2 million transactions
- **Granularity**: Daily → aggregated to monthly
- **Features**: Region, Product Category, Revenue, Units, Channel

## 🔄 ETL Pipeline Architecture
```
[Raw CSVs / DB] → Extract (Pandas/Spark)
                → Data Wrangling (null imputation, deduplication, outlier removal)
                → Transform (aggregation, encoding, normalisation)
                → Load (BigQuery/MySQL)
                → ARIMA Model Inference
                → Tableau/Power BI Dashboard
```

## 🧠 Model Details
| Parameter | Value |
|---|---|
| Model | SARIMA(2,1,2)(1,1,1)₁₂ |
| Selection Method | auto_arima (AIC minimisation) |
| Train Period | Jan 2022 – Jun 2024 |
| Test Period | Jul – Dec 2024 |
| MAPE | 4.2% |
| RMSE | ₹2.14 Lakhs |
| AIC Score | 1842.3 |

## 📁 Project Structure
```
sales-forecasting/
│
├── data/
│   ├── raw/              # Original CSVs
│   └── processed/        # Cleaned data
│
├── etl/
│   ├── extract.py        # Data extraction from multiple sources
│   ├── transform.py      # Cleaning, encoding, aggregation
│   └── load.py           # Push to BigQuery/MySQL
│
├── notebooks/
│   ├── 01_EDA.ipynb      # Exploratory Data Analysis
│   ├── 02_arima_model.ipynb  # Model building & evaluation
│   └── 03_forecasting.ipynb  # Forward forecasting
│
├── dashboard/
│   └── sales_forecast.twbx   # Tableau workbook
│
├── index.html            # Live interactive dashboard
├── requirements.txt
└── README.md
```

## 🚀 How to Run (Python)
```bash
git clone https://github.com/arjun-sharma/sales-forecasting
cd sales-forecasting
pip install -r requirements.txt

# Run ETL pipeline
python etl/extract.py
python etl/transform.py
python etl/load.py

# Run forecasting notebook
jupyter notebook notebooks/02_arima_model.ipynb
```

## 📌 Key Findings
- **West India** drives 29% of total revenue — highest regional contributor
- **Q4 (Oct–Dec)** shows consistent seasonal spike (~40% above baseline)
- ARIMA model outperforms Prophet on this dataset by 1.8% MAPE
- **Electronics** category has highest revenue volatility (σ = 12.4%)

## 🔑 ATS Keywords Covered
`ETL Pipelines` · `Data Wrangling` · `Predictive Analytics` · `Statistical Modelling` · `Time-Series Analysis` · `Apache Spark` · `BigQuery` · `SQL` · `Tableau` · `Business Intelligence` · `Pandas` · `NumPy` · `Python` · `Data Visualisation`

---
**Author**: Arjun Sharma | B.Tech CSE (Data Science) | arjun.sharma@gmail.com
