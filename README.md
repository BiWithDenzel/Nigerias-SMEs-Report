# 📊 SME Performance Intelligence Dashboard (Nigeria)  
An end-to-end **Business Intelligence & Economic Analytics project** that transforms raw SME data into strategic business intelligence using **Power BI, Power Query, Excel, data transformation, and DAX**.

This project demonstrates how data can be leveraged beyond visualization to uncover **economic patterns, business vulnerabilities, structural inefficiencies, and policy opportunities** within Nigeria’s SME ecosystem.

---

# 🧾 Project Overview  

Small and Medium Enterprises (SMEs) are widely recognized as the backbone of Nigeria’s economy, contributing significantly to employment generation, innovation, and GDP. However, despite their importance, many SME-related datasets are often underutilized, fragmented, or presented without sufficient context for strategic decision-making.

This project was developed to solve that problem by building a **full-scale Business Intelligence solution** capable of answering critical economic and operational questions:

- Are SMEs growing sustainably or inconsistently?  
- How financially healthy are SMEs?  
- How much do SMEs contribute to Nigeria’s GDP?  
- What factors influence SME failure rates?  
- Does access to credit significantly affect SME survival?  
- Are women adequately represented in SME ownership?  

---

## 🎯 Project Objectives  

The dashboard was designed to:

- Monitor SME growth and performance over time  
- Evaluate the financial health of SMEs through revenue trends  
- Quantify SME contribution to national GDP  
- Identify systemic risks through failure rate analysis  
- Explore relationships between financing and business survival  
- Assess inclusivity through women-owned SME metrics  

---

# 🏗️ Analytics Pipeline  

This project follows a complete Business Intelligence workflow:

## **1. Data Collection**
- Raw SME industry dataset (Excel)

## **2. Data Cleaning & Transformation**
Power Query was used for:
- Handling missing or inconsistent values  
- Standardizing formatting  
- Creating derived fields  
- Ensuring analytical consistency  

## **3. Data Preparation**
The dataset was structured for:
- Trend analysis  
- KPI development  
- Category segmentation  
- Comparative performance evaluation  

## **4. Data Analysis**
DAX measures were created for:
- KPI calculations  
- Revenue changes  
- Failure trends  
- Percentage indicators  

## **5. Data Visualization**
Power BI was used to create:
- Interactive dashboards  
- Executive KPI cards  
- Trend visuals  
- Comparative insights  

---

# 📷 Dashboard Preview  

*(Insert dashboard image here)*  

---

# 🖥️ Dashboard Overview  

The SME Performance Dashboard provides stakeholders with a comprehensive ecosystem view through:

- Executive KPI cards  
- SME composition analysis  
- GDP contribution trends  
- Failure rate analysis  
- Credit accessibility comparison  
- Women-owned business trends  
- Automated strategic insights  

---

# 📌 Key KPIs  

| KPI | Value |
|-----|------|
| Total MSMEs | 327,011,967 |
| Avg Annual Revenue | ₦279,186 |
| GDP Contribution | 47.10% |
| Failure Rate | 21.15% |

---

# 📈 Dashboard Visualizations & Deep Insights  

---

# 1️⃣ SME Growth Trend  

This visualization tracks the total number of SMEs over time.

## 🔎 Insight Explained  

At first glance, SME numbers appear relatively stable, but deeper analysis reveals **inconsistent growth patterns**, with fluctuations rather than steady upward progression.

## What This Means:
This suggests that while SMEs remain numerous, the ecosystem may be facing:

- Market instability  
- Economic disruptions  
- Policy inconsistency  
- Business survival challenges  

## Strategic Interpretation:
A healthy SME ecosystem should ideally show **consistent growth and upward mobility**, not stagnation or volatility.

## Business Implication:
Nigeria may not have an SME quantity problem — it may have an SME sustainability problem.

---

# 2️⃣ Average Revenue Trend  

This KPI reflects the average earnings power of SMEs.

## 🔎 Insight Explained  

A **0.6% decline in annual revenue** indicates that SMEs are generating slightly less income over time.

## Possible Causes:
- Rising operational costs  
- Inflationary pressure  
- Reduced consumer purchasing power  
- Poor financing structures  

## Strategic Interpretation:
Even if SME numbers remain high, lower revenue suggests businesses may be surviving but underperforming.

## Business Implication:
This can lead to:
- Lower reinvestment capacity  
- Reduced scalability  
- Increased vulnerability to failure  

---

# 3️⃣ GDP Contribution Trend  

SMEs contribute **47.1% to GDP**, making them a major economic driver.

## 🔎 Insight Explained  

This is a strong signal that SMEs are essential to Nigeria’s economy—not peripheral contributors.

## Strategic Interpretation:
A major shock to SMEs could significantly affect:
- National productivity  
- Employment  
- Household income  
- Economic resilience  

## Business Implication:
Supporting SMEs is not just business development—it is macroeconomic protection.

---

# 4️⃣ Failure Rate vs Access to Credit  

This compares SME mortality against financing accessibility.

## 🔎 Insight Explained  

The data strongly suggests that **limited credit access contributes to higher SME failure rates**.

## Why This Matters:
SMEs often require financing for:
- Inventory  
- Expansion  
- Equipment  
- Operational continuity  

Without access to capital:
- Cash flow weakens  
- Growth stalls  
- Survival probability drops  

## Strategic Interpretation:
Credit is not optional—it is often a determinant of business continuity.

## Business Implication:
Improving financial accessibility could directly reduce business failure rates.

---

# 5️⃣ SME Composition Analysis  

Micro enterprises dominate SME distribution.

## 🔎 Insight Explained  

This indicates that while entrepreneurship is widespread, many businesses struggle to scale into small or medium categories.

## Possible Reasons:
- Funding constraints  
- Limited infrastructure  
- Weak operational systems  
- Low productivity  

## Strategic Interpretation:
Nigeria’s challenge may be less about creating SMEs and more about helping SMEs scale.

## Business Implication:
An economy dominated by micro-businesses may face productivity limitations.

---

# 6️⃣ Women-Owned SME Trend  

Women-owned SMEs account for approximately **1.5%**.

## 🔎 Insight Explained  

This indicates a substantial gender inclusion gap.

## Strategic Interpretation:
This low representation may reflect:
- Access barriers  
- Funding inequality  
- Social limitations  
- Structural disadvantages  

## Business Implication:
Nigeria may be underutilizing a significant portion of its entrepreneurial capacity.

---

# 🧮 Power BI Measures (DAX)  

## Total SMEs  

```DAX
Total SMEs = 
SUM('SME Data'[total_smes])
