# ✈️ Indian Airlines Performance & Revenue Analysis

An end-to-end interactive **Power BI** analytics solution evaluating flight operations, financial profitability, sustainability metrics, and airport route traffic across **40,000+ flights** from **5 Indian carriers** (2023–2026).

---

## 📊 Dashboard Previews

### Page 1: Executive Financial & Operational Overview
![Executive Overview](images/Indian_Airline_dashboard_overview.jpg)

### Page 2: Origin & Destination Airport Route Traffic
![Airport Route Traffic](images/Indian_Airline_dashboard_page-0002.jpg)

---

## 🎯 Key KPIs & Summary Metrics

| Metric | Value | Scope / Notes |
| :--- | :--- | :--- |
| **Total Flights** | **40,000** | Across 5 carriers & 380 routes |
| **Total Seat Capacity** | **6.87M (7M)** | Narrow-body & wide-body fleet |
| **Total Passengers** | **5.61M (6M)** | **83.15%** average load factor |
| **Total Revenue** | **₹33.71B** | Cumulative ticket revenue |
| **Estimated Profit** | **₹18.41B** | Net of estimated operating costs |
| **Avg Fuel Efficiency** | **2.66** | Fleet fuel efficiency index |
| **Avg Flight Duration** | **182.24 min** | ~3 hours per flight |
| **CO2 Per Passenger** | **68.43** | Per-passenger carbon footprint |

---

## 🔍 Key Business Insights

* **Airline Profitability Gap:** **Air India** leads revenue (**₹15.17B**) and estimated profit (**₹11.70B**) with the highest customer rating (**4.15/5**), whereas **Star Air** recorded a net operating loss (**-₹0.58B** on **₹0.57B** revenue).
* **Market Share vs. Margin:** **IndiGo** operates the largest flight volume (**16,075 flights / 40.19%** share) and generates **₹10.34B** in revenue, but higher operating costs (**₹5.88B**) yield **₹4.46B** in estimated profit.
* **Seasonal Demand Surges:** Monthly passenger volume peaks sharply in **April–May (~0.65M–0.67M passengers/month)** during summer travel and dips in **November (~0.32M)**.
* **High-Volume Airport Hubs:** **Bagdogra Airport** leads origin traffic (**2,115 departures**), followed by **Bhubaneswar (2,078)** and **Mumbai (2,069)**, while **Thiruvananthapuram (2,060)** and **Chennai (2,051)** lead destination arrivals.

---

## 🗂️ Dataset & Data Model

* **Source File:** `data/Indian_Airlines_Dataset.xlsx`
* **Tables:**
  * `Flight_Data` (**40,000 rows × 38 columns**): Flight IDs, dates (`2023-01-01` to `2026-10-29`), airline/aircraft metadata, origin/destination airports & regions, delays, load factor, fares, revenue, fuel usage, CO2 emissions, customer ratings, complaints, operating costs, and estimated profit.
  * `Aircraft_Images` (**5 rows × 4 columns**): Lookup table mapping each airline to its flagship aircraft model (`Boeing 787-8 Dreamliner`, `Airbus A320neo`, `Boeing 737-800`, `Boeing 737 MAX 8`) for dynamic visual rendering.

---

## 🛠️ Tech Stack & Features

* **Power BI Desktop & DAX:** Custom KPI cards, conditional aircraft image rendering, airline/month/year slicers, donut charts, clustered column comparisons, trend lines, and origin-destination traffic matrices.
* **Microsoft Excel:** Multi-sheet relational data source (`Flight_Data` & `Aircraft_Images`).

---

## 📁 Repository Structure

```text
Indian_Airlines_Analysis/
├── dashboard/
├── data/
├── images/
│   ├── Indian_Airline_dashboard_overview.jpg
│   └── Indian_Airline_dashboard_page-0002.jpg
├── Report/
└── README.md
```

---

## 👤 Author

**Alupana Balaji Reddy**  
M.Tech in Medical Biotechnology, IIT Hyderabad  
[GitHub](https://github.com/AlupanaBalajiReddy)