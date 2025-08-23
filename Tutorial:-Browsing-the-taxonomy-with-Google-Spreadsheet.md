# Access

To visualize and browse the taxonomy through Google spreadsheet:
1. Click on the [Job Title Taxonomy Versioned spreadsheet](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?gid=448511163#gid=448511163) link
2. Go to the read-only `master v1` tab.
3. Create a `Filtered View` by selecting in menu `Data` > `Create filter view`

# Canonical Title: the taxonomy's main entity
The `canonical_title` [field](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Getting-started:-Directory-Structure-and-Taxonomy-Schema#pcanonical_title) includes a formal (canonical) representation for a job title in the taxonomy.

4. Apply filter on `canonical_title` > `Filter by condition` > `Text contains` > type `eval`. 

  This outputs 5 canonical titles: 
- "**Content / Search Evaluator**"
- "**Content Evaluation Team Lead**"
- "**Content Evaluator / Data Analyst**" 
- "**Data Evaluator**"
- "**Search Evaluation Lead**"
<img width="1300" height="259" alt="Screenshot 2025-08-13 163952" src="https://github.com/user-attachments/assets/a4fd7e78-ce04-415f-b578-210821fd2416" />

5. Note the data is _denormalized_: there is a row per each existing relation. Here, **"Data Evaluator"** `canonical title` appears more than once because it maps to more than one aliases (see section below).

# Aliases: a title's exact synonyms
[See schema description here](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Getting-started:-Directory-Structure-and-Taxonomy-Schema#alias)

6. In the filtered fields above, "**Data Evaluator**" occurs twice as a `canonical_title`. Two aliases (or possible textual representations) map to it:
- "**Data Evaluator**"
- "**Data Assessor**"

# What is a Parent Title? 
[See schema description here](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Getting-started:-Directory-Structure-and-Taxonomy-Schema#parent_title)

7. "**Data Evaluator**" canonical title appears several times in the `parent_title` field: it is parent to 2 other canonical titles in a one-to-many, parent-to-children relationship between canonical titles:
- "**Content / Search Evaluator**"
- "**Content Evaluator / Data Analyst**"
<img width="1150" height="471" alt="Screenshot 2025-08-19 103156" src="https://github.com/user-attachments/assets/62dc34a7-61d3-46ba-8865-177dbfde4199" />

# Browsing the entire taxonomy
8. You can use filters on all columns in the spreadsheet in a similar fashion. 

For instance, if you wish to see only "**Data Labeling**" related roles, filter `function` > select `Data Labeling` > click `OK`
<img width="1150" height="400" alt="Screenshot 2025-08-19 105545" src="https://github.com/user-attachments/assets/5f96126d-6a93-4020-958c-c0766bc4c3a0" />

Find out more about attribute and classification fields, their definitions, and how they relate to canonical titles or to aliases in the [taxonomy schema definition](https://github.com/DataOperationsIL/TitleTaxonomy/wiki/Getting-started:-Directory-Structure-and-Taxonomy-Schema).