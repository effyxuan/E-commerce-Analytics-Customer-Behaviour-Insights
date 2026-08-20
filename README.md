# E-commerce Analytics & Customer Behaviour Insights

## Overview

This project analyzes a synthetic multi-table e-commerce dataset to identify **revenue drivers, product performance, customer purchasing behaviour, basket composition, and conversion bottlenecks**.

Using **SQL (DuckDB)** and **Python**, the analysis combines exploratory data analysis with three business-focused questions covering **product and inventory health, customer purchasing diversity, and conversion funnel performance**.

The analysis identifies a key revenue growth opportunity: **customers and orders with greater purchasing diversity contribute disproportionately to platform revenue**, while the largest conversion bottleneck occurs before add-to-cart.

---

## Analytical Framework

The project follows a structured analytical workflow:

```text
Data Quality & Exploratory Data Analysis
                ↓
Product & Revenue Performance
                ↓
Business Questions
       ┌────────┼────────┐
       ↓        ↓        ↓
      Q1       Q2       Q3
       ↓        ↓        ↓
 Product &   Customer &  Conversion
 Inventory    Basket      Funnel
   Health    Behaviour   Optimization
       └────────┼────────┘
                ↓
      Key Findings & Recommendations
                ↓
            Limitations
```

### Business Areas

**1. Product Performance & Inventory Health**

Evaluate revenue distribution across categories, brands, and products, and assess SKU-level sales velocity and inventory health.

**2. Customer Purchasing Behaviour & Basket Impact**

Segment customers based on purchasing diversity and compare single-category versus cross-category baskets to quantify their revenue contribution.

**3. Conversion Funnel Optimization**

Analyze customer behaviour across **View → Cart → Purchase** and identify the major drop-off stages and category-level conversion differences.

---

# Dataset

**Source:** [Kaggle — E-commerce Dataset](https://www.kaggle.com/datasets/abhayayare/e-commerce-dataset/data)

**Author:** YUSUF ALSABBAGH

**Dataset Type:** Synthetic e-commerce retail dataset generated with Python.

The dataset contains six relational tables covering:

| Table         | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| `users`       | User profiles, demographics, and signup information                  |
| `products`    | Product catalogue including category, brand, price, and rating       |
| `orders`      | Order-level transaction records                                      |
| `order_items` | Products, quantities, prices, and item-level revenue within orders   |
| `events`      | User behavioural events including view, cart, wishlist, and purchase |
| `reviews`     | Product review data                                                  |

The dataset is used to examine product performance, customer purchasing patterns, basket composition, and customer journey behaviour.

---

# Exploratory Data Analysis

## 1. Data Quality Check

The dataset was assessed across four dimensions:

* **Completeness** — Missing values across tables and key fields
* **Unique Values** — Unique identifiers and value distributions
* **Consistency** — Cross-table relationships and data consistency
* **Outliers** — Identification of unusual values and distributions

---

## 2. Order Distribution & Main Metrics

The analysis examined:

* Monthly revenue
* Monthly order volume
* Revenue trends
* Overall order and revenue metrics

### Key Observation

Monthly revenue and order volume were analyzed to establish the overall sales pattern before moving into product-level and customer-level analysis.

---

## 3. Product Distribution

Product performance was examined across:

* Brands
* Categories
* Products
* SKUs

The analysis then moved from overall product distribution to more detailed product performance and sales velocity analysis.

---

## 4. Funnel Conversion

A behavioural funnel was constructed using:

**View → Cart → Purchase**

The funnel was analyzed both overall and by product category to identify conversion performance and the largest drop-off stage.

---

# Business Questions

## Q1. Inventory Health & Product Velocity

### Goal

Identify **star products, dead stock, and slow-moving SKUs** to evaluate overall inventory health across the platform.

### Analysis

* **Q1-1 Top Performing Products (Star Products)**
* **Q1-2 Dead Stock (Never Purchased)**
* **Q1-3 Sales Velocity**
* **Q1-4 Category Sales Velocity**

Sales velocity was measured using **average days per unit sold** and analyzed at both SKU and category levels.

### Key Finding

Electronics generated approximately **$1.99M in revenue**, substantially higher than other categories, while its product average price was approximately **$849**.

At the SKU level, product performance varied considerably. Several products required more than **200 days per unit sold**, highlighting potential slow-moving inventory even where products had recorded purchases.

### Business Implication

Revenue concentration and differences in SKU sales velocity suggest that product performance should be monitored at both **category and SKU level** to support merchandising and inventory decisions.

---

## Q2. Cross-Category Purchasing & Revenue Impact

### Goal

Determine whether customers and orders with greater purchasing diversity contribute more revenue.

### Analysis

Two perspectives were used:

**Customer-level analysis**

* Customer segmentation
* Cross-brand purchasing
* Cross-category purchasing
* Average customer spend
* Revenue contribution

**Order-level analysis**

* Basket category diversity
* Single-category vs cross-category baskets
* Average items per order
* Average order value (AOV)
* Revenue contribution

### Key Findings

#### Customer-level

**Cross-brand & cross-category customers** represented:

* **70.7% of customers**
* **89.6% of total revenue**
* Average spend of approximately **$1,100.75**

In comparison, **single-group customers** represented 25.5% of customers and contributed 8.1% of revenue.

#### Order-level

**Cross-category baskets** represented:

* **57.61% of orders**
* **79.11% of revenue**
* **4.17 average items per order**
* **$817.65 AOV**

Single-category baskets represented 42.39% of orders and generated an AOV of $293.52.

Therefore, cross-category baskets generated approximately **2.8x higher AOV** than single-category baskets.

### Business Implication

Purchasing diversity is strongly associated with higher revenue contribution.

The **25.5% of customers classified as single-group customers** represent a significant addressable segment for cross-selling and basket expansion.

---

## Q3. Conversion Funnel Optimization

### Goal

Analyze customer conversion behaviour across:

**View → Cart → Purchase**

and identify the key drop-off stages for optimization.

### Analysis

Conversion performance was evaluated through:

* View → Cart CVR
* Cart → Purchase CVR
* Overall CVR
* Category-level conversion rates
* Category-level funnel drop-off rates

### Key Findings

The overall funnel achieved:

| Funnel Stage    | Conversion Rate |
| --------------- | --------------: |
| View → Cart     |       **21.5%** |
| Cart → Purchase |       **33.3%** |
| View → Purchase |       **7.15%** |

The largest drop-off occurred between **View and Cart**, with approximately **77–80% of users dropping off before adding a product to their cart**.

Category-level overall CVR ranged from **6.76% to 7.58%**, indicating relatively limited differences across categories.

### Business Implication

The analysis suggests that the main optimization opportunity lies in the **product consideration stage**, rather than being driven primarily by category differences.

---

# Key Visualizations

The following visualizations highlight the most important findings from the analysis.

## 1. Revenue by Category

This visualization compares revenue performance across product categories.

<img width="1732" height="460" alt="image" src="https://github.com/user-attachments/assets/e5b94d93-8626-45da-86d1-dca15e487732" />


**Key takeaway:** Electronics is the primary revenue contributor, generating approximately $1.99M in revenue. Its relatively high average product price is an important factor behind its strong revenue performance.

---

## 2. Cross-Category Basket Contribution

This visualization compares the percentage of orders and percentage of revenue contributed by single-category and cross-category baskets.

<img width="1722" height="460" alt="image" src="https://github.com/user-attachments/assets/61f001b5-425e-42a0-b7af-f3470fa20382" />


**Key takeaway:** Cross-category baskets account for **57.61% of orders but 79.11% of revenue**, demonstrating their disproportionate contribution to platform revenue.

---

## 3. Conversion Funnel Drop-off by Category

This visualization compares View → Cart and Cart → Purchase drop-off rates across categories.

<img width="1737" height="466" alt="image" src="https://github.com/user-attachments/assets/23527013-126c-47d2-89a6-158cffb51465" />


**Key takeaway:** View → Cart drop-off remains consistently high across categories, ranging from approximately **77% to 80%**, making the early product consideration stage the primary conversion bottleneck.

---

# Key Findings & Recommendations

## 1. Cross-Category Purchasing Is Strongly Associated with Higher Customer Value

Cross-brand & cross-category customers account for **70.7% of customers but generate 89.6% of total revenue**.

At the order level, cross-category baskets contribute **79.11% of revenue** despite representing 57.61% of orders.

### Recommendation

Prioritize CRM initiatives that encourage customers to expand into additional product categories through:

* Personalized campaigns
* Cross-category product recommendations
* Bundle incentives
* Complementary-product recommendations

**Business objective:** Increase customer purchasing diversity and basket value.

---

## 2. Revenue Performance Is Strongly Influenced by Product Price and Product Mix

Category-level revenue varies substantially despite relatively comparable order volumes. Electronics generated approximately **$1.99M in revenue**, while product average prices and SKU-level performance also varied considerably.

Several products showed sales velocity of more than **200 days per unit sold**, indicating potential slow-moving inventory.

### Recommendation

Monitor SKU-level performance through product performance dashboards to support:

* Merchandising decisions
* Assortment planning
* Inventory management
* Identification of slow-moving products

---

## 3. The Largest Conversion Opportunity Lies Before Add-to-Cart

The overall funnel achieved a **21.5% View → Cart CVR**, while approximately **77–80% of product viewers dropped off before adding products to their carts**.

Category-level CVR differences were relatively small, suggesting that the early product consideration stage is a more important optimization opportunity than category-level targeting alone.

### Recommendation

Improve the product consideration experience through:

* Product page optimization
* Clearer pricing communication
* Stronger product imagery
* Customer reviews and ratings
* Promotional incentives
* Clearer calls-to-action

**Business objective:** Reduce friction before add-to-cart and improve early-stage conversion.

---

# Tech Stack

### Data Analysis

* **DuckDB**
* **SQL**

### Data preparation & notebook workflow

* **Python**
* **Pandas**

### Data Visualization

* **Plotly**

### Environment

* **Google Colab**

---

# Project Structure

```text
E-commerce-Analytics-Customer-Behaviour-Insights/
│
├── assets/
│   ├── top_products_performance.png
│   ├── basket_type_revenue_distribution.png
│   └── conversion_funnel_dropoff.png
│
├── E_commerce_Analytics_&_Customer_Behaviour_Insights_2026.ipynb
│
└── README.md
```

### Notebook Structure

The notebook follows the complete analysis from data preparation to business recommendations:

```text
01. Overview
02. Analytical Framework
03. Dataset Details

EDA — Exploratory Data Analysis
├── 1. Data Quality Check
│   ├── 1-1 Completeness
│   ├── 1-2 Check Unique Value
│   ├── 1-3 Consistency
│   └── 1-4 Outlier
│
├── 2. Order Distribution & Main Metrics
│   ├── 2-1 Monthly Revenue & Order Volume
│   └── 2-2 Key Metrics
│
├── 3. Product Distribution
│   ├── 3-1 Top Brands / Categories / Products
│   └── 3-2 SKU Distribution
│
└── 4. Funnel Conversion

Business Questions
├── Q1. Inventory Health & Product Velocity
│   ├── Q1-1 Top Performing Products
│   ├── Q1-2 Dead Stock
│   ├── Q1-3 Sales Velocity
│   └── Q1-4 Category Sales Velocity
│
├── Q2. Cross-Category Purchasing & Revenue Impact
│   ├── Q2-1 Customer Segmentation
│   ├── Q2-2 Basket Category Diversity
│   └── Q2-3 Basket Diversity
│
└── Q3. Conversion Funnel Optimization

Key Findings & Recommendations
└── Limitations
```

---

# Analysis Workflow

The project connects exploratory analysis with business-oriented SQL analysis:

```text
Data Quality
     ↓
EDA & Business Metrics
     ↓
Product Performance
     ↓
Inventory & Sales Velocity
     ↓
Customer Segmentation
     ↓
Basket Diversity
     ↓
Conversion Funnel
     ↓
Key Findings
     ↓
Business Recommendations
```

---

# Limitations

This project uses a **synthetic e-commerce dataset**.

Key limitations include:

* Limited brand differentiation
* Limited transaction scale
* Synthetic purchasing behaviour
* Potential limitations in generalising category-level purchasing patterns
* Seasonal patterns may not fully represent real-world e-commerce behaviour

Therefore, findings should be interpreted as analytical patterns within the dataset rather than direct predictions of real-world customer behaviour.

---

# Conclusion

This project demonstrates how **SQL and Python can be used to translate e-commerce data into actionable business insights**.

Three key opportunities were identified:

1. **Increase customer purchasing diversity** — Cross-category customers and baskets contribute disproportionately to platform revenue.
2. **Improve product and inventory management** — Large differences in product revenue, price, and sales velocity highlight opportunities for SKU-level monitoring.
3. **Optimize the early conversion journey** — The View → Cart stage represents the largest funnel bottleneck, with approximately 77–80% drop-off.

Overall, the analysis connects **product performance, customer behaviour, basket composition, and conversion performance** to practical e-commerce growth opportunities.
