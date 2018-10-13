Many questions in medical research involve time:
* How many patients are readmitted to hospital within 30 days after surgery?
* How many patients get pharmaceutical X before Y?
* How many cancer patients get chemotherapy within 100 days before they die?
* How many diabetes patients experience more than five events with high levels of blood sugar in a year?

Answering such questions is sometimes relatively easy using modern computer programming and databases, but some are suprisingly difficult. In order to make it easier, Sotra uses an approach that mimics the waw these phrases are expressed in natural language. Here are some examples of possible queries, to count the number of people satisfying various conditions in a dataframe with event level data. 

    expr = '4AB02 before 4AB04'
    expr = 'min 2 of 4AB02 before 1st of 4AB04'
    expr = 'min 5 of blood_sugar>8 within 365 days

    df.count_persons(expr, col=ncmp)

**The structure of these queries is as follows:** 
- **Specify an event using a code or an expression** 
The event could be that the patient received a special medical code (like 4AB02) or that she was measured with high blood sugar (glucose>8). It is also allowed to use logical operators (anr, or, not) and special code notation like stars (capture all codes starting with a pattern), hyphens (all codes for numbers counting up between the hyphen) and colon (all codes from the codebok that exist between the codes):

    K50*              # Patients who have had a diagnosis starting with K50
    K50* and not K51*  # Patients who have had a diagnosis starting with K50, but never had  diagnosis starting with K51

- **Add information about column**
If the event is an expression like ''glucose>8'', the name of the column is in the condition itself, but if the event is a code, you have to specify which columns in the dataframe the computer should look for the codes using the 'in' keyword.
 
    4AB02 in ncmp
 
Sometimes it gets a bit annoying to specify the column name all the time, so it is possible to avoid this by creating a function to specficy rules for assinging columns, for instance that codes of a certain length are automatically assigned to one or more columns. Note also that multiple columns are allowed (comma seperated) and that special notation is also allowed(star, hyphen, colon):

    K50 in icd1, icd2
    K50 in icd*
    K50 in icd1-10

**Add a prefix if desired**
Events can have prefixes. For instance, 4AB02 marks all events with 4AB02, but sometimes we want to have a more selective focus. If we want to count or select persons for whom the first of 4AB02 comes before the fifth of 4AB02, we could use the following query:

    1st of 4AB02 before 5th of 4AB04  

The following prefixes are allowed:
- min, max, equal   # Specifies the number of required events before a condition is satisfied
- 1st, 2nd, 3rd ... # Specifies the position of an event
- first/last 5      # Selects the first/last n number of the event

This makes is possible to perform quite complex queries. For instance, to count or select persons with more than 2 events of a diagnosis, who also have at least five events with a given pharmaceutical (X) before the third of another (Y):

    (min 2 of K50) and (first 5 of X before 3rd of Y)
  
It is also possible to uese the code prefixes on expressions, not only codes. In the example below, we capture patients who have at least five events in hospital when they stayed for more than six days all within a 100 day period after a surgery code:

    min 5 length_of_stay>6 within 100 days after N8dde

With expressions it is also possisible to use a function - sum - to count the number of patients who received a dose that cumulatively exceeded a given limit:

    sum(pain_killers)>90 within 100 days


## Use @ to refer to externally defined lists
Sometimes the list of relevant codes can be very long. Instead of forcingthe userin to put all the codes in the expressions itself, it is possible to define the list of codes outside of the expression and refer to the variable name using the prefic @ in the expression:

    bio_pharma = ['4AB02', 4AB03, 4AB04, 4AB05, 4AB06]
    surgery = ['4AB02', 4AB03, 4AB04, 4AB05, 4AB06]

    count_persons('@bio_pharma after @surgery')

## Easily test different variations of the expression
One time consuming taske when running queries, is to try the same query with slightly different conditions. To make this as easy as possible Snotra expressions can be formulated with an inbuild option to try out different values and produce the results for all the possible variations. Consider:

    expr = 'min 2 of K50 or K51 within ?[100, 200, 300] days'
    df.count_persons(expr)

The question mark followed by the list of values, makes the program run the query three times, one for each of the possible values specified in the list. Since we now how three outputs, the function will return a dictionary with three values, and the key is the specific search pharse used.

Note that is is possible to specify multiple variations and that the notation can be used everywhere. The following will work:

    min ?[2,4,6] of ?[K50, K51] within ?[100, 200, 300] days

The notation to specify variatios is very flexible and if desired it can be used even on operators and logical conditions (like and, or) in itself, not just codes and values. For instance, to count how many persons have a registration with glucose levels above, below or exactly 8:
   
    glucose ?[>,<,=] 8

In short, when you want to try out different alternatives, use a question mark in the expression followed by a list of the alternatives you want to try out in square brackets.

Note that adding multiple alternatives to several of the options, greatly increases the number of queries that need to be run. Two variables each with two options, means four deparate queries, but three variables each with three options each require 27 different runs. The more queries you ask for, the more time it will take to get the answers. Internally Snotra tries to reduce the time it takes to run different variations of the same query by remembering the parts of the expression that is similar to queries already evaluated. Still, the user is advised to be carefult when specifying many options.

# Conditions depending on the event number
Sometimes we would like to know whether an intervention occurs early in the treatment. To do so, use the special keyword ´´events´´:

    4AB02 before 10th event

This expression does not use a specific code, but the keyword event. This keyword is available is all queries as if it symbolises a code. For instance, to count the number of people who has a chemo-therapy exposede in the last five events:

    Z5* within last 5 events
 
## Different time units (minutes, seconds)
If the time unit of interest is not days, but how close events are in terms of seconds or minutes, it is possible to use these time units too:
    min 2 of X within 20 seconds
This feature is experimental, and the time units that are available are: days, minutes, seconds.


## More examples
To get a feeling for the possibilities, the following examples may be useful:

How many patients have been registered with a glucose level above 8 more than three times in the first year after being diagnosed with diabetes?

   expr = 'min 3 of glucose>8 within 365 days after 1st I50'

Patients with a diagnosis of fracture who have also received a total dosage of painkillers summing to more than 300 tablts in (any) three month time period:

     expr = 'S72* and sum(painkillers)>300 within 90 days'


Patients with at least two Infalmmatory Bowel Disease within 365 days who also have received pharmaceutical X before Y:

    expr = 'min 2 of (K50* or K51') and 4AB02 before 4AB04'
 

## Notes on the implementation








 



