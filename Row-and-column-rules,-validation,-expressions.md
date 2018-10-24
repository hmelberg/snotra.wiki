The expression 

    count_persons('min 2 of L04AB02 in atc') 

counts the number of persons in the dataset who has received a total of at least two L04AB02 codes. If, however, we want to count persons who have received at lest two similar codes in one event (i.e. in the same row in the data), we need to specify that the counting should be done by rows:

    count_persons('by row: min 2 of L04AB02 in atc') 

Or alternatively:

    count_persons('min 2 of L04AB02 in atc', axis=0)

But this last option would not permit mixing of column and row expressions.

Why do we need both columns and row expressions? Examples include:
- To make validation rules about codes that should never occur in the same event (GP reimbursement codes have many examples of this)
- And conversely, to check how often it happens ... but then the function should not be count_persons, but count_events(expression) or count_rows(), and select_rows()
- Still, it might be useful to select or count peersons who at some point have had two or more codes in the same event.

As it is, for instance:
    
    count_persons('4AB02 and 4AB04') 

does not require the codes to be in the same row. This is by design. The original aim was precisely to count/select patients with the two codes independently of when they were received. But if we want to require that the expressions should be interpreted as 'people who have the two codes in the same event' there should be a way to express this as well.

     count_persons('4AB02 and within same row 4AB04')
     count_persons('by row: 4AB02 and 4AB04')
     count_persons('4AB02 and 4AB04 in same event')





