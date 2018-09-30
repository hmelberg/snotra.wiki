Many questions in medical research involve time:
* How many patients are readmitted to hospital within 30 days after surgery?
* How many patients get pharmaceutical X before Y?
* How many cancer patients get chemotherapy within 100 days before they die?
* How many diabetes patients experience more than five events with high levels of blood sugar in a year?

Answering such questions is sometimes relatively easy using modern computer programming and databases, but some are suprisingly difficult. In order to make it easier, we use an approach that mimics the way the phrase is expressed in natural language. Here are some examples of possible queries given a dataframe with event level data. These example assumes that each event has a date and that it belongs to a person (a pid - person id - which is in the index of the dataframe). 

    expr = '4AB02 before 4AB04"

    df.count_persons(expr, col=ncmp)

The structure of these queries is as follows: The computer needs to know, first of all, the event your are interested in. The event could be that the patient received a special medical code (like 4AB02) or that she was measured with high blood sugar (glucose>8). 

If the event is a code, you also have to specify which columns in the dataframe the computer should look for the codes usinng the 'in' keyword: '4AB02 in ncmp, atc'. Multiple columns are allowed (comma seperated). It is also allowed to use special code notation like stars (capture all codes starting with a pattern), hyphens (all codes between the hyphen) and colon (all codes from the codebok that exist between the codes).

Events can have prefixes that selects a given event. For instance, 4AB02 marks all events with 4AB02, but sometimes we want to have a more selective focus: We may want to know if the first of 4AB02 comes before the fifth of 4AB02:
    1st of 4AB02 before 5th of 4AB04


    expr = 'readmission_code within 30 days after surgery_code"

    expr = 'last Z51 in codes within 100 days before last event"

    expr = 'min 5 of blood_sugar>8 within 365 days'




 



