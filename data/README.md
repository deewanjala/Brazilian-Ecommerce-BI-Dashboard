# 📂 Data Folder

## Overview

This folder contains information about the dataset used in this Business Intelligence project.

Due to the size of the original dataset, the raw data files are **not included** in this repository.


## Dataset

**Brazilian E-Commerce Public Dataset by Olist**

The dataset contains anonymized information about orders placed on the Olist platform between 2016 and 2018.

It includes multiple related tables covering:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Sellers
- Geolocation
- Product Categories


## Data Source

The dataset is publicly available on Kaggle:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce


## Data Preparation

The following data preparation steps were performed before analysis:

- Imported tables into Power BI.
- Verified data types.
- Created relationships between tables.
- Built a Calendar table for time-based analysis.
- Created calculated columns including:
  - Delivery Days
  - Delivery Time Group
  - Valid Delivery
- Investigated missing and inconsistent records.
- Excluded invalid delivery records from delivery performance analysis while preserving the original dataset.


## Notes

The original dataset remains unchanged.

Cleaning and transformations were performed within Power BI to preserve the integrity of the raw data and ensure reproducibility of the analysis.