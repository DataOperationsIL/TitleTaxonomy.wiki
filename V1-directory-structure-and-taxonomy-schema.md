*** See also the [JSON-based schema structure](https://github.com/DataOperationsIL/TitleTaxonomy/blob/feat/initial-schema-setup/v1/schema/taxonomy-schema.json) ***

# Directory structure:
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

# Master CSV 
## Master fields

- **alias**:
    - **Type**: entity (leaf node)
    - **Format**: string (unique key, non-nullable)
    - **Description**: alternative or commonly used title.
- **canonical_title**:
    - **Type**: entity (node)
    - **Format**: string (non-nullable)
    - **Description**: the canonical representation of a job title.
- **parent_title**:
    - **Type**: entity (node)
    - **Format**: string (nullable)
    - **Description**:
        - A parent_title is a canonical_title that is higher up the child to parent title hierachy.
        - The child title (canonical_title) 'is a kind of' parent title (parent_title), and it is more specific than the parent.
        - The child titles inherit most characteristics from the parent but may focus on narrower areas.
        - A parent title encompasses **closely related canonical titles**, though each may have different professional focuses or domains of expertise.
            - In some organizations, child titles may be considered synonyms of the parent, but not universally.
- **title_definition:**
    - **Type**: attribute of canonical_title
    - **Format**: string (nullable)
    - **Description:** Textual description of the role.
- **function:**
    - **Type**: attribute of canonical_title
    - **Format**: string (nullable)
    - **Values**: [“Data Operations Management”, “Data Labeling”]
- **function_ISO-8K-150:**
    - **Type**: attribute of canonical_title
    - **Format**: string (nullable)
    - **Values**: [“Data Manager”, “Data Administrator”, “Data Technician”]
    - **Description:** Function of the role as per ISO-8000-150 classification standard.
- **is_generic:**
    - **Type**: attribute of canonical_title
    - **Format**: boolean (nullable)
    - **Values**: [”yes”, null]
    - **Description:** Whether this canonical title is used for roles with a great variety of responsibilities, skill sets and seniority levels.
- **is_people_manager**:
    - **Type**: attribute of canonical_title
    - **Format**: boolean (nullable)
    - **Values**: [”yes”, null]
    - **Description**: Whether this role involves people management
- **is_active:**
    - **Type**: attribute of alias
    - **Format**: boolean (non-nullable)
    - **Values**: [”yes”, “no”]
    - **Description**: Whether this alias is currently in active use.
- **alias_company**:
    - **Type**: attribute of alias
    - **Format**: list (nullable)
    - **Values**: join to the company data canonical_company field
    - **Description**: company where alias was observed.
- **alias_time_stamp**:
    - **Type**: attribute of alias
    - **Format**: date
    - **Description**: date when alias was added.
- **comment**:
    - **Type**: attribute of alias
    - **Format**: string (nullable)
    - **Description**: Free text comment for internal purpose.

## Master relations

- **parent_to**:
    - direction:  parent_title → canonical_title
    - one-to-many
- **canonical_to:**
    - direction: canonical title → alias
    - one-to-many

<img width="1150" height="471" alt="Screenshot 2025-08-19 103156" src="https://github.com/user-attachments/assets/62dc34a7-61d3-46ba-8865-177dbfde4199" />

## Master classification schemes

- [**function**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes#i-job-function)
- [**function-ISO-8K-150**](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/V1-job-function-classification-schemes#ii-job-function-iso-8k-150)

# Company CSV fields

- company:
    - **Type**: entity
    - **Format**: string (unique key, non-nullable)
    - **Description**: alternative or commonly used named for a company.
- **canonical_company**:
    - **Type**: entity
    - **Format**: string (nullable)
    - **Description**: the canonical representation of a company.
- **linkedin**:
    - **Type**: attribute
    - **Format**: string (nullable)
    - **Description**: linkedin url for this company.
- **industry**:
    - **Type**: attribute
    - **Format**: string (nullable)
    - **Description**: the company industry.
- website:
    - **Type**: attribute
    - **Format**: string (nullable)
    - **Description**: alternative or commonly used title.
- **notes**:
    - **Type**: attribute
    - **Format**: string (nullable)
    - **Description**: for internal purpose.
- **is_active:**
    - **Type**: attribute
    - **Format**: boolean (non-nullable)
    - **Values**: [”yes”, “no”]
    - **Description**: Whether this company is currently in active use.

# Dictionary CSV fields
- **alias**:
    - **Format**: string
    - **Description**: a list of all available unique aliases in the current version.
- **canonical_title**:
    - **Format**: string
    - **Description**: a list of all available unique canonical job titles in the current version.
- **parent_title**:[**DEPRECATED**]
- **function**:[**DEPRECATED**]