# Project 03: E-Commerce Sales Trend & Customer Value Analysis

Analysis of a synthetic e-commerce dataset (`2,000` orders across January–December 2026 and `149` unique customers) using Python, Pandas, NumPy, Matplotlib, and Seaborn to uncover monthly revenue trends, product category performance, and customer spending concentration.

## Key Metrics & Findings

- **Total Simulated Revenue:** `2,404,233.29` across `2,000` orders
- **Unique Customers:** `149`
- **Monthly Revenue:** February recorded the highest revenue (`232,027.20`), while August recorded the lowest (`179,783.75`).
- **Category Performance:** **Book** was the top-performing category at `853,984.93` (~35.5% of total revenue).
- **Customer Value (Top 10%):** The top 15 customers (~10% of 149) generated `392,047.58` (**16.31%** of total revenue), indicating revenue is spread across the broader customer base rather than heavily concentrated in an 80/20 split.

> **Data Note:** Synthetic order data generated using NumPy and Pandas (`random seed 42`). Results describe the simulated dataset only and contain no real customer information.

## Dashboard Preview

![E-Commerce Sales Analysis Dashboard](Project_03_Dashboard.png)

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Contents

- `Project_03_Sales_Trend_Analysis.ipynb` — Main Jupyter Notebook covering synthetic data generation, inspection, feature engineering, monthly/category/customer analysis, dashboard creation, and business recommendations
- `Project_03_Dashboard.png` — Exported summary visualization dashboard
- `Project_03_Business_Brief.pdf` — Executive business brief summarizing findings and recommendations

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/hariomgupta2596-source/Project_03_Sales_Trend_Analysis.git
   cd Project_03_Sales_Trend_Analysis
   ```
2. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Project_03_Sales_Trend_Analysis.ipynb
   ```
