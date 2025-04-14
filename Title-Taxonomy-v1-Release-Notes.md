# Content

- Job titles taxonomy content:
    - 107 canonical titles
    - 136 aliases
    - 17 parent titles
    - 2 classification schemes for function:
        - Function (”Data Labeling” vs “Data Operations Management”)
        - Function-ISO-8K-150 (based on the ISO 8000-150 schema)
- Company data:
    - 282 companies
    - 40 industries
- Labelled dataset:
    - 27 listings labelled with v1 canonical titles
    - Taxonomy coverage estimate (based on this small dataset): 92%

# Data Access

## Through git

- Github Project Space: https://github.com/DataOperationsIL/TitleTaxonomy
- V1 Location: [xxxxx]
- Files:
    - master.csv : the full denormalized taxonomy
    - taxonomy-schema.json : a JSON structure describing the taxonomy schema
    - dictionary.csv : a table including lists of unique values for taxonomy data validation
    - company.csv: a list of companies with a data operations department, and metadata
    - labelled-job-descriptions.csv : a labelled job descriptions sample for coverage evaluation
    - readme.json : version metadata

## Through Google Spreadsheet

[[Data Operations Job Titles Taxonomy Versioned](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?usp=sharing)]

# Suggested Usages

1. Title search expansion: Filter on the parent title to help extend a title search for job or candidate hunting, by identifying similar child titles related to this parent.

1. Jobs data retrieval and labeling: Retrieve and label online jobs with taxonomy titles.
    1. Skill analysis on jobs and skill-based knowledge base creation
    2. Specialties analysis on jobs
2. Data Operations IL Salary Survey: use classification schemes and parent-based title expansion to group survey participants into new buckets.

# Schemes

[[V1 taxonomy schema](https://www.notion.so/V1-taxonomy-schema-1cb7459b3e238068aa73facace079bee?pvs=21)]

[[V1 classification schemes](https://www.notion.so/V1-classification-schemes-1c37459b3e2380bdad1ded616f5d3a8b?pvs=21)]

# Testing

[[V1 quality evaluation](https://www.notion.so/V1-quality-evaluation-1cb7459b3e2380d18c8ef1fe5e41651f?pvs=21)]

[[V1 data integrity validation checklist](https://www.notion.so/V1-data-integrity-validation-checklist-1c87459b3e23804f932be85508c70c99?pvs=21)]