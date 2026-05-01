# E-commerce &Customer Behavior Analysis 📊

A complete exploratory data analysis project focused on understanding **what drives customer purchasing power** using an e-commerce dataset from Kaggle.

---

## 📌 Project Objective

The main goal of this project is to identify the key factors influencing:
- Customer spending behavior
- Purchase frequency
- Customer satisfaction
- Retention patterns

At the end, the aim to answer:

> **What actually drives customers to spend more money?**

---

## 📂 Dataset

- Source: Kaggle E-commerce Dataset
- Key features:
  - Customer demographics (age, gender, city)
  - Purchase behavior (amount spent, product category)
  - Engagement metrics (session duration, pages viewed)
  - Discounts and pricing
  - Delivery time
  - Ratings and retention status

---

## 🛠 Tools & Technologies

- Python 🐍
- Pandas (data cleaning & transformation)
- Matplotlib & Seaborn (data visualization)
- Jupyter Notebook

---

## 🔄 Workflow

### 1. Data Cleaning
- First hand Data inspection 
- Created meaningful categories (binning)

### 2. Feature Engineering
- Created:
  - Price groups (cheap, mid, premium)
  - Discount bins
  - Amount bins
  - Delivery speed categories

### 3. Exploratory Data Analysis (EDA)
- Univariate analysis (distribution checks)
- Bivariate analysis (relationships between variables)
- Group-based analysis (customer segments)

### 4. Visualization
- Bar charts
- Scatter plots
- Line plots
- Grouped comparisons

---

## 📊 Key Insights

### 1. Customer Behavior
- Young adults spend the most overall
- Adults generate high volume but lower value per purchase
- Older customers are low frequency but slightly higher value

---

### 2. Product Performance
- Electronics generate the highest revenue per transaction
- Fashion drives volume but lower individual spending
- Premium-priced products dominate revenue contribution

---

### 3. Discounts
- Moderate discounts drive the highest spending efficiency
- Heavy discounts do not improve sales performance
- Most purchases happen with little or no discount

---

### 4. Engagement vs Spending
- Weak correlation between engagement and spending
- Most users show low engagement and low spending
- High spenders exist but are a small group (outliers)

---

### 5. Delivery Impact
- Fast delivery increases satisfaction for new customers
- Returning customers prefer consistency (normal delivery)
- Slow delivery consistently reduces ratings

---

### 6. Customer Ratings
- High ratings (5) dominate overall
- Returning customers consistently give higher ratings
- Satisfaction is strongly linked to retention

---

## 🧠 Final Answer: What Drives Customer Purchasing Power?

Customer purchasing power is driven by a combination of:

- **Customer type** (young adults + returning customers spend more)
- **Product category** (electronics and premium goods dominate revenue)
- **Discount strategy** (moderate discounts perform best)
- **Delivery experience** (fast and reliable delivery increases satisfaction)
- **Engagement level** (only high-intent users convert into high spenders)

👉 Overall conclusion:
> Purchasing power is NOT driven by a single factor. It is a mix of **customer segmentation, perceived value, and service quality**, with high-value customers forming a small but critical revenue-driving group.

---

## 📌 Key Learnings

- Real data is highly skewed, not evenly distributed
- Correlation alone is not enough for business insight
- Segmentation reveals patterns hidden in averages
- Most revenue comes from a small subset of users
- Business behavior is non-linear, not simple cause-effect

---

## 🚀 Project Outcome

This project simulates a real-world data analyst workflow:
- Cleaning messy data
- Building meaningful features
- Extracting business insights
- Translating numbers into decisions

---

## 📁 Project Structure
Ecommerse_analysis/
│
├── data/
│   └── ecommerce_customer_behavior_dataset.csv
│
├── notebook/
│   └── E-commerce_Customer_Behavior_Analysis.ipynb
│
├── visualizations/  
│
└── README.md

## 📎 Future Improvements

- Build predictive model for customer spending
- Add clustering for customer segmentation
- Deploy dashboard using Streamlit
- Automate insight generation pipeline

---

## 👤 Author

Data Science & Analytics Learning Project  
Focused on real-world business intelligence using Python.

---

## 🚀 How to Run
1. Clone the repo
2. Open notebook
3. Run all cells