🚀 NEON KPI PRO

A futuristic business intelligence and machine learning dashboard built with Python + Streamlit.

Monitor business KPIs, forecast multiple metrics, simulate business scenarios, identify high-churn periods, and detect unusual KPI behaviour — all from one interactive command centre.

✨ Capabilities
- 📊 Executive overview: Revenue, active users, conversion, churn, uptime, trends and recent records.
- 🔮 Multi-metric forecasting: Forecast revenue, active users, conversion, churn and new users for 7–60 days. Compares Random Forest, Extra Trees, Gradient Boosting and Linear Regression using a chronological holdout.
  
- 🎛️ What-if simulator: Change business inputs and estimate revenue under a selected scenario.

- 🚨 Risk analytics: Classify high-churn periods and detect unusual KPI patterns with Isolation Forest.

- 🧠 Model lab: MAE, RMSE, R², feature importance and KPI correlation analysis.

- 📁 Data explorer: Upload compatible CSV files and export cleaned data, forecasts and anomaly reports.

🧰 Tech Stack
Python · Streamlit · Pandas · NumPy · Scikit-learn · Plotly

📂 Project Structure
NEON_KPI_PRO/
├── app.py
├── sample_kpi_data.csv
├── requirements.txt
└── README.md

▶️ Run locally
pip install -r requirements.txt
streamlit run app.py

Open http://localhost:8502 in your browser.

📊 Dataset
The included dataset contains 540 synthetic daily records with revenue, active/new users, conversion, churn, marketing spend, support tickets and uptime.

For CSV uploads, use these exact columns:

date, revenue, active_users, new_users, conversion_rate, churn_rate, marketing_spend, support_tickets, uptime_pct

Use at least 60 complete daily records for the demo models.

⚠️ Important
This is an educational portfolio project using synthetic data. Forecasts and scenario outputs are estimates, not guaranteed outcomes. The churn classifier predicts high-churn periods using a demo threshold (churn rate ≥ 3%); it does not predict individual customer churn. Validate models with representative real data before business use.

Built to turn KPI data into actionable-looking intelligence. ✨
