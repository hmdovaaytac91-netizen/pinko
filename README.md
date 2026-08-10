# pinko
# 🏋️‍♂️ Sportswear Sales & Profit Analytics Dashboard

An interactive and comprehensive Power BI dashboard designed to analyze retail sportswear sales performance, profitability trends, customer patterns, and product category insights across various store locations and major athletic brands.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Key Performance Indicators (KPIs)](#key-performance-indicators-kpis)
- [Dataset Features](#dataset-features)
- [Dashboard Features & Highlights](#dashboard-features--highlights)
- [Project Structure](#project-structure)
- [Installation & How to View](#installation--how-to-view)
- [Author](#author)

---

## 📊 Overview

This project provides an end-to-end data analysis solution for a global sportswear retailer. Using **Power BI**, **DAX**, and structured data modeling, the interactive dashboard (`pink_dashboard.pbix`) empowers stakeholders to track revenue growth, identify high-margin product lines, analyze customer segmentation (Members vs. New Customers), and evaluate return rates across different cities and brands.

---

## 📈 Key Performance Indicators (KPIs)

- **Total Revenue (Sales):** ~$1.06M
- **Total Net Profit:** ~$528.4K
- **Total Orders Processed:** 8,000 orders
- **Timeframe Covered:** 2023 – 2025
- **Retail Footprint:** 10 major US cities across 8 top athletic brands

---

## 🗂️ Dataset Features (`sportswear_sales_dataset.csv`)

The underlying dataset consists of **8,000 transaction records** with 18 key attributes:

| Column Name | Description |
| :--- | :--- |
| `Order ID` | Unique identifier for each retail order |
| `Order Date` | Transaction date (2023 - 2025) |
| `City` / `Store Name` | Retail store location details |
| `Product Category` | Apparel, Accessories, Outerwear, Footwear, Bags |
| `Brand Name` | Nike, Adidas, Puma, Reebok, Under Armour, New Balance, Fila, Asics |
| `Size` | Product sizing (S, M, L, XL, XXL) |
| `Payment Mode` | Credit Card, Debit Card, Online |
| `Customer Type` | Member vs. New Customer |
| `Quantity` / `Unit Cost` / `Unit Price` | Financial unit metrics |
| `Sales` / `Cost` / `Profit` | Calculated order metrics |
| `Return Status` | Order return status (`Yes` / `No`) |

---

## 🎨 Dashboard Features & Highlights

- **Interactive Filters & Slicers:** Filter seamlessly by **Year**, **Product Category**, **Brand Name**, **City**, and **Customer Type**.
- **Sales & Profitability Analysis:** Breakdown of top-performing brands and highest revenue categories.
- **Geographic Performance:** Regional distribution of sales across major cities (New York, Los Angeles, Chicago, Houston, Dallas, Atlanta, etc.).
- **Customer Segmentation:** Comparison between loyalty Members and New Customers in terms of order volume and average order value.
- **Custom DAX Measures:** Standardized financial metrics for Sales, Cost, Profit Margins, and Order Volumes.

---

## 📁 Project Structure
