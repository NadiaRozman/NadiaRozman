# Hi, I'm Nadia! ☺️

I have a background in clinical research, public health trials and digital banking operations, with an interest in using data to understand real-world problems and inform better decisions.

I'm developing my expertise in data analytics and data science, working with Python, SQL, machine learning and NLP to explore datasets, identify patterns and build analytical solutions across healthcare and business domains.

My projects combine domain knowledge with practical technical applications, from analysing clinical trial registry data for feasibility insights to examining customer behaviour and operational performance in banking.

---

## 🌟 Featured Projects

### 🧬 [Clinical Trials Analysis: Exploring Registry Data for Feasibility Insights](https://github.com/NadiaRozman/Clinical_Trials_Analysis)

> *An analysis of 5,000 ClinicalTrials.gov-derived records to examine the clinical trial landscape, explore patterns in study characteristics and recorded status, and assess the usefulness of registry data for early feasibility research.*

**Objective**

To investigate what publicly available clinical trial registry data can reveal about research activity, including recruitment status, trial phases, enrollment and geographical distribution. The project also explores whether selected registry characteristics can distinguish studies currently recorded as completed from those with other statuses.

**Main Findings**

- **Research activity:** 47.72% of the studies were recruiting and 26.02% were completed, providing a snapshot of activity across the dataset.
- **Enrollment patterns:** The median recorded enrollment was 78 participants, compared with a mean of 3,479, showing how a small number of very large studies can distort averages.
- **Trial phases:** Phase-specific completion proportions varied, but 71.98% of records had an unknown or N/A phase, limiting how confidently these patterns can be interpreted.
- **Study descriptions:** A TF-IDF and Logistic Regression model achieved a ROC-AUC of 0.69 when distinguishing completed studies from other recorded statuses, indicating limited classification performance from trial summaries alone.
- **Classification performance:** The original XGBoost model achieved 16.54% recall for completed studies in the test set, meaning it identified only a small proportion of the studies recorded as completed.

**Feasibility Relevance**

The analysis illustrates how registry data can help identify research activity and potentially competing studies. However, registry information alone cannot establish patient availability or a site's recruitment capacity. Those assessments require additional epidemiological, patient population and site-level operational data.

**Technical Workflow**

| Notebook | Focus |
|---|---|
| 📊 Data Acquisition & EDA | Data extraction, XML parsing, cleaning and exploratory analysis |
| 📝 NLP & Text Analytics | TF-IDF, Logistic Regression, MiniLM embeddings, clustering and zero-shot classification |
| 🤖 Machine Learning | Classification, XGBoost, hyperparameter tuning and model evaluation |
| 🗄️ SQL Analytics | SQLite, joins, aggregations and registry data queries |

**Tech:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `XGBoost` · `Hugging Face Transformers` · `Sentence Transformers` · `SQLite` · `Plotly` · `Matplotlib` · `Seaborn`

<sub>Note: Machine learning results are from an initial analysis. Subsequent review identified issues in sponsor and keyword feature engineering. The models have not yet been rerun, so these results should be interpreted with caution.</sub>

---

### 🏦 [Retail Banking Operations Analytics: End-to-End SQL Case Study](https://github.com/NadiaRozman/SQL_Banking_Operations_Analytics)

> *An end-to-end analysis of a synthetic Malaysian banking dataset to examine customer behaviour, transaction patterns, service performance and operational risk through SQL.*

**Objective**

To explore how SQL can be applied to retail banking data to understand customer segments, transaction activity, complaint resolution, retention patterns and product performance. The project also aims to consolidate operational metrics into an executive KPI scorecard for business monitoring.

**Main Findings**

- **Customer segmentation:** The Mass segment accounted for 55.5% of customers, with an average of 1.91 products held per customer. Private Banking customers held an average of 2.81 products.
- **Transaction behaviour:** Mobile App and Online Banking accounted for over 65% of recorded transactions, indicating substantial digital channel usage within the dataset.
- **Customer retention:** Customers with five or more years of tenure had a 93% engagement rate, compared with 71% among customers with less than one year of tenure.
- **Transaction concentration:** The top 20% of customers by transaction spend accounted for approximately 58% of total transaction value.
- **Service performance:** Customer satisfaction scores were lower among complaints that breached their SLA targets, highlighting the importance of timely complaint resolution.
- **Operational risk:** Developed a composite risk scorecard incorporating complaints, SLA exposure, transaction failures and customer account indicators to support operational monitoring.

**Business Relevance**

The analysis demonstrates how SQL can support business intelligence across customer segmentation, transaction monitoring, retention analysis and service performance. The findings can inform potential cross-selling opportunities, customer engagement strategies, service improvements and operational risk monitoring.

The executive scorecard brings multiple operational indicators together to provide a consolidated view of business performance and areas requiring attention.

**Technical Workflow**

| Query File | Focus |
|---|---|
| 📋 Customer Segmentation | Customer profiling, segment distribution, age bands and tenure analysis |
| 💳 Transaction Analysis | Transaction trends, month-on-month changes, channel mix and risk flags |
| 📞 Complaints & SLA | Complaint trends, SLA breach rates, CSAT analysis and customer risk indicators |
| 🔄 Cohort Retention | Cohort analysis, dormancy detection and Pareto analysis |
| 📦 Product Performance | Product adoption, complaint ratios and segment affinity |
| 🏆 Executive Scorecard | Consolidated KPI reporting and composite operational risk assessment |

**Tech:** `SQL` · `SQLite` · `CTEs` · `Window Functions` · `Joins` · `Aggregations` · `Python` · `Pandas` · `Matplotlib` · `Seaborn`

<sub>Note: This project uses a synthetic Malaysian banking dataset. The findings and performance metrics are illustrative and should not be interpreted as representing actual customer behaviour or banking operations.</sub>

---

## 🔹 Other Projects

### Machine Learning

- [**Cat vs Dog CNN Image Classifier**](https://github.com/NadiaRozman/Cat-vs-Dog-CNN-Image-Classifier) — End-to-end CNN with TensorFlow/Keras for binary image classification, including data augmentation and evaluation.
- [**Bank Customer Churn Prediction (ANN)**](https://github.com/NadiaRozman/ANN_Bank_Customer_Churn_Prediction) — Artificial Neural Network predicting customer churn for retention strategy insights.
- [**Vehicle Market Segmentation**](https://github.com/NadiaRozman/ML_Clustering_Vehicle_Market_Segmentation) — K-Means and Hierarchical Clustering to segment vehicles by specification.
- [**Startup Profit Prediction**](https://github.com/NadiaRozman/ML_Regression_Startup_Profit_Prediction) — Compared multiple regression models to predict startup profitability.
- [**Drug Classification**](https://github.com/NadiaRozman/ML_Classification_Drug_Prediction) — Classification models for predicting drug effectiveness.

### Analytics & NLP

- [**Employee Attrition & Retention Analysis**](https://github.com/NadiaRozman/Analytics_Portfolio_Dual_Projects/tree/main/Project_1_Employee_Attrition) — End-to-end HR analytics with EDA, statistical analysis, Tableau dashboards and predictive modelling.
- [**Customer Sentiment Analysis**](https://github.com/NadiaRozman/Analytics_Portfolio_Dual_Projects/tree/main/Project_2_Sentiment_Analysis) — NLP project on hotel reviews using VADER, TF-IDF and neural networks.
- [**Python Data Analysis Project**](https://github.com/NadiaRozman/Python_Data_Analysis_Project) — Exploring datasets with Python to uncover patterns and trends.
- [**SQL Data Analysis Project**](https://github.com/NadiaRozman/SQL_Data_Analysis_Project) — SQL-based analysis on real-world datasets for actionable insights.

### Visualization

- [**Tableau Dashboards**](https://github.com/NadiaRozman/Sales_Performance_Analysis_Tableau) — Interactive Tableau dashboards visualizing sales performance.
- [**Seattle Airbnb Analysis**](https://github.com/NadiaRozman/Tableau_Learning_Project_Seattle_Airbnb_2016) — Analysis of Airbnb listings and pricing trends.

---

## 🔹 Skills

**Languages & Tools:** Python · SQL · TensorFlow · Keras · Tableau · NLTK · Pandas · NumPy · Scikit-learn · XGBoost · SHAP · Hugging Face Transformers · Sentence Transformers · Matplotlib · Seaborn · Plotly · SQLite · WordCloud

**Techniques:** Regression · Classification · Clustering · Artificial Neural Networks · Convolutional Neural Networks · NLP · Sentiment Analysis · Model Evaluation · Data Cleaning · Exploratory Data Analysis · Data Visualization · ETL Pipelines · SQL Analytics

---

📌 Projects include notebooks and environment files where applicable. Explore my [repositories](https://github.com/NadiaRozman?tab=repositories) to view the code, analysis and project documentation.

🔗 **Connect:** [LinkedIn](https://www.linkedin.com/in/nadia-rozman-4b4887179/) · [GitHub](https://github.com/NadiaRozman)
