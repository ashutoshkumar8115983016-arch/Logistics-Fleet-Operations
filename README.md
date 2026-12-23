# 🚚 Logistics & Fleet Operations Dashboard — Power BI

An interactive 4-page Power BI dashboard analyzing **end-to-end logistics operations** — order volume, on-time delivery performance, CSAT, average delivery time, hub processing capacity, driver performance, and fleet health.

> ⚠️ **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## 🎯 Project Objective

To build a single source of truth for logistics operations that answers:

- Kitne **Total Orders** aaye, aur **On-Time Delivery Rate**, **CSAT %**, aur **Avg Delivery Time (hrs)** kya hai — month-over-month trend ke saath?
- Kaunsa **Hub** capacity ke hisaab se orders process kar raha hai, aur kis hub ki **on-time delivery** sabse acchi/kharab hai?
- Kaunsa **Driver** sabse zyada deliveries kar raha hai, uski **experience vs rating** kaisi hai, aur **delayed delivery rate** kya hai?
- **Fleet** me kitne vehicles active vs maintenance me hain, kaunsa model/type sabse zyada hai, aur vehicle age ka breakdown kya hai?
- Har hub ko orders process karne me **kitne hours** lagte hain (day-wise heatmap)?

---

## 🖥️ Dashboard Pages & Previews

The dashboard has **4 report pages** with left-side navigation:

### 1. Logistics Dashboard (Main Overview)
![Logistics Dashboard](screenshots/01_logistics_dashboard.png)
- **KPI Cards (4)** — Total Orders (1,170), On Time Delivery Rate (78.5%), CSAT % (83.1%), Avg Delivery Time (37.34 hrs) — sab me **PM (Previous Month)** aur **% From PM** variance
- **Hubs card** — Order Processed vs Hub Capacity (clustered bar), On Time Delivery Rate by HubName
- **Drivers card** — Experience vs Rating scatter, Delayed Delivery Rate by DriverName
- **Vehicles card** — Active vs Maintenance donut (73.33% active, 26.67% maintenance), Active vehicles by model

### 2. Driver Overview
![Driver Overview](screenshots/02_driver_overview.png)
- Driver selector dropdown — **Christopher Rodriguez** example
- Dynamic narrative: *"Christopher Rodriguez made 28 Deliveries in March 2024"*
- Driver profile card — Name, Hire Date, YOE (Years of Experience), Star Rating (★★★★☆ via `UNICHAR`)
- **Total Orders by Month** area chart (Jan–Dec)
- Experience vs Rating scatter + Delayed Delivery Rate by DriverName bar chart

### 3. Hubs Overview
![Hubs Overview](screenshots/03_hubs_overview.png)
- Hub KPI: **No. of Hubs: 6**
- **Order Processed vs Hub Capacity** — grouped bar chart (Sum of Hub Capacity vs Total Orders)
- **On Time Delivery Rate by HubName** — bar chart (San Antonio 86.5%, El Paso 85.8%, ..., Houston 78.3%)
- **Hub Processing Time Heatmap** — HubName × Day (Mon–Sun) + horizontal bar (35–37 hrs)
- Title: *"How many hours does it take Hubs to Process Orders?"*

### 4. Vehicle Overview
![Vehicle Overview](screenshots/04_vehicle_overview.png)
- Fleet KPI: **No. of Vehicles: 45**
- **Active vs Maintenance** donut (33 active, 12 maintenance)
- **Active vehicles** bar chart — Mercedes Sprinter (47), Ford Transit (40), Chevrolet Express (25)...
- **Count of Breakdown by Vehicle Age and Breakdown** scatter
- **Breakdown by Vehicle Model** bar chart (Freightliner M2 — 153, Mercedes Sprinter — 92...)
- **Breakdown by Vehicle Code** bar chart
- **Active vehicles by type** donut — Van (64.74%), Pickup (22.91%), Box Truck (8.01%)

---

## 🧱 Data Model

**Tables:**
- `Orders` — Order ID, Order Status, Is On Time, Delivery Time Hours, Customer Satisfaction Score, Driver, Hub, Vehicle
- `Hubs` — Hub ID, HubName, Hub Capacity
- `Drivers` — DriverID, DriverName, Hire Date, Experience Years, Performance Rating
- `Vehicles` — Vehicle ID, Model, Code, Vehicle Age, Type, Status
- `Dim Date` — Date, Month_nm, Year, Month Number

**Relationships:** `Dim Date` → `Orders`, aur `Orders` ko `Hubs`, `Drivers`, `Vehicles` se link kiya gaya hai (many-to-one).

---

## 🧮 DAX Highlights (27 Measures)

Full DAX reference is in [`DAX_Measures.xlsx`](DAX_Measures.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Core aggregation** | `Total Orders`, `Delivered order`, `On Time Delivered orders`, `Late Delivered orders` | `COUNT` + `CALCULATE` with `Order Status` & `Is On Time` filters |
| **Delivery rates** | `On Time Delivery Rate`, `Delayed Delivery Rate` | `DIVIDE(On Time / Late Delivered, Delivered order)` |
| **CSAT** | `CSAT satisfied Orders`, `CSAT %` | `CALCULATE([Total Orders], CSAT >= 4)` + `DIVIDE` |
| **Avg delivery time** | `Avg Delivery Time(hrs)` | `AVERAGE(Orders[Delivery Time Hours])` |
| **Month-over-Month** | `PM Avg Delivery`, `MOM %`, `PM on time Delivery`, `MOM on Time delivery`, `PM CSAT`, `MOM CSAT`, `MOM Avg Delivery %` | `CALCULATE(..., DATEADD(Dim Date[Date], -1, MONTH))` + `DIVIDE` |
| **Dynamic KPI text** | `No. of Hubs`, `No. of Drivers`, `No. of vehicles` | String prefix + `COUNT(...)` |
| **Dynamic titles** | `Drivers Title`, `Driver Name Title`, `Hire date`, `YOE` | `SELECTEDVALUE(...)` + string concatenation |
| **Selected period title** | `Selected Year Month` | `SELECTEDVALUE(Month_nm) & " " & SELECTEDVALUE(Year)` |
| **Star rating visual** | `Star Rating` | `REPT(UNICHAR(9733), AVG) & REPT(UNICHAR(9734), 5-AVG)` |

**Key takeaway:** Har KPI ke saath **PM (previous month) aur MoM %** ka pattern — ek hi template se 4 KPIs ke comparisons. Driver profile me `UNICHAR` + `REPT` se 5-star visual banaya, jo text-based measures ka accha use case hai.

---

## 📈 Visuals Used

- **KPI Cards (4)** — Total Orders, On-Time Delivery Rate, CSAT %, Avg Delivery Time — sab PM & MoM ke saath
- **Scatter Charts** — Experience vs Rating, Vehicle Age vs Breakdown
- **Clustered Bar Charts** — Hub Capacity vs Total Orders, Delayed Delivery Rate by Driver
- **Donut Charts** — Active vs Maintenance vehicles, Vehicle Type split
- **Heatmap Matrix** — Hub processing time by Day (Mon–Sun)
- **Area Chart** — Total Orders by Month
- **Dropdown / Dynamic Selector** — Driver name, Select Measure
- **Left Navigation Buttons** — 4 pages ke beech switch
- **Slicers** — Year, Month

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, date/hub/driver/vehicle dimension prep
- **DAX** — 27 custom measures (time intelligence, MoM comparisons, dynamic text, ratings)

---

## 📂 Repository Contents
