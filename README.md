# 🛍️ E-Commerce Customer Spending Prediction Using Linear Regression
Predicting customer annual spending using multiple linear regression. Includes full EDA, data preprocessing, model training, and business insights on mobile vs web usage behavior.
## 📊 Predicting Annual Spending from Online User Behavior

---

### 🔗 Demo Link  
👉 [View Project Notebook](http://localhost:8889/notebooks/E-Commerce(Linear%20Regression).ipynb)

---

## 🗂️ Table of Contents
1. [Project Overview](#Project-Overview)  
2. [Business Understanding](#business-understanding)  
3. [Data Understanding](#data-understanding)  
4. [Modeling Approach](#modeling-approach)  
5. [Results and Insights](#results-and-insights)  
6. [Technologies Used](#technologies-used)  
7. [Setup and Installation](#setup-and-installation)  
8. [Project Status](#project-status)  
9. [Credits and Acknowledgements](#credits-and-acknowledgements)

---

## 📘 Project Overview
**Built** a predictive model using **Linear Regression** to analyze how customer behavior influences **annual spending** in an e-commerce platform.  
**Explored** key behavioral metrics like website and app usage to **identify patterns** that drive revenue and customer engagement.  
This project demonstrates how data-driven insights can guide business decisions and improve marketing strategies.

---

## 💼 Business Understanding
The business goal is to determine **which channel — website or mobile app — contributes more to customer spending**, and **how membership duration impacts sales**.

### Business Questions:
1. Which customer behaviors have the strongest impact on spending?
2. Should the company prioritize improving the **mobile app** or the **website experience**?
3. Can we accurately **predict future spending** based on customer activity data?

### Objective:
**Developed** a linear regression model that:
- **Predicts** the `Yearly Amount Spent` by customers.  
- **Identifies** the most influential features on spending.  
- **Supports** marketing and resource allocation decisions.

---

## 📊 Data Understanding
The dataset contains **500 customer records** with the following variables:

| Feature | Description | Type |
|----------|--------------|------|
| `Email` | Customer email | Object |
| `Address` | Customer physical address | Object |
| `Avatar` | Profile image color | Categorical |
| `Avg. Session Length` | Average duration of a session | Continuous |
| `Time on App` | Time spent on the mobile app | Continuous |
| `Time on Website` | Time spent on the website | Continuous |
| `Length of Membership` | Years as a customer | Continuous |
| `Yearly Amount Spent` | **Target Variable** – Annual spending | Continuous |

### Data Preparation Steps:
- **Removed** non-numeric features (Email, Address, Avatar).  
- **Checked** for missing or inconsistent data.  
- **Performed** Exploratory Data Analysis (EDA) using Seaborn and Plotly.  
- **Validated** linear relationships between predictors and target variable.

---

## 🧮 Modeling Approach
- **Algorithm Used:** `LinearRegression` from `sklearn.linear_model`  
- **Data Split:** 70% training / 30% testing (`test_size = 0.3`)  
- **Independent Variables:**  
  - `Avg. Session Length`  
  - `Time on App`  
  - `Time on Website`  
  - `Length of Membership`  
- **Dependent Variable:**  
  - `Yearly Amount Spent`

### Evaluation Metrics:
- **Mean Squared Error (MSE)**  
- **Root Mean Squared Error (RMSE)**  
- **R² Score** (to assess how well the model explains variance)

---

## 📈 Results and Insights
**Key Findings:**
- `Length of Membership` is the **strongest predictor** of annual spending.  
- `Time on App` shows a **stronger positive correlation** with spending than `Time on Website`.  
- The model achieved a **high R² value**, indicating strong predictive accuracy.  

### Business Recommendation:
Focus on **enhancing the mobile app experience**, as it has a greater influence on spending behavior than the website.

### Visual Insights:
- **Pair Plots:** Revealed positive relationships between features and spending.  
- **Residual & Q–Q Plots:** Confirmed normal distribution and reliable model fit.  
- **Correlation Matrix:** Highlighted key feature dependencies.

---

## 🧰 Technologies Used
- **Python 3.x**  
- **NumPy, Pandas** – Data analysis and preparation  
- **Matplotlib, Seaborn, Plotly** – Visualization and EDA  
- **Scikit-Learn** – Model training and evaluation  
- **Jupyter Notebook** – Development environment  

---

## ⚙️ Setup and Installation
1. Clone the repository  
   ```bash
   git clone https://github.com/PaaKwesiPrah/Ecommerce-Linear-Regression.git
   cd Ecommerce-Linear-Regression
   pip install -r requirements.txt
   jupyter notebook

   E-Commerce(Linear Regression).ipynb
  📌 Project Status
  
  ✅ Completed
  The model performs well with clear insights and high accuracy.
  
  🚀 Next Steps:
  
  Experiment with Polynomial Regression and Random Forests for comparison.
  Deploy as a Streamlit dashboard for interactive predictions.
  Combine with customer segmentation for deeper personalization.
  
  🙌 Credits and Acknowledgements
  
  Dataset: E-Commerce Customers dataset (Kaggle).
  
  Author: Prince PaaKwesi Prah

