# ☕ Coffee Sales Dashboard  
### Excel Data Analytics Project

![Dashboard Screenshot](https://github.com/Zaidkamel/coffee_sales_dashboard/blob/main/Dashboard%20image/Screenshot%202026-03-10%20040322.png)

---

## 📌 Dashboard Summary  
This project transforms raw coffee sales data into a fully interactive Excel dashboard.  
It includes data cleaning, XLOOKUP automation, standardized formatting, pivot table analysis, line charts, bar charts, slicers, a timeline, and dynamic filtering across all visuals.

---

## 🛠 Data Preparation

### 🔍 XLOOKUP (Customers & Products)
- Pulled **Customer Name, Email, Country** from the *customers* table  
- Used **IF + XLOOKUP** to prevent showing “0” emails  
- Retrieved **Coffee Type, Roast Type, Size, Unit Price** from the *products* table  
- Automated population of product details using the Product ID  

### 💰 Sales Calculation
**Sales = Unit Price × Quantity**

### 🔠 IFS Standardization  
Converted abbreviations into full readable names:

**Coffee Type:** Robusta, Excelsa, Arabica, Liberica  
**Roast Type:** Medium, Light, Dark  

### 📅 Date & Number Formatting  
- Date format standardized to **DD-MMM-YYYY**  
- Size formatted as `0.0 "kg"`  
- Unit Price & Sales formatted as USD with thousand separators  

### 🧹 Data Integrity  
- Removed duplicate records  
- Converted cleaned data into an official **Excel Table** (`orders`)  
- Ensures the dataset automatically expands when adding new rows or columns  

---

## 📊 Pivot Tables & Charts

### 📈 Total Sales Over Time  
A line chart was built to show coffee sales trends across months and years.

**Key Details:**  
- Rows: Order Date (grouped by Years & Months)  
- Columns: Coffee Type Name  
- Values: Sum of Sales  
- Fully customized purple theme with unique colors for each coffee type  

**Insights:**  
- Sales show **clear seasonal fluctuations**, with multiple spikes in late-year months such as November and December.  
- **Arabica consistently leads**, showing the strongest and most stable demand over the years.  
- Excelsa and Liberica show **periodic surges**, indicating niche but growing popularity.  
- Robusta displays **high variability**, suggesting it is influenced by short-term promotions or customer-specific preferences.  

---

## 🌍 Sales by Country  
A bar chart was created to identify high-performing geographic markets.

**Insights:**  
- The **United States dominates sales**, contributing the majority of total revenue.  
- **Ireland** shows moderate performance with strong growth potential.  
- The **United Kingdom** appears as an emerging market, highlighting opportunities for targeted marketing.

---

## 🥇 Top 5 Customers  
This chart highlights the highest-spending customers.

**Insights:**  
- The top customers spend between **$278–$317**, indicating a stable high-value customer segment.  
- Multiple customers show similar spending levels, meaning revenue is **not dependent on a single buyer**, which is healthy for business stability.  
- These customers are ideal candidates for **loyalty programs or personalized offers** to strengthen retention.

---

## 🔁 Dynamic Pivot Source Update  
A new **Loyalty Card** column was added to the orders table.

Because the dataset was in an **Excel Table**:
- The table automatically expanded to include the new column  
- Pivot tables recognized it immediately after **Refresh**  
- "Loyalty Card" could then be used as a slicer for deeper segmentation  

---

## 🧾 Conclusion  
This project demonstrates a complete end-to-end Excel data analytics workflow—from raw data to an interactive, insightful dashboard.  
Through dynamic filtering, automated lookups, clean formatting, and well-designed visuals, the dashboard provides a clear understanding of customer behavior, product trends, and geographic performance.  

It highlights:
- Strong market presence in the U.S.,  
- A healthy distribution of high-value customers,  
- Seasonal sales patterns across coffee types,  
- And opportunities for expansion in developing markets.

Overall, the dashboard serves as a practical and scalable solution for monitoring coffee sales performance and guiding strategic business decisions.

---
