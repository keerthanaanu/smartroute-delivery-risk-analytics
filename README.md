# SmartRoute: Supply Chain Delivery Risk and Operational Efficiency Analytics

> **Data & Business Analytics Project** \| **MySQL + Microsoft Power
> BI**

An interactive business intelligence project that explores e-commerce
order fulfilment, delivery risk, shipping efficiency, customer and
geographical order patterns, and product/order activity.

------------------------------------------------------------------------

## 1. Author & Training Details

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  **Student Name**                    Keerthana G

  **Student Code**                    AF05362631

  **Training Organization**           Anudip Foundation

  **Course**                          Data & Business Analytics With AI

  **Project Name**                    SmartRoute Supply Chain Delivery
                                      Risk and Operational Efficiency
                                      Analytics
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Project Overview

SmartRoute analyzes historical e-commerce order and shipment records to
understand how orders move through the delivery process. The dashboards
bring together order volume, delivery status, late-delivery risk, actual
versus scheduled shipping duration, customer segments, geographical
distribution, product demand, and order status.

The project is an **operations and delivery performance analysis**, not
a sales-revenue or profit analysis. It does not calculate sales revenue,
profit, or sales growth. Instead, it focuses on order fulfilment and
operational indicators available in the selected dataset.

### Business domain

-   E-commerce operations
-   Order fulfilment
-   Shipping and logistics
-   Delivery performance
-   Customer and product order patterns

### Main objectives

-   Monitor overall order and customer activity.
-   Identify late-delivery patterns and risk across shipping modes and
    markets.
-   Compare actual shipping duration with scheduled shipping duration.
-   Explore order distribution by customer segment, country, and region.
-   Understand product order frequency, category quantities, and
    order-status patterns.

------------------------------------------------------------------------

## 3. Problem Statement

E-commerce operations involve multiple shipping modes, markets, customer
groups, products, and order statuses. Without a consolidated view, it
can be difficult to identify where delivery delays occur, which shipping
modes take longer, and how order activity varies across locations and
products.

This project uses MySQL and Power BI to organize and analyze the
available order-level data and present the findings through five
interactive dashboard pages. The analysis supports operational
monitoring and helps identify areas that may require further
investigation.

------------------------------------------------------------------------

## 4. Dataset & Source

**Dataset name:** DataCo Smart Supply Chain Dataset (also referred to as
the DataCo Global Supply Chain dataset).

**Source name:** DataCo dataset.

The dataset contains historical e-commerce order, customer, product,
shipping, delivery, and geographical information. The project uses the
fields relevant to delivery and operational analysis.

### Fields used in the analysis

The selected fields cover areas such as:

-   **Order details:** Order ID, Order Item ID, Order Date, Order
    Status, Order Item Quantity, Type
-   **Shipping and delivery:** Shipping Date, Shipping Mode, Days for
    Shipping (Real), Days for Shipment (Scheduled), Delivery Status,
    Late Delivery Risk
-   **Customer details:** Customer ID, Customer Segment
-   **Product details:** Product Name, Category Name
-   **Geographical details:** Market, Order Country, Order Region
-   **Other retained descriptive fields:** Department Name, where
    applicable

> The original dataset contains additional fields, including sales- and
> profit-related attributes. This project does not use those fields to
> perform sales or profitability analysis. The analysis is scoped to the
> retained operational fields.

### Dataset scale shown in the report

The dashboard displays approximately **66K orders**, **21K customers**,
and **118 products**. The order-item visualizations show approximately
**180.5K order-item records**. These are dashboard-level figures and may
vary with filters and the aggregation used.

**Data preparation note:** The project retained a focused subset of the
original dataset's columns for the stated analysis. The exact row count
and final column count should be confirmed against the final
imported/cleaned table before submission.

------------------------------------------------------------------------

## 5. Tools & Technologies

  -----------------------------------------------------------------------
  Tool / Technology                   Purpose
  ----------------------------------- -----------------------------------
  **MySQL**                           Database creation, data storage,
                                      and SQL querying

  **MySQL Workbench**                 Database management and query
                                      execution

  **Microsoft Power BI Desktop**      Data transformation, measures,
                                      interactive visuals, and dashboards

  **Power Query**                     Data inspection and cleaning

  **DAX**                             Calculated measures and KPI
                                      calculations

  **CSV**                             Dataset file format
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Project Workflow

1.  **Dataset acquisition** -- Obtained the DataCo supply chain/order
    dataset.
2.  **Data inspection** -- Reviewed the available fields and identified
    columns relevant to delivery and operational analysis.
3.  **Data selection and cleaning** -- Retained relevant columns and
    checked data quality, including blank/null values, data types, and
    duplicate records as part of the preparation process.
4.  **MySQL database setup** -- Created the project database and
    imported the dataset into a table.
5.  **Power BI connection** -- Connected Power BI Desktop to the MySQL
    database.
6.  **Data preparation** -- Reviewed the imported table and prepared
    fields for reporting.
7.  **DAX measures** -- Created measures for order, customer, product,
    delivery, and shipping indicators.
8.  **Dashboard development** -- Built five report pages with KPI cards,
    charts, slicers, and business insights.
9.  **Validation** -- Reviewed visual outputs and checked that the
    displayed insights matched the selected fields and aggregations.

------------------------------------------------------------------------

## 7. Dashboard Pages

The Power BI report contains **five dashboard pages**.

### Page 1 -- Delivery Overview Analysis

**Purpose:** Provides a high-level summary of order volume, customer
count, shipping-mode distribution, market distribution, and delivery
status.

**Components:** - KPI cards: Total Orders, Total Customers, Late
Delivery Percentage - Column chart: Total Orders by Shipping Mode - Bar
chart: Total Orders by Market - Doughnut chart: Total Orders by Delivery
Status - Slicer: Order Date - Business insight area: Highlights the
leading shipping mode, market, and delivery-status distribution

**Business questions:** - How many orders and customers are represented
in the report? - Which shipping mode has the highest order count? -
Which market has the highest order count? - How are orders distributed
across delivery statuses?

### Page 2 -- Late Delivery and Risk Analysis

**Purpose:** Focuses on late-delivery patterns and the relationship
between delivery risk, shipping modes, and markets.

**Components:** - KPI cards: Late Delivery Orders, On-Time Delivery
Orders, Late Delivery Percentage - Stacked column chart: Late Delivery
Risk by Shipping Mode - Bar chart: Late Delivery Orders by Market -
Doughnut chart: Order-item count by Delivery Status - Slicer: Shipping
Mode - Business insight area: Identifies shipping modes and markets with
higher late-delivery counts/risk

**Business questions:** - How many orders are classified as late versus
on time? - Which shipping mode has the highest count of
late-delivery-risk order items? - Which market has the highest number of
late-delivery orders? - What is the distribution of order items across
delivery statuses?

### Page 3 -- Shipping and Logistics Analysis

**Purpose:** Compares actual shipping duration with scheduled shipping
duration across shipping modes and examines average shipping duration by
market.

**Components:** - KPI cards: Average Shipping Days, Average Scheduled
Shipping Days, Total Orders - Bar chart: Average Shipping Days by
Shipping Mode - Clustered column chart: Average Actual and Scheduled
Shipping Days by Shipping Mode - Line chart: Average Shipping Days by
Market (as shown in the report) - Slicer: Shipping Mode - Business
insight area: Highlights shipping modes with longer average duration and
differences between actual and scheduled duration

**Business questions:** - Which shipping modes have the highest average
actual shipping duration? - How does actual shipping duration compare
with scheduled duration for each shipping mode? - Which market has the
highest average shipping duration?

### Page 4 -- Geographical and Customer Analysis

**Purpose:** Explores order distribution across customer segments,
countries, and geographical regions.

**Components:** - KPI cards: Total Orders, Total Customers, Total
Products - Doughnut chart: Total Orders by Customer Segment - Bar chart:
Total Orders by Order Country - Column chart: Total Orders by Order
Region - Slicer: Customer Segment - Business insight area: Identifies
the leading customer segment, country, and region by order count

**Business questions:** - Which customer segment has the highest number
of orders? - Which country has the highest number of orders? - Which
order region has the highest number of orders? - How does the order
distribution change across customer segments?

### Page 5 -- Product and Order Analysis

**Purpose:** Examines frequently ordered products, order-status
distribution, and quantities across product categories.

**Components:** - KPI cards: Total Products, Total Orders, Total
Customers - Bar chart: Order-item count by Product Name - Doughnut
chart: Order-item count by Order Status - Column chart: Order Item
Quantity by Category Name - Slicer: Customer Segment - Business insight
area: Highlights frequently ordered products, common order statuses, and
categories with higher ordered quantities

**Business questions:** - Which product has the highest number of order
items? - Which order status has the highest order-item count? - Which
product category has the highest total order quantity? - How does
product order activity vary by customer segment?

------------------------------------------------------------------------

## 8. DAX Measures & Report Aggregations

The report uses measures and visual-level aggregations such as:

-   **Total Orders** -- Counts distinct order IDs.
-   **Total Customers** -- Counts distinct customer IDs.
-   **Total Products** -- Counts distinct product names.
-   **Late Delivery Orders** -- Counts orders classified as late
    delivery, according to the report's delivery-status logic.
-   **On-Time Delivery Orders** -- Counts orders classified as on-time
    delivery, according to the report's delivery-status logic.
-   **Late Delivery Percentage** -- Calculates the late-delivery share
    using the defined late-delivery and total-order measures.
-   **Average Shipping Days** -- Calculates the average actual shipping
    duration.
-   **Average Scheduled Shipping Days** -- Calculates the average
    scheduled shipping duration.
-   **Order-item count** -- Counts Order Item ID records in product,
    delivery-status, and risk visuals.
-   **Order item quantity** -- Sums Order Item Quantity for
    category-level quantity analysis.

> Use the exact DAX definitions from the final `.pbix`/`.sql` project
> files when documenting implementation details. The measure
> descriptions above explain their intended analytical purpose.

------------------------------------------------------------------------

## 9. Key Findings Presented

The dashboard screenshots and selected filters show patterns such as:

-   Standard Class has the highest order volume among the displayed
    shipping modes.
-   Europe has the highest order count among the displayed markets in
    the overview.
-   The report highlights late-delivery risk by shipping mode and
    late-delivery counts by market.
-   Actual and scheduled shipping durations can be compared to identify
    differences by shipping mode.
-   Consumer is the largest customer segment in the displayed customer
    analysis.
-   The United States has the highest order count among the countries
    shown in the report.
-   The Perfect Fitness Perfect Rip Deck is the leading product by
    order-item count in the displayed product analysis.
-   Complete is the largest order-status category in the displayed
    order-status distribution.
-   Cleats is the leading category by total order-item quantity in the
    displayed category chart.

These findings describe the report view and its current data/filter
context. They should be rechecked if the dataset, filters, or measures
are changed.

------------------------------------------------------------------------

## 10. Project Outcomes

-   Consolidated order, customer, product, shipping, and delivery
    information into an interactive reporting solution.
-   Created a five-page Power BI report for delivery overview, delivery
    risk, shipping efficiency, geography/customer patterns, and
    product/order activity.
-   Used KPI measures and visualizations to make operational patterns
    easier to explore.
-   Enabled users to filter the report by order date, shipping mode, and
    customer segment.
-   Demonstrated an end-to-end analytics workflow using MySQL, Power
    Query, DAX, and Power BI.

------------------------------------------------------------------------

## 11. Repository Structure

A suggested GitHub repository structure:

``` text
SmartRoute-Delivery-Analytics/
│
├── Dataset/
│   ├── README.md
│   └── (Place the permitted dataset file here, if redistribution is allowed)
│
├── SQL/
│   └── project_queries.sql
│
├── PowerBI/
│   └── SmartRoute_Delivery_Analytics.pbix
│
├── Screenshots/
│   ├── Dashboard1_Delivery_Overview.png
│   ├── Dashboard2_Late_Delivery_Risk.png
│   ├── Dashboard3_Shipping_Logistics.png
│   ├── Dashboard4_Geographical_Customer.png
│   └── Dashboard5_Product_Order.png
│
├── Documentation/
│   └── Project_Report.pdf
│
└── README.md
```

### Dashboard Screenshots

Add your actual Power BI screenshots to the `Screenshots/` folder using
the filenames below. The image links will display once those files are
committed to GitHub.

#### 1. Delivery Overview Analysis

![Delivery Overview
Dashboard](Screenshots/Dashboard1_Delivery_Overview.png)

#### 2. Late Delivery and Risk Analysis

![Late Delivery and Risk
Dashboard](Screenshots/Dashboard2_Late_Delivery_Risk.png)

#### 3. Shipping and Logistics Analysis

![Shipping and Logistics
Dashboard](Screenshots/Dashboard3_Shipping_Logistics.png)

#### 4. Geographical and Customer Analysis

![Geographical and Customer
Dashboard](Screenshots/Dashboard4_Geographical_Customer.png)

#### 5. Product and Order Analysis

![Product and Order Dashboard](Screenshots/Dashboard5_Product_Order.png)

------------------------------------------------------------------------

## 12. How to Use

1.  Clone or download this repository.
2.  Open the SQL script in MySQL Workbench and configure the
    database/table names if required.
3.  Import the dataset into your local MySQL instance, subject to the
    dataset's licence and source terms.
4.  Open the `.pbix` file in Power BI Desktop.
5.  Update the MySQL connection settings to match your local server and
    credentials.
6.  Refresh the data to load the report.

**Note:** The dataset and database connection are not embedded in this
README. Users need access to the dataset and a configured MySQL instance
to refresh the report.

------------------------------------------------------------------------

## 13. Conclusion

-   SmartRoute provides a consolidated view of e-commerce order
    fulfilment, delivery risk, shipping duration, customer/geographical
    order patterns, and product/order activity.
-   The five interactive Power BI pages help users explore operational
    performance and identify areas that may need further investigation.

------------------------------------------------------------------------

## 14. Credits & Data Use

-   **Training Organization:** Anudip Foundation
-   **Course:** Data & Business Analytics With AI
-   **Dataset attribution:** DataCo Smart Supply Chain Dataset.
-   Please consult the original dataset download page and its
    licence/terms before redistributing the dataset. Do not upload
    restricted or third-party data to GitHub without permission.

------------------------------------------------------------------------

*Prepared as an academic Data & Business Analytics project.*
