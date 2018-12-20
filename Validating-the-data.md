After receiving a file with data, it is useful to run several checks to make sure that the data is internally consistent. For instance, there should be no individuals with a negative age and all disease codes used should refer to valid codes. The paragraphs below describe a work-flow and a tool that makes the process of checking the validity of the data as easy as possible. 

**The basic idea: A set of rules the data should conform to**

The first step is to create an object where we can store our rules: 

    rule = Rules() 

The next step is to add one or more rules:

    rule.add("age>0")

And finally, we can check whether the data in a dataframe (df) conforms to the rules:

    rule.check(df)

All rules are stored in the rule object, and we can view, and load/save the "rulebook":
    rule.view()
    rule.save("hospital_data_rules")

**What kind of rules are needed - and how should they be expressed?**
A list of some possible rules that we would like to express and check before analysing a dataset may help organize our thoughts about data validation.
- The range of values in one or more columns (age>25)
- The datatype of columns (age should be integers, not strings or floats)
- Values in a column should be one of a pre-defined set of possible values (only "valid codes" are accepted)
- Rules related to groups and aggregates (No individuals should have two different dates of death) 
- Row related rules involving more than one column (If column for gender is male, the code in the column for disease cannot indicate pregnant)
- Structural properties: After sorting events by person and date, age for each individual should never decrease

Here is how some of these rules can be expressed and added to the rulebook:
    "0<=age>140" (defines valid age range)
    "gender == ['male', 'female', 'no answer']" (valid values for the gender column)
    "not (gender == 'male' and icd=='O85')" (no males can have diagnosis as pregnant)

But some rules are not easily expressed in simple expressions. For instance, to check whether some individuals mistakenly have received two different dates of death, we might try:

    "not(df.groupby('pid')['date_dead'].nunique()>1)"

These more complicated expressions can also be added to the rulebook. However, since some of these rules have a common structure, we have also added shorthand functions that can be used. For instance, if you want to check whether  individuals with the same id number also has the same gender for all events:

    "not(df.groupby('pid')['gender'].nunique()>1)"
     Or you can use a pre-defined function that does the same:
    "gender.stable(wrt='pid')
    And similarly:
    "dead_date.stable(wrt='pid')

There are a number of such pre-defined functions:
    "age.is_int()"
    "gender.one_of('male', 'female', 'no answer')
    "person_number.no_missing()"

The idea is that it is easier and the intent is more transparent when the rule is expressed using a pre-existing function, but since not all possible rules have a pre-defined function, it is also possible to add a long expression to the rulebook.

**Three extensions**
**Same rule for many columns**
Sometimes is is a bit verbose to add the same rule for many columns. For instance, we may want to check if many columns contain only positive values:
"age>=0"
"person_number>0"
Instead of connecting one rule to one column at a time, it is possible to add the same rule to many columns, by using the keyword col:
"col>=0 for col: age, person_number"
The rule will then be applied to all the columns listed.

Note that this works in general:
"col.is_int() for col in age, pid"

**Extend by adding your own functions**

**Add actions to deal with invalid values**

**Use expression-language as rules**















