# 🛒 Zepto Grocery Data Analysis — SQL Project
This is a complete real world data analyst portfolio project based on an e-commerce inventory dataset scraped from
Zepto - one of the India's fastest growing quick e-commerce startups.
This project simulates real analyst workflows ,from raw data exploration to business focused data analysis.
## 📌 Project Overview
Performed end-to-end SQL analysis on Zepto's product catalogue data to uncover 
pricing patterns, discount strategies, inventory gaps, and revenue estimates.

## 🗃️ Dataset
- Source: Zepto grocery platform product data
- ~1000+ SKUs across multiple categories
- Fields: product name, category, MRP, discount %, stock status, weight, quantity

## 🧹 Data Cleaning
- Removed records with MRP = 0
- Converted prices from paise to rupees
- Handled NULL values across key columns

## 📊 Key Business Questions Answered
| # | Question |
|---|----------|
| 1 | Top 10 best-value products by discount % |

| 2 | High MRP products that are out of stock |

| 3 | Estimated revenue per category |

| 4 | Products with MRP > ₹500 but discount < 10% |

| 5 | Top 5 categories by average discount |

| 6 | Best price-per-gram products (weight > 100g) |

| 7 | Products grouped by weight: Low / Medium / Bulk |

| 8 | Total inventory weight per category |

## 🛠️ Tools Used
- PostgreSQL
- pgAdmin / psql

## 📂 Files
- `Zepto_Data.sql` — DDL, data cleaning & all analysis queries

## 🙋 Author
**Deepanshi Atras** | [LinkedIn](https://linkedin.com/in/deepanshiatras77) | 
[GitHub](https://github.com/deepanshiatras)
