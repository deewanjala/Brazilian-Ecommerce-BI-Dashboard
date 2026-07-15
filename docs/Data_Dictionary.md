# Data Dictionary

## Project

**Business Sales Dashboard from E-Commerce Data**

Dataset: Brazilian E-Commerce Public Dataset by Olist



## 1. Orders Table

| Column | Description |
|---------|-------------|
| order_id | Unique order identifier |
| customer_id | Customer who placed the order |
| order_status | Current order status |
| order_purchase_timestamp | Purchase date and time |
| order_approved_at | Order approval timestamp |
| order_delivered_carrier_date | Date shipped by carrier |
| order_delivered_customer_date | Delivery date |
| order_estimated_delivery_date | Estimated delivery date |

## Entity Relationship Overview

Customers
    │
    │ customer_id
    ▼
Orders
    │
    ├──────── order_items
    │              │
    │              ▼
    │          Products
    │
    ├──────── Payments
    │
    ├──────── Reviews
    │
    └──────── Sellers

## Notes

This table is the central fact table and connects customers, products, payments, and reviews.

## Customers

Contains customer identification and location information.

Primary Key:
- customer_id


## Order Items

Contains every product purchased in each order.

Primary Key:
- order_id
- order_item_id

Foreign Keys:
- order_id
- product_id
- seller_id


## Products

Contains product details.

Primary Key:
- product_id


## Payments

Contains payment methods and payment values.

Primary Key:
- order_id


## Reviews

Contains customer review scores and comments.

Primary Key:
- review_id

Foreign Key:
- order_id


## Sellers

Contains seller information.

Primary Key:
- seller_id

## Geolocation

Contains Brazilian ZIP code coordinates.


## Product Category Translation

Maps Portuguese category names to English.