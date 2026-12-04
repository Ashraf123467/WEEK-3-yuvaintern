# Virtual Construction Business Intelligence – Week 3 Advanced Data Models & DAX Calculations

**Intern:** Ashraf Shabbir Shikalgar  
**Role:** Virtual Construction Business Intelligence Intern  
**Organization:** YuvaIntern (A Henry Harvin Education Initiative)  
**Duration:** November 11, 2026 – December 23, 2026 (6 Weeks)  
**Deliverable:** Week 3 – Building Advanced Data Models and DAX Calculations  

---

## 📌 Project Overview
This repository contains the **Week 3 Semantic Modeling & DAX Technical Report** for the Virtual Construction Business Intelligence (VCBI) internship. The objective of this phase is to engineer a high-performance **Multi-Fact Star Schema** in **Microsoft Power BI** and develop advanced **DAX (Data Analysis Expressions)** measures for real-time construction project controls, Earned Value Management (EVM), and predictive cost forecasting.

---

## 🎯 Key Highlights of the Report
* **Enterprise Star Schema & ER Architecture:** Models two central transactional fact tables (`Fact_Project_Metrics` for weekly/activity-level progress and `Fact_Budget_Baseline` for monthly budget allocations) governed by four conformed dimension tables (`Dim_Project`, `Dim_Date`, `Dim_WBS_Trade`, and `Dim_Vendor`) with a visual Entity-Relationship diagram.
* **Relationship & Governance Rules:** Enforces one-to-many (`1:*`) single-direction filter propagation, prevents budget fan-out by separating weekly actuals from monthly baselines, establishes a continuous calendar date table, and centralizes explicit KPI measures.
* **Advanced Construction DAX Measure Library:**
  * **Cumulative Project Actual Cost:** Running S-curve expenditure calculation using `CALCULATE`, `FILTER`, and `ALLSELECTED`.
  * **Cost Variance (`CV` & `CV %`):** Real-time budget health tracking using `VAR/RETURN` optimization and safe `DIVIDE()` handling.
  * **Earned Value Efficiency Ratios (`CPI` & `SPI`):** Normalized Cost Performance Index and Schedule Performance Index measures across multi-scale infrastructure projects.
  * **Predictive Estimate at Completion (`EAC` & `VAC`):** Forecasts total final project cost using composite `CPI × SPI` efficiency weighting.
  * **Vendor Overrun Risk Ranking:** Dynamic subcontractor risk prioritization using `RANKX` and context transition.
* **Filter Propagation & Critical Review:** Explains end-to-end slicer-to-measure evaluation mechanics and evaluates VertiPaq performance strengths alongside real-world construction modeling limitations.

---

## 📂 Repository Contents
* `Week_3_Advanced_Data_Models_DAX_Virtual_Construction_BI_Ashraf_Shikalgar.docx` – Complete Week 3 Data Modeling & DAX Technical Report (including ER diagrams and Power BI implementation screenshots).
