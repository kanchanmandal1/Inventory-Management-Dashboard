# Inventory-Management-Dashboard
Inventory Management Dashboard built using SQL and Power BI to analyze stock levels, inventory value, factory performance, and inventory availability, enabling data driven supply chain decisions.

## 👨🏻‍💻 Problem Statement
An electronics manufacturing company operating across six manufacturing facilities, faced challenges in managing and monitoring its inventory operations. Inventory information was maintained across separate factory ERP systems, making it difficult for management to obtain a consolidated view of inventory performance.

The absence of centralized inventory reporting created several operational challenges:
- Lack of Centralized Inventory Visibility: Inventory data was scattered across multiple factory systems, making cross-factory comparison and reporting time-consuming.
- Poor Stock Availability Monitoring: Management lacked clear visibility into available and reserved stock levels, making it difficult to identify factories with potential stock availability issues.
- Limited In-Transit Inventory Tracking: Inventory being transported between facilities was not adequately monitored, creating visibility gaps and potential delays in stock replenishment.
- Insufficient Inventory Value Monitoring: Inventory value was reviewed through periodic reports, limiting the ability to monitor working capital and compare inventory value across factories.
- Lack of Category and Division-Level Insights: Management had limited visibility into inventory distribution across product categories and business divisions, making inventory planning and allocation more difficult.<br>
&nbsp;

## 📌 Project Statement
The project aims to develop an interactive Inventory Management and Supply Chain Analytics Dashboard using SQL and Microsoft Power BI to improve inventory visibility and support data-driven operational decisions. <br>
Objectives (optional section under the statement):
- Consolidate inventory data from all six factories into one view.
- Measure stock availability and reservation levels against a target (80% availability).
- Give visibility into in-transit stock to prevent unexpected stockouts.
- Monitor inventory value by factory, year and business unit.
- Identify the factories and categories that need attention first.
- Provide self-service filtering by year, region and factory.<br>
&nbsp;

## 🛠️ Tools Used
- MS SQL Server
- Power BI<br>
&nbsp;

## 🖧 Diagram
<img width="1300" height="800" alt="database_diagram" src="https://github.com/user-attachments/assets/058fc69c-f199-4f17-9ea0-d2d55f9e5d7c" /><br>
&nbsp;
## 📊 Dashboard
1. Inventory Management
   <img width="6150" height="3525" alt="Inventory Management Dashboard_page-0001" src="https://github.com/user-attachments/assets/6b688248-91a1-47c9-b291-d402eeed3d45" />
   - Shows full inventory position in one glance.
   - Shows where stock is concentrated, so regional dependency risk is visible.
   - Reveals how stock moves over time, which supports demand planning.
   - Shows which factories have the most free stock and which have the least.
   - Shows which product categories take up the most inventory, so teams know where to focus.<br>

2. Stock Analysis
   <img width="6150" height="3525" alt="Inventory Management Dashboard_page-0002" src="https://github.com/user-attachments/assets/6b5548e1-6eba-4c08-a281-b84db3b838fe" />
   - Shows how much stock is free to sell and how much is already committed, which is the real measure of readiness to meet demand.
   - Shows which factories are growing, shrinking or unstable, so managers can rebalance stock between sites.
   - Shows how the mix of available, reserved and in-transit stock changes over time, helping spot overstocking or shortages early.
   - Makes in-transit stock visible, so receiving teams can prepare for incoming goods and avoid surprise stockouts.

3. Inventory Value
   <img width="6150" height="3525" alt="Inventory Management Dashboard_page-0003" src="https://github.com/user-attachments/assets/2a4d3852-69e6-4265-88dc-77bdefb18053" />
   - Shows which factories hold the most value, so control and monitoring can be targeted there.
   - Shows whether value moves with physical stock, which helps spot cost or pricing effects.
   - Shows which business units carry the most inventory, supporting budgeting and capital allocation.

4. Factory View
   <img width="6150" height="3525" alt="Inventory Management Dashboard_page-0004" src="https://github.com/user-attachments/assets/55a3f816-0727-42ef-85db-a57348dbd913" />
   - Shows in one chart whether bigger factories also manage availability well.
   - Highlights the factories with the weakest availability, so action goes where it's needed most.
   - Shows how balanced the factory network is.
   - Utilization % shows how much stock is committed or moving versus sitting idle.
   - The health status gives managers a quick signal of which sites are in trouble.<br>
&nbsp;


## 🚀 KPI Achievement
<img width="2472" height="1017" alt="KPI_Achievement_Summary_BW" src="https://github.com/user-attachments/assets/27c025f8-ad2f-4da9-95fd-61658e5778a5" />


&nbsp;
## 🔎 Insights
- Kathmandu has the highest availability (78.81%).
- Munich has the lowest (77.71%) and the highest utilization (42.48%).
- Availability sits in a narrow band (77.71%–78.81%) across all six plants, which points to a company-wide reservation pattern rather than one weak site.
- Pune is the largest plant: 86.6K units on hand, $14.47M in value and the most in-transit stock (15.5K units).
- APAC holds 68.71% of on-hand stock (277.27K units). Europe holds 15.71% and North America 15.58%.
- Housing & Living is the highest-value business unit ($13.00M, 20.32%). Lifestyle is the lowest ($8.18M, 12.79%).
Top categories by on-hand units: Smart Hub (25K), Dimmers (23K), AA Battery (20K), LED Lighting (20K).
On-hand stock fell to about 59K in 2023, then rose to about 72K in 2024 and 73K in 2025.
