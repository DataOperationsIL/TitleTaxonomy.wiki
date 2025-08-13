1. Access the read-only `master v1` tab on the [Job Title Taxonomy Versioned spreadsheet](https://docs.google.com/spreadsheets/d/1mUNWUzPhC54qTaApOafmnNWCV3Ocg0ldFmVxj-ge-eU/edit?gid=448511163#gid=448511163)
2. The taxonomy's main concept is canonical_title: this field includes all formal (canonical) representations of documented job titles. Apply filter on `canonical_title` > `Filter by condition` >   `Text contains 'eval'`
3. In the obtained fields, there are 5 canonical titles: "Content / Search Evaluator", "Content Evaluation Team Lead, "Data Evaluator", "
Search Evaluation Lead"
<img width="1556" height="309" alt="Screenshot 2025-08-13 163952" src="https://github.com/user-attachments/assets/f8019249-b1fb-4a25-8706-51001fc1fe93" />
4. "Data Evaluator" occurs twice in the canonical_title field. This is because it has two aliases (possible textual representations): "DAta Evaluator" and "Data Assessor". These are exact synonym titles.
5. "Data Evaluator" appears also several times in the parent_title field. It is a parent canonical title of 2 other canonical titles: "Content / Search Evaluator" and "Content Evaluator / Data Analyst"

 and parent_title, where


Note: The taxonomy is denormalized in this tabular format: all taxonomy information is available in this table, except for company information.