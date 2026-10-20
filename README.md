# Hospital Patient Utilisation, Healthcare Costs and Insurance Coverage Analysis

## 1. Project Overview & Scenario
A hospital management team requires an evaluation of historical patient encounters, healthcare costs, insurance coverage, and patterns of repeat hospital visits to support operational and financial decision-making. This project analyzes five related healthcare datasets (patients, encounters, procedures, organizations, and insurance payers) to identify important patterns and deliver an interactive dashboard.

This documentation covers the successful completion of the Excel exploratory data analysis and the end-to-end Power BI report development, addressing approximately 90% of the analytical objectives defined in the project brief.

## Live Interactive Dashboard

Interact with the dashboard [here](<iframe title="Hospital Patient Utilisation, Healthcare Costs and Insurance Coverage Analysis (Power BI)" width="600" height="373.5" src="https://app.powerbi.com/view?r=eyJrIjoiODY4YmQ1MGItNmM2My00ZGJiLTlmNDgtMWM2NWMzNTYzODBlIiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9&pageName=e731d262cbe042a02ade" frameborder="0" allowFullScreen="true"></iframe>)

## 2. Tech Stack & Tools
* **Excel:** Exploratory Data Analysis (EDA), initial data profiling, missing-value assessment, and data dictionary schema review.
* **Power BI (Power Query):** Data extraction, transformation, and loading (ETL), including merging tables, handling null values, and feature engineering.
* **Power BI (DAX):** Custom measure creation, advanced aggregations, and time-intelligence calculations.
* **Figma:** Custom UI/UX wireframing for a professional, structured 3-page report layout.

## 3. Data Preparation & ETL (Power Query)
The raw datasets were rigorously cleaned and transformed to ensure high performance and analytical accuracy:
* **Fact Table Integration:** The transactional `Encounters` and `Procedures` tables were merged as a new query to serve as a single, centralized `fact_table_encounter_procedure`.

<img width="1366" height="578" alt="Encounters Table" src="https://github.com/user-attachments/assets/cc5895fa-4973-4e52-a175-637cdda64c9e" />
<img width="1366" height="577" alt="Procedures Table" src="https://github.com/user-attachments/assets/39ea6812-97ea-4256-bbf0-f25270178f15" />
<img width="1366" height="575" alt="fact_table_encounter_procedure" src="https://github.com/user-attachments/assets/90182cfb-3f32-4dfc-bd88-a8c37bc848e2" />

* **Dimension Tables:** The remaining descriptive tables were established as `patients_dim`, `payers_dim`, and `organizations_dim`.

<img width="1366" height="578" alt="payers_dim" src="https://github.com/user-attachments/assets/e2f7a1e9-8d4c-4c78-95eb-a880c1a0758f" />
<img width="1366" height="584" alt="patients_dim" src="https://github.com/user-attachments/assets/c69bc223-1c41-4a02-8c4d-2d54d94043f9" />
<img width="1364" height="582" alt="organizations_dim" src="https://github.com/user-attachments/assets/909a0221-03cc-4ef3-9ee1-dff90fff0ca1" />

* **Data Cleansing:** Standardized data types across all fields, removed duplicate records, resolved null values, and stripped out unnecessary columns to reduce model size and optimize report rendering.
* **Feature Engineering:**
    * Calculated exact patient age in years by extracting the difference between the patient's birthdate and a defined reference date.
    * Grouped continuous ages into structured categorical buckets (e.g., 81-90, 91-100) for demographic analysis.
    * Concatenated patient title, first name, and last name fields into a unified "Full Name" column.

## 4. Data Modeling (Star Schema & DAX)
The report utilizes a highly optimized Star Schema to manage relationships between the merged transactional data and the descriptive dimensions:
* **Relationships:** A 1-to-Many relationship connects the `patients_dim`, `payers_dim`, and `organizations_dim` to the central `fact_table_encounter_procedure` using primary and foreign keys.
<img width="1051" height="496" alt="Modeling View" src="https://github.com/user-attachments/assets/2da71fff-719e-47a2-8d4e-7fa31c332fab" />
<img width="1366" height="556" alt="Fact Table" src="https://github.com/user-attachments/assets/147afefc-46ed-4799-a155-c55312548ec4" />
<img width="1366" height="557" alt="PayersDim" src="https://github.com/user-attachments/assets/f4ee832b-3e12-42e6-8be9-ca8cfaa04c3a" />
<img width="1366" height="556" alt="PatientsDim" src="https://github.com/user-attachments/assets/0f49fbde-ea52-4128-bc25-6886092a6db3" />
<img width="1362" height="561" alt="OrganizationDim" src="https://github.com/user-attachments/assets/abdb4677-f624-4550-8db5-675abbe49740" />

* **Time Intelligence:** A dedicated `Date_Dim` table was created using DAX `CALENDAR` functions to serve as the master time dimension, enabling robust Year/Quarter/Month trend analysis.

<img width="1366" height="559" alt="DateDim" src="https://github.com/user-attachments/assets/0dd7e9eb-b46d-499d-a157-b87e6ae465f2" />

* **Measure Architecture:** A dedicated `_Measures` table was built to house all Key Performance Indicators (KPIs). Key DAX logic includes:
    * *Financials:* `Total Claim Cost`, `Total Payer Coverage`, `Remaining Amount`, `Avg Total Claim Cost`, `% Covered by Payer`, and `Average Encounter Cost`.
    * *Utilisation:* `Total Encounters`, `Unique Patients`, `Average Encounter Duration`, and `Multiple Encounter Patients`.
    * *Coverage Logic:* `% Zero Coverage` and `Zero Coverage Encounters`.
 
<img width="275" height="391" alt="_Measures" src="https://github.com/user-attachments/assets/33c6063c-db79-4aea-9726-0f00e9c83acb" />
<img width="248" height="409" alt="__Measures" src="https://github.com/user-attachments/assets/5e0c1f21-3beb-4c8f-91fc-9a2b250a5f8f" />

## 5. UI/UX Design & Dashboard Visualizations
Before building the visuals in Power BI, a custom 3-page wireframe was developed in Figma to establish clear navigation panes, distinct visual boundaries, and a consistent color palette.
<img width="1920" height="1080" alt="Hospital Utilisation Overview" src="https://github.com/user-attachments/assets/3adca0ac-9437-4d44-84e2-d4f6cfa2ef81" />
<img width="1920" height="1080" alt="Healthcare Financial Performance" src="https://github.com/user-attachments/assets/df9703a0-2661-453a-b5a4-e3f6744376b0" />
<img width="1920" height="1080" alt="Patient Demographics and Repeat Encounters" src="https://github.com/user-attachments/assets/fc05979a-0000-4bfb-9034-1c06d41449dd" />

## 5. Dashboard Pages
The final report is split into three easy-to-read pages:

### Page 1: Hospital Visits Overview
<img width="782" height="446" alt="Page 1" src="https://github.com/user-attachments/assets/4f5d8959-55cb-4dc3-9ca0-b774d850fdd4" />

This page shows how busy the hospital is.
* **Total Visits:** There were 37,000 total visits made by 28,000 unique patients between 2011 and 2022.
* **Trends:** A chart shows how patient visits went up and down over the years, peaking around 2013.
* **Visit Types:** Most visits are quick "walk-in" (ambulatory) visits, making up 48% of the total.
* **Time Spent:** Patients who stay overnight (inpatient) are there for an average of 63 hours, while walk-in visits take less than 10 hours.

### Page 2: Financial Performance
<img width="779" height="442" alt="Page 2" src="https://github.com/user-attachments/assets/76699895-d2ae-49eb-9a72-8f4b89ef3af3" />

This page focuses on money, costs, and insurance coverage.
* **Total Costs:** The hospital billed a total of $302.91 million. The average cost for a single visit was $117.82.
* **Who Pays:** Insurance companies only paid for about 36% of the total costs. This means patients were left to pay the remaining 64% (about $193 million) themselves.
* **Insurance Companies:** A chart shows which insurance companies pay the most, with Medicaid and Anthem leading the way.

### Page 3: Patient Details
<img width="780" height="445" alt="Page 3" src="https://github.com/user-attachments/assets/6c6afa61-837e-4441-9511-73e3bf71ad2d" />

This page looks at who the patients are and how often they return.
* **Uninsured Patients:** A major red flag is that almost half of all visits (about 19,000) had no insurance coverage at all.
* **Age Groups:** The hospital mostly treats older people. The average patient is almost 75 years old, and the highest number of visits comes from people between 91 and 100 years old.
* **Repeat Visitors:** There were 857 patients who visited the hospital more than once, and most of these returning patients were elderly.

## 6. Key Findings and Recommendations
Based on the data, the hospital management should look into these three areas to improve their business:

1. **Too Many Patients Without Insurance**
   * *The Problem:* Almost half of all visits had no insurance, leaving patients responsible for $193 million in medical bills.
   * *The Fix:* The hospital should hire financial helpers to assist patients in signing up for insurance programs (like Medicaid) as soon as they walk through the door. This will help ensure the hospital gets paid for its services.
2. **An Aging Patient Group**
   * *The Problem:* The average patient is nearly 75 years old, and the busiest age group is over 90.
   * *The Fix:* The hospital should hire more doctors and nurses who specialize in caring for the elderly. They should also make sure the hospital building is easy and safe for older patients to walk around in.
3. **Long Hospital Stays**
   * *The Problem:* Quick walk-in visits bring in the most patients, but patients who are admitted to stay overnight are kept in the hospital for a very long time (an average of 63 hours).
   * *The Fix:* Management should check why overnight patients stay so long. They might be waiting too long for paperwork or lab results to go home. Fixing these delays will free up beds faster.

## 7. Conclusion
By cleaning messy hospital data and turning it into clear, interactive charts, this project helps hospital leaders easily understand how their business is doing. The final dashboard highlights exactly where the hospital needs to improve: helping patients get insurance, focusing on elderly care, and speeding up long hospital stays. These clear, simple insights give management the information they need to provide better care while running a more successful hospital.

## Author
Ibrahim Abdulrasaq (Data & BI Analyst)
