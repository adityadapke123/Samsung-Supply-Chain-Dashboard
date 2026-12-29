# Samsung Supply Chain & Logistics Analytics

**Supply Chain Analytics | Operational Performance | Business Intelligence**

A Power BI project designed to analyze financial performance, inventory, supplier performance, shipments and customer activity through a centralized dashboard.

## Dashboard Preview

![Samsung Supply Chain Dashboard](Dashboard_Preview.png)

## Business Problem

Supply chain operations generate data across procurement, production, inventory, shipments and sales. Analyzing these activities separately makes it difficult to understand overall operational and financial performance.

This project consolidates key business metrics into a centralized dashboard to support operational analysis and business decision-making.

## Business Objectives

- Monitor revenue, profit and profitability.
- Evaluate supplier lead times.
- Track inventory levels across products.
- Monitor shipment and delivery quantities.
- Compare revenue across sales channels.
- Provide a consolidated view of supply chain performance.

## Tools and Technologies

| Tool | Application |
|---|---|
| Excel | Dataset exploration |
| Power BI | Data visualization and dashboard development |
| DAX | KPI calculations |
| Data Modeling | Analysis across related business datasets |

## Dataset Structure

The project contains ten CSV files representing different areas of supply chain operations.

### Dimension Tables

| File | Description |
|---|---|
| dim_customer.csv | Customer information |
| dim_date.csv | Date information |
| dim_facility.csv | Facility information |
| dim_product.csv | Product information |
| dim_supplier.csv | Supplier information |

### Fact Tables

| File | Description |
|---|---|
| fact_inventory.csv | Inventory records |
| fact_procurement.csv | Procurement records |
| fact_production.csv | Production records |
| fact_sales.csv | Sales records |
| fact_shipment.csv | Shipment records |

## Key Performance Indicators

| Metric | Dashboard Result |
|---|---:|
| Total Revenue | 176.95M |
| Total Profit | 48.56M |
| Profit Margin | 27.44% |
| Order Quantity | 129K |
| Sales Quantity | 187K |
| Total Shipments | 8K |
| Shipment Quantity | 3M |
| Delivered Quantity | 187K |
| Inventory Value | 160K |

Values are displayed using the dashboard's existing number formatting. Currency and quantity units require confirmation against the dataset.

## KPI Calculation

Profit margin is calculated using the following DAX measure:

    Profit Margin % = DIVIDE([Profit], [Total_Revenue])

The result is formatted as a percentage.

## Business Insights

### Financial Performance

The dashboard reports revenue of 176.95 million and profit of 48.56 million, resulting in a profit margin of 27.44%.

### Sales Channel Performance

Amazon records the highest revenue among the sales channels displayed in the dashboard.

### Inventory Analysis

Product-level inventory visualization highlights differences in stock allocation across product categories.

### Supplier Performance

Supplier lead-time comparisons provide a starting point for evaluating procurement performance and identifying potential operational delays.

## Business Recommendations

- Monitor profitability alongside revenue growth.
- Review inventory allocation across product categories.
- Track supplier lead times to identify procurement bottlenecks.
- Compare sales channel performance to support business planning.
- Investigate shipment and delivery discrepancies using consistent KPI definitions.

## Repository Structure

| File | Description |
|---|---|
| Samsung_Supply_Chain_Analytics.pbix | Original Power BI report |
| Dashboard_Preview.png | Updated dashboard screenshot |
| dim_*.csv | Dimension datasets |
| fact_*.csv | Transaction and operational datasets |
| README.md | Project documentation |

## How to Explore the Project

1. Download the Power BI file and CSV datasets.
2. Open the report using Power BI Desktop.
3. Update the local dataset paths in Power Query if required.
4. Explore the dashboard, data model and DAX measures.

## Project Limitations

- This is an independent portfolio project, not an official Samsung business report.
- Dataset provenance and measurement units require further confirmation.
- Findings represent the available dataset rather than verified Samsung business performance.
- Business recommendations require further operational validation before implementation.

## Skills Demonstrated

Power BI | DAX | Excel | Data Modeling | Supply Chain Analytics | Operational Analytics | KPI Reporting | Business Intelligence | Data Visualization

## Author

**Aditya Laxman**
