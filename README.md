# SupplyChainandInventoryAnalysis
The Supply Chain &amp; Inventory Analytics project is an interactive Power BI dashboard designed to analyze retail sales performance, inventory levels, product profitability, and transaction trends.
# Supply Chain & Inventory Analytics | Power BI Project

## Project Overview

The **Supply Chain & Inventory Analytics** project is an interactive Power BI dashboard designed to analyze retail sales performance, inventory levels, product profitability, and transaction trends.

The objective of this project is to transform raw retail sales and inventory data into meaningful business insights that can help organizations improve inventory management, understand product performance, monitor profitability, and make informed business decisions.

This project combines sales and inventory analysis to provide a broader view of retail business operations and identify opportunities for better demand planning, stock optimization, and operational efficiency.

## Project Objectives

- Analyze overall retail sales and profitability.
- Monitor inventory quantity and inventory value.
- Evaluate product and category-wise sales performance.
- Identify top-performing products and business divisions.
- Analyze monthly sales, profit, and transaction trends.
- Understand the relationship between sales performance and inventory management.
- Provide actionable recommendations for improving business performance.

## Tools and Technologies

- **Power BI Desktop:** Dashboard development and data visualization.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculated measures and analytical calculations.
- **Microsoft Excel / CSV:** Dataset handling and initial data inspection.
- **Data Modeling:** Star-schema approach using fact and dimension tables.

## Dataset Description

The project uses retail sales and inventory datasets containing information about products, stores, suppliers, sales transactions, and stock quantities.

The data includes two primary fact tables:

### 1. FactSales
Contains retail sales transaction information, including:
- Transaction Date
- Product Number
- Product Description
- Product Category and Division
- Store
- Sales Amount
- Cost of Goods Sold (COGS)
- Quantity Sold
- Number of Transactions
- Return Information

### 2. FactInventory
Contains inventory-related information, including:
- Start Date and End Date
- Product Number
- Product Description
- Product Category and Division
- Supplier
- Store
- Quantity on Hand
- Stock Selling Amount
- Cost of Stocks
- Stock Unit Selling Price
- Stock Unit Cost Price

### Data Model

The project uses a structured data model consisting of:

- FactSales
- FactInventory
- DimProduct
- DimStore
- DimDate

Dimension tables support filtering and analysis across the fact tables. The date dimension is connected to sales transactions, while inventory records are analyzed using their validity dates.

## Dashboard Structure

The Power BI report is organized into four analytical dashboards.

### Page 1: Overall Business and Sales Performance

Provides an executive overview of the retail business through key performance indicators and sales visualizations.

Key analysis:
- Total Sales
- Net Profit
- Profit Margin
- Total Units Sold
- Monthly Sales Trend
- Sales by Product Division

Business purpose: Understand overall business performance, revenue trends, and profitability across product divisions.

### Page 2: Inventory and Stock Performance

Focuses on inventory levels, stock value, product categories, and supplier distribution.

Key analysis:
- Total Stock Quantity as of the selected date
- Inventory Value as of the selected date
- Inventory by Product Category
- Inventory by Supplier
- Product-wise Inventory Details

Business purpose: Monitor stock availability, understand inventory distribution, and support better inventory planning.

### Page 3: Product Performance and Profitability Analysis

Evaluates product-level and category-level performance to identify important contributors to business revenue and profitability.

Key analysis:
- Total Sales
- Total Units Sold
- Net Profit
- Top 10 Products by Sales
- Sales by Product Category
- Monthly Profit Trend
- Product Performance Details

Business purpose: Identify high-performing products, understand category contribution, and evaluate profitability trends.

### Page 4: Sales Volume and Transaction Analysis

Examines sales volume and transaction activity across different periods and business divisions.

Key analysis:
- Total Units Sold
- Total Transactions
- Total Sales
- Total COGS
- Monthly Units Sold
- Transactions by Month
- Units Sold by Division

Business purpose: Understand customer purchasing activity, sales volume patterns, and transaction trends.

## Important Data Points

The following figures were identified from the original dataset and initial analysis:

| Business Metric | Value |
|---|---:|
| Net Sales | $10,482,110.25 |
| Sales Before Returns | $11,215,681.26 |
| Sales Returns / Adjustments | -$733,571.01 |
| Total COGS | $5,847,751.10 |
| Net Profit | $4,634,359.15 |
| Total Units Sold | 116,995 |

*Note: These are reference figures from the original dataset analysis. They should be reconciled with the refreshed Power BI report before being treated as final dashboard results.*

## Key Business Insights

1. **Revenue Performance:** The business generated approximately $10.48 million in net sales, indicating substantial retail sales activity.

2. **Profitability:** The business recorded approximately $4.63 million in net profit based on the initial sales and COGS calculations.

3. **Returns and Adjustments:** Sales returns and adjustments amounted to approximately $733,571, highlighting the importance of monitoring returns and their impact on net revenue.

4. **Product Performance:** Product-level and category-level analysis helps identify the products and divisions contributing most to sales.

5. **Inventory Visibility:** Inventory analysis provides insights into stock quantities, inventory value, supplier distribution, and potential stock imbalances.

6. **Sales Trends:** Monthly sales, profit, and transaction analysis helps identify changes in business performance over time.

## Business Recommendations

### Inventory Management
- Monitor products with zero or negative stock quantities.
- Review inventory levels regularly to reduce stock shortages and excess inventory.
- Use historical sales trends to support demand forecasting.
- Monitor supplier-wise inventory distribution.
- Align replenishment decisions with product demand and sales performance.

### Sales and Product Strategy
- Focus on consistently high-performing products and categories.
- Review low-performing products to identify opportunities for improvement.
- Monitor monthly sales and profit trends.
- Evaluate product costs and selling prices to maintain healthy profitability.
- Investigate sales returns and adjustments to identify possible improvement areas.

### Business Action Plan
- Establish regular monitoring of sales and inventory KPIs.
- Improve coordination between sales, purchasing, and inventory operations.
- Use product-level insights to support purchasing and replenishment decisions.
- Review profitability and inventory performance periodically.
- Make data-driven decisions to improve operational efficiency and business growth.

## Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- Data Modeling
- DAX Measures
- KPI Development
- Data Visualization
- Sales and Profitability Analysis
- Inventory Analysis
- Business Intelligence
- Analytical Thinking
- Business Insights and Recommendations

## Project Outcome

This project demonstrates how Power BI can be used to convert retail sales and inventory data into an interactive business intelligence solution.

By combining sales performance, inventory monitoring, product profitability, and transaction analysis, the dashboards provide a structured view of business operations and support data-driven decision-making.

The project also demonstrates practical skills in data preparation, data modeling, DAX calculations, dashboard development, and business analysis.

## Author

**Shruti Chourey**

Aspiring Data Business Analyst | Data Analytics Enthusiast | Business Intelligence Learner

**Tools:** Power BI | Advanced Excel | SQL | Python | Generative AI | Jira | Agile

---

*This project was developed as part of my Data Analytics and Business Intelligence portfolio to demonstrate practical Power BI and business analysis skills.*