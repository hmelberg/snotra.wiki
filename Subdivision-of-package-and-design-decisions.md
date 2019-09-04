I am considering subdividing the package into smaller packages. The separate modules would fit logically as different steps in the process, but also have a design and a syntax that is common. here are my thoughts about the separate modules and syntax, so far:

1. Codebook: To handle medical codes
Main use: 
- lookup (explain codes)
- search (find codes), 
- expand (provide complete list of codes based on shorthand code syntax with stars, hyphen and colon)
- storage for different/multiple codebooks, add, delete (of course)
- storage and quick access for (named and multiple) codelists (for given diseases i.e. all codes that belong to diabetes)

2. Read/extract from multiple files
- If the user has mutiple files (eg annual files) it should be easy to read some/all columns, for a selected group of individuals (all events of patients with diabetes, or just all diabetes events) even if the columns have changed name (so need some kind of schema) and some of the columns may need new coding (say ethnicity or missing value was changed at some point in time).

3. Rulebook: Validate data
- Store (add, delete) rules about the data (eg. birth year should be stable across observations for same persons, no illegal codes allowed)
- Test rules and report results
- Action rules to change data if test fail
- Factory to suggest rules

4. Utilities
- Merge columns (icd)
- Mark rows
- Extract new rows

5. Query language: To identify individuals who satisfy certain criteria in event-level data

6. count_persons







