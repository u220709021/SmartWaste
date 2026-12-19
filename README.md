# SmartWaste — AI & IoT Municipal Waste Route Optimization

> **3rd Place — MSKÜ Hackathon** | **EIT Jumpstarter 2026 (Urban Mobility Cohort) — Team Passione**
>
> *Note: This is a public architecture showcase repository. The production codebase, proprietary datasets, and commercial deployment assets are kept private.*

## Overview
Coastal and urban municipalities rely heavily on static waste-collection schedules, causing fuel waste on half-empty bins and overflow in high-density zones. **SmartWaste** replaces fixed collection routes with a hardware-agnostic, AI-driven SaaS platform that forecasts container fill levels and dynamically optimizes collection paths.

## System Architecture
```mermaid
flowchart LR
    A[Ultrasonic IoT Sensors<br/>Fill-Level Telemetry] --> B[Predictive AI Module<br/>3-Hour Fill Forecasting]
    B --> C[Google OR-Tools Engine<br/>Dynamic VRP Solver]
    C --> D[React Driver Dashboard<br/>Live Route & Stop Updates]
    D --> E[Google Maps Sync<br/>Turn-by-Turn Navigation]
```

## Optimization Approach (Google OR-Tools)
* **Proactive Filtering:** Predictive models estimate bin fill levels **3 hours ahead**, excluding low-fill containers from the active collection graph.
* **Vehicle Routing Problem (VRP):** A Python-based Google OR-Tools solver computes minimum-cost paths across selected stops while respecting vehicle capacity and operational time constraints.
* **Driver Execution:** Calculated routes are pushed to a React-based tablet interface synchronized with Google Maps for real-time navigation.

## Key Benchmark Results (Simulation & Pitch Evaluation)
| Metric | Impact |
| :--- | :--- |
| **Fuel Consumption** | **-63.5%** reduction vs. static routes |
| **Total Operational Time** | **-58.3%** reduction |
| **On-Time Collection Rate** | **98%** target reliability |

## Tech Stack
* **Optimization & Backend:** Python, Google OR-Tools, Predictive ML Modeling
* **Frontend & Navigation:** React (Driver Tablet Dashboard), Google Maps Integration
* **IoT Layer:** Hardware-agnostic ultrasonic sensor ingestion

## Visual Previews
- **Demo Video:** [Watch the Live Prototype Demo](https://youtu.be/M6VN0sOYjSo)
![Driver Dashboard](assets/dashboard.png) 
![Route Optimization Comparison](assets/route-comparison.png)

## Recognition
* **3rd Place, MSKÜ Hackathon:** Built and pitched a working route-optimization prototype under strict time constraints.
* **EIT Jumpstarter 2026:** Selected into the Urban Mobility cohort as Team Passione.
