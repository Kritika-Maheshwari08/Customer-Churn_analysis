# Telecom Customer Churn Analysis

This repository contains a comprehensive analysis of a telecom company's customer data to identify key drivers of attrition (churn) and provide actionable recommendations for improving customer retention.

## Project Structure

| File Name | Type | Description |
| :--- | :--- | :--- |
| `Customer Churn.csv` | Dataset (CSV) | The raw dataset containing 7,043 customer records with demographic, service, and account information, along with the target variable (`Churn`). |
| `CustomerChurn.ipynb` | Jupyter Notebook | The main analytical workflow, including Exploratory Data Analysis (EDA), feature engineering, visualization of key insights, and statistical analysis. |
| `Customer churn summary.pdf` | Executive Summary (PDF) | A polished, high-level document containing the key findings, conclusions, and strategic business recommendations derived from the analysis. |
| `README.md` | Documentation | This file. |

## 📊 Executive Summary of Key Findings

This analysis revealed a significant **26.5% overall customer churn rate**. The primary factors strongly correlated with a customer's decision to leave are:

1.  **Contract Type:** Customers on **Month-to-month contracts** exhibit the highest risk of churn, while those with one or two-year contracts show greater loyalty.
2.  **Internet Service:** Customers subscribed to the **Fiber Optic** internet service show a higher propensity to churn compared to other service types.
3.  **Customer Tenure:** **New customers** (those with tenure $\le 2$ months) are highly volatile and represent a critical risk segment.
4.  **Payment Method:** The **Electronic Check** payment method is highly correlated with churn, suggesting friction in the billing or payment process for this group.

## 🎯 Recommendations for Retention

Based on the analysis, the following strategic recommendations are proposed (detailed further in `Customer churn summary.pdf`):

* **Strengthen Onboarding:** Implement targeted retention campaigns and enhanced support for customers within their first 60 days of service.
* **Promote Long-Term Contracts:** Offer loyalty benefits and discounts to incentivize migration from month-to-month to annual contract terms.
* **Optimize Payment Experience:** Investigate and resolve issues associated with the Electronic Check payment method, and promote reliable automatic payment options.
* **Enhance Fiber Service:** Monitor and improve service reliability and clearly communicate the value proposition to Fiber Optic subscribers.

## 🛠️ Requirements & How to Run the Notebook

To replicate the analysis in the `CustomerChurn.ipynb` notebook, you will need a Python environment with the following libraries:

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn` (for any potential model building, if included)

You can install the required packages using pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
