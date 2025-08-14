# Access

To visualize the taxonomy through Google spreadsheet: click on the [Job Title Taxonomy Versioned spreadsheet](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?gid=448511163#gid=448511163) link, then go to the read-only `master v1` tab.

# What is a Canonical Title?
`canonical_title` is the taxonomy's main entity. 
This field includes the formal (canonical) representations of all job titles in the taxonomy.
1. Create a `Filtered View` by selecting in menu `Data` > `Create filter view`
2. Apply a filter on `canonical_title` > `Filter by condition` >   `Text contains 'eval'`
3. 5 canonical titles that include substring `eval` are filtered: 
- "**Content / Search Evaluator**"
- "**Content Evaluation Team Lead**"
- "**Content Evaluator / Data Analyst**" 
- "**Data Evaluator**"
- "**Search Evaluation Lead**"
<img width="1307" height="309" alt="Screenshot 2025-08-13 163952" src="https://github.com/user-attachments/assets/a4fd7e78-ce04-415f-b578-210821fd2416" />
4. Note some canonical titles, like "Data Evaluator", appear more than once. This occurs because the data is denormalized: there is a row for each existing relation. In this case, "Data Evaluator" maps to more than one aliases (see section on aliases below).

# What is an Alias?
5. In the filtered fields above, "Data Evaluator" occurs twice as a `canonical_title`. Two aliases (or possible textual representations) map to it and are its exact synonyms: 
- "**Data Evaluator**"
- "**Data Assessor**"

# What is a Parent Title? 
6. "**Data Evaluator**" appears also several times in the `parent_title` field. It is defined as parent to 2 other canonical titles in a one-to-many, parent-to-children relationship between canonical titles:
- "**Content / Search Evaluator**"
- "**Content Evaluator / Data Analyst**"

<img width="848" height="486" alt="Screenshot 2025-08-14 114932" src="https://github.com/user-attachments/assets/ab9b5090-6e55-459b-9885-8666c4ae8392" />

#Browsing the taxonomy
You can use the filters in the spreadsheet in a similar fashion, on any field of interest. You can find out more about attribute and classification fields, and how they relate to canonical titles or to aliases in the [taxonomy schema definition](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Getting-started:-Directory-Structure-and-Taxonomy-Schema).

For instance, if you wish to see only "Data Labeling" roles, filter `function` > select `Data Labeling` > press `OK`




Note: The taxonomy is denormalized in this tabular format: all taxonomy information is available in this table, except for company information.