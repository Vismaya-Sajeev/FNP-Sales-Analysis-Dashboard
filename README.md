# Ferns N Petals (FNP) Sales & Gift Analytics Dashboard

An end-to-end Excel sales analytics dashboard analyzing **1,000 customer orders** for Ferns N Petals (FNP) to uncover seasonal gifting trends, top categories and products, peak ordering hours, and delivery performance.

## Project Objective
To turn raw e-commerce order data into actionable insights that support **revenue growth, seasonal inventory planning, evening promotional timing, and delivery speed improvement**.

## Tools & Workflow
- **Power Query:** Cleaned and transformed order, customer, and product tables; calculated row-level `Revenue` (`Price (INR) × Quantity`) and `Delivery Days`; extracted `Month`, `Month Name`, and `Hour`.
- **Power Pivot:** Modeled tables in a Star Schema using `Customer_ID` and `Product_ID` relationships.
- **Pivot Tables, Charts & Slicers:** Built KPI summaries, Bar/Column/Line/Area charts, and interactive **Occasion** and **Month Name** slicers connected via Report Connections.

## Key Insights (Baseline: 1,000 Orders)
- **Total Revenue:** ₹35,20,984 (`₹35.2L`)
- **Average Order Value:** ₹3,521
- **Average Delivery Time:** 5.53 days (minimal correlation between order quantity and delivery days)
- **Seasonal Peaks:** **August** (`₹737.4K`), **February** (`₹704.5K`), **March** (`₹511.8K`), and **November** (`₹449.2K`) drive roughly **68%** of total revenue.
- **Top Occasion & Categories:** **Anniversary** leads occasions (`₹674.6K`, 19.2% of sales), while **Colors** (`₹1,005.6K`), **Soft Toys** (`₹740.8K`), and **Sweets** (`₹733.8K`) lead categories.
- **Peak Shopping Hours & Regions:** Orders peak in the evening (**7–9 PM**, highest at **8–9 PM** with `₹186.4K`), with strong order counts in cities such as **Imphal, Dhanbad, Kavali, and Haridwar**.

## Recommendations
1. Schedule campaigns between 7:00 PM and 9:00 PM** to match peak buying activity.
2. Pre-stock top categories** (`Colors`, `Soft Toys`, `Sweets`) ahead of peak gifting months.
3. Focus on regional delivery efficiency** in high-volume non-metro hubs to improve the 5.53-day average.
3. **Pre-stock top categories** (`Colors`, `Soft Toys`, `Sweets`) ahead of peak gifting months.
4. **Focus on regional delivery efficiency** in high-volume non-metro hubs to improve the 5.53-day average.
