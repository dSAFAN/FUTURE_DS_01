# FUTURE_DS_01: Business Sales Performance Analytics 📊

**Future Interns Fellowship Program - Task 1 (Data Science & Analytics Track)**

## 📌 Project Overview
This repository contains the deliverables for Task 1 of the Future Interns Data Science & Analytics program. The objective was to analyze business sales data to identify revenue trends, top-selling products, high-value categories, and regional performance. 

Instead of a standard one-page summary, I architected a fully relational, multi-page **Power BI Enterprise Dashboard** focusing on uncovering hidden profit margins and product efficiency rather than just top-line volume.

## 📂 Deliverables
* **Interactive Dashboard Source:** [Global_Sales_Executive_Dashboard.pbix](Global_Sales_Executive_Dashboard.pbix)
* **High-Level PDF Report:** [Global_Sales_Executive_Dashboard.pdf](Global_Sales_Executive_Dashboard.pdf)

## 🛠️ Actions Taken
* **Data Modeling:** Architected a **Snowflake schema** to connect isolated product, customer, and sales tables. Purposefully normalized dimension tables (such as separating Geography/Country from Customer data) to ensure data integrity and optimize performance around the central Sales fact table.
* **Measure Creation:** Replaced all implicit drag-and-drop metrics with hardcoded, explicit DAX measures for total control over the calculation engine.
* **UI/UX Engineering:** Designed a clean, shadow-box interface featuring interactive cross-filtering, dynamic slicers, and custom report-page tooltips to eliminate canvas clutter.
  
## 🧠 Key Learnings
* **The Power of Iterators:** Mastered DAX iterator functions (specifically `SUMX`) to calculate row-by-row manufacturing costs against dynamic date and category contexts.
* **Context Transition:** Learned how filter context completely changes the mathematical behavior of standard aggregations, necessitating advanced explicit measures.
* **Storytelling via Tooltips:** Discovered how to hide granular, secondary data points (like category-specific margins) inside hover-state tooltips, keeping the primary visual clean and executive-friendly.

## 📈 Key Business Insights
* **The Volume vs. Value Gap:** Mountain and Road Bikes drive the massive **$29.4M** top-line revenue, but their extreme manufacturing and shipping costs drastically reduce actual corporate profit. 
* **The "Hidden" MVPs:** Accessories (like Socks and Fenders) generate lower total revenue but operate at a massive **67% profit margin**. For every dollar spent on these add-ons, the business retains significantly more cash.
* **Strategic Recommendation:** Marketing efforts should heavily promote accessory add-ons at the point of hardware checkout to maximize the efficiency of every transaction.

---
*Developed by Safan Dar | Data Science & Analytics Intern @ Future Interns*
