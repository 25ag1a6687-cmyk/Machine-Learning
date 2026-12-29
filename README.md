# Machine-Learning
NEON KPI INTELLIGENCE
Futuristic Machine Learning KPI Dashboard using Streamlit
NEON KPI INTELLIGENCE is an interactive business intelligence dashboard built with Python, Streamlit, and Machine Learning. It uses a futuristic neon-style interface to monitor key performance indicators (KPIs), visualize business trends, and estimate revenue using a Random Forest Regression model.
Project type: Machine Learning / Data Analytics
Interface: Streamlit
Dataset: Synthetic sample business KPI data

1. Project Overview
Businesses use Key Performance Indicators (KPIs) to understand how well their operations are performing. This project demonstrates how machine learning can support KPI analysis by learning relationships between business metrics and revenue.

The dashboard provides:
- A futuristic dark interface with neon-inspired styling.
- KPI cards for revenue, active users, conversion rate, and platform uptime.
- Interactive charts to explore business performance.
- A Random Forest model that estimates revenue from selected KPI signals.
- A scenario simulator that lets users change KPI values and view the model's estimated revenue.
- Feature-importance and correlation visualizations.
- CSV upload support for compatible datasets.
2. Objectives
1. Build an interactive KPI dashboard using Streamlit.
2. Generate and analyse sample business performance data.
3. Apply a supervised machine learning regression algorithm.
4. Predict estimated revenue using business KPI inputs.
5. Display trends and model insights through interactive visualizations.
6. Provide an interface that makes KPI information easier to explore.
3. Technologies Used
Technology	Purpose
Python	Main programming language
Streamlit	Interactive web dashboard
Pandas	Data loading and manipulation
NumPy	Numerical operations
Scikit-learn	Machine learning model and evaluation
Random Forest Regressor	Revenue estimation
Plotly	Interactive charts and visualizations
4. Project Structure
NEON_KPI_ML_Dashboard/
│
├── app.py                 # Main Streamlit application
├── sample_kpi_data.csv    # Synthetic sample KPI dataset
├── requirements.txt       # Required Python packages
└── README.md              # Project documentation
5. Dataset Description
The project includes a synthetic dataset named sample_kpi_data.csv, containing 420 daily sample records.
Column	Description
date	Date of the observation
revenue	Daily business revenue
active_users	Number of active users
new_users	Number of newly acquired users
conversion_rate	Percentage of users converting
churn_rate	Percentage of users leaving
marketing_spend	Marketing expenditure
support_tickets	Number of customer support tickets
uptime_pct	Platform uptime percentage
The dataset is generated for demonstration and educational purposes. It does not represent a real company's performance.
6. Machine Learning Methodology
Algorithm: Random Forest Regression
Random Forest Regression is a supervised machine learning algorithm that combines predictions from multiple decision trees to estimate a continuous numerical value.

In this project:
- Target variable: revenue
- Input features: active_users, new_users, conversion_rate, churn_rate, marketing_spend, support_tickets, and uptime_pct.
- Training approach: The data is split chronologically: the first 80% is used for training and the latest 20% for testing.
- Evaluation metrics: Mean Absolute Error (MAE) and R-squared (R²).
The model is trained when the Streamlit application runs. Its predictions are estimates based on the supplied dataset and should not be treated as guaranteed future revenue.
7. Dashboard Modules
A. Performance Dashboard
Displays the latest KPI values and visualizes revenue, conversion rate, and churn rate trends.
B. ML Forecast Lab
Displays model evaluation metrics, allows users to adjust KPI inputs, and estimates revenue for the selected scenario. It also displays feature importance.
C. Signal Diagnostics
Displays a correlation heatmap to help explore relationships between revenue and the other KPI signals.
D. CSV Upload
Allows users to upload their own CSV file. The file must contain all required dataset columns and at least 30 complete rows.
8. Installation and Execution
Requirements
- Python 3.10 or newer
- Internet connection for installing Python packages
- A web browser
Step 1: Extract the project
Extract the downloaded ZIP file into a folder.
Step 2: Open the project folder
Open Command Prompt or the terminal inside the extracted project directory.
Step 3: Install dependencies
pip install -r requirements.txt
Step 4: Run the application
streamlit run app.py
Step 5: Open the dashboard
Streamlit normally opens the dashboard automatically. If it does not, open:
http://localhost:8501
9. Sample Output
When the application starts, the dashboard displays:
- Revenue, active users, conversion rate, and platform uptime.
- Interactive business performance charts.
- Model MAE and R² evaluation values.
- Estimated revenue for a user-selected KPI scenario.
- Feature-importance and correlation charts.
The displayed values depend on the dataset loaded by the application.
10. Advantages
- Easy-to-use interactive dashboard.
- Combines KPI monitoring and machine learning.
- Supports scenario-based revenue estimation.
- Visualizes business data in an understandable format.
- Can be adapted to other business datasets with the required columns.
11. Limitations and Future Scope
Current limitations
- The included data is synthetic, not real business data.
- Model quality depends on the quality and quantity of the uploaded data.
- Correlation does not prove causation.
- The model's scenario estimates are not guaranteed business outcomes.
Future enhancements
- Connect the dashboard to a live database.
- Add user authentication and role-based access.
- Add more machine learning models for comparison.
- Include anomaly detection and automated KPI alerts.
- Add time-series forecasting for future KPI trends.
- Deploy the dashboard to a cloud hosting platform.
12. Conclusion
NEON KPI INTELLIGENCE demonstrates how machine learning and interactive data visualization can be combined to analyse business performance. The project uses a Random Forest Regression model to estimate revenue from selected KPI signals and presents the results through a futuristic Streamlit dashboard.

It provides a foundation for developing more advanced, data-driven business intelligence systems.
