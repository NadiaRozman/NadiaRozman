# Hi, I'm Nadia! ☺️

I have a background in clinical research, public health research and digital banking operations, with an interest in how data can support decision-making in healthcare and business.

My experience working across these fields has shaped the way I approach data analysis. I'm particularly interested in understanding the context behind the data, identifying operational challenges and translating analytical findings into useful information.

Through my portfolio, I explore how Python, SQL, data visualisation, machine learning and natural language processing can be applied to questions in clinical research, healthcare and business operations.

---

## 🌟 Featured Projects

### 🧬 [Clinical Trial Registry Analysis: Feasibility and Recruitment](https://github.com/NadiaRozman/Clinical_Trials_Analysis)

An analysis of 5,000 clinical trial registry records derived from ClinicalTrials.gov to explore how registry data can inform early-stage clinical trial feasibility and recruitment assessment.

Having worked at investigator sites, I wanted to understand how registry information could help identify ongoing research activity, potentially competing studies and institutions with relevant clinical research experience.

**Key findings**

- **Clinical research activity:** Of the 5,000 studies reviewed, 2,386 were recruiting and 735 were not yet recruiting, providing an initial overview of ongoing and upcoming research activity within the sample.
- **Competitive trial identification:** An illustrative type 2 diabetes feasibility search narrowed 98 condition-related studies to five candidates after applying study design, phase and recruitment status criteria. None listed Malaysia in the archived sample, which does not establish an absence of local recruitment competition.
- **Geographical and site assessment:** Malaysia was represented by 23 studies and 59 facility entries. However, 32 facility entries lacked individual recruitment status, highlighting the importance of confirming recruitment activity directly with sites.
- **Recruitment requirements:** Enrolment varied considerably across study designs, demonstrating why recruitment benchmarks should be based on comparable protocols rather than overall averages.
- **Study identification:** Comparing keyword-based and semantic search methods revealed differences in the studies retrieved, suggesting that combining multiple search approaches could broaden an initial feasibility review.

**Relevance to clinical research**

The project demonstrates how registry data can contribute to trial landscape assessment, competitive trial identification and preliminary country and site feasibility research.

It also highlights the limitations of registry information when assessing actual recruitment capacity. Operational recommendations would require additional information on protocol eligibility, patient availability, historical recruitment performance, site resources and existing study commitments.

An additional exploratory machine learning analysis examines recorded trial status and shows how information associated with study progress can affect classification results. It does not predict future recruitment success.

| Notebook | Focus |
|---|---|
| Data Acquisition & EDA | Registry data acquisition, trial characteristics, geographical distribution and feasibility assessment |
| NLP & Text Analytics | Identification of clinically related studies using TF-IDF, MiniLM embeddings and text analysis |
| Machine Learning | Recorded-status classification, model evaluation, sensitivity analysis and model interpretation |
| SQL Analytics | Relational database design and repeatable feasibility queries |

**Tools:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `XGBoost` · `SHAP` · `Sentence Transformers` · `SQLite` · `Matplotlib`

*The analysis uses an archived registry snapshot dated 20 September 2023. Findings describe the sampled studies rather than the current global clinical trial landscape.*

---

### 🏦 [Retail Banking Operations Analysis: Customer Activity and Service Performance](https://github.com/NadiaRozman/SQL_Banking_Operations_Analytics)

Drawing on my background in digital banking operations, this project explores how SQL and Python can be used to examine customer activity, transaction reliability, complaint resolution and operational performance.

The analysis uses a synthetic Malaysian banking dataset containing 2,000 customers, 18,000 transaction attempts and 1,200 complaint filings across five relational tables. Data validation established a historical analytical population of 1,691 customers, 12,846 eligible transaction attempts and 845 eligible complaint filings, of which 502 were suitable for SLA and customer satisfaction measurement.

**Key findings**

- **Data quality:** Identified 5,154 transactions and 355 complaint filings dated before account opening. Eligibility rules were applied through SQL views while preserving the original source records.
- **Customer portfolio:** The Mass segment represented 55.5% of the customer snapshot and held an average of 1.91 products, compared with 2.96 among Affluent customers.
- **Transaction reliability:** Mobile App and Online Banking accounted for 64.59% of eligible transaction attempts. Comparing failure counts and rates highlighted why both measures matter when monitoring channel performance.
- **Service performance:** Transaction Disputes had the highest measured SLA breach rate (26 of 65 measurable cases, or 40%). The comparison of satisfaction scores did not support the assumption that breaching the SLA consistently reduces customer satisfaction.
- **Customer engagement and value concentration:** Acquisition cohorts were examined using fixed observation windows. The highest-value customer quintile contributed 43.29% of gross successful transaction value, while periods of observed inactivity were distinguished from churn, which cannot be measured from a single customer snapshot.

**Relevance to banking operations**

The project demonstrates how customer, transaction and complaint records can be brought together to assess operational performance, identify areas for further investigation and develop meaningful KPI reporting.

An additional exploratory executive scorecard combines observed customer engagement, transaction reliability, SLA performance and customer satisfaction into a segment-level monitoring framework. A sensitivity analysis examines the effect of alternative KPI weights.

| SQL Analysis | Focus |
|---|---|
| Analytical Views | Data quality, eligibility rules and relational data preparation |
| Customer Segmentation | Customer profiles, portfolio distribution and product holdings |
| Transaction Analysis | Transaction activity, channel reliability and exploratory amount screening |
| Complaints & SLA | Complaint resolution, category-specific targets and customer satisfaction |
| Cohort & Engagement Analysis | Early transaction engagement, activity recency and value concentration |
| Product Performance | Product adoption and relative service demand |
| Executive Scorecard | Consolidated operational KPIs and weighting sensitivity |

**Tools:** `SQL` · `SQLite` · `CTEs` · `Window Functions` · `Python` · `Pandas` · `Matplotlib`

*This project uses a synthetic dataset, covering transaction and complaint activity from January 2023 to December 2024 and a separate April 2026 customer snapshot. The findings illustrate analytical approaches rather than actual customer behaviour or institutional performance.*

---

## 🔹 Other Projects

### Machine Learning

- [**Cat vs Dog CNN Image Classifier**](https://github.com/NadiaRozman/Cat-vs-Dog-CNN-Image-Classifier): Binary image classification using convolutional neural networks, data augmentation and model evaluation.
- [**Bank Customer Churn Prediction (ANN)**](https://github.com/NadiaRozman/ANN_Bank_Customer_Churn_Prediction): Exploring customer churn prediction using artificial neural networks.
- [**Vehicle Market Segmentation**](https://github.com/NadiaRozman/ML_Clustering_Vehicle_Market_Segmentation): Vehicle segmentation using K-Means and hierarchical clustering.
- [**Startup Profit Prediction**](https://github.com/NadiaRozman/ML_Regression_Startup_Profit_Prediction): Comparison of regression models for predicting startup profitability.
- [**Drug Classification**](https://github.com/NadiaRozman/ML_Classification_Drug_Prediction): Comparison of machine learning classifiers using an educational, healthcare-inspired dataset.

### Data Analytics & NLP

- [**Employee Attrition & Retention Analysis**](https://github.com/NadiaRozman/Analytics_Portfolio_Dual_Projects/tree/main/Project_1_Employee_Attrition): Investigation of employee attrition through exploratory analysis, statistical analysis, predictive modelling and Tableau dashboards.
- [**Customer Sentiment Analysis**](https://github.com/NadiaRozman/Analytics_Portfolio_Dual_Projects/tree/main/Project_2_Sentiment_Analysis): Analysis of hotel reviews using VADER, TF-IDF and neural networks.
- [**Python Data Analysis Project**](https://github.com/NadiaRozman/Python_Data_Analysis_Project): Data exploration, analysis and visualisation using Python.
- [**SQL Data Analysis Project**](https://github.com/NadiaRozman/SQL_Data_Analysis_Project): Investigation of datasets using SQL queries and analytical techniques.

### Data Visualisation

- [**Sales Performance Analysis**](https://github.com/NadiaRozman/Sales_Performance_Analysis_Tableau): Interactive Tableau dashboards examining sales performance.
- [**Seattle Airbnb Analysis**](https://github.com/NadiaRozman/Tableau_Learning_Project_Seattle_Airbnb_2016): Visual exploration of Airbnb listings and pricing patterns.

---

## 🔹 Technical Skills

| Area | Skills |
|---|---|
| Programming & Databases | Python, SQL, SQLite |
| Data Analytics | Pandas, NumPy, data cleaning, exploratory data analysis, ETL pipelines |
| Machine Learning | Scikit-learn, XGBoost, regression, classification, clustering, model evaluation, SHAP |
| Deep Learning | TensorFlow, Keras, artificial neural networks, convolutional neural networks |
| Natural Language Processing | NLTK, TF-IDF, VADER, Hugging Face Transformers, Sentence Transformers |
| Data Visualisation | Tableau, Matplotlib, Seaborn, Plotly, WordCloud |

---

## 🔗 Connect with me

[LinkedIn](https://www.linkedin.com/in/nadia-rozman-4b4887179/) · [GitHub Repositories](https://github.com/NadiaRozman?tab=repositories)

My repositories include project documentation, analytical findings, notebooks, SQL queries and reproducibility instructions where applicable.
