# E-Commerce Data Analytics Project

This project contains a comprehensive exploratory data analysis (EDA) and visualization pipeline for an e-commerce dataset (Olist dataset), focusing on sales trends, logistics performance, customer satisfaction, and geographic distribution.

---

## 🚀 Project Overview

The goal of this project is to analyze e-commerce data using Python to uncover key business insights, including:

* Identifying top-performing product categories and geographic regions.
* Analyzing delivery times and spotting major delivery delay patterns.
* Detecting cost and price outliers using Interquartile Range (IQR) and box plots.
* Reviewing customer satisfaction metrics through sentiment/review score distributions.

---

## 🛠️ Tech Stack & Libraries

Make sure you have the following Python libraries installed before running the analysis:

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`

---

## 📊 Key Visualizations & Scripts Included

1. **Sales & Trends:** Monthly order volume trend line charts to track growth over time.
2. **Logistics & Delivery Analysis:** Total delivery days vs. delivery delay trend lines to identify when orders cross the critical 30-day threshold.
3. **Geographic Distribution:** Order breakdown by customer state and top cities.
4. **Product Analysis:** Top 10 product categories by order volume and category share via pie charts.
5. **Outlier Analysis:** IQR and box plot detection for item prices, freight values, and review scores.
6. **Correlation Matrix:** Heatmap mapping relationships between numerical features like price, freight value, and delivery metrics.

---

## ⚙️ How to Run

1. Clone or download this repository/notebook.
2. Ensure your dataset (e.g., `olist_merged_dataset.csv`) is loaded into your working environment as `df`.
3. Run the Jupyter Notebook cells sequentially to generate the charts and diagnostic metrics.