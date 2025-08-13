# Access

To visualize the taxonomy through Google spreadsheet: click on the [Job Title Taxonomy Versioned spreadsheet](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?gid=448511163#gid=448511163) link, then go to the read-only `master v1` tab.

# What is a Canonical Title?
`canonical_title` is the taxonomy's main entity. It includes the formal (canonical) representations of job titles in the taxonomy.
1. On the spreadsheet, apply a filter on `canonical_title` > `Filter by condition` >   `Text contains 'eval'`
2. In the filtered fields, there are 5 canonical titles: 
- "Content / Search Evaluator"
- "Content Evaluation Team Lead"
- "Data Evaluator"
- "Search Evaluation Lead"
<img width="1556" height="309" alt="Screenshot 2025-08-13 163952" src="https://github.com/user-attachments/assets/f8019249-b1fb-4a25-8706-51001fc1fe93" />

# What is an Alias?
3. In the filtered fields above, "Data Evaluator" occurs twice in `canonical_title`. This is because it has two aliases (or possible textual representations). These are exact synonym titles: 
- "Data Evaluator"
- "Data Assessor"

# What is a Parent Title? 
4. "Data Evaluator" appears also several times in the `parent_title` field. It is parent to 2 other canonical titles in a one-to-many parent-to-children canonical titles relationship:
- "Content / Search Evaluator"
- "Content Evaluator / Data Analyst"

# Entity attributes and classification labels




Note: The taxonomy is denormalized in this tabular format: all taxonomy information is available in this table, except for company information.