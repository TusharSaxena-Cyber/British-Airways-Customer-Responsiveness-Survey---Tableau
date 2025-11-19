# British Airways Customer Responsiveness – Tableau Dashboard

This project analyzes responses from a **British Airways customer satisfaction / service survey** and visualizes how passengers feel about different aspects of their experience, with a focus on **responsiveness** (how quickly and effectively BA addresses customer needs, issues, and interactions).

The goal of the project is to practice end-to-end BI work in **Tableau**: importing and cleaning survey data, building calculated fields, and designing a clear, business-focused dashboard for stakeholders in customer experience or operations.

---

## 📁 Dataset

- **Context:** Survey of British Airways customers
- **Type:** Structured survey data (one row per respondent)
- **Typical fields included:**
  - Passenger demographics (e.g., age group, gender, travel purpose)
  - Flight details (e.g., cabin class, trip type, route / region)
  - Ratings on key service dimensions (e.g., check-in, boarding, cabin crew, in-flight service)
  - Overall satisfaction and likelihood to recommend (NPS-style)
  - Perception of **responsiveness** (speed of support, problem resolution, staff helpfulness)

> Note: The dataset is used for learning and visualization purposes. Any personal identifiers are removed or anonymized.

---

## 🎯 Objectives

1. Understand how customers rate **British Airways' responsiveness** compared to other service dimensions.
2. Identify which customer segments (cabin class, route, purpose of travel, etc.) are **more or less satisfied**.
3. Highlight key drivers that might influence overall satisfaction and willingness to recommend BA.
4. Build an interactive Tableau dashboard suitable for **customer experience managers** and **operations teams**.

---

## 🧹 Data Preparation

Data was cleaned and prepared before and within Tableau:

- Removed duplicates and incomplete rows with missing key fields.
- Standardized categorical variables (e.g., cabin class names, region labels).
- Converted rating fields to numeric types for aggregation.
- Created calculated fields, for example:
  - Overall satisfaction score
  - Average responsiveness score
  - NPS-style segments (Promoters / Passives / Detractors) if applicable
- Grouped certain categories where needed (e.g., combining similar routes or regions).

---

## 📊 Dashboard Overview (Tableau)

The **British Airways Customer Responsiveness** dashboard focuses on making it easy to answer:

> “Which customers are happy with BA’s responsiveness, and where are the weak spots?”

Typical components:

- **Overall KPIs**
  - Average responsiveness score
  - Average overall satisfaction
  - Number of survey responses
- **Responsiveness by Segment**
  - Bar charts or heatmaps showing responsiveness ratings by:
    - Cabin class (Economy, Premium Economy, Business, First)
    - Travel purpose (Business vs Leisure)
    - Region or route group
- **Service Dimension Comparison**
  - Side-by-side view of responsiveness vs other service dimensions  
    (e.g., check-in, boarding, staff behaviour, in-flight comfort)
- **Customer Distribution**
  - Breakdown of responses by segment (e.g., class, age group, region).
- **Interactivity**
  - Filters for cabin class, travel purpose, region, and other dimensions
  - Hover tooltips to reveal underlying values and segment details

---

## 💡 Example Insights

Some of the kinds of insights this dashboard can reveal:

- Certain cabin classes or routes may score **lower on responsiveness** despite similar scores on other service dimensions.
- **Business travellers** might have **higher expectations**, leading to lower responsiveness scores compared to leisure travellers.
- There may be specific regions or routes where prompt handling of issues drives **higher overall satisfaction**.
- Improvements in responsiveness (e.g., faster problem resolution, proactive communication) could significantly impact **likelihood to recommend**.

---

## 🛠 Tools & Techniques

- **Tableau Desktop**
  - Data connection to CSV/Excel survey files
  - Calculated fields for composite scores
  - Parameters and filters for user-driven exploration
  - Interactive dashboard layout and design
- **Excel / CSV**
  - Initial inspection and light cleaning of survey data

---

## 🚀 How to Use

1. Open the Tableau workbook (`.twb` or `.twbx`) in **Tableau Desktop** or Tableau Public.
2. Use filters (e.g., cabin class, region, travel purpose) to focus on specific customer segments.
3. Explore how responsiveness scores change across dimensions and segments.
4. Use insights to inform potential improvements in customer support, communication, and service delivery.

---

## 🙋 About Me

I’m Tushar Saxena, an aspiring data and BI professional, building projects in:

- Tableau
- Power BI
- SQL
- Excel
- Python (in progress)

This project is part of my portfolio to demonstrate my ability to turn raw survey data into **clear, actionable visual stories** for business stakeholders.
