# Amazon India Sales Dashboard
**Student:** Chandana M R | **Tool used:** Excel & Jupyter Notebook

## 1. Project overview
This dashboard gives Ravi, a manager with a non-technical background, a one-page view of Amazon India sales from January 2024 to August 2026. It shows overall sales and profit, category and product performance, order status with returns and cancellations, and payment, fulfilment and state performance. It is designed so Ravi can understand the business without technical knowledge.

## 2. Dataset
The dataset has 10,000 rows and 13 columns: Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status and Ship_State. Orders run from 1 January 2024 to 30 August 2026. Order_Date is stored as text in the source file. The order statuses are Delivered (8,147), Shipped (868), Returned (485) and Cancelled (500). The sections of the brief are overall sales and profit, category and product performance, order status and losses, and payment, fulfilment and state performance.

## 3. Data preparation
- Checks done: no missing values, no duplicate Order_IDs, and all 10,000 rows were checked. The date column was kept exactly as received, and the original file in the data folder was not edited.
- Fields I created: Net Sales (sales excluding cancelled and returned orders) and Net Units (units excluding cancelled and returned orders). Monthly totals use the first seven characters of Order_Date (YYYY-MM).
- How I treated cancelled and returned orders: these orders still carry sales value (about ₹1.56 Cr) but have zero profit. Gross Sales includes them, and Net Sales excludes them. Revenue, profit margin, and average order value use Net Sales, so the figures show the money the business keeps.

## 4. KPI definitions
- Total Sales = SUM of Total_Sales_INR for all orders (Gross Sales). Net Sales = SUMIFS of Total_Sales_INR where Order_Status is not "Cancelled" or "Returned".
- Profit Margin % = Total Profit ÷ Net Sales × 100.
- Return Rate % = Returned orders ÷ Total orders × 100.
- Cancellation Rate % = Cancelled orders ÷ Total orders × 100.
- Average Order Value = Net Sales ÷ number of net orders.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Net sales were ₹14.01 Cr from 10,000 orders, with a profit margin of 23.67%. Cancelled and returned orders account for about ₹1.56 Cr, roughly 10% of gross sales.
2. Electronics & Mobiles is the largest category, with ₹11.11 Cr in net sales (about 79% of the total) and ₹2.63 Cr in profit. It also loses the most sales to returns and cancellations, at ₹1.24 Cr.
3. Monthly net sales have been steady rather than rising. They average ₹0.44 Cr a month, and the highest month was July 2026 at ₹0.57 Cr.
4. Seller-fulfilled orders are lost more often. About 12.2% of Merchant (FBM) and Seller Flex orders were returned or cancelled, compared with 10.2% for Amazon-fulfilled (FBA) orders. This difference is statistically significant (p ≈ 0.02).
5. UPI is the largest payment method by net sales at ₹7.04 Cr. Maharashtra is the largest state at ₹2.66 Cr, followed by Karnataka at ₹2.22 Cr and Delhi at ₹2.00 Cr. Differences in lost orders between payment methods are not statistically significant (p ≈ 0.09).

## 7. Recommendations
1. Review the process for seller-fulfilled orders (Merchant FBM and Seller Flex). Their loss rate is about 2 percentage points higher than that for Amazon-fulfilled orders. Matching the FBA rate would prevent roughly 54 lost orders across the period. This is supported by finding 4.
2. Focus returns and cancellation reviews on Electronics & Mobiles, which loses ₹1.24 Cr in sales, more than any other category. This is supported by finding 2.
3. Collect cost data (purchase cost, commissions, and shipping) before setting profit margin targets. Profit margin on individual orders ranges from about 14% to 33%, and the current data cannot explain why. This is supported by the margin analysis in python_analysis.

## 8. How to use the dashboard
- Use the two dropdowns at the top of the Dashboard sheet, Category and Fulfilment. Choose "All" to see the whole business, or choose one value. The cards and charts update automatically.
- The Dashboard shows the KPI cards, the monthly sales and profit trend, the 6-month forecast, category performance, the top 10 products, order status, return and cancellation rates, payment method, fulfilment method and state sales.
- The Tables sheet holds the formulas behind every chart. The Data sheet is a copy of the source data. The Lists sheet holds the dropdown values.
- The forecast is static model output and does not change with the dropdowns.

## 9. Limitations
- The data has no cost information, so profit margin cannot be explained by order details.
- There is no customer ID, so repeat-customer analysis is not possible.
- Shipped orders are included in gross and net sales, although their final outcome is not yet known.
- The data covers about 2.7 years, so the 6-month forecast is a rough guide rather than a precise prediction.
- The filters are dropdowns rather than Excel slicers.
- Differences in losses between payment methods and states are not statistically significant, so they are shown for reference only.
