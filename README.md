SalesScope — Sales Analytics Dashboard

SalesScope is an interactive sales analytics dashboard built in Power BI on top of a sales dataset that I cleaned and prepared in Excel. The goal was to take a messy, real-world style dataset and turn it into one clear screen that answers the basic questions a sales manager asks: how much are we selling, where, from what, to whom, and when.

The data
Order-level sales records: order ID, order date, customer, product, employee, city and governorate, quantity, unit price, discount, revenue, cost and profit.

Data cleaning in Excel
- Removed duplicate rows and duplicate orders
- Fixed inconsistent text: category typos like Accesories, extra spaces, mixed capitalization
- Standardized dates, unit prices and discount values, converting percentages stored as text into real numbers
- Recalculated missing quantities and revenue, and checked that revenue equals quantity × unit price × (1 − discount)
- Rebuilt the cost and profit columns so the numbers stay consistent across the file
- Prepared a clean single-sheet table so Power BI loads one tidy table

Dashboard build in Power BI
- Loaded the cleaned table and set the city column as a geographic data category so the map places the points correctly
- Wrote DAX measures for the KPIs: Total Sales, Total Profit, Orders, Avg Order and Share % by governorate
- Built the layout in layers: custom header, sidebar with city and product slicers, a KPI row, then a grid of charts
- Applied a dark theme with a baby blue accent and a circular logo
- <img width="909" height="507" alt="First dashboard" src="https://github.com/user-attachments/assets/5cef5df3-9ec1-4f70-a3aa-069d9555e8b0" />


What the report shows
- KPI cards: total profit 1.58M, 60 orders, total unit price 3M
- Map: sales distribution by city
- Top 10 customers by revenue
- Revenue by city as a donut chart, 7.47M total
- Revenue by product name
- Monthly revenue trend

Skills demonstrated
Excel: data cleaning and validation. Power BI: data modeling, DAX measures, map visuals, slicers and report design. Data storytelling: turning raw numbers into a layout someone can read in ten seconds.

Tools: Excel, Power BI Desktop
Author: Mohamed Hossam
