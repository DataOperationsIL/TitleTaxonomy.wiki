# Data Access and Schema
**1. Through git**: [https://github.com/DataOperationsIL/TitleTaxonomy/tree/feat/initial-schema-setup/v1](https://github.com/DataOperationsIL/TitleTaxonomy/tree/feat/initial-schema-setup/v1)

**2. Through Google Spreadsheet**: [Data Operations Job Titles Taxonomy Versioned](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?usp=sharing)

**3. Schemes:**
* [[V1 directory structure and taxonomy schema](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-directory-structure-and-taxonomy-schema)]
* [[V1 classification schemes](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes)]

# Content
## Summary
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
## Testing
* [[V1 quality evaluation](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-quality-evaluation)]
* [[V1 data integrity checks](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-data-integrity-validation-checklist)]

# Suggested Usages
1. [**Title search expansion**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Tutorial:-Browsing-for-related-titles-for-job-search-expansion)
Filter on the parent title to help extend a title search for job or candidate hunting, by identifying similar child titles related to this parent.

2. **Jobs data retrieval and labeling**
Retrieve and label online jobs with taxonomy titles.
    1. Skill analysis on jobs and skill-based knowledge base creation
    2. Specialties analysis on jobs

3. **Data Operations IL Salary Survey**
Use classification schemes and parent-based title expansion to group survey participants into new buckets.