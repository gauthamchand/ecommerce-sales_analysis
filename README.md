# E-commerce Sales Analysis

An Excel dashboard analysing 500 e-commerce orders placed across India in 2025 (1 Jan to 30 Dec). The project looks at revenue, profit, product mix, regional performance, payments, returns and discounts.

## Dataset

`Ecommerce_Data` sheet: 500 orders, 21 columns, with no missing values or duplicate order IDs.

| Group | Columns |
|---|---|
| Order | Order_ID, Order_Date, Order_Status, Shipping_Days, Return_Status |
| Customer | Customer_ID, Customer_Name, Gender, Age, City, State |
| Product | Category, Sub_Category, Product, Quantity, Unit_Price |
| Financial | Discount, Sales, Cost, Profit, Payment_Mode |

## Tools used

- Microsoft Excel: PivotTables, PivotCharts, slicers and KPI cards
- Dashboard layout in the `REPORT` sheet

## Workbook structure

| Sheet | Purpose |
|---|---|
| `Ecommerce_Data` | Raw order data |
| `Sheet3` | Pivot summaries behind the charts |
| `KPI` | Headline metrics |
| `REPORT` | Final interactive dashboard |

## Key metrics

| Metric | Value |
|---|---|
| Total sales | ₹78.48 lakh (₹7,847,592) |
| Total profit | ₹19.57 lakh (₹1,957,268) |
| Profit margin | 24.9% |
| Total orders | 500 |
| Unique customers | 246 |
| Average order value | ₹15,695 |
| Average shipping time | 3.4 days |

## Key insights

1. **Electronics drives the business.** It brings in about 81% of sales (₹63.5 lakh) from 30% of orders. Laptops alone contribute almost half of total revenue.
2. **Margins are steady at 24-25% across categories**, so profit tracks revenue. Growth depends on selling more high-ticket items.
3. **Delhi, Pune and Ahmedabad lead on sales.** By state, Maharashtra and Tamil Nadu are the top two, together about 37% of revenue.
4. **Sales are uneven through the year.** January was the peak (₹14.1 lakh), followed by a dip in February-March and another high in June (₹9.5 lakh).
5. **Discounts do not hurt margin.** Orders with 10% and 20% discounts earned the best margins (26.9% and 28.4%), most likely because of which products were discounted.
6. **Returns and cancellations cost margin.** Returned orders (31 orders, ₹4.4 lakh) earned 20% margin, and cancelled orders earned 21%.
7. **Cash on Delivery is the weakest payment mode** at 22% margin, versus 26-27% for UPI, cards and debit cards. UPI is the most used (119 orders).

## Recommendations

- Protect and expand Electronics, especially Laptops and Mobiles, while building up the smaller categories.
- Investigate the reasons behind returns and cancellations to recover lost margin.
- Nudge Cash on Delivery customers towards UPI or card payments.
- Plan stock and campaigns around the January and mid-year peaks, and run promotions in slow months.

## How to use

1. Download `Ecommerce_report.xlsx`.
2. Open it in Excel and go to the `REPORT` sheet.
3. Use the slicers to filter by category, city or other fields.

## Author

Gautham Chand
