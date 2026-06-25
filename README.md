# AIML Weekly Assignments

Welcome to my **AIML Weekly Assignments** repository! This repository serves as a centralized hub to document, track, and share solutions for all weekly assignments throughout the AIML course.

Each week is organized in its own directory containing the assignment questions, dataset, and code solutions (Jupyter Notebooks) with detailed insights and analysis.

---

## 📅 Table of Assignments

| Week | Topic / Challenge | Solution Notebooks | Status |
|---|---|---|---|
| **Week 1** | [RetailIQ: E-commerce Churn & Return Prediction](#week-1-retailiq-e-commerce-churn--return-prediction) | [Solution Notebook](file:///c:/Users/rachi/Desktop/AIML-weekly-assignment/Week%201%20Assignment/solution.ipynb) / [Clean Notebook](file:///c:/Users/rachi/Desktop/AIML-weekly-assignment/Week%201%20Assignment/customer-churn-prediction.ipynb) | ✅ Completed |
| **Week 2** | *Upcoming Assignment* | *TBD* | ⏳ Pending |

---

## 📁 Repository Structure

```
AIML-weekly-assignment/
├── README.md                  <- This guide and index of assignments
└── Week 1 Assignment/
    ├── Questions.pdf          <- Assignment requirements and guidelines
    ├── ecommerce_500k.csv      <- Raw E-commerce Dataset (500k rows)
    ├── solution.ipynb         <- Solution Notebook with executed cell outputs
    └── customer-churn-prediction.ipynb <- Clean, structured solution template
```

---

## 🚀 Week 1: RetailIQ E-commerce Churn & Return Prediction

### 📋 Overview
This assignment focuses on Exploratory Data Analysis (EDA), auditing, data visualization, and building a robust data preprocessing pipeline for predicting customer product returns (`is_returned`) from an e-commerce dataset containing **500,000 orders** and **30 columns**.

### 🛠️ Key Phases Covered

#### **Phase 1: Data Audit (Checking our Data)**
- Loaded the 500k-row dataset and audited columns for missing values.
- Key findings showed significant missing entries in columns like `return_reason`, `shipping_cost`, `rating`, and `customer_age`.

#### **Phase 2: Pricing Analysis (Checking for Skewness)**
- Visualized the distribution of prices using histograms.
- Observed a **right-skewed** price spread, meaning cheaper products are ordered in much higher volumes.

#### **Phase 3: Categorical Columns Identification**
- Identified categorical text fields (like `category`, `sub_category`, `shipping_method`, `payment_method`, etc.) to count their unique variations.
- Discovered high-cardinality features like `city` and `sub_category` requiring specific encoding methods.

#### **Phase 4: Return Analysis (Why are customers returning products?)**
- Generated return rate visualizations per product category.
- Found that **Electronics** and **Furniture** have higher return percentages, suggesting potential quality, size, or shipping damage challenges.

#### **Phase 5: Feature Engineering & Preprocessing Pipeline**
- Built a reusable Scikit-Learn pipeline using `ColumnTransformer`.
- Automated **Imputation** (replacing missing numerical values with the mean, categorical with a constant), **Scaling** (`StandardScaler`), and **Encoding** (`OneHotEncoder`).

#### **Phase 6: Finding Important Features**
- Evaluated correlation metrics between engineered variables and the `is_returned` target to select model inputs.

### 💡 Key Insights
1. **Cheaper items drive volume**: Lower-priced items dominate the orders, highlighting budget-sensitive consumer behavior.
2. **Category returns vary**: High return rates in Furniture and Electronics point to the need for better product information pages, quality control, or returns policies.
3. **Pipeline Readiness**: The end-to-end pipeline handles imputation and encoding robustly, ensuring incoming raw data is clean and prepared for machine learning modeling.

---

<!-- UPCOMING_WEEKS_ANCHOR: Future weeks' assignments can be appended below this line -->