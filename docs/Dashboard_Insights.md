# Business Sales Dashboard Insights

## Executive Overview

The Executive Overview provides a high-level summary of the company's business performance through key performance indicators (KPIs) and monthly revenue trends.

### Key Findings

- The dashboard summarizes Total Revenue, Total Orders, Total Customers, Total Sellers, and Average Customer Review Score.
- Monthly revenue shows a steady upward trend from late 2016 through 2018, indicating business growth over time.
- Revenue fluctuations across months may reflect seasonal purchasing behaviour and marketplace expansion.



## Sales Analysis

The Sales Analysis page provides insights into product performance, regional sales distribution, and customer payment preferences.

### Product Performance

The **Health & Beauty** category generated the highest revenue, contributing approximately **BRL 1.44 million**, making it the company's best-performing product category.

The **Watches & Gifts** category ranked second with approximately **BRL 1.30 million** in revenue.

Among the Top 10 product categories, **Garden Tools** ranked tenth, generating approximately **BRL 0.58 million**.

### Geographic Performance

São Paulo (**SP**) generated the highest revenue at approximately **BRL 5.9 million**, followed by Rio de Janeiro (**RJ**) and Minas Gerais (**MG**).

These findings suggest that revenue is concentrated within Brazil's largest economic regions.

### Customer Payment Behaviour

Credit Cards accounted for approximately **74%** of all payments, making them the preferred payment method.

Boleto represented **19%** of transactions, while Vouchers accounted for **5%**.

These results indicate that customers strongly prefer electronic card payments.


## Key Business Insights

- Revenue is concentrated among a small number of high-performing product categories.
- São Paulo serves as the marketplace's strongest revenue-generating region.
- Credit Cards dominate customer payment preferences.
- The marketplace demonstrates consistent revenue growth throughout the observed period.

## Customer Satisfaction Analysis: Delivery Time vs. Review Score
**Objective**

To investigate whether delivery time is associated with customer satisfaction.

**Visualization**

A clustered column chart comparing Average Review Score across Delivery Time Groups (valid deliveries only).

**Findings**

The analysis indicates that average customer review scores decrease steadily as delivery time increases. Customers who received their orders within shorter delivery periods generally reported higher satisfaction than customers who experienced longer delivery times. This pattern suggests a negative association between delivery time and customer satisfaction.


**Limitation**

Although the analysis demonstrates an association between longer delivery times and lower customer review scores, it does not establish that delivery time alone caused lower satisfaction. Other factors, including product quality, seller communication, packaging, pricing, and customer expectations, may also have influenced customer ratings.



**Business Recommendation**

The company should continue monitoring delivery performance and prioritize reducing delivery delays where operationally feasible. Additionally, low-rated orders should be analyzed alongside customer review comments and seller information to determine whether delivery delays, product quality, or other service factors contributed to customer dissatisfaction.

# Lessons Learned

## Technical Lessons
- Importance of data modeling before visualization.
- Difference between calculated columns and measures.
- Filter propagation affects calculations across related tables.
- Relationships alone do not guarantee correct filter context.
- Visual filters, page filters, and report filters serve different purposes.

## Analytical Lessons
- Correlation does not imply causation.
- Every insight should be supported by evidence.
- Every visualization should answer a business question.
- Business recommendations should be based on analytical findings rather than assumptions.

## Personal Reflection
This project strengthened my understanding that Business Intelligence is not about creating attractive dashboards. It is about understanding the business problem, preparing reliable data, producing trustworthy insights, and communicating recommendations that support decision-making.
