📊 PR. 1 FUNDAMENTAL BOOSTER - EXCEL PROJECT DOCUMENTATION 🚀
📌 Project Overview
Welcome to the PR. 1 Fundamental Booster Project documentation! 🎓 This comprehensive Excel workbook is designed to demonstrate core spreadsheet functionalities, data analytics techniques, automated conditional formatting, and advanced lookup operations using real-world data scenarios.

The project is structured across five dedicated, fully dynamic worksheets:

🏠 Project Overview: Executive dashboard, Table of Contents, and key performance indicators (KPIs).
🎓 Students Grade: Academic scoring, letter grade classification, text manipulation, and dynamic Filtering.
💰 Sales Data: Commercial transactions, volume-based discount calculations, math rounding, and multi-criteria regional aggregations.
👥 Employee Data: HR payroll records, service tenure calculations, salary tiering, and departmental summaries.
🔍 Tasks & Functions Playground: Interactive search engines implementing modern and legacy lookup functions (VLOOKUP, XLOOKUP, INDEX & MATCH, XMATCH, INDIRECT, OFFSET).
🎨 Color Coding & Formatting Standards
To ensure auditability, scannability, and professional visual hierarchy, standard color conventions are applied across all worksheets:

Color Fill	Cell Type	Description
🟦 Light Blue (#DCE6F1)	Editable Input Cells	Contains raw data inputs, criteria parameters, and lookup search fields.
🟩 Light Green (#E2EFDA)	Calculated Formula Cells	Fully dynamic cells powered by Excel formulas (no hardcoded numbers).
🟦 Dark Navy (#2F5496)	Table Header Rows	Primary table headers formatted with bold white text.
🔷 Medium Blue (#4472C4)	Section Headers	Visual breaks dividing major logic blocks and summary tables.
📋 Worksheet Breakdown & Logic
1. 🎓 Students Grade Worksheet
Objective: Evaluate student academic performance across subjects and automate grade distribution.
Key Operations:
📊 Average Score: Computes the mean score across Math, Science, and English.
🏅 Grade Classification: Employs a nested IF structure to assign letter grades (A for >= 90, B for >= 80, C for >= 70, D for >= 60, F for < 60).
⭐ Honor Roll Check: Uses IF(AND(...)) to flag students achieving >80 in both Math and Science.
📝 Text Extraction: Uses LEFT and FIND to pull student first names, and UPPER for standardized uppercase formatting.
📅 Tenure Tracking: Measures enrollment duration in days using date arithmetic (TODAY() - Enrollment Date).
⚡ Dynamic Top Performers: Features an automated =FILTER() dynamic array table extracting students with an average score >80.
2. 💰 Sales Data Worksheet
Objective: Process commercial transactions, calculate tiered discounts, and summarize regional revenue.
Key Operations:
🏷️ Tiered Volume Discount: Applies a nested IF logic (10% for > $30,000, 5% for > $15,000, else 0%).
💵 Net Revenue Calculation: Evaluates final payable amounts after discount subtractions.
🎯 Promo Eligibility Check: Uses IF(OR(...)) to mark orders over $20,000 or containing "Laptop".
🔢 Financial Rounding: Demonstrates =ROUND(Amount, -2) for nearest-hundred and =CEILING.MATH(Amount, 100) for ceiling-hundred adjustments.
📈 Regional Summaries: Uses SUMIFS to aggregate sales revenue by Region and Product.
3. 👥 Employee Data Worksheet
Objective: Manage HR headcount records, track service longevity, and calculate departmental payroll metrics.
Key Operations:
⏳ Tenure Calculation: Computes exact years of service using =ROUNDDOWN((TODAY() - Joining Date)/365.25, 1).
👔 Salary Tier Classification: Categorizes staff into Executive (>= $100k), Senior (>= $70k), and Standard (< $70k) tiers via nested IF.
📊 Departmental Analytics: Summarizes Total Salary (SUMIFS), Average Salary (AVERAGEIFS), and Headcount (COUNTIFS) across Finance, IT, HR, and Marketing.
4. 🔍 Tasks & Functions Playground Worksheet
Objective: Provide an interactive sandbox for testing lookup techniques and dynamic range evaluations.
Key Functions Demonstrated:
🔎 VLOOKUP: Performs standard vertical lookups to retrieve Student Names and Average Scores by Student ID.
⚡ XLOOKUP: Provides flexible, multi-directional search for Employee details without column order limits.
🧩 INDEX & MATCH: Combines positional matching for robust 2D table lookups.
🎯 XMATCH: Locates exact row indices of products within transaction lists.
🔄 INDIRECT & OFFSET: Evaluates dynamic range addresses and sliding window summation.
💡 Key Highlights for Submission & Presentation
⚡ 100% Dynamic & Automated: Zero hardcoded values in calculated columns. Updating blue input cells automatically recalculates all outputs across sheets.
🛡️ Audit-Ready Presentation: Gridlines removed, clear headers, zebra striping on wide tables, and frozen top rows for smooth scrolling.
🚀 Modern + Classic Formula Integration: Demonstrates mastery over traditional functions (VLOOKUP, INDEX/MATCH) alongside modern Excel dynamic arrays (XLOOKUP, =FILTER).
🤝 Connect with me :

📧 email id:riddhichavda59@gmail.com

   linkdin id: www.linkedin.com/in/RiddhiChavda592008

📽️ Explanation Video :https://drive.google.com/file/d/1kiKet5HXj2Nsq4KASYwtJ5Tf2R0vd5JH/view?usp=sharing

