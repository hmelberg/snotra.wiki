
In patient databases there are typically information about the diagnosis of the patient. Often there is more than one diagnosis. Sometimes this information is split into several columns. Other time codes are comma separated in a single column. Here is an example where some patients are recorded with one and other patients are recorded with two diagnosis at the same event. 

### Hospital events for persons (pid), at different dates and associated diagnosis
                
|pid_index  |  date  |     icd                 
|----------|--------|-------
|1     |   2015-01-22 |      K51
|1     |    2015-01-31   |    S72
|2     |    2015-03-03    |   S72
|2     |    2015-02-02 | K50, K52
|4     |    2015-01-29 | K50, K51
|4     |    2015-02-11 | K52, S72
|6     |    2015-02-23 |      I50
|7     |    2015-02-02 |      K51
|9     |    2015-02-20 | I50, K50

This is an example of what one might call 'messy' data since the column with the icd codes does not contain a single value. An alternative data structure would be:

|pid_index  |  date  |     icd_1 | icd_2                 
|----------|--------|-------|---
|1     |   2015-01-22 |      K51|
|1     |    2015-01-31   |    S72|
|2     |    2015-03-03    |   S72|
|2     |    2015-02-02 | K50| K52
|4     |    2015-01-29 | K50| K51
|4     |    2015-02-11 | K52| S72
|6     |    2015-02-23 |     | I50
|7     |    2015-02-02 |      |K51
|9     |    2015-02-20 | I50| K50

To split values in a single column into several colums with single values, we use the following line:

    expanded = df.icd.str.split(',', expand=True).add_prefix('icd_')

Now there is only a single icd in a column, but we have two or more columns. Often we may end up with very many colums. 

It is possible to organize the data in both ways and there are advantages and disadvantages of both. A disadvantage of the splitted format, is that it may up taking a lot of memory since it will have many empty rows. Some people get more than 20 codes, which means that we have to have 20 columns and those with only 1 diagnosis will be recorded with nineteen missing values. On the other hand, many methods assume single values in  cells. For instaces, to count the number of times a code is used, we cannot use a df.icd.value_counts() because this would split the codes.

The alternative, however, is also problematic since we have to perform some small pandas acrobatics in order to do a value count when what we are interested in is located in many columns:

df[['icd_1', 'icd2']].apply(pd.value_counts, axis=1).sum()

Since both data structures are used, and since both have advantages and disadvantages, one of the aims of Snotra was to make it easier to deal with both structures. This means that methods and functions will work with with many columns with single values as well as one column with multiple values. For instance, the method code_count() ca be used as follows:

    df.code_counts(cols='icd', sep=',') # The sep keyword indicates mutiple values
    df.code_counts(cols=['icd_1', 'icd_2']) # Count values from many columns
    df.code_counts(cols=['icd_main', 'icd_other'], sep=',') # Count values from many columns, and the columns may have more than one value in a cell

You may also leave out the sep keyword and Snotra will infer whether the column is a single value column or not. In this way, you do not have to worry about the distinction between data structures at all and you can just write:

    df['icd'].code_count()
    df[['icd_1', 'icd_2']].code_count()

The last method, however, canbe quite verbose if you have many columns. With 20 icd columns, from icd_1 to icd_20 we would have to write:

    df[['icd_1', 'icd_2', 'icd_3' ... 'icd_19', 'icd_20']].code_count()

This is cumbersome and in order to solve this, Snotra allows the use of special notation:

    df[['icd_*']].code_count() # includes all columns startinf with icd_
    df[['icd_1-icd20']].code_count() # includes all columns in the count between the end numbers
    df[['icd_1:icd20']].code_count() # includes all columns located between icd_1 and icd_20 

The first is self-explanatory, but the difference between last two may need some explanation. icd_1-icd20 creates a list starting from the lowest number icd_1 and counts up, in steps of 1, to the last, icd_20. This means that it will include icd_1, icd_2, ... , icd_19, icd_20, but it will not include, for instance icd_1b. icd_1:icd_20 will include everything that is in the column list bettween (and including) icd_1 and icd_20. If, for instance ncmp_1 is located between the two in the dataframe, it will be included.  













 



Snotrs supports both types of data-structures. 



The advantage of a singe column with all icd codes, is that many operations work best with a single column. 

Many columns with single values is may take a lot of memory since many of the rows will have missing values. In that case one might consider using a dataframe that is designed to handle many missing values (sparse dataframe). 
Multiple comma separated codes are