
# SmartWaste — AI & IoT Municipal Waste Route Optimization

> **3rd Place — MSKÜ Hackathon 2026** | **EIT Jumpstarter 2026 (Urban Mobility Cohort) — Team Passione**
>
> *Note: This is a public architecture showcase repository. The production codebase and commercial pitch materials are kept private.*

## Overview
Coastal and urban municipalities rely heavily on static waste-collection schedules, leading to wasted fuel on under-filled bins and overflow in high-density zones. **SmartWaste** is a prototype SaaS platform that replaces fixed schedules with dynamic, fill-level-driven collection routing and real-time driver guidance.

## My Role (Team Project)
Built collaboratively as part of **Team Passione**:
* **Frontend & Dashboard Development:** Built the React-based web operator interface and driver tablet dashboard (live map tracking, fill-threshold controls, anomaly alert panels, and route navigation view).
* **System Integration:** Connected the frontend dashboards with the Python / Google OR-Tools routing backend to visualize dynamically calculated routes and stop updates.
* **Product & Pitching:** Served as designated team representative for **EIT Jumpstarter 2026 (Urban Mobility Cohort)**, co-developing and presenting the technical architecture and scalability pitch.

## System Architecture
```mermaid
flowchart LR
    A["Simulated IoT Sensors<br>150 Fethiye Bins (FET-SYN)"] --> B["Threshold Filter & Anomaly Rules<br>Fill >= 70% & Flatline Detection"]
    B --> C["Google OR-Tools Engine<br>Dynamic VRP Solver (Backend)"]
    C --> D["React Operator & Driver UI<br>Live Map, Alerts & Route Updates"]
    D --> E["Navigation Sync<br>Turn-by-Turn Driver Guidance"]
```

## Prototype Implementation vs. Planned Roadmap
* **Dynamic Route Optimization (Implemented):** A Python backend powered by **Google OR-Tools** solves the Vehicle Routing Problem (VRP) over containers exceeding the operator-defined fill threshold (e.g., $\ge 70\%$).
* **Rule-Based Sensor Anomaly Detection (Implemented):** Flags potentially faulty sensors when consecutive readings remain unchanged (e.g., no change across the last 3 telemetry updates).
* **Driver & Operator Dashboards (Implemented):** Interactive map showing bin status, critical/urgent counts, simulation clock, and a dedicated driver tablet navigation mode.
* **Forecasting Layer (Conceptual / Planned):** Future roadmap includes time-series fill-level forecasting (3–24h horizon) incorporating seasonal tourism influx once real municipal sensor logs are collected.

## Simulation Setup & Benchmark Results
> **Synthetic Data Disclosure:** All sensor telemetry (`FET-SYN-001` to `FET-SYN-150`) is **synthetic data generated over real Fethiye district coordinates** to simulate municipal collection scenarios, rather than live municipal hardware feeds.

| Metric | Simulation Impact (vs. Static Routes) |
| :--- | :--- |
| **Fuel Consumption** | **-63.5%** estimated reduction |
| **Total Operational Time** | **-58.3%** estimated reduction |
| **On-Time Collection Rate** | **98%** simulated target |

## Tech Stack
* **Frontend:** React, Interactive Web Mapping (Leaflet), Google Maps Integration
* **Backend & Routing:** Python, Google OR-Tools (VRP)
* **Data & Telemetry:** Synthetic Fethiye geospatial sensor dataset (150 simulated ultrasonic nodes)

## Visual Previews & Demo
- **Demo Video:** [Watch the Live Prototype Demo](https://youtu.be/M6VN0sOYjSo)

<!-- Dosya adlarini kendi assets/ klasorundekilerle ayni tut -->
![Driver Navigation Dashboard](assets/dashboard.png)
*Driver tablet navigation view displaying the active optimized collection route (Turkish UI).*

![Operator Map and Anomaly Dashboard](assets/route-comparison.png)
*Operator dashboard mapping 150 simulated Fethiye bins (`FET-SYN-*`), interactive fill-level threshold slider, and rule-based sensor anomaly alerts (Turkish UI).*

## Recognition
* **3rd Place, MSKÜ Hackathon (2026):** Built and pitched the working SmartWaste prototype under strict time constraints.
* **EIT Jumpstarter 2026 (Smart Cities & Urban Mobility Cohort):** Selected into the Smart Cities &  Urban Mobility cohort as Team Passione.
<img width="225" height="212" alt="urban" src="https://github.com/user-attachments/assets/036628c2-56a8-470a-9617-20da6a889d27" />
