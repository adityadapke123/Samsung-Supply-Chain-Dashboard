# Samsung Supply Chain & Logistics Analytics

**Operational Analytics | Supply Chain Management | Business Intelligence**

A Power BI analytics project designed to monitor financial performance, inventory, supplier performance, shipments and customer activity through a centralized dashboard.

## Dashboard Preview

![Supply Chain Dashboard](Screenshot%202026-05-27%20011412.png)

## Business Problem

Supply chain operations generate data across procurement, production, inventory, shipments and sales.

Analyzing these areas separately can make it difficult to identify operational inefficiencies and understand overall business performance.

This project brings these areas together into a centralized reporting dashboard to support business analysis and operational decision-making.

## Business Objectives

- Monitor revenue, profit and profitability.
- Analyze supplier lead times.
- Track inventory levels across products.
- Monitor shipment and delivery quantities.
- Compare revenue across customer sales channels.
- Provide a centralized view of supply chain performance.

## Tools and Technologies

| Tool | Application |
|---|---|
| Excel | Dataset exploration |
| Power BI | Data visualization and reporting |
| DAX | KPI calculations |
| Data Modeling | Analysis across related business datasets |

## Dataset Structure

The repository contains ten CSV files covering different areas of supply chain operations.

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

## Dashboard KPIs

| Metric | Displayed Result |
|---|---:|
| Total Revenue | 176.95M |
| Total Profit | 48.56M |
| Profit Margin (approximately) | 27% |
| Order Quantity | 129K |
| Sales Quantity | 187K |
| Total Shipments | 8K |
| Shipment Quantity | 3M |
| Delivered Quantity | 187K |
| Inventory Value | 160K |

Values are taken from the existing dashboard preview. Currency and quantity units should be confirmed against the dataset.

## Business Insights

### Financial Performance

The dashboard reports total revenue of 176.95 million and profit of 48.56 million, indicating an overall profit margin of approximately 27%.

### Sales Channel Performance

Amazon shows the highest revenue among the sales channels displayed in the dashboard.

### Inventory Analysis

Product-level inventory visualization highlights differences in stock allocation across product categories.

### Supplier Performance

Supplier lead-time comparisons provide a starting point for evaluating procurement performance and identifying potential delays.

## Business Recommendations

- Monitor profitability alongside revenue growth.
- Review stock allocation across product categories.
- Track supplier lead times to identify potential procurement bottlenecks.
- Compare sales channel performance to support business planning.
- Investigate shipment and delivery discrepancies using consistent KPI definitions.

## Repository Contents

- Dashboard screenshot
- Customer, date, facility, product and supplier datasets
- Inventory, procurement, production, sales and shipment datasets
- Project documentation

## Project Limitations

- This is an independent portfolio project, not an official Samsung business report.
- Dataset provenance and measurement units require further confirmation.
- Dashboard findings represent the available dataset rather than verified Samsung business performance.
- The original Power BI project file is not currently included in the repository.

## Skills Demonstrated

Power BI | DAX | Excel | Data Modeling | Supply Chain Analytics | Operational Analytics | KPI Reporting | Business Intelligence | Data Visualization

## Author

**Aditya Laxman**
