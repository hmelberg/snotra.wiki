Snotra is designed to make it easy to deal with all kinds of code labels. A code can be any string of characters (numbers or letters), but it should not contain whitespace. It may contain underscore and symbols, but some special symbols may cause problems and should be avoided. 

### Characters to avoid in the code system
- \ (backspace)
- ? (questionmark)
- * (star)
- - (hyphen)
- : (colon)
- () (parenthesis)

### Decimals in ICD?
The framework has been developed using standard medical codes (ATC, ICD) and these work fine: S72, 4AB02 and so on. The decimal sign is usually ignored in the ICD system ie. it is S720, not S72.0. Both are allowed, but the systems has been developed mainly using codes without decimal signs.

## Code columns should be of the string datatype 

## Pure integer codes?
The code column should be of the datatype string. Columns with pure integer codes (integer datatype) may work in some cases, but it remains to be tested more. For instance, numbers cannot be sliced or searched for sub-content as long as it is an integer. This means that start notation will not work, unless the column is first converted to a string datatype.

## Mixed and Missing codes
Sometimes before cleaning the data, it may appear that a column is a string column, but it is really a mixed column. This is a common problem in several code systems where most codes are a mixture of numbers and letters (4AB02), but some codes may be pure integers (71). The DRG coding systems have several such codes and this may lead the initial dataframe to have a mixed datatype. The user should clean the data and transform the data so it is in a strong datformat (using ``df[col]=df.col.astype(str)`` to avoid problems. 

## Missing values in a code column
Observations with missing values may make it impossible to create a pure string column (since some observations are missing). If you have missing values in the code column, these can be replaced by empty strings:
df[col] = df[col].fillna('') before converting everything to a string:

    df[code_col]=df[code_col].fillna('').astype(str)

### Can codes be a categorical datatype?
We would like to support this since it speeds up many functions, but it is difficult to support this and at the same time support code columns with multiple codes in one cell (in which case there should be two categories in a cell, but this is not possible with the categorical datatype. We may be able to infer the datatype and make separate functions depending on the datatype, but so far we have developed Snotra on the assumption that the code columis of a string datatype and not a categorical datatype.

## Date columns
The columns refering to dates should be have the dataformat datetime (not strings). The default date column for when an event happens (or start) is the column in the dataframe labelled 'date.' The default column for when an event ends is event_end (if there is an end date). In addition to date and event_end, some functions (eg. stringify duration) can use a duration column to calculate the end. For instance, a prescription may have a start date and an integer column indicating for how many days the prescription is supposed to last. The duration column should be an numeric column.

## Individual identification number
Each event should be associated with a person using a column with integers and by defauld we assume this column has the name "pid" (person identifier'). In many cases it is best if this is also used as an index column because this anables the use of methods on series that rely on 'pid' These are methods that require informaiton about the identification and when the pid is in the index even a series of other values also include information about the id. 

To avoid ambiguity errors, we give the name pid_index to the index value of pid, and the name 'pid' to the column in the dataframe. The use of the term-pid. is optional and functions accept a keyword other than pid if you want to use a different name for the column that associates an event with a person. But we would encourage 'pid' since this is the default is many functions and it would save the users quite a lot of typing. If it has a different name, it can easily be changed in pandas:

    df['your_column_with_ids'] = df.replace(columns={'your_column_with_ids':'pid})
    df = df.set_index('pid', drop = False)
    df.index_name = 'pid_index'




