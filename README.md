# Emergency-Department-Performance-Dashboard

    A Power BI dashboard for monitoring key performance indicators (KPIs) of an Emergency Department (ER), including patient volume, wait times, admission rates, satisfaction scores, and demographic breakdowns.


📊 Overview

      This dashboard provides a real-time view of ER performance across multiple dimensions:

          Patient Volume — Total patients and total ER visits
          Operational Efficiency — Average wait time and admission rate
          Patient Experience — Average satisfaction score
          Demographics — Breakdown by age group, gender, and race
          Clinical Flow — Patients by department referral and wait time status
          Trends — ER visits over time (monthly)
          
🗂️ Data Model

          Table	Description
          
                Dim_Patient	Patient master data (demographics, unique patient ID)
                Dim_Department	Department reference table (department names, IDs)
                Fact_ER_Visits	Fact table of individual ER visit records
                Dim_Date	Date dimension for time-based analysis
    

🛠️ Tools Used
  
    Power BI Desktop
    DAX for measures and calculated columns
📁 Files
    
    File	Description
    ER_Dashboard.pbix	Main Power BI dashboard file
📌 Notes

    This is a work-in-progress analytics project. Contributions, suggestions, and issue reports are welcome.
