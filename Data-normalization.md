There are three main reasons to normalize a database.  The first is to minimize duplicate data, the second is to minimize or avoid data modification issues, and the third is to simplify queries. 

There are three common forms of database normalization: 1st, 2nd, and 3rd normal form. They are also abbreviated as 1NF, 2NF, and 3NF respectively. 
The forms are progressive, meaning that to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form, and 2nd normal form must adhere to those for 1st normal form. Before we discuss the various forms and rules in detail, let’s summarize the various forms:

*First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
*Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
*Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key