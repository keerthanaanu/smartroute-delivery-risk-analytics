# SmartRoute: Supply Chain Delivery Risk & Operational Efficiency Analytics

## Project Overview

SmartRoute is a data analytics project focused on e-commerce order management, delivery performance, and shipping operations. It uses the **DataCo Global Smart Supply Chain dataset** to explore delivery risks, shipping-duration variations, geographical order patterns, customer segments, product demand, and order statuses.

The project uses **MySQL** for database management and **Microsoft Power BI** for data analysis and interactive dashboard development. The dashboards present operational information in a clear format to support data-driven decision-making.

## Problem Statement

E-commerce businesses manage large volumes of orders across products, customers, markets, countries, and shipping methods. Delivery delays, variations in shipping duration, changes in order status, and geographical differences can make operational monitoring challenging.

Without structured analysis, it can be difficult to identify late-delivery risks, understand shipping performance, monitor order patterns, and evaluate product demand. This project analyses these areas using database and business intelligence tools.

## Project Objectives

- Analyse overall order and delivery performance using relevant business metrics.
- Identify late-delivery risks across shipping modes and markets.
- Compare actual shipping duration with scheduled shipping duration.
- Analyse customer segments and geographical order distribution.
- Explore product demand, order quantities, and order-status patterns.
- Present findings through interactive Power BI dashboards.

## Dataset Information

| Item | Details |
|---|---|
| Dataset name | DataCo Smart Supply Chain Dataset |
| Dataset source | [Mendeley Data – DataCo Smart Supply Chain Dataset](https://data.mendeley.com/datasets/8gx2fvg2k6/5) |
| Format | CSV |
| Number of records | 180,519 |
| Main fields | Order ID, Customer ID, Product Name, Shipping Mode, Delivery Status, Late Delivery Risk, Order Date, Shipping Date, Market, and Order Country |

The dataset is used to analyse order, delivery, shipping, customer, geographical, and product-related information.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| MySQL | Database creation and data management |
| MySQL Workbench | SQL operations and database handling |
| Microsoft Power BI | Interactive dashboard development and reporting |
| Power Query Editor | Data transformation and cleaning |
| DAX | Calculated measures and KPI creation |

## Project Workflow

1. **Data Collection:** Obtained the DataCo Smart Supply Chain dataset in CSV format.
2. **Database Management:** Created a database in MySQL Workbench and imported the dataset.
3. **Data Connection and Cleaning:** Connected the MySQL data source to Power BI and performed data cleaning using Power Query Editor.
4. **Data Analysis:** Used SQL and Power BI to examine delivery, shipping, customer, geographical, and product information.
5. **Dashboard Development:** Created DAX measures and developed interactive Power BI dashboard pages.
6. **Documentation:** Organised the project report, SQL script, Power BI file, and dashboard screenshots in the project folders.

## Power BI Dashboard Pages

The project contains five dashboard pages. Each page focuses on a different aspect of supply chain delivery and operational performance.

### 1. Delivery Overview Analysis

**Purpose:** Understand overall order and delivery performance.

- **KPI cards:** Total Orders, Total Customers, and Late Delivery Percentage.
- **Visuals:** Orders by Shipping Mode, Orders by Market, and Delivery Status Distribution.
- **Slicer:** Order Date.
- **Analysis:** Highlights the most common delivery status, the shipping mode with the highest order volume, and the leading market.

**Screenshot:**

<img width="1197" height="735" alt="Dashboard 1" src="https://github.com/user-attachments/assets/66a0ae05-2fee-44b9-a3e6-6bc88966aca5" />



### 2. Late Delivery and Risk Analysis

**Purpose:** Identify late-delivery risks across shipping modes and markets.

- **KPI cards:** Late Delivery Orders, On-Time Delivery Orders, and Late Delivery Percentage.
- **Visuals:** Late Delivery Risk by Shipping Mode, Delivery Status Distribution, and Late Delivery Orders by Market.
- **Slicer:** Shipping Mode.
- **Analysis:** Helps identify shipping modes and markets with higher late-delivery risk.

**Screenshot:**

<img width="1196" height="740" alt="Dashboard 2" src="https://github.com/user-attachments/assets/5b69d1fc-8803-4cd1-88e7-703f0205bb23" />




### 3. Shipping and Logistics Analysis

**Purpose:** Evaluate shipping duration and operational efficiency.

- **KPI cards:** Average Shipping Days, Average Scheduled Shipping Days, and Total Orders.
- **Visuals:** Average Shipping Days by Shipping Mode, Actual vs. Scheduled Shipping Days, and Average Shipping Days by Market.
- **Slicer:** Shipping Mode.
- **Analysis:** Compares shipping duration across shipping modes and markets and highlights differences between actual and scheduled shipping days.

**Screenshot:**

<img width="1198" height="742" alt="Dashboard 3" src="https://github.com/user-attachments/assets/b8490766-45dc-45a5-882b-ee6708a9b005" />




### 4. Geographical and Customer Analysis

**Purpose:** Understand geographical order distribution and customer segments.

- **KPI cards:** Total Orders, Total Customers, and Total Products.
- **Visuals:** Orders by Customer Segment, Top 10 Countries by Orders, and Orders by Region.
- **Slicer:** Customer Segment.
- **Analysis:** Identifies leading customer segments, countries, and geographical regions based on order volume.

**Screenshot:**

<img width="1193" height="736" alt="Dashboard 4" src="https://github.com/user-attachments/assets/1ae0ed99-272f-458b-a65f-4b0cab9cd764" />




### 5. Product and Order Analysis

**Purpose:** Analyse product demand and order-status distribution.

- **KPI cards:** Total Products, Total Orders, and Total Customers.
- **Visuals:** Order Items by Product Name, Order Items by Order Status, and Order Quantity by Category.
- **Slicer:** Customer Segment.
- **Analysis:** Highlights frequently ordered products, common order statuses, and categories with higher order quantities.

**Screenshot:**

<img width="1192" height="742" alt="Dashboard 5" src="https://github.com/user-attachments/assets/c28731fb-f537-40fb-90eb-b8d79b0d8d03" />



## Repository Structure

```text
SmartRoute-Delivery-Risk-and-Operational-Efficiency-Analytics/
│
├── Dataset/
│   ├── Raw_Data/
│   └── Cleaned_Data/
│
├── SQL/
│   └── smartroute_analysis.sql
│
├── PowerBI/
│   └── Smartroute Analysis.pbix
│
├── Screenshots/
│   ├── Dashboard1_Delivery_Overview.png
│   ├── Dashboard2_Late_Delivery_Risk.png
│   ├── Dashboard3_Shipping_Logistics.png
│   ├── Dashboard4_Geographical_Customer.png
│   └── Dashboard5_Product_Order.png
│
├── Documentation/
│   └── SmartRoute Supplychain Delivery Risk and Operational Efficiency Analysis .pdf
│
└── README.md
```

## How to Use This Repository

1. Clone or download this repository.
2. Open the SQL script in MySQL Workbench and review the database queries.
3. Make sure the dataset is available in the `Dataset/` folder and update any file paths in the SQL script if required.
4. Open the `.pbix` file in Microsoft Power BI Desktop.
5. If prompted, configure the data-source connection for your local MySQL environment.
6. Use the dashboard pages and the screenshots in the `Screenshots/` folder to review the project analysis.


## Project Outcomes

- Analyses overall order and delivery performance.
- Examines late-delivery risks across shipping modes and markets.
- Compares actual and scheduled shipping durations.
- Explores customer segments and geographical order distribution.
- Identifies product and order-status patterns.
- Presents the analysis through five Power BI dashboard pages.

## Author Details

| Field | Details |
|---|---|
| Student Code | AF05362631 |
| Student Name | Keerthana G |
| Training Organization | Anudip Foundation |
| Course | Data & Business Analytics With AI |
| Project Name | SmartRoute Supply Chain Delivery Risk and Operational Efficiency Analytics |

---


