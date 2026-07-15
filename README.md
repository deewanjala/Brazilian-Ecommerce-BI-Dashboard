# 🛒 Brazilian E-Commerce Business Intelligence Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📖 Project Overview

This project presents a Business Intelligence dashboard developed using the Brazilian E-Commerce Public Dataset by Olist. The objective was to transform raw transactional data into actionable business insights that support strategic decision-making.

Rather than focusing solely on dashboard development, the project followed the complete Business Intelligence lifecycle—from understanding the business problem and preparing the data to building an interactive dashboard and communicating evidence-based recommendations.



## 🎯 Business Objectives

The project aimed to answer the following business questions:

- Which product categories generate the highest revenue?
- Which Brazilian states contribute the most revenue?
- How do customers prefer to pay?
- What is the overall level of customer satisfaction?
- Is delivery time associated with customer satisfaction?



## 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Microsoft Excel
- Git & GitHub
- VS Code (Documentation)



## 📂 Dataset

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

The dataset contains information on:

- Orders
- Customers
- Products
- Sellers
- Payments
- Reviews
- Geolocation



## 📊 Dashboard Pages

### Page 1 — Executive Sales Overview

Provides an executive summary of business performance through KPIs and sales trends.

**KPIs**

- Total Revenue
- Total Orders
- Total Customers
- Total Sellers
- Average Review Score

Visualizations include:

- Monthly Revenue Trend
- Revenue by Product Category
- Revenue by State
- Payment Method Distribution



### Page 2 — Customer Satisfaction Analysis

Focuses on understanding customer experience.

Visualizations include:

- Review Score Distribution
- Average Review Score
- Delivery Time vs Customer Satisfaction

The analysis investigates whether delivery performance is associated with customer satisfaction while acknowledging that correlation does not imply causation.



### Page 3 — *(Future Enhancement)*

This page is reserved for advanced customer analytics, seller performance, or predictive insights as future project extensions.



## 📈 Key Business Insights

### Sales Performance

- Health & Beauty generated the highest revenue.
- Watches & Gifts ranked second among product categories.
- São Paulo (SP) contributed the highest revenue, followed by Rio de Janeiro (RJ) and Minas Gerais (MG).

### Customer Payments

- Credit Card accounted for approximately 74% of all payments.
- Boleto represented about 19%.
- Voucher payments accounted for approximately 5%.

### Customer Satisfaction

- Customers reported an average review score of approximately **4.08 / 5**.
- Most customers awarded five-star ratings.
- One-star reviews represented a notable minority that requires further investigation.

### Delivery Performance

Analysis showed that average customer review scores generally decreased as delivery time increased.

This suggests an association between delivery performance and customer satisfaction; however, the analysis does not establish causation.



## 💡 Business Recommendations

- Continue improving delivery performance to enhance customer satisfaction.
- Investigate one-star reviews using customer comments and complaint categories.
- Monitor operational bottlenecks causing long delivery times.
- Strengthen logistics in lower-performing regions.
- Continue promoting preferred payment methods while improving alternative payment experiences.



## ⚠ Limitations

- Correlation does not imply causation.
- Customer satisfaction may also be influenced by product quality, seller communication, pricing, packaging, and customer expectations.
- Some delivery records contained missing or inconsistent dates and were excluded from delivery performance analysis through a valid delivery subset.



## 📚 Skills Demonstrated

- Business Intelligence
- Data Cleaning
- Data Modeling
- DAX
- Power Query
- Dashboard Design
- KPI Development
- Customer Analytics
- Sales Analytics
- Data Storytelling
- Business Reporting
- Evidence-Based Decision Making



## 🎓 Key Lessons Learned

This project reinforced several important Business Intelligence principles:

- Understand the business before building dashboards.
- Data modeling is the foundation of accurate reporting.
- Relationships and filter propagation directly affect analytical results.
- Every visualization should answer a business question.
- Correlation should never be interpreted as causation without supporting evidence.
- Documentation is an essential part of every BI project.



## 📷 Dashboard Preview

![Executive Dashboard](images/dashboard1.png)

![Customer Satisfaction Dashboard](images/dashboard2.png)

![Operations Dashboard](images/dashboard3.png)

- Executive Dashboard
- Customer Satisfaction Dashboard
- Additional Analytics Dashboard

# Outputs

This folder contains outputs generated during exploratory data analysis.

## charts/
Contains visualizations exported from Python during EDA.

## reports/
Contains exported summary tables and statistical reports used during analysis.

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Business-Sales-Dashboard.git
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Open the notebooks in Jupyter Notebook or Visual Studio Code.



## 🚀 Future Improvements

- Publish dashboard using Power BI Service.
- Add drill-through pages.
- Implement dynamic tooltips.
- Introduce time intelligence measures.
- Perform predictive customer satisfaction analysis.
- Develop seller performance analytics.



## 👩‍💻 Author

**Diana Wanjala**

Bachelor of Science in Statistics & Information Technology

Aspiring Business Intelligence Analyst | Data Analyst | Analytics Enthusiast|Data Scientist

*"Understand the business. Understand the data. Then build the dashboard."*