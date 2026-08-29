# GlobalStore Sales Performance Dashboard 📊

An Excel data analysis project exploring whether **discounting to boost sales actually increases profit**, using the Global Superstore order dataset. Built as an interactive dashboard with pivot tables, charts, and slicers.

---

## 🎯 Objective

Retail businesses often discount products to drive sales volume — but does that strategy actually help or hurt profit? This project analyzes order-level sales data to answer:

- Does higher discounting correlate with higher or lower profit?
- Which categories/sub-categories are most profitable?
- How do sales and profit trend across months?
- What's the impact of shipping cost across categories?

---

## 🗂️ Dataset

- **Source:** Global Superstore order dataset
- **Size:** ~51,330 rows
- **Key columns:** Order ID, Order Date, Product ID, Sales, Quantity, Discount, Profit, Shipping Cost, Order Priority, Category, Sub-Category, Product Name

---

## 🛠️ Tools Used

- Microsoft Excel
  - Pivot Tables & Pivot Charts
  - Slicers & Timeline
  - Conditional Formatting
  - Chart formatting & KPI cards

---

## 📈 Dashboard Features

- **KPI Cards:** Total Sales, Quantity, Profit, Discount %
- **Category Wise Sales** — bar chart comparing Furniture, Office Supplies, Technology
- **Category Wise Profit** — pie chart breakdown by category
- **Category Wise Shipping Cost** — trend across categories
- **Discount Impact on Sales & Profit** — combo chart showing how discount bands affect profit
- **Month Wise Sum & Profit** — line chart tracking sales/profit across the year
- Interactive filtering via **Year, Month, Category, Sub-Category, and Ship Mode slicers**

---

## 🔍 Key Insights

- **Higher discounts hurt profit** — profit is highest in the "No Discount" and "Low Discount" bands and drops sharply as discount level moves to "Medium" and "High", suggesting aggressive discounting is not translating into extra profit.
- **Sales volume doesn't offset the profit loss** — even though discounting is meant to boost sales, the profit trendline falls faster than the sales trendline as discount % rises, indicating discounts are eating into margins more than they're growing revenue.
- **Category performance is uneven** — Office Supplies and Furniture drive the bulk of sales, but profit share across categories doesn't move in the same proportion, meaning some categories are more profitable per rupee of sales than others.
- **Overall recommendation:** discounting should be capped or targeted (e.g. only on slow-moving sub-categories) rather than applied broadly, since the data shows profit erosion beyond a certain discount threshold.

---

## 🙋 Author

**Shweta Bhasar**
*Data Analyst*