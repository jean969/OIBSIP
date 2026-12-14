📊 Task 1: Exploratory Data Analysis (EDA) on Retail Sales Data

**Intern:** Yavo Jean-Pierre  
**Track:** Data Analytics — Oasis Infobyte SIP (Level 1, Task 1)  
**Folder:** `DataAnalytics-L1-EDARetailSales`

---

🎯 Project Objective
Perform a comprehensive Exploratory Data Analysis (EDA) on a retail sales dataset (`1,000` transactions across `2023`) to uncover sales trends, customer demographic patterns, product category performance, and formulate actionable business recommendations.

🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

📋 Key Analyses Performed
1. **Data Inspection & Cleaning:** Verified dataset dimensions (`1,000 rows × 9 columns`), zero missing values, zero duplicates, and converted `Date` to `datetime`.
2. **Descriptive Statistics:** Computed mean, median, mode, and standard deviation (`Total Amount` mean: `$456.00`, median: `$135.00`, total revenue: `$456,000`).
3. **Time Series Analysis:** Plotted monthly and quarterly sales trends to identify seasonal revenue peaks.
4. **Customer Demographics:** Analyzed age distribution (18–64 years, mean age `41.4`) and gender breakdown (`51.0% Female`, `49.0% Male`).
5. **Product & Category Performance:** Evaluated revenue across categories (`Electronics`: `$156,905`, `Clothing`: `$155,580`, `Beauty`: `$143,515`) and ranked the top 10 highest-grossing product segments.
6. **Correlation Analysis:** Built a correlation heatmap confirming that `Price per Unit` (`r = 0.85`) is the strongest driver of `Total Amount`.
7. **Category × Gender Spending Distribution:** Used boxplots to uncover spending dispersion across customer segments.

💡 Actionable Business Recommendations
1. **Align Inventory with Seasonal Peaks:** Increase stock levels and promotional campaigns 3 weeks ahead of high-revenue months (May and October) while introducing targeted discounts during slower months.
2. **Promote High-Value Product Bundles ($300–$500):** Leverage the strong correlation between unit price and total revenue (`r = 0.85`) by bundling flagship items with lower-priced accessories (`$25–$50`) to raise the median basket size (`$135`).
3. **Adopt Demographic-Agnostic Marketing:** Since age (`r = -0.06`) and gender (`51% / 49%`) show balanced purchasing behavior across all three categories, segment marketing campaigns by basket value and category affinity rather than restrictive demographic filters.