# Integrated Commerce and Distribution System

A database-driven retail management project developed using **MySQL, Python, and Power BI**. The system manages retail sales, inventory, warehouses, physical stores, dealers, employees, and product distribution through a centralized database.

The project includes **12 warehouses and 5 physical stores** at different locations. Customers can purchase products online or through physical stores, while registered dealers supply products to warehouses and stores using registered transport companies.

## Key Features

- **Retail Order Management:** Supports both online and offline customer purchases.
- **Inventory Management:** Maintains product stock records across warehouses and physical stores.
- **Dealer Management:** Manages registered dealers and their product supplies.
- **Distribution Management:** Handles product movement from dealers to warehouses or stores through transport companies.
- **Shipment Management:** Manages shipments for online orders.
- **Stock Monitoring:** Identifies Out of Stock, Critical Stock, and Low Stock products using SQL views.
- **Business Analytics:** Uses interactive Power BI dashboards to analyze sales, inventory, logistics, and workforce operations.

## Database Design – MySQL

Designed a relational database to manage different operations of the retail and distribution system.

- Created tables with primary keys, foreign keys, and appropriate constraints.
- Established relationships between customers, products, orders, inventory, warehouses, stores, dealers, and transport entities.
- Used SQL queries, views, stored procedures, functions, and triggers for data management and analysis.
- Maintained separate inventory records for warehouses and physical stores.

## Synthetic Data Generation – Python

Developed custom Python scripts to generate the project's synthetic dataset instead of relying on pre-existing or downloaded datasets.

Generated interconnected sample data for customers, products, dealers, employees, warehouses, stores, inventory, orders, shipments, and transport-related records.

## Business Analytics – Power BI

Developed an interactive Power BI report consisting of five dashboard pages covering different aspects of the retail and distribution system.

1. **Business Performance Overview:** Sales trends, top products, category-wise sales, and online vs. store orders.
2. **Warehouse Inventory and Operations:** Warehouse-wise inventory, stock levels, and stock alerts.
3. **Store Inventory and Operations:** Store-wise inventory, category analysis, and stock monitoring.
4. **Supply Chain and Logistics:** Dealer supplies, transportation, shipment costs, and delivery performance.
5. **Employee and Workforce Operations:** Employee distribution, assignments, designations, and hiring trends.

*Dashboard screenshots are available in the Docs folder.*

## Challenges Faced and Solutions

**1. Shipment Generation for Offline Orders:** Initially, shipment records were being generated for all orders, including offline store purchases. Since offline purchases do not require a separate shipment, I revised the order-handling logic to distinguish between online and offline orders and generate shipments only for online orders.

**2. Missing Inventory Records:** Initially, some products did not have inventory records for every warehouse and store. Since the stock alert views used INNER JOIN, products with missing inventory records were excluded from the results. I used CROSS JOIN and LEFT JOIN to identify missing product-location combinations and inserted records with zero quantity. I then updated selected zero-stock records to create a varied sample inventory distribution, ensuring that every product had an inventory record for each warehouse and store.

**3. Stock Alert Classification:** Created separate SQL views for warehouse and store inventory to monitor stock availability. Used CASE statements to classify products as Out of Stock (quantity = 0), Critical Stock (quantity ≤ 5), and Low Stock (quantity ≤ 10), making it easier to identify products requiring replenishment.

## Technology Stack

| Technology | Purpose |
|---|---|
| MySQL | Database design, queries, and data management |
| Python | Synthetic data generation |
| Power BI | Data visualization and business analytics |

## Project Structure

```text
Integrated-Commerce-and-Distribution-System/
│
├── Database/       # SQL scripts and database objects
├── Python/         # Python scripts for data generation
├── Data/           # Generated CSV datasets
├── PowerBi/        # Power BI report
└── Docs/           # ER diagram and dashboard screenshots
```

## Future Scope

The project can be further enhanced by integrating AI/ML-based features:

- **Location-Based Source Selection:** Select the nearest suitable warehouse or store based on customer and dealer locations.
- **Inventory Prediction:** Predict future stock requirements using product categories, historical sales, orders, and current inventory.
- **Smart Transportation and Replenishment:** Suggest suitable supply quantities for different distribution levels, such as dealer-to-warehouse and warehouse-to-store.
- **Inventory Optimization:** Recommend when to replenish stock, how much to replenish, and which source should fulfill the requirement based on predicted demand and current inventory.

## Author

**Palak Gujrathi**

Computer Engineering Student

[GitHub Profile](https://github.com/Palak-Gujrathi)
