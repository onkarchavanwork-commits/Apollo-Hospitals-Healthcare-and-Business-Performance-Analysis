# Apollo Hospitals Network Analytics & Executive Performance

An integrated healthcare analytics project uniting operational, financial, clinical, and patient-experience metrics across multi-branch Apollo Hospitals operations.

## Executive Summary

Across **104,500 patient visits** from **19,868 unique patients**, the network generated **₹344.20M** in net revenue (₹370.85M gross) while maintaining a **4.12 / 5.0** patient satisfaction rating. Outpatient care drives most footfall (**66.9%**), while revenue realization and morning/diagnostic queues represent the primary operational levers.

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Unique Patients | 19,868 | Multi-branch HMIS scope |
| Total Visits | 104,500 | OPD 66.9%, IPD 17.4%, Emergency 15.7% |
| Total Admissions | 21,688 | 3,491 ICU stays (16.1% ICU rate) |
| Gross Revenue | ₹370.85M | Before ₹36.29M discounts/concessions |
| Net Revenue | ₹344.20M | Realizable income |
| Total Collected | ₹277.28M | 80.6% collection rate |
| Pending Receivables | ₹67.59M | Corporate & insurance settlement exposure |
| Patient CSAT | 4.12 / 5.0 | Network average |
| Avg. Inpatient LOS | 4.36 days | Up to 30 days max (e.g., Breast Cancer, Leukemia, Prematurity) |

## Business Problem & Objectives

- **Business Objective:** Deliver a centralized, multi-dashboard analytics solution unifying clinical, financial, operational, and CSAT performance across branches.
- **Revenue Leakage & Collections:** Address pending receivables (₹67.59M), discounts (₹36.29M), and insurance claim shortfalls.
- **Operational Bottlenecks:** Mitigate morning surges, patient wait times, and diagnostic/radiology report delays.
- **Capacity & Utilization:** Balance bed occupancy and physician workloads for high-LOS complex conditions.

## Dataset & Schema

- **Origin:** Hospital Management Information System (HMIS) export spanning locations such as Mumbai (Navi Mumbai, Andheri, Bandra) and Bangalore (Whitefield, Jayanagar).
- **Core Structure:** Fact table (`Fact_Patient_Visit`) linked to dimension tables for hospitals, doctors, departments, diagnoses, insurance/corporate payers, and payment modes.
- **Key Fields:** Patient Key, Visit Type (OPD/IPD/Emergency), Arrival Hour, Waiting Time (mins), Consultation Duration (mins), Length of Stay (days), Diagnosis, Gross/Net Bill Amount, Collected Amount, Insurance Claim Status, Payment Channel, and CSAT Score.

## Data Cleaning & Preparation

- **Header Cleanup:** Removed DAX/Power Query table prefixes (e.g., `Fact_Patient_Visit[...]`) for readable field names.
- **Missing Value Handling:** Defaulted non-admitted LOS to `0` and unlinked insurance/payment keys to `0` / Cash where applicable.
- **Standardization:** Normalized dates (`YYYYMMDD` to standard dates), currency/numeric fields, and categorical statuses.
- **Feature Grouping:** Binned timestamps into `VisitHour` and grouped ages into brackets (e.g., 19–30, 31–45).

## Key Highlights

### Regional & Revenue Distribution
- **Top Branches:** Mumbai - Navi Mumbai (₹36.04M), Mumbai - Andheri (₹35.74M), Mumbai - Bandra (₹32.16M), Bangalore - Whitefield (₹28.63M).
- **Peak Revenue Months:** January (₹37.02M), June (₹35.56M), May (₹34.70M), March (₹34.45M).

### Clinical Mix & Top Diagnoses
- **Visit Breakdown:** OPD 69,867 (66.9%), IPD 18,190 (17.4%), Emergency 16,443 (15.7%).
- **Demographics:** Ages 19–45 account for **58.4%** of footfall (61,077 visits: 30,539 aged 19–30; 30,538 aged 31–45).
- **Top Diagnoses / Packages:** Heat Stroke (5,974), Preventive Health Check / Executive Packages (5,400), Food Poisoning & Gastroenteritis (4,968), Chronic Kidney Disease (3,049), Conjunctivitis (2,638).

### Payments & Insurance Claims
- **Payment Channels:** UPI ₹73.72M (26.6%), Insurance / Cashless ₹55.17M (19.9%), Cash ₹47.84M (17.3%), Credit Cards ₹41.54M (15.0%).
- **Claims Performance:** **61.1%** approval rate (₹41.26M approved of ₹67.50M submitted across 8,442 claims).
- **Top Corporate Accounts:** Reliance Corporate (₹4.56M), TCS Corporate (₹4.51M), Infosys Corporate (₹4.07M).

### Workflow, Departments & Turnaround Times
- **Wait & Consults:** Avg. wait time **35.1 min** (Cardiology up to 46.5 min); avg. consultation **12.2 min**.
- **Peak Arrivals:** 8:00 AM – 11:00 AM surge (22,300+ combined visits), peaking at 9:00 AM (11,480) and 10:00 AM (10,843).
- **Top Departments:** General Medicine (12,164), Orthopaedics (6,274), Dermatology (6,057), Emergency Medicine (5,792).
- **Diagnostics TAT:** Lab avg. **10.3 hrs**; Radiology avg. **6.22 hrs** — MRI **13.07 hrs**, CT **8.94 hrs**, Ultrasound **4.99 hrs**, X-Ray **4.04 hrs**.

## Analytics & Excel Tooling

- **Pivot Tables & Charts:** Dynamic aggregation across branches, diagnoses, departments, and payment modes.
- **Lookups & Formulas:** `XLOOKUP`, `INDEX-MATCH`, and dynamic arrays linking facts and dimensions.
- **DAX / Calculated Measures:** Net Revenue (`Gross Revenue - Discounts`), ICU rate, collection rate (`Collected / Net Revenue`), and claim approval rate.
- **Interactivity & Formatting:** Slicers (city/branch, period, visit type, department) and conditional formatting for bottlenecks.

## Strategic Roadmap

1. **Elevate Claims Approval Rate:** Audit pre-authorization and documentation for corporate TPAs (Reliance, TCS, Infosys) to push approval from 61.1% toward 85% and unlock ₹25M+ in recoveries.
2. **Resolve Radiology Bottlenecks:** Add priority triage and off-peak/extended coverage to cut MRI reporting from 13.07 hrs to **< 6 hrs**.
3. **Optimize Peak Morning Shifts:** Stagger appointments and reallocate registration/physician coverage for the 8:00–11:00 AM window.
4. **Clear ₹67.59M Receivables:** Dedicate corporate billing follow-up workflows to accelerate settlements.

## Repository Contents (Expected)

- `Apollo Hospital Onkar Chavan.xlsx` — Workbook with data model, pivots, and dashboards
- `Apollo Hospitals Executive Performance Deck.pptx` — 10-slide executive summary deck
- `Apollo Key Performance Insights.docx` — Narrative KPIs, methodology, and recommendations
- `README.md` — Project documentation
