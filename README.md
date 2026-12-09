# Week 01 – Data Understanding

## Objective

Understand the Heavy Suppliers & Warehouse dataset, its business context, table structure, columns, and relationships.

## Work Completed

* Reviewed all 12 datasets and their schemas.
* Identified dimensions, transaction tables, and master data.
* Examined row counts, data types, null values, and duplicate records.
* Identified primary and foreign-key candidates.
* Documented important business entities such as customers, suppliers, products, branches, sales, purchases, invoices, payments, and stock movements.

## Tools Used

* Power BI
* Power Query
* Excel
* CSV datasets

## Outputs

* Dataset inventory
* Data dictionary
* Initial data-quality observations
* Identified fact and dimension tables

## Key Insights

* The project contains 12 interconnected datasets covering sales, purchasing, suppliers, inventory, warehouses, invoices, payments, and stock movements.
* Several tables require validation before being used as relationship keys.
* Transaction tables contain significantly more records than master tables, making a star-schema model appropriate.

  ----------------------------------
# Week 02 – Data Cleaning & Transformation

## Objective

Prepare the raw datasets for reliable analysis by correcting data types, cleaning text, and validating data quality.

## Work Completed

* Removed blank rows and unnecessary spaces.
* Applied Trim and Clean transformations to text columns.
* Standardized date, numeric, and text data types.
* Converted warehouse capacity values into numeric values.
* Handled null values appropriately.
* Created validation columns for stock and transaction data.
* Checked duplicate IDs and inconsistent records.

## Tools Used

* Power Query
* Power BI
* Excel

## Outputs

* Cleaned datasets
* Data-quality validation
* Standardized columns
* Transformation queries

## Key Insights

* Some IDs contain duplicates and require business-level validation before creating one-to-many relationships.
* Cancelled purchase orders contain blank received dates, which should be preserved rather than replaced.
* Inventory stock values require additional validation against stock ledger movements.

  ---------------------
  # Week 03 – Data Modeling

## Objective
Build a scalable Power BI data model connecting master, transaction, and date tables.

## Work Completed
- Created dimension tables for Branch, Customer, Product, Supplier, and Date.
- Organized transactional data into fact tables.
- Created one-to-many relationships.
- Applied single-direction cross-filtering.
- Connected sales and purchase headers with their respective line tables.
- Created active and inactive date relationships.
- Developed the `DimDate` table using DAX.

## Tools Used
- Power BI
- Power Query
- DAX

## Outputs
- Star-schema data model
- Relationship diagram
- DimDate table
- Active/inactive date relationships

## Key Insights
- A star schema provides cleaner filtering and easier DAX calculations.
- Header-to-line relationships support detailed transaction analysis.
- Inactive date relationships allow analysis using delivery, expected delivery, received, and due dates.

  ## Screenshots of One to Many Relationships
  <img width="1290" height="611" alt="Screenshot 2026-10-06 123900" src="https://github.com/user-attachments/assets/0983853d-db88-4037-b829-36304f926b4a" />
  <img width="1322" height="624" alt="Screenshot 2026-10-06 123927" src="https://github.com/user-attachments/assets/b764812b-94fb-4e54-8f58-7cd26f79f69d" />
  <img width="1298" height="627" alt="Screenshot 2026-10-06 123952" src="https://github.com/user-attachments/assets/f66e51cc-0614-456e-bcf0-892e524daff5" />
  <img width="1363" height="660" alt="Screenshot 2026-10-06 124027" src="https://github.com/user-attachments/assets/9c02e5e7-b290-4762-b50a-1e46ffbd0d2c" />
----------------------
# Week 04 – Sales Analysis

## Objective
Analyze sales performance across customers, products, branches, channels, and time.

## Work Completed
- Analyzed sales orders and sales order lines.
- Created sales KPIs and measures.
- Analyzed sales by product, category, branch, customer, and sales channel.
- Examined order trends over time.
- Analyzed delivery performance.
- Added interactive date and business filters.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Sales analysis dashboard
- KPI cards
- Sales trend visuals
- Product and branch analysis

## Key Insights
- Sales performance can be analyzed at both order and line-item level.
- Time-based analysis helps identify changes in sales demand.
- Branch, product, and sales-channel analysis provides a detailed view of business performance.

## Screenshots of Overview and Sales Analysis Dashboard
<img width="981" height="552" alt="Supply Overview" src="https://github.com/user-attachments/assets/ba6c7742-09a3-4b90-a7fe-c5cc4466b65b" />
<img width="982" height="552" alt="Supply Sales" src="https://github.com/user-attachments/assets/353c8340-dcc8-476d-a59b-07b33fb792a2" />

-------------------------------------
# Week 05 – Purchase Order Analysis

## Objective
Analyze purchasing activity, purchase costs, delivery performance, and order status.

## Work Completed
- Analyzed purchase order headers and line items.
- Calculated purchase value and GST-related metrics.
- Analyzed purchase orders by supplier and branch.
- Compared expected and actual delivery dates.
- Analyzed purchase order status.
- Created supplier and purchase performance visuals.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Purchase analysis dashboard
- Purchase KPIs
- Supplier purchase analysis
- Delivery performance analysis

## Key Insights
- Purchase analysis helps monitor procurement volume and supplier activity.
- Expected versus received dates can be used to evaluate delivery performance.
- Supplier and branch-level analysis supports procurement monitoring.
  <img width="982" height="551" alt="Screenshot 2026-12-03 171309" src="https://github.com/user-attachments/assets/f7d0e267-9ba8-409b-b70c-57266ce1079f" />

--------------------------------
# Week 06 – Supplier Analysis

## Objective
Evaluate supplier performance based on reliability, lead time, purchase activity, and regional information.

## Work Completed
- Analyzed supplier master data.
- Compared suppliers by region and product category.
- Examined supplier lead times.
- Analyzed reliability scores.
- Connected suppliers with purchase orders.
- Created supplier performance KPIs.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Supplier analysis dashboard
- Supplier KPI cards
- Supplier comparison visuals
- Lead-time analysis

## Key Insights
- Supplier performance can be evaluated using multiple operational indicators rather than purchase value alone.
- Lead time and reliability are important dimensions for procurement analysis.
- Regional supplier analysis helps understand the supplier network.
  <img width="982" height="552" alt="Screenshot 2026-12-03 182341" src="https://github.com/user-attachments/assets/45c54dec-1a3f-47c0-8e61-dc01f602e786" />


--------------------
# Week 07 – Inventory Analysis

## Objective
Analyze inventory levels and identify products requiring stock monitoring.

## Work Completed
- Analyzed inventory by product and branch.
- Compared current stock with reorder, safety, and maximum stock levels.
- Created stock-status validation logic.
- Identified potential reorder and overstock conditions.
- Connected inventory with product and branch dimensions.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Inventory dashboard
- Stock-status indicators
- Product stock analysis
- Branch inventory analysis

## Key Insights
- Inventory levels should be evaluated against reorder, safety, and maximum-stock thresholds.
- Product-level analysis helps identify items requiring further investigation.
- Current stock values should be validated against stock movement records before making operational decisions.
  <img width="981" height="551" alt="Screenshot 2026-12-07 003103" src="https://github.com/user-attachments/assets/aeb9be59-76fd-4dbb-857c-76de37036f6e" />

- --------------
# Week 08 – Warehouse & Branch Analysis

## Objective
Analyze warehouse capacity, branch performance, operational cost, and market demand.

## Work Completed
- Analyzed branches and warehouse characteristics.
- Converted warehouse capacity into numeric values.
- Compared warehouse capacity and operational costs.
- Analyzed branch revenue and employee information.
- Evaluated market demand indicators.
- Examined service-center availability.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Warehouse analysis dashboard
- Branch performance visuals
- Capacity analysis
- Operational KPI analysis

## Key Insights
- Branches differ in capacity, revenue, operational cost, and market demand.
- Combining operational and commercial metrics provides better branch-level analysis.
- Warehouse capacity can be compared with inventory and demand indicators for further investigation.
  <img width="983" height="553" alt="Screenshot 2026-12-03 230535" src="https://github.com/user-attachments/assets/76f0df4a-9089-482a-a9d3-a28637c40298" />

- ---------------
# Week 09 – Invoice & Payment Analysis

## Objective
Analyze invoices, payment activity, payment status, and customer receivables.

## Work Completed
- Analyzed invoice transactions.
- Examined invoice and due dates.
- Calculated invoice and payment metrics.
- Analyzed payment methods.
- Compared invoice values with payment activity.
- Identified duplicate IDs requiring validation.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Invoice analysis dashboard
- Payment analysis
- Payment-method visuals
- Receivables monitoring KPIs

## Key Insights
- Invoice and payment analysis helps monitor cash-flow-related activity.
- Due-date analysis provides visibility into outstanding payment timelines.
- Duplicate invoice and payment IDs require validation before establishing direct relationships.
  <img width="983" height="555" alt="Screenshot 2026-12-04 081717" src="https://github.com/user-attachments/assets/d89f385c-47ee-4ad8-9642-bd228aa6a286" />

- ----------------------
  # Week 10 – Stock Movement Analysis

## Objective
Analyze inventory movements across products, branches, movement types, and dates.

## Work Completed
- Analyzed stock ledger transactions.
- Standardized stock movement types.
- Created inbound and outbound movement logic.
- Calculated net quantity movement.
- Analyzed movements by product, branch, and date.
- Compared stock movements with inventory records.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Stock movement dashboard
- Inbound/outbound analysis
- Product movement analysis
- Branch movement analysis

## Key Insights
- Stock ledger data provides transaction-level visibility into inventory movements.
- Inbound and outbound movements can be analyzed separately to understand stock flow.
- Comparing ledger activity with inventory master data helps identify potential data-quality issues.
  <img width="982" height="549" alt="Screenshot 2026-12-06 003137" src="https://github.com/user-attachments/assets/bcd3e241-0028-4199-8853-d052227b932e" />


  ------------------
  # Week 11 – Advanced Analysis & KPI Development

## Objective
Combine the developed data model and analytical measures to create advanced business insights.

## Work Completed
- Developed reusable DAX measures.
- Created time-based analysis using `DimDate`.
- Implemented active and inactive date calculations.
- Added Top-N analysis.
- Created drill-through analysis for key business entities.
- Added interactive slicers and dashboard navigation.
- Applied conditional formatting and dynamic reporting techniques.

## Tools Used
- Power BI
- DAX
- Power Query

## Outputs
- Advanced KPI measures
- Drill-through pages
- Interactive filters
- Dynamic analytical visuals

## KPI Development
1)Total Sales = SUM(FactSalesOrder[line_grand_total])

2)Total Orders = DISTINCTCOUNT(FactSalesOrder[so_id])

3)Total Payments = COUNTROWS(FactPayment)

4)Total Movements = COUNTROWS(FactStockLedger)

5)Total Invoices = DISTINCTCOUNT(FactInvoice[invoice_id])

6)Total Inventory Record = COUNTROWS(FactInventory)

7)Total Customers = DISTINCTCOUNT(FactSalesOrderLine[customer_id])

8)Total Current Stock = SUM(FactInventory[current_stock])

9)Total Payment Collected = SUM(FactPayment[payment_amount])

10)Total Branches = DISTINCTCOUNT(DimBranch[branch_id])

11)Total Branch Employees = SUM(DimBranch[total_employees])

12)Total Branch Sales = SUM(FactSalesOrderLine[grand_total])

13)Total Invoiced = SUM(FactInvoice[grand_total])

14)Total Product = DISTINCTCOUNT(FactInventory[product_id])

15)Total Purchase Orders = DISTINCTCOUNT(FactPurchaseOrder[po_id])

16)Total Purchase Value = SUM(FactPurchaseOrderLine[line_grand_total])

17)Total Quantity = SUM(FactSalesOrder[quantity])

18)Total Stock In = CALCULATE(SUM(FactStockLedger[quantity]),FactStockLedger[movement_type] = "IN")

19)Total Stock Out = CALCULATE(SUM(FactStockLedger[quantity]),FactStockLedger[movement_type] = "OUT")

20)Total Warehouse Capacity = SUM(DimBranch[warehouse_capacity_sqft])

21)Total Suppliers = DISTINCTCOUNT(DimSupplier[supplier_id])

22)Stock In % = DIVIDE([Total Stock In],[Total Stock In] + [Total Stock Out],0)

23)Stock Out % = DIVIDE([Total Stock Out],[Total Stock In] + [Total Stock Out],0)

24)Average Lead Time = AVERAGE(DimSupplier[lead_time_days])

25)Average Reliability = AVERAGE(DimSupplier[reliability_score])

26)Avg Order Value = DIVIDE([Total Sales],[Total Orders],0)

27)Avg PO Value = DIVIDE([Total Purchase Value],[Total Purchase Orders],0)

28)Avg Supplier Lead Time = AVERAGE(DimSupplier[lead_time_days])

29)Collection Rate % = DIVIDE([Total Collected],[Total Invoiced],0)

30)Delayed Delivery % = DIVIDE([Delayed POs],[On-Time POs] + [Delayed POs],0)

31)Delayed POs = CALCULATE(DISTINCTCOUNT(FactPurchaseOrder[po_id]),FactPurchaseOrder[Delivery Performance] = "Delayed")

32)Estimated Gross Margin % = DIVIDE([Estimated Gross Profit],[Total Sales],0)

33)Estimated Gross Profit = [Total Sales] - [Estimated Product Cost]

34)Estimated Product Cost = SUMX(FactSalesOrder,FactSalesOrder[quantity] *RELATED(DimProduct[unit_cost]))

35)Low Stock Items = COUNTROWS(FILTER(FactInventory,FactInventory[current_stock] > 0 &&
        FactInventory[current_stock] <= FactInventory[reorder_level]
    )
)

36)Net Stock Movement = [Total Stock In] - [Total Stock Out]

37)On Time Delivery % = 
DIVIDE(
    [On Time Purchase Orders],
    [Received Purchase Orders],
    0
)

38)On Time Purchase Orders = 
CALCULATE(
    DISTINCTCOUNT(FactPurchaseOrder[po_id]),
    FILTER(
        FactPurchaseOrder,
        NOT ISBLANK(FactPurchaseOrder[received_date])
            && FactPurchaseOrder[received_date]
                <= FactPurchaseOrder[expected_delivery_date]
    )
)

39)Out of Stock Items = 
COUNTROWS(
    FILTER(
        FactInventory,
        FactInventory[current_stock] <= 0
    )
)

40)Outstanding Balance = [Total Invoiced] - [Total Collected]
41)Overstock Items = 
COUNTROWS(
    FILTER(
        FactInventory,
        FactInventory[current_stock] > FactInventory[max_stock]
    )
)

42)Pending POs = 
CALCULATE(
    DISTINCTCOUNT(FactPurchaseOrder[po_id]),
    FILTER(
        FactPurchaseOrder,
        ISBLANK(FactPurchaseOrder[received_date])
            && FactPurchaseOrder[po_status] <> "Cancelled"
    )
)

43)Received POs = 
CALCULATE(
    DISTINCTCOUNT(FactPurchaseOrder[po_id]),
    FactPurchaseOrder[po_status] = "Received"
)

## Key Insights
- Combining multiple business dimensions provides a more complete view of operations.
- DAX-based date analysis enables flexible reporting across different business dates.
- Drill-through functionality allows users to move from summary KPIs to detailed records.
  <img width="982" height="546" alt="Screenshot 2026-12-08 112622" src="https://github.com/user-attachments/assets/9766f5b2-f66a-45f1-9215-0ca689d0dd3c" />


----------------------
# Week 12 – Final Dashboard & Internship Project

## Objective
Integrate the complete 12-week analysis into a professional, interactive Power BI solution.

## Work Completed
- Consolidated the complete Power BI data model.
- Finalized relationships and DAX measures.
- Created executive-level KPI reporting.
- Added interactive slicers and navigation.
- Implemented drill-through and detailed analysis.
- Reviewed data quality and model performance.
- Prepared final dashboard screenshots and project documentation.

## Tools Used
- Power BI
- Power Query
- DAX
- Excel
- GitHub

## Outputs
- Final Power BI dashboard
- Complete data model
- DAX measures
- Dashboard screenshots
- Project documentation
- GitHub portfolio repository

## Key Insights
- The integrated model provides a unified view of sales, purchasing, suppliers, inventory, warehouses, invoices, payments, and stock movements.
- Interactive reporting enables users to analyze performance by time, branch, customer, supplier, and product.
- Data validation remains important when using operational datasets for business decisions.
## Final Dashboard Video


https://github.com/user-attachments/assets/e0db657d-2990-476c-b433-dd132f841a5a

## Key Business Insights
1. Sales Performance
- Total sales reached approximately ₹32.42 billion (as displayed in the dashboard).
- Engine products contribute the largest sales share at 33.18%.
- Hydraulic products contribute 28.45%.
- Chennai South Hub leads branch sales with ₹6.6 billion, followed by Kolkata East Depot at ₹6.1 billion.
2. Purchase Order Performance
- The dashboard tracks approximately 24,000 purchase orders.
- Around 90.13% of purchase orders are received.
- Approximately 9.88% are cancelled.
- Monitoring cancelled orders can help identify procurement inefficiencies.
3. Supplier Performance
- Supplier analysis tracks purchase value, supplier reliability, and delivery performance.
- Comparing supplier lead time with reliability scores can help identify dependable suppliers.
- On-time delivery and delayed purchase orders are important indicators for supplier evaluation.
4. Financial Performance
- Gross profit: ₹12.46 billion.
- Gross margin: 38%.
- Collection rate: 80%.
- Outstanding balance: ₹5.95 billion.
The collection rate and outstanding balance highlight opportunities to improve payment collection and cash flow management.

5. Inventory & Warehouse Management
- Stock movement and inventory analysis help monitor warehouse operations.
- Branch-wise warehouse capacity comparisons can support better resource allocation.
- Inventory monitoring can help identify potential stock shortages and excess inventory.
6. Advanced Business Analysis
- Monthly sales versus purchase trends.
- Branch-wise performance comparisons.
- Supplier lead time versus reliability.
- Brand-level sales and purchase comparisons.







## Conclusion
This 12-week project demonstrates practical experience in data cleaning, data modeling, DAX, Power BI visualization, KPI development, and business-oriented analytics.
  




