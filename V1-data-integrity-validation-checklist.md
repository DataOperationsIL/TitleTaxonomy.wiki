<aside>
💡

Due to time and resource restrictions, and the limited data size, we implemented semi-automatic validation. For future versions, this process will be automated to run validations against dictionary.csv (data integrity) and master.csv (semantic relations integrity)

</aside>

### Validation rules


- Taxonomy data integrity control:
    - Type enforcement, including  Classification labels come from a closed list of values; People manager attribute is boolean; etc. : 
        - DONE (using Google spreadsheet validation dropdown menus in the taxonomy)
    - Deduplication – no two rows are exactly the same.
        - DONE (no duplicate alias found in the taxonomy)
    - Trimming - strings have no preceding and trailing spaces
        - DONE (in dictionary with Google spreadsheet function)
    - Multiple spaces between tokens are forbidden
        - DONE (in dictionary, using Find regex)
    - Casing: aliases are in lowercase, canonical titles are in title case (all words are capitalized)
        - DONE (in dictionary)
    - Special characters: mostly alphanumerics are allowed, except a few declared exceptions (/’-) and in the definition attribute, which is free text and can include punctuation.
        - DONE 
    - Deletions: Full entry removal is forbidden; allowed by turning is_active field to FALSE
        - IRRELEVANT FOR V1 (baseline)
    - ~~Unique identifiers for aliases and for canonical titles (can be handled in a separate worksheet)~~
    - Aliases and canonical_title in the dictionary exist in the taxonomy as well
        - DONE (vlookup)
    - alias_company exists in the company data in the canonical_company field
        - DONE (vlookup)
    - All entries in the dictionary are unique
        - DONE 
    - Mandatory fields are filled in
        - DONE 

- Taxonomy semantic logic control requirements:
    - Each alias is unique
        - DONE (136 unique aliases)
    - Each alias maps to a single canonical title (Note: With a proper taxonomy editor tool and format, we can map many-to-many)
        - DONE (pivot table)
    - A canonical title can map to more than one alias
        - OK
    - A parent title needs to be declared as a canonical title
        - DONE (vlookup)
    - A parent title can map to more than one canonical child title
        - OK
    - A canonical child title can map to only one parent title (Note: With a proper taxonomy editor tool and format, we can map many-to-many)
        - DONE (pivot # of unique parent maps to canonical title)
    - No circular mapping of parent-child canonical titles
        - DONE (using Gemini)
    - All values of attributes for a certain canonical title (e.g. function and function-8k-150; is_people_manager) are consistent for that same canonical title.
        - DONE 

- Labelled dataset validation
    - Each true label is a canonical_title in v1
        - DONE (split labels by “|”, then vlookup)