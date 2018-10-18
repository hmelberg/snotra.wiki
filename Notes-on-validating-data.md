**Introduction**
Before analyzing data, it is useful to check for internal consistency. Sometimes this is as as as checking that there are no values less than zero in a column for age. This is easy enough, but event level data with repeated observations of the same individuals may have more complicated check. For instance:
- Gender should be the same for all individuals with the same id number
- Age should never decrease when events are sorted according to date (within observations for an individual)
- Individuals who are males should never get a certain medical codes (giving birth!)

There might be many such conditions and it seems to be useful to have a tool that makes it easy and expresss the rules, conduct the tests, and take corrective action.

**Express the rules**
There are at least three types of general rules:
- Columns rules about values in a column (Example: Must be larger than zero)
- Row rules about values are allowed in the same event (Sometimes two codes are not allowed within the same event)
- Group rules about values that are allowed within a block regardless of the specific row/event (Within the same id, all values for gender should be the same)

We would like a framework to handle all rules types: column, row and group. Case 1 and 2 are often quite easy to express, while group rules are sometimes harder. Of course, rules may be mixed and even more complex:
    - Pharmaceutical X should always be observed before pharmaceutical Y for each individual
    - There should be at least 5 events of X before we observe one event of Y
    - No single individual should receive a total dose above 100 within a time period of 100 days

In additon to simple rules for rows and columns, we would also like the framework to be able to handle these complicated tules. Note that there is a gray zone here between checking for logical inconsistencies - age descreasing as time increases - and complex events that are logically possible bust just undesirable. We may not want to go too far in the latter direction with our tests, but it is nice if the framework is general enought to express and include validating tests of all types.

Lastly, it would be nice if the rules were objects that could easily be collected, listed, read, saved, shared, and revised.

**One solution and some questions**
In Snotra, rules are expressions. These expressions can be used directly to check the data, or stores in objects. The object can be used to tests all the columns and rows in a dataframe with all teh rules that are stores in the rule-object.

    df.check_columns('age>0, icd==@icd_codes')
    df.check_rows('never: 4A* in icd1 and 3c in icd2')
    df.check_groups('select 4A: sum(ddd)<100 within 100 days')


to be continued

 









-  If X in A, then never Y in B
-
    - rules for categorical variables like codes (e.g. must be five characters)



- Rules about 




there are several reasons why we might want to use a specially designed framework to conduct the tests:
- To keep a record of all checks that are done (in a format that is easy to read)
- 
-  

 but even level data with repeated observations of the same individuals may have more complicated checks