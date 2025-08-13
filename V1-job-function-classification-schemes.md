# I. Job Function

## Labels

- **Data Operations Management**
- **Data Labelling**

Source: Data Operations IL community
# II. Job Function ISO-8K-150

## Labels

- [**Data Manager**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes#data-manager)
- [**Data Administrator**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes#data-administrator)
- [**Data Technician**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes#data-technician)

## Source

- ISO Framework for Data quality management - ISO 8000-150:2022  https://www.iso.org/obp/ui/#iso:std:iso:8000:-150:ed-1:v1:en
- Scheme description https://www.dpadvantage.co.uk/wp-content/uploads/2018/03/DPA-White-Paper-ISO-8000-Part-150-1-1.pdf

## Description

The methodology defined by the standard is summarised by the following nine box model:

![data_ops_classification](https://github.com/user-attachments/assets/ecd11353-7c4a-407b-8007-e41671f25ccd)

This model is divided into three **vertical ‘processes’** and three **horizontal ‘roles’**.
The three key processes are as follows:

- Data Operations processes focus on the factors that affect data quality and the usage of data
    - Data Architecture Management manages the organisation wide data architecture (Data Manager level)
    - Data Design manages data standards and definitions, database and system implementation
    and configuration (Data Administrator level)
    - Data Processing covers activities that create, modify, update and transfer data (Data Technician level)
- Data Quality Monitoring defines a systematic approach to assess the levels of data quality
    - Data Quality Planning sets the objectives of data quality management to align with
    organisational objectives  (Data Manager level)
    - Data Quality Criteria Setup sets the measures and methods to assess data quality (Data Administrator level)
    - Data Quality Measurement is the process that utilises these data quality criteria in order to
    assess data quality levels (Data Technician level)
- Data Quality Improvement process corrects data errors detected and eliminates the root causes of data errors
    - Data Stewardship and Flow Management is the process that analyses data flows and
    responsibilities and manages the stewardship of data operations  (Data Manager level)
    - Data Error Cause Analysis is the process the identifies root causes of data errors in order to
    prevent them reoccurring (Data Administrator level)
    - Data Error Correction is the process that corrects data that does not meet standards or data
    quality criteria (Data Technician level)

The standard also defines three generic roles – Data Manager, Data Administrator and Data Technician. 

For many organisations, these levels are probably too simplistic, however, they do provide an indication of whether the low level processes are strategic, tactical or operational.

## Label definitions

### **Data Manager**:
    - Level: Strategic
    - Definition:
        - The **data manager** performs the role that directs a guideline for master data quality management in compliance with objectives of an organization, manages factors that impact data quality at an organization level, and establishes the plans for performing data quality activities in the organization.
        - Along with each major top-level process, the **data manager** maintains data consistency in individual information systems through the organization-wide data architecture management, and analyzes factors that affect data quality in data quality planning.
        - In addition, the **data manager** takes a role of granting **data administrators** the authority to trace and correct data over the information systems or organization.
    - Responsibilities:
        - Data architecture management.
        - Data quality planning.
        - Data stewardship and flow management.
    - Job titles examples: Catalog Operation Manager, Content Team Lead, Head of Linguistics
### **Data Administrator**:
    - Level: Tactical
    - Definition:
        - The **data administrator** controls and coordinates over data technicians by defining criteria required to maintain the quality of master data, and prevents a recurrence of the same data errors by analyzing the causes of errors or designing data schema.
        - In general, supporting resources and guidelines to **data technicians**, the **data administrator** carries the data quality plan into practice to achieve the objectives set by the **data manager**.
    - Responsibilities:
        - Data design.
        - Data quality criteria setup.
        - Data errors cause analysis.
    - Job titles examples: Knowledge Engineer, Language Data Analyst, Taxonomist
### **Data Technician**:
    - Level: Operational
    - Definition:
        - The **data technician** creates, reads, modifies, and deletes data as per guidelines of data quality management set by the **data administrator**, and measures data quality and corrects erroneous data as a result of the measurement.
        - While the **data manager** or **administrator** can handle data even across its own business scope in accordance with data flows, the **data technician** handles data within its business scope.
    - Responsibilities:
        - Data processing.
        - Data quality measurement.
        - Data error correction.
    - Job titles examples: Data Evaluator, Catalog Specialist, Data Labeler

## Classification guidelines (WIP)

1. Each canonical title is assigned one of the three role labels: Data Manager, Data Administrator and Data Technician.
2. Label job descriptions by identifying the title’s role level: Strategic (”Data Manager”), Tactical (”Data Administrator”) or Operational (”Data Technician”)
    1. Identify their key role reponsibilities in the data quality management process  (e.g. “Data Processing”, “Data Stewardship/Flow Management”), and to which level they are associated in the nine box model (”Data Processing” is Operational, “Data Stewardship Management” is Strategic).
    2. For example:
        1. Quality Data Analysts should be labelled as “Data Administrator”, as their key role responsibility is “Data Error Cause Analysis”.
        2. Data Collection Team Lead is labeled as “Data Manager”, as his/her key role responsibilities relate to “Data Flow Management” and “Data Quality Planning”.

<aside>
💡 Know issues 💡 

In middle to small sized organizations, a data quality professional takes on several hats. For example, a taxonomist will often plan the scheme (Data Design) and apply data fixes (Data Error Correction).

1. With that in mind, the current scheme applies only one label to each title.
2. In a future version, we will consider labeling titles with their key reponsibilities (9 boxes) instead of the current 3-class based role level schema. 
</aside>