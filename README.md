# 📊 AI & Data Science Job Market Forecasting using Machine Learning

This project forecasts global trends in the AI and Data Science job market using machine learning. It analyses historical job postings data to predict future job demand and salary growth — helping students, professionals, and organisations make better-informed decisions.

A key challenge: there's no "future-labelled" data to train on. This project solves that by engineering custom growth-based target variables instead of predicting static values directly.

---

## 🎯 Objective

Forecast AI and Data Science job market trends by modelling demand and salary growth, and identify high-opportunity roles through a combined **Opportunity Index**.

---

## 💡 Key Contribution (Novelty)

Instead of predicting static values, this project introduces three engineered targets:

- **Demand Growth (Y₁)** — year-over-year change in job demand
- **Salary Growth (Y₂)** — year-over-year change in salary
- **Opportunity Index** — a combined metric capturing overall market potential

This transformation enables supervised learning even without predefined future targets.

---

## 🔄 Methodology

**Data Preparation**
Multi-year job postings dataset including job title, country, salary, experience, and year.

**Feature Engineering**
Built a panel dataset (role, country, year) with lag features to capture temporal trends.

**Target Variable Creation**
Demand Growth (Y₁), Salary Growth (Y₂), and Opportunity Index.

**Model Training**
Linear Regression, Random Forest, XGBoost, and a Naive Baseline for comparison.

**Evaluation**
Train: 2020–2025 | Test: 2026 | Metrics: RMSE, MAE, R²

**Forecasting**
Final predictions generated for 2027.

---

## 📁 Project Structure

```
AI-Data-Science-Job-Market-Forecasting/
│
├── data/
│   └── ai_jobs.csv                  # Raw job postings dataset
│
├── notebooks/
│   └── Project.ipynb                # Full analysis & modelling notebook
│
├── results/
│   ├── salary_model_results.csv
│   ├── opportunity_model_results.csv
│   └── top_opportunities_2026.csv
│
├── images/                          # Visualisations (see below)
│
├── report/
│   ├── 24303399_ShreyashGhute_TABA.pdf
│   └── 24303399_ShreyashGhute_DM_TABA.pptx
│
├── requirements.txt
└── README.md
```

---

## 📊 Models Used

| Model | Purpose |
|---|---|
| Naive Baseline | Reference benchmark |
| Linear Regression | Primary model (best performance) |
| Random Forest | Non-linear modelling |
| XGBoost | Advanced boosting model |

---

## 📈 Evaluation Metrics

Models were evaluated using **RMSE**, **MAE**, and **R² Score** to assess both accuracy and interpretability.

---

## 📊 Visualisations

**Job postings over time**
![Job Postings by Year](images/job_postings_by_year.png)

**Job postings by title**
![Job Postings by Title](images/job_postings_by_title.png)

**Average salary per year**
![Average Salary per Year](images/average_salary_per_year.png)

**Average salary by job title**
![Average Salary by Job Title](images/avg_salary_by_job_title.png)

**Feature correlation heatmap**
![Correlation Heatmap](images/correlation_heatmap.png)

**Actual vs predicted Opportunity Index (2026 validation)**
![Actual vs Predicted Opportunity Index](images/actual_vs_predicted_opportunity_index.png)

**2027 forecast**
![Prediction 2027](images/prediction_2027.png)

**Predicted salaries 2027**
![Predicted Salaries 2027](images/predicted_salaries_2027.png)

**Top predicted opportunity roles**
![Top Predicted Jobs](images/top_predicted_jobs.png)

---

## 📉 Validation

The model was validated on 2026 data, which was not used during training. Actual vs. predicted plots showed strong alignment, supporting the model's ability to generalise to unseen data.

---

## 🔮 Forecasting (2027)

Using the trained model, the project predicts job demand and salary trends for 2027, identifies top role-country combinations, and observes stable, realistic growth patterns.

---

## 📊 Key Insights

- Demand and salary do not always move together
- Growth-based modelling improves forecasting capability over static-value prediction
- Linear models performed competitively with strong feature engineering
- The Opportunity Index provides a balanced view of market potential across roles

---

## 🔮 Future Improvements

- Incorporate NLP for skill-based analysis
- Use dedicated time-series models (e.g. SARIMA)
- Expand the dataset with more countries and roles
- Integrate real-time job market data

---

## ⚙️ Setup

```bash
pip install -r requirements.txt
```

Then open `notebooks/Project.ipynb` to run the full analysis.

---

## 👤 Author

**Shreyash Ghute**
MSc Data Analytics, National College of Ireland
www.linkedin.com/in/shreyashghute • [GitHub](https://github.com/shreyashghute19)
