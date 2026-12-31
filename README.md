# Hi, I'm Nadia! ☺️

I have a background in clinical research, public health research and digital banking operations, with an interest in how data can support decision-making in healthcare and business.

My experience working across these fields has shaped the way I approach data analysis. I'm particularly interested in understanding the context behind the data, identifying operational challenges and translating analytical findings into useful information.

Through my portfolio, I explore how Python, SQL, data visualisation, machine learning and natural language processing can be applied to questions in clinical research, healthcare and business operations.

---

## 🌟 Featured Projects

### 🧬 [Clinical Trial Registry Analysis: Feasibility and Recruitment](https://github.com/NadiaRozman/Clinical_Trials_Analysis)

An analysis of 5,000 clinical trial registry records derived from ClinicalTrials.gov to explore how publicly available data could inform early-stage clinical trial feasibility and recruitment assessment.

Having worked at investigator sites, I wanted to understand how registry information could help identify ongoing research activity, potentially competing studies and institutions with relevant clinical research experience.

**Key findings**

- **Clinical research activity:** Of the 5,000 studies reviewed, 2,386 were recruiting and 735 were not yet recruiting, providing an initial overview of ongoing and upcoming research activity within the sample.
- **Competitive trial identification:** An illustrative type 2 diabetes feasibility search narrowed 98 condition-related studies to five potentially competing trials after considering study design, phase and recruitment status.
- **Geographical and site assessment:** Malaysia was represented by 23 studies and 59 facility entries. However, 32 facility entries lacked individual recruitment status, highlighting the importance of confirming recruitment activity directly with sites.
- **Recruitment requirements:** Enrolment varied considerably across study designs, demonstrating why recruitment benchmarks should be based on comparable protocols rather than overall averages.
- **Study identification:** Comparing keyword-based and semantic search methods revealed differences in the studies retrieved, suggesting that combining multiple search approaches could broaden an initial feasibility review.

**Relevance to clinical research**

The project demonstrates how registry data can contribute to trial landscape assessment, competitive trial identification and preliminary country and site feasibility research.

It also highlights the limitations of registry information when assessing actual recruitment capacity. Operational recommendations would require additional information on protocol eligibility, patient availability, historical recruitment performance, site resources and existing study commitments.

An additional exploratory machine learning analysis examines recorded trial status and the limitations of using cross-sectional registry information to assess future recruitment outcomes.

| Notebook | Focus |
|---|---|
| Data Acquisition & EDA | Registry data extraction, XML parsing, trial characteristics, geographical distribution and feasibility assessment |
| NLP & Text Analytics | Identification of clinically related studies using TF-IDF, MiniLM embeddings and text analysis |
| Machine Learning | Recorded-status classification, model evaluation, sensitivity analysis and model interpretation |
| SQL Analytics | Relational database design and repeatable feasibility queries |

**Tools:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `XGBoost` · `SHAP` · `Sentence Transformers` · `SQLite` · `Matplotlib`

*The analysis uses an archived registry snapshot dated 20 September 2023. Findings describe the sampled studies rather than the current global clinical trial landscape.*

---

### 🏦 [Retail Banking Operations Analytics: End-to-End SQL Case Study](https://github.com/NadiaRozman/SQL_Banking_Operations_Analytics)

Drawing on my background in digital banking operations, this project explores how SQL can be used to examine customer behaviour, transaction activity, service performance and operational risk.

The analysis uses a synthetic Malaysian banking dataset containing 2,000 customers, 18,000 transactions and 1,200 complaints across five relational tables.

**Key findings**

- **Customer segmentation:** The Mass segment accounted for 55.5% of customers but held fewer products per customer than the Private Banking segment, identifying an area for further investigation into product adoption.
- **Digital banking activity:** Mobile App and Online Banking accounted for over 65% of recorded transactions, demonstrating the importance of monitoring digital channel performance.
- **Customer engagement:** Customers with five or more years of tenure had a 93% engagement rate, compared with 71% among customers with less than one year of tenure.
- **Transaction concentration:** The top 20% of customers by spending accounted for approximately 58% of total transaction value.
- **Service performance:** Customer satisfaction scores were lower among complaints that breached their service-level agreement (SLA) targets.
- **Operational monitoring:** Developed a composite risk scorecard combining complaint history, SLA exposure, transaction failures and customer account indicators.

**Relevance to banking operations**

The project demonstrates how customer, transaction and service data can be brought together to investigate operational performance, identify areas requiring attention and develop consolidated KPI reporting.

The final executive scorecard combines customer retention, engagement, service quality and operational reliability into a single segment-level monitoring framework.

| SQL Analysis | Focus |
|---|---|
| Customer Segmentation | Customer profiles, segment distribution, product holdings and tenure |
| Transaction Analysis | Transaction trends, channel performance and risk indicators |
| Complaints & SLA | Complaint resolution, SLA breaches and customer satisfaction |
| Cohort Retention | Customer engagement, dormancy and transaction concentration |
| Product Performance | Product adoption, segment affinity and complaint patterns |
| Executive Scorecard | Consolidated KPIs and operational performance monitoring |

**Tools:** `SQL` · `SQLite` · `CTEs` · `Window Functions` · `Python` · `Pandas` · `Matplotlib` · `Seaborn`

*This project uses a synthetic dataset. Its findings demonstrate analytical approaches and do not represent actual customer behaviour or banking performance.*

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
