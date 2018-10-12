Many questions in medical research involve time:
* How many patients are readmitted to hospital within 30 days after surgery?
* How many patients get pharmaceutical X before Y?
* How many cancer patients get chemotherapy within 100 days before they die?
* How many diabetes patients experience more than five events with high levels of blood sugar in a year?

Answering such questions is sometimes relatively easy using modern computer programming and databases, but some are suprisingly difficult. In order to make it easier, we use an approach that mimics the way the phrase is expressed in natural language. Here are some examples of possible queries given a dataframe with event level data. 

    expr = '4AB02 before 4AB04'
    expr = 'min 2 of 4AB02 before 1st of 4AB04'
    expr = 'min 5 of blood_sugar>8 within 365 days


    df.count_persons(expr, col=ncmp)

The structure of these queries is as follows: 
- **Specify an event using a code or an expression** 
The event could be that the patient received a special medical code (like 4AB02) or that she was measured with high blood sugar (glucose>8). It is also allowed to use logical operators (anr, or, not) and special code notation like stars (capture all codes starting with a pattern), hyphens (all codes for numbers counting up between the hyphen) and colon (all codes from the codebok that exist between the codes):

    'K50*'              # Patients who have had a diagnosis starting with K50
    'K50* and not K51*' # Patients who have had a diagnosis starting with K50, but never had  diagnosis starting with K51

- **Add information about column**
If the event is an expression like ''glucose>8'', the name of the column is in the condition itself, but if the event is a code, you have to specify which columns in the dataframe the computer should look for the codes using the 'in' keyword. 
    '4AB02 in ncmp'
 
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
  
It is also possible to uese the code prefixes on expressions, not only codes: In the example below, we capture patients who have at least five events in hospital where they stayed for more than six days all within a 100 day period after a surgery code:
    min 5 length_of_stay>6 within 100 days after N8dde

With expressions, it is also possisible to use a function - sum - to count the number of patients who received a dose that cumulatively exceeded a given limit. The expressions to count patients over a given time period received more than a given dosage of painkillers or sterioids:
    sum(pain_killers)>82 within 100 days





    expr = 'readmission_code within 30 days after surgery_code"

    expr = 'last Z51 in codes within 100 days before last event"

    expr = 'min 5 of blood_sugar>8 within 365 days'




 



