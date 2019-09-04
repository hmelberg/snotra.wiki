I am considering subdividing the package into smaller packages. The separate modules would fit logically as different steps in the process, but also have a design and a syntax that is common. here are my thoughts about the separate modules and syntax, so far:

**1. Codebook: To handle medical codes**
Main use: 
- lookup (explain codes)
- search (find codes), 
- expand (provide complete list of codes based on shorthand code syntax with stars, hyphen and colon)
- storage for different/multiple codebooks, add, delete (of course)
- storage and quick access for (named and multiple) codelists (for given diseases i.e. all codes that belong to diabetes)
- code conversion (eg from icd 10 to 9, or from icd to snomed)
- updating of codes (new codebook)

**2. Read/extract from multiple files**
- If the user has multiple files (eg annual files of hospital data) it should be easy to read some/all columns, for a selected group of individuals (all events of patients with diabetes, or just all diabetes events) even if the columns have changed name (so need some kind of schema) and some of the columns may need new coding (say ethnicity or missing value was changed at some point in time).
- If the user has multiple files with information about individuals - for instance hospital stays and prescriptions - it should be easy to merge the files (also for a selected group of individuals). It should also be possible to only merge aggregate information.
- More generally it would be useful to be able to create individual level files (with aggregate and or summary information) from event level files
- handle multiple files with across multiple years


**3. Rulebook: Validate and revise data**
- Store (add, delete) rules about the data (eg. birth year should be stable across observations for same persons, no illegal codes allowed)
- Test rules and report results
- Action rules to change data if test fail
- Factory to suggest rules
- Option to Keep history of revisions?

**4. Utilities**
- Merge columns (icd)
- Mark rows
- Extract new rows
- create row variables form series (eg. all icd a person has received)
- count_codes
- select_persons
- mark_rows
- extract_codes (and create new columns)

**5. Query language/expressions: To identify rows/individuals who satisfy certain criteria in event-level data**
- including temporal queries
- example: "min 5 4AB02 before 1st 4AB03"


**6. Person level functions**
- count_persons

**7. Pattern detection#: Easily identify shifts and outlier**
- after providing some initial information (pid, time var, grouping vars, outcome vars)

**8. Typical treatment patterns**
- Stringify methods
- Methods to work with the result of stringified functions (no_repeats, uniqify, change time scale, combine, merge, overlap, query/counting functions)
- Visualizations of results and sub-results (Sankey, bars, animations)
- A set of standard graphs and tables for a given disease/population

**9. localization, costumization, defaults, config**
- example: set default id to "pid" and change it
- allow meta-information in a dataframe (and method to create, add, include this)

**10. easy calculations**
- charlson comorbidity index
- eq5d, sf36

** Long term dreams **

**11. create markov models**

**12. cluster analysis, machine learning, syntehtic control, diff in diff?**
- maybe a wrapper around scikitlearn, or just not do it?

**13. out-of memory use**
- allow delayed evaluation or chunked evaluation, or to change back-end (dask) to make it possible to use data larger than memory
 






