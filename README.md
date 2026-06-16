# 🚑 CODE BLUE – Emergency Operations Intelligence Dashboard

## 📌 Project Overview

The **Code Blue – Emergency Operations Intelligence Dashboard** is an end-to-end healthcare analytics solution developed in Power BI to provide healthcare executives, hospital administrators, operational managers, and clinical leaders with a comprehensive view of emergency department performance, patient flow efficiency, workforce sustainability, capacity utilisation, and clinical outcomes across a network of hospitals.

Modern healthcare organisations generate vast amounts of operational, workforce, financial, and clinical data. However, these datasets are often fragmented across multiple systems, making it difficult to obtain a holistic view of organisational performance. This project addresses that challenge by integrating patient activity, staffing, financial performance, and outcome data into a unified business intelligence platform.

The dashboard transforms raw healthcare data into actionable insights through advanced data modelling, DAX calculations, custom HTML/CSS visualisations, and interactive reporting capabilities. It enables decision-makers to identify operational bottlenecks, monitor workforce wellbeing, evaluate patient outcomes, optimise resource allocation, and improve overall service delivery.

---

# 🎯 Business Problem

Healthcare systems continue to face increasing operational pressure due to:

- Rising patient demand
- Emergency department overcrowding
- Workforce shortages
- Staff burnout and absenteeism
- Bed capacity constraints
- Increasing readmission rates
- Clinical quality and safety requirements

Hospital leadership teams often struggle to answer critical questions such as:

- Which hospitals experience the highest patient demand?
- Where are operational bottlenecks occurring?
- Which departments contribute most to patient delays?
- How does workforce burnout impact patient satisfaction?
- Which hospitals present the greatest operational risk?
- Which diagnosis categories are associated with higher mortality and readmission rates?
- Which hospitals are best prepared to meet future demand?

This project was designed to address these challenges by creating a centralised Emergency Operations Intelligence Dashboard capable of supporting evidence-based decision-making across multiple hospitals.

---

# 🏗️ Data Architecture

The solution was built using a **Star Schema Data Model** to ensure scalability, performance, and analytical flexibility.

## Fact Tables

### Fact_Patient_Visits

Contains patient-level activity including:

- Patient arrivals
- Admission type
- Wait times
- Length of stay
- Diagnosis categories
- Clinical outcomes
- Treating doctors
- Hospital assignments

### Fact_Staffing

Contains workforce-related information including:

- Staff availability
- Doctors on duty
- Overtime hours
- Burnout indicators
- Staff absences
- Workforce costs

### Fact_Financials

Contains organisational performance indicators including:

- Bed occupancy
- Mortality rates
- Readmission rates
- Patient satisfaction scores
- Complaint rates
- Burnout indices
- Operational readiness metrics

---

## Dimension Tables

- Dim_Hospital
- Dim_Patient
- Dim_Doctor
- Dim_Department
- Dim_Diagnosis
- Dim_Date
- Dim_Region

<img width="1288" height="715" alt="pga1" src="https://github.com/user-attachments/assets/afe7540a-a8b6-4699-b459-ff718959f5d4" />
<img width="1288" height="715" alt="pga1" src="https://github.com/user-attachments/assets/1be04e35-3c08-4c75-a1bd-74934b3e16e9" />
<img width="1875" height="815" alt="Model BLUE" src="https://github.com/user-attachments/assets/a92d4d40-b357-44c5-86f0-89a55486a39b" />

---

# 📊 Dashboard Overview

The dashboard consists of four integrated analytical pages designed to provide both operational and strategic insights.

---

# 🚨 Page 1 – Emergency Command

## Objective

Provide executives with a real-time overview of emergency operations, healthcare demand, capacity utilisation, and service performance.

---

## Key Performance Indicators

| KPI | Value |
|------|--------|
| Total Visits | 9,994 |
| Average Wait Time | 61.4 mins |
| Average Length of Stay | 41.5 hrs |
| Bed Occupancy Rate | 54.0% |
| Mortality Rate | 3.32% |
| Readmission Rate | 17.0% |

---

## Key Findings

### Patient Demand Analysis

The healthcare network recorded **9,994 patient visits**, highlighting significant demand across participating hospitals.

Admission distribution revealed:

| Admission Type | Volume |
|----------------|---------|
| Emergency | ~4,000 |
| Urgent | ~3,000 |
| Elective | ~2,000 |
| Transfer | ~1,000 |

Emergency and Urgent admissions accounted for approximately **70% of total activity**, indicating substantial pressure on emergency care pathways.

---

### Regional Performance

The **South East region** recorded the highest patient activity with approximately **2,700 visits**, significantly exceeding demand in Yorkshire and East of England.

This suggests considerable variation in healthcare demand across regions and highlights opportunities for targeted resource allocation.

---

### Patient Flow Analysis

Average wait times reached **61.4 minutes** across the network.

Highest average waits:

| Hospital | Avg Wait |
|-----------|-----------|
| Nuffield Health Woking | 107.7 mins |
| Sandwell General | 103 mins |

Lowest average waits:

| Hospital | Avg Wait |
|-----------|-----------|
| King's College | 29 mins |
| Norfolk & Norwich | 29 mins |

The significant variation in waiting times suggests differences in operational efficiency and patient flow management practices.

---

### Capacity and Outcome Analysis

Bed occupancy averaged **54%**, remaining comfortably below critical NHS thresholds.

However:

- Mortality Rate = **3.32%**
- Readmission Rate = **17.0%**

The elevated readmission rate suggests opportunities to improve discharge planning, follow-up care, and patient education programmes.

---

### Severity Analysis

Severity Level 3 patients represented the largest patient group:

| Severity Level | Visits |
|----------------|---------|
| Severity 3 | 3,078 |

This indicates that the majority of patients required moderate levels of intervention rather than critical emergency care.

---

## Business Recommendations

- Optimise triage processes to reduce waiting times.
- Investigate delays at Nuffield Health Woking Hospital.
- Strengthen discharge planning initiatives.
- Improve follow-up care pathways.
- Allocate resources based on regional demand patterns.

  <img width="1288" height="715" alt="pga1" src="https://github.com/user-attachments/assets/73308b5c-019c-4ed1-9cf1-d9ff9d25891d" />


---

# 🚦 Page 2 – Patient Flow & Bottleneck Analysis

## Objective

Identify delays, throughput constraints, and inefficiencies throughout the patient journey.

---

## Admissions Analysis

Highest admission volumes:

| Hospital | Admissions |
|-----------|------------|
| UCL | 284 |
| Royal Cornwall | 275 |
| Bristol Royal | 262 |
| Alder Hey | 256 |
| King's College | 254 |

These hospitals carry the largest patient load and therefore face increased pressure on beds, staffing, diagnostics, and discharge pathways.

---

## Departmental Performance

Longest average patient stays:

| Department | Avg LOS |
|------------|----------|
| ICU | ~43 hrs |
| Respiratory | ~43 hrs |
| Neurology | ~42 hrs |
| Orthopaedics | ~42 hrs |

Extended stays suggest opportunities to improve:

- Diagnostic turnaround times
- Specialist consultations
- Discharge planning
- Bed management

---

## Bottleneck Score Analysis

A custom Bottleneck Score was developed using:

- Wait times
- Treatment delays
- Capacity utilisation
- Workforce pressure

Highest Bottleneck Scores:

| Hospital | Score |
|-----------|---------|
| Nuffield | 89 |
| Sandwell | 86 |
| Leeds | 82 |
| UCL | 77 |
| Harrogate | 75 |

Nuffield emerged as the network's most constrained hospital.

---

## Hospital Performance Matrix

The matrix combined:

- Total visits
- Wait times
- Satisfaction scores
- Bed occupancy
- Mortality rates
- Readmission rates
- Burnout indices

Top-performing hospitals:

- UCL
- Royal Cornwall
- Alder Hey

These organisations demonstrate strong operational performance and can serve as internal benchmarks.

---

## Business Recommendations

- Benchmark Nuffield against King's College.
- Prioritise bottleneck reduction initiatives.
- Improve throughput in ICU and Respiratory departments.
- Strengthen discharge coordination processes.
- Develop network-wide patient flow standards.

  <img width="1292" height="720" alt="pga2" src="https://github.com/user-attachments/assets/dbd55a78-0073-4de9-a63f-359c64db104b" />


---

# 👥 Page 3 – Workforce & Capacity Management

## Objective

Evaluate workforce sustainability, staffing efficiency, and organisational capacity.

---

## Workforce Overview

| KPI | Value |
|--------|---------|
| Staff FTE | 15,560 |
| Overtime Hours | 996,621 |
| Burnout Index | 0.593 |
| Total Beds | 4,988 |
| ICU Beds | 762 |

The network employs over **15,000 staff** supporting operations across eleven hospitals.

---

## Workforce Pressure Analysis

Overtime exceeded **996,000 hours**, indicating significant workforce pressure.

Burnout Index reached **0.593**, placing the workforce within a moderate-to-high burnout risk category.

Monthly trend analysis revealed increasing overtime and burnout throughout the year.

---

## Burnout by Grade

Highest burnout risk:

- Senior Registrars
- Registrars

These roles represent critical workforce groups and therefore constitute a significant organisational risk.

---

## Staff Cost Analysis

Highest staffing expenditure:

| Hospital |
|-----------|
| Alder Hey |
| UCL |
| Bristol Royal |

Staff costs exceeded approximately **£2.8 million** in these hospitals.

---

## Staff Absence Analysis

Highest absence levels:

| Hospital | Absences |
|-----------|-----------|
| Nuffield | 28K |
| Harrogate | 24K |
| King's College | 21K |

High absence levels directly contribute to overtime and burnout.

---

## Capacity Analysis

Although occupancy remains relatively stable, workforce availability appears to be a more significant constraint than physical bed capacity.

This suggests that future operational improvements should focus on workforce planning rather than infrastructure expansion.

---

## Business Recommendations

- Implement targeted wellbeing programmes.
- Reduce dependency on overtime.
- Improve workforce scheduling.
- Develop retention strategies for Registrars.
- Monitor hospitals exhibiting high burnout and absence levels.

  <img width="1279" height="718" alt="pga3" src="https://github.com/user-attachments/assets/ed91aa94-f9af-470f-a393-dd838daed927" />


---

# 🎯 Page 4 – Outcomes, Risks & Strategic Actions

## Objective

Evaluate clinical outcomes, organisational readiness, and strategic risk exposure.

---

## Outcome Overview

| KPI | Value |
|--------|---------|
| Mortality Rate | 3.32% |
| Readmission Rate | 17.0% |
| Complaint Rate | 7.4% |
| Satisfaction Score | 62.5 |
| Max Readiness Score | 61.3 |
| Min Readiness Score | 58.9 |

---

## Patient Experience Analysis

Patient satisfaction averaged **62.5/100**, indicating moderate performance across the network.

Complaint rates remained relatively low at **7.4%**, suggesting operational pressures have not yet translated into significant patient dissatisfaction.

---

## Readiness Assessment

Highest readiness:

| Hospital | Score |
|-----------|---------|
| Bristol Royal | 61.3 |

Lowest readiness:

| Hospital | Score |
|-----------|---------|
| Leeds General Infirmary | 58.9 |

Readiness scores provide a forward-looking assessment of organisational preparedness.

---

## Capacity and Mortality Assessment

Hospitals exhibiting elevated risk:

- Sandwell
- Leeds
- King's College

These hospitals demonstrated combinations of:

- Higher occupancy
- Elevated mortality
- Increased operational pressure

---

## Diagnosis Risk Analysis

Highest-risk diagnosis categories:

- DX13
- DX12
- DX09
- DX06

These diagnosis groups recorded the highest combined mortality and readmission rates and therefore warrant targeted quality improvement initiatives.

---

## Business Recommendations

- Improve patient follow-up programmes.
- Strengthen discharge planning.
- Monitor high-risk hospitals.
- Prioritise intervention within high-risk diagnosis pathways.
- Develop predictive risk-monitoring frameworks.

  <img width="1291" height="724" alt="pga5" src="https://github.com/user-attachments/assets/e772d982-c3ec-4188-b4d0-f6576dd81635" />


---

# 🛠️ Technical Skills Demonstrated

## Power BI

- Interactive Dashboards
- KPI Reporting
- Drill-through Analysis
- Dynamic Navigation

## Data Modelling

- Star Schema Design
- Relationship Management
- Fact-Dimension Modelling

## DAX

Developed advanced measures including:

- Mortality Rate
- Readmission Rate
- Burnout Index
- Bottleneck Score
- Readiness Score
- Capacity Metrics

## Advanced Visualisation

- HTML/CSS KPI Banners
- Hospital Risk Matrix
- Patient Journey Funnel
- Executive Navigation Menu
- Workforce Analytics Visuals

---

# 💡 Key Business Value

This solution enables healthcare leaders to:

✅ Monitor nearly 10,000 patient visits through a single intelligence platform

✅ Identify operational bottlenecks in real time

✅ Improve patient flow efficiency

✅ Monitor workforce wellbeing and burnout risk

✅ Evaluate hospital readiness and capacity pressure

✅ Benchmark hospital performance across multiple sites

✅ Improve patient outcomes through evidence-based interventions

✅ Support strategic resource allocation and workforce planning

---

# 🚀 Tools Used

- Power BI
- DAX
- Power Query
- HTML/CSS
- Star Schema Modelling
- Healthcare Analytics
- Data Visualisation
- Business Intelligence

---

# Conclusion

The **Code Blue – Emergency Operations Intelligence Dashboard** demonstrates how advanced analytics, healthcare data modelling, and interactive visualisation techniques can transform fragmented healthcare data into a powerful decision-support system.

By integrating patient demand, operational performance, workforce sustainability, capacity management, and clinical outcomes into a single analytical environment, the solution provides healthcare organisations with the visibility required to improve efficiency, enhance patient care, and strengthen operational resilience.

This project showcases expertise in healthcare analytics, business intelligence, data modelling, DAX development, executive dashboard design, and strategic performance management, making it a strong addition to any Data Analytics, Business Intelligence, Healthcare Analytics, or Data Science portfolio.
