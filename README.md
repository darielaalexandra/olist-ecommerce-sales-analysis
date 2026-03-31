# Olist E-Commerce Sales Analysis

![Dashboard](dashboard.png)

## Project Overview
End-to-end sales analysis of Olist, a Brazilian e-commerce platform, covering 100k+ orders from September 2016 to August 2018. The goal was to identify revenue trends, top-performing categories, regional distribution, and the relationship between delivery time and customer satisfaction.

## Tools & Technologies
- **Python** (pandas, matplotlib) — data cleaning and exploratory analysis
- **Looker Studio** — interactive BI dashboard
- **Google Sheets** — data connection layer
- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Dashboard
The dashboard includes:
- Total Revenue, Total Orders, and Average Order Value KPIs
- Monthly Revenue Trend (Sep 2016 – Aug 2018)
- Top 10 Product Categories by Revenue
- Top 10 Brazilian States by Revenue
- Average Delivery Days by Review Score

## Key Findings
- Olist grew from near zero to BRL 1.5M in monthly revenue in just 2 years
- November 2017 was the peak month, driven by Black Friday
- Bed/Bath/Table, Beauty & Health, and Electronics are the top 3 revenue categories
- São Paulo accounts for 37% of total revenue
- Delivery time is the main driver of customer satisfaction — 1-star orders took ~19 days vs ~10 days for 5-star orders

## Project Structure
```
├── olist-ecommerce-sales-analysis.ipynb  # Python analysis notebook
├── dashboard.png                          # Looker Studio dashboard screenshot
└── README.md
```

## 🚀 How to Run
1. Clone this repository
2. Open the notebook in Kaggle or Jupyter
3. Connect the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle
4. Run all cells
