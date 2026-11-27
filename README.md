# Power BI Assignment - Charts and Measures

Datasets Used:
1. Amazingcart.xlsx
2. Customer_Data.xlsx
3. Employee_Layoffs.xlsx

## Charts Created

> Clustered Column Chart - Amazingcart
   Shows countries with highest order placements.

> Line Chart - Customer_Data
   Shows count of orders received per date.

> Pie Chart - Employee_Layoffs
   Shows locations with highest number of layoffs.

## Calculated Column Created

In Customer Data table:
Total Price New = Customer_Data[Quantity] * Customer_Data[Price]

This column replicates the existing Total Price column.

## Measures Created
Total Orders = COUNT(ListOfOrders[Order ID])
Total Profit = SUM(OrderBreakdown[Profit]) 

Total Rows = COUNTROWS(Customer Data)
Total Sales = SUM('Customer Data'[Total_Price_New])

Valid Records = COUNTA('Customer Data'[Price Per Unit ])
Total Missing Values =  COUNTBLANK('Customer Data'[Address]) + 0

Smallest Value = MIN('Customer Data'[Price Per Unit ])
Largest Value = MAX('Customer Data'[Price Per Unit])

## Tools Used
Power BI Desktop, Power Query, DAX

## Files
- Power BI Assignment 2 DAX and Data Visualization.pbix
- Amazingcart.xlsx
- Customer_Data.xlsx
- Employee_Layoffs.xlsx

Submitted by: Rashina ka
