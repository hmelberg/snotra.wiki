### The challenge
A common problem for data scientists working with hospital and prescription data, is to use an event-level dataset set to answer person-level questions. For instance, faced with a dataset with all hospital events, it it is easy to count the number of times a given diagnosis was used (event-level), but it is often slightly more complicated to answer how many persons who received a given code (person-level). As an illustration, consider the following dataframe with hospital events:

|pid |       gender | age |      date |     icd
 --   | --------- |--|-----|--                          
|1              |f   |80 |2015-01-22|      K51
|1              |f   |80 |2015-01-31|      S72
|2              |m   |85 |2015-03-03|      S72
|2              |m   |85 |2015-02-02|  K50,K52
|4              |m   |25 |2015-01-29|  K50,K51
|4              |m   |25 |2015-02-11 | K52,S72
|6              |f   |29 |2015-02-23|      I50
|7              |f   |83 |2015-02-02|      K51
|9              |f   |48 |2015-02-20|  I50,K50

To count the number of _events_ with males vs. females, we would write:

    df.gender.value_counts()

But if we want to know how many male pateients there are, we have to use a groupby:

    df.groupby('gender').pid.nunique()

This is not difficult, but it is slightly inconvenient. And it gets even more inconvenient to answer individual level questions when we make more complex queries. For instance: What is the proportion of men among those who have the diagnosis K50?  

We cannot simply do:

    k50=df.icd.str.contains('K50')

    df[k50].value_counts(normalize=True)

Since this would only tell us the percentage of the events with males, not the percentage of individuals who are males. Instead we would have to do something like:

        df[k50].groupby('pid').gender.first().value_counts(normalize=True)

That is, in order not to count the same person twice we use only the first observation of the gender for each individual after grouping on the personal id. Within this data, where each individual is only observed once, it is possible to do a value_count to get the percentage of males and females with the diagnosis.

While it is perfectly possible to get individual level answers from event level data, it often involves some cognitive work since we have to think about the best way of structuring the commands to get the correct answer as fast as possible. Often this will involve one or more groupby's. There are, however, some alternatives to this that might be useful to know about. For instance, if we have a dummy variable for male and if the personal id is an index, we could use the level keyword when asking for a mean:

    df['female'] = np.where(df.gender=='f',1,0)   # dummy column for female
    df[k50].female.any().mean(level='pid_index').mean()

This works, but it does not feel very elegant or intuitive. We had to take the mean value for female for the different individuals to get one observation per individual, and then the mean of this to get the percentage of males vs. females.

In sum, while it is perfectly possible to get individual level answers from event level data, it requires a little work. It would be easier if we could have some special methods that automatically too into account the fact that we have event data. Snotra does this. For instance, the method/function count_persons() is explicitly designed to count the number of unique individuals in a dataset where one individual may have several events. With this methods we would write:

    df[k50].count_persons('female==1', normalize=True)

The method also allows logical expressions, so the following would also work:

    df.count_persons("icd='K50' and gender=='f'")

Note that the logical operator 'and' operates on an individual level, not the event level. For instance, a person may never have received drug X and Y at the same time (same event), but when the 'and' is used in the count_persons method it is translated to the individual level so the condition is true if the person has received both X and Y, independent of when the person got it. This is another example of the approach to make it easier to use event level data to answer individual level questions. Running:

    df.icd.eval("(icd_1=='K50' and icd_2=='K51') or (icd_1=='K51' and icd_2=='K50')")

would tell us how many events there was both K50 and K51, but it is almost helpessly verbose if we have many icd columns and the questions we have is not just about how many events there are where both codes are used, but how many individuals who have received both diagnoses. Count_persons makes this easier:

    df.count_persons('K50 and K51', cols = ['icd_1', 'icd_2'] # if you have multiple icd columns
    df.icd.count_persons('K50 and K51']  # if you have one icd column

Internally the 'and' is evaluated at the individual level i.e. the function first examines whether the individual has K50 (at any time) and then does the same for K51 and finally it evaluates the logical 'and' at the individual level. This makes it easy to select or count or individuals who, for instance, have only received K50 and never K51:

    df.icd.count_persons('K50 and not K51')

By introducing these functions, like count_persona and allowing logical expressions evaluated at the individual level, Snotra tries to make it easier to use event level data to answer individual level questions.


