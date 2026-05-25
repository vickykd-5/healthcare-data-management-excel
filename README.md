# 🏥 Emergency Room (ER) Operations & Patient Experience Analytics Dashboard

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#business-problem)
- [Key Objectives](#key-objectives)
- [Dataset Information](#-dataset-information)
- [Tools \& Technologies Used](#-tools--technologies-used)
- [Data Cleaning \& Transformation Process](#-data-cleaning--transformation-process)
- [Data Analysis \& Dashboard Architecture](#-data-analysis--dashboard-architecture)
- [Key Operational Insights](#-key-operational-insights)
- [Strategic Business Recommendations](#-strategic-busiess-recommendations)
- [Dashboard Preview](#-dashboard-preview)
- [How to Use \& Explore](#-how-to-use--explore)
- [Key Deliverables \& Analytical Wins:](#-key-deliverables--analytical-wins)
- [Author \& Contact](#-author--contact)

### 📊 Project Overview
This project delivers a comprehensive, interactive healthcare operations dashboard designed to monitor, analyze, and optimize Emergency Room performance. By integrating raw admission records with structured temporal tracking, this data analytics solution transforms operational logs into actionable clinical insights. 

### Business Problem
Healthcare facilities frequently struggle with ER bottlenecks, unpredictable patient spikes, unmonitored waiting room delays, and fluctuating patient satisfaction. This project addresses these pain points by visualizing operational inefficiencies, identifying bottlenecks across specific medical departments, and tracking clinical metrics to ensure optimal patient throughput and care quality.

### Key Objectives
* **Operational Throughput:** Quantify and analyze patient wait times across clinical departments.
* **Resource Allocation:** Map out daily arrival trends to optimize staff schedules against high-volume days.
* **Quality of Care:** Correlation analysis between patient wait times, admission flags, and satisfaction scores.
* **Demographic Insights:** Breakdown clinical utilization metrics by patient age groups and racial demographics.

---

## 📅 Dataset Information
The underlying architecture utilizes a multi-table relational model structured across three distinct functional layers:

| Layer / Sheet Name | Key Metrics / Columns | Description |
| :--- | :--- | :--- |
| **Hospital Data Management** | `Patient Id`, `Admission Date/Time`, `Name`, `Gender`, `Age`, `Race`, `Department Referral`, `Admission Flag`, `Satisfaction Score`, `Waittime` | Comprehensive operational log containing granular patient transaction data. |
| **Calendar Table** | `Date` | A continuous date reference dimension table allowing seamless temporal and trend analysis. |
| **Pivot Report** | Aggregated views: `Distinct Count of Patient Id`, `Average Satisfaction Score`, `Average Wait time`, `Age Groupings` | The analytical staging area powering the front-end KPI tiles and interactive charts. |

* **Total Records Scanned:** 999 transactions (Subset analytical models evaluated at 480 unique patient visits).
* **Source Domain:** Healthcare Operations / Clinical Data Management.

---

## 🛠️ Tools & Technologies Used
* **Microsoft Excel:** Core data engine for modeling, processing, and presentation.
* **Power Query / Data Modeling:** Utilized for building cross-table relationships between the calendar dimension and core transaction tables.
* **Pivot Tables & Pivot Charts:** Utilized to aggregate multi-dimensional cross-sections of operational metrics dynamically.
* **Advanced Formulas:** Execution of data bucketing, conditional logic (`IF`, `AVERAGEIFS`), and time-series extraction.
* **Conditional Formatting:** Applied to isolate extreme wait times and alert stakeholders to low satisfaction thresholds.

---

## 🧼 Data Cleaning & Transformation Process
Before building the dashboard visualization layer, a rigorous ETL (Extract, Transform, Load) workflow was executed to ensure absolute data integrity:

1.  **Deduplication:** Isolated unique patient occurrences using `Distinct Count` modeling to avoid inflation of throughput rates.
2.  **Missing Value Strategy:** Patient satisfaction scores and admission metrics with null flags were bucketed cleanly into standard categories to prevent skewing statistical averages.
3.  **Data Standardisation:** Cleaned inconsistent textual inputs within categorical vectors like `Race` and `Department Referral` (e.g., handling "None" values vs. active specialty routing).
4.  **Feature Engineering (Calculated Columns):**
    * **Age Groups:** Segmented continuous age integers into logical cohorts (`0-09`, `10-19`, `20-29`, etc.) for demographic parsing.
    * **Attending Status:** Programmatically categorized patients into `On Time` vs `Delay` vectors based on critical thresholds of operational waiting room metrics.

---

## 📈 Data Analysis & Dashboard Architecture

### Metric & KPI Framework
The analytical model systematically monitors three primary performance facets:
* **Volume Metrics:** `Total Patients` handled, further segmented by `Admitted` vs `Not Admitted` paths.
* **Efficiency Metrics:** Comprehensive monitoring of `Patient Wait Time` across daily charts and specific medical fields.
* **Sentiment Metrics:** Continuous averaging of `Patient Satisfaction Scores` scaled from 1 to 10.

### Dashboard Interactivity & Visual Layout
The front-end user interface is structured cleanly to maximize executive scannability:
* **KPI Scorecard Summary:** Instant visibility into critical metrics (Total unique volume, baseline wait times, and satisfaction scores).
* **Daily Volumetric Trend Line:** Tracks the daily influx of patients into the Emergency Room to flag specific days of operational strain.
* **Departmental Referral Distribution Matrix:** A categorical distribution chart isolating which clinical paths (e.g., *General Practice*, *Orthopedics*, *Physiotherapy*, *Cardiology*) draw the highest ER volume.
* **Throughput Status Gauge:** A binary breakdown tracking overall service efficiency (`Delay` vs `On Time`).

---

## 💡 Key Operational Insights

* **The Admission Paradigm Split:** The ER operates on an almost perfectly balanced split, with **50.45% of patients categorized as "Not Admitted"** and **49.54% resulting in "Admitted" status**. This underscores the heavy burden placed on the ER as a frontline screening environment.
* **The General Practice Bottleneck:** Out of all clinical referrals mapped from the ER, **General Practice represents the largest operational bucket (93 patients)**, followed by Orthopedics (35 patients) and Physiotherapy (20 patients). A vast majority (291 patients) bypass formal referrals entirely.
* **Critical Waiting Times:** The baseline average waiting room latency is locked at **34.4 minutes per patient**. Day-to-day parsing reveals extreme efficiency spikes and drops, with certain intervals jumping well past safe institutional baselines.
* **Demographic Influx:** The primary age demographic utilizing emergency services belongs to the **30-39 age bucket (73 patients)**, closely followed by the **0-09 pediatric cohort (63 patients)** and **40-49 adult cohort (63 patients)**.
* **The Service Level Backlog:** Service level agreement analysis reveals an operational bottleneck: **55.6% of patient visits fall under a "Delay" status (267 patients)**, compared to only **44.4% processed "On Time" (213 patients)**.

---

## 🚀 Strategic Business Recommendations

1.  **Staff Scaling for General Practice:** Because General Practice dominates the ER referral pipeline, allocate dedicated primary care practitioners directly into the ER screening bay to accelerate throughput.
2.  **Targeted Wait Time Interventions:** Implement a mandatory clinical review trigger when a patient's wait time surpasses the current 34.4-minute average baseline to actively pull down the **55.6% Delay rate**.
3.  **Pediatric and Young Adult Resource Optimization:** Adjust ER shift scheduling and room setups to accommodate the heavy influx of pediatric (0-09) and young adult (30-39) cases, ensuring appropriate specialized personnel are available during historical peak arrival hours.
4.  **Feedback Loop Enhancement:** Isolate records matching low satisfaction scores to evaluate whether long wait times or specific department workflows are driving negative patient experiences.

---

## 🖼️ Dashboard Preview

![Dashboard Screenshot](Images/Emergency Room (ER) Operations & Patient Experience Analytics Final Dashboard.jpg)

---

## 🛠️ How to Use & Explore

1.  Clone this repository to your local machine:
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    ```
2.  Open the `Dashboard.xlsx` workbook using **Microsoft Excel 2016 or newer**.
3.  Ensure you **Enable Macros / Active Content** if prompted, to allow internal relationships to process.
4.  Navigate to the main **Dashboard** sheet to interact with operational toggles.
5.  To refresh the analytical pipeline after inspecting or altering data within the `Hospital Data Management` sheet, go to the **Data** tab in the Excel ribbon and click **Refresh All**.

---

## Key Deliverables & Analytical Wins:
* Mapped critical operational pathways, discovering that nearly 55.6% of incoming ER transactions faced operational processing delays.
* Isolated departmental bottlenecks, identifying General Practice as the single largest referral strain on emergency staff.
* Created a clean, recruiter-friendly interactive executive interface to track real-time changes across Patient Satisfaction, Wait Times, and Admission Flags.

This project highlights the massive impact that structured data cleaning, modeling, and strategic visualization can have on reducing operational friction and improving the overall patient care experience.

## 👨‍💻 Author & Contact

**Author:** Vivek Deore

📧 Email: vivekkdeore001@gmail.com

🔗 LinkedIn: https://linkedin.com/in/your-profile

🔗 GitHub: https://github.com/yourusername

Check out the full repository here: [Insert GitHub Link]

#DataAnalytics #HealthcareAnalytics #ExcelDashboards #OperationsManagement #DataVisualization #KPI #BusinessIntelligence
