# V1 Data Access
**1. Through git**
- V1 Github Location: (https://github.com/DataOperationsIL/TitleTaxonomy/tree/feat/initial-schema-setup/v1)
- Directory structure:
> - data/
>   - [**master.csv**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/data/master.csv) : the full taxonomy (denormalized)
>   - [**company.csv**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/data/company.csv): companies that have a data operations department
>   - [**dictionary.csv**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/data/dictionary.csv) : unique values for taxonomy data validation
> - gold/
>   - [**labelled-job-descriptions.csv**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/gold/labelled-job-descriptions.csv) : a labelled sample of job descriptions for coverage evaluation
> - schema/
>   - [**taxonomy-schema.json**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/schema/taxonomy-schema.json) : JSON-based taxonomy schema
> - [**manifest.json**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/manifest.json) : version metadata
> - [**release-notes-md**](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/release-notes.md) : version release notes

**2. Through Google Spreadsheet**
[[Data Operations Job Titles Taxonomy Versioned](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?usp=sharing)]

# V1 Content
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
## V1 Schema and testing
* [[V1 taxonomy schema](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-taxonomy-schema)]
* [[V1 classification schemes](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes)]
* [[V1 quality evaluation](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-quality-evaluation)]
* [[V1 data integrity checks](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-data-integrity-validation-checklist)]

# Suggested Usages
**1. Title search expansion**
Filter on the parent title to help extend a title search for job or candidate hunting, by identifying similar child titles related to this parent.

**2. Jobs data retrieval and labeling**
Retrieve and label online jobs with taxonomy titles.
    1. Skill analysis on jobs and skill-based knowledge base creation
    2. Specialties analysis on jobs

**3. Data Operations IL Salary Survey**
Use classification schemes and parent-based title expansion to group survey participants into new buckets.