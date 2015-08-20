## Common Aggregate Functions

|Movies|||
|---|---|---|
|title|cost|duration|
|A|100|1|
|B|200|2|
|C|300|3|
|Null|400|4|

#### Query to find total number of rows:
```sql
Select count(*) FROM Movies;
#O/P: 4 
```



#### Query to find sum of rows:

```sql
Select sum(cost) FROM Movies; 
#O/P: 1000
```


#### Query to find average of rows:
```sql
Select avg(cost) FROM Movies; 
#O/P: 250
```
#### Query to find minimum of rows:
```sql
Select min(cost) FROM Movies; 
#O/P: 100
```
#### Query to find Maximum of rows:
```sql
Select max(cost) FROM Movies; 
#O/P: 400

Select min(cost), max(cost) FROM Movies;
#O/P: 100 400

Select count(title) FROM Movies;
#O/P: 3 (Over here it won't count NULL)
```

## Aggregate Functions Within SQL Clauses:

|Movies|||
|---|---|---|
|title|cost|genre|
|A|100|Horror|
|B|200|Horror|
|C|300|Romance|
|D|400|Romance|

#### **`Group by`** query is used to find total cost categorized by type of genre

```sql
Select genre, sum(cost) FROM Movies GROUP BY genre;
#O/P: Horror: 300
#     Romance: 700
```

|Movies|||
|---|---|---|
|title|cost|genre|
|A|100|Horror|
|B|200|Horror|
|C|300|Romance|
|D|400|Romance|
|E|500|Comedy|

```sql
Select genre, sum(cost) FROM Movies GROUP BY genre;
#O/P: Horror: 300
#     Romance: 700
#     Comedy: 500
```

#### Query for getting genre which has only appear more than once. This can be done using **`Having`** clause
```sql      
Select genre, sum(cost) FROM Movies GROUP BY genre Having COUNT(*) > 1;
#O/P: Horror: 300
#     Romance: 700
```

```sql
Select genre, sum(cost) FROM Movies WHERE cost>=200 GROUP BY genre Having COUNT(*) > 1;
#O/P: Horror: 200
#     Romance: 700
```

## Identifying Constraints

|Promotions|||
|---|---|---|
|id|name|category|
|1|Half-off|Discount|
|2|Mantiee|Non-cash|
|3|Null|Merchandise|

```sql
CREATE TABLE Promotions
( 
id int, 
name varchar(50),
category varchar(15)
);

It should give error if we run following query, but it is not giving any validation
INSERT INTO Promotions(id, category) VALUES (3, Merchandise)

#### After writing 'NOT NULL' it will give error
CREATE TABLE Promotions
( 
id int, 
name varchar(50) NOT NULL,
category varchar(15)
);
````

#### To Insert Unique value
'''sql
CREATE TABLE Promotions
( 
id int, 
name varchar(50) NOT NULL UNIQUE,
category varchar(15)
);
```

#### Should not allow duplicate or NULL value

|Promotions|||
|---|---|---|
|id|name|category|
|1|Half-off|Discount|
|2|Mantiee|Non-cash|
|3|Null|Merchandise|
|3|full|Merchandise|

```sql
CREATE TABLE Promotions
( 
id int PRIMARY KEY, 
name varchar(50),
category varchar(15)
);
```
#### Difference between **`Primary Key`** and **`NOT NULL + UNIQUE`**
Primary Key can be defined only once in table, whereas NOT NULL + UNIQUE can defined multiple times.

## Creating Valid difference between 2 Tables:

|Promotions|||                                                     
|---|---|---|                                                    
|id|name|category|                                              
|1|Half-off|Discount|                                           
|2|Mantiee|Non-cash|                                            
|3|trip|Merchandise             


|Movies|||    
|---|---|---|                                                    
|id|title|                                             
|1||                                           
|2||                                             
|3||

|Promotions|||                                                     
|---|---|---|                                                    
|id|movie_id|name|category|                                              
|1|1|Half-off|Discount|                                           
|2|2|Mantiee|Non-cash|                                            
|3|3|trip|Merchandise   

#### It should give error if we try to insert data for movie_id in promotion database because it is foreign key of Movies database by creating REFERENCE 

```sql
CREATE TABLE Promotions(it will not give error and this is bad data)
( 
id int PRIMARY KEY, 
name varchar(50),
category varchar(15)
);

CREATE TABLE Promotions(it willgive error)
( 
id int PRIMARY KEY, 
movie_id int REFERENCEs movie(id)/Movies(database table name), 
name varchar(50),
category varchar(15)
);

####OR
CREATE TABLE Promotions(it will give error)
( 
id int PRIMARY KEY, 
movie_id int, 
name varchar(50),
category varchar(15)
FOREIGN KEY(movie_id) REFERENCES movies 
);
```

#### We can delete the data of parent table whoes data is used in another table(Orphan)
```sql
DELETE FROM Movies WHERE id=3; (error)

DELETE FROM Promotions WHERE Movie_id=3;
DELETE FROM Movies WHERE id=3; (no error)
```

#### Check is used avoid to entry of negative data
```sql
CREATE TABLE Promotions
( 
id int PRIMARY KEY CHECK (duration > 0), 
name varchar(50),
category varchar(15)
);

INSERT INTO Promotions(id,name,category)
VALUES (-1, A, B1) (It should give error)
```     

## Normalization 
- It is the process of reducing duplication in database table
- First NFR: Tables must not contain repeating groups of data in one column   
- Second NFR: Tables should not conatin redundancy(unnecessary repeating information)

**NFR1**

|Promotions||||                                                     
|---|---|---|---|                                                    
|id|title|genre|duration|                                              
|1|A|Romance|110|                                           
|2|**B**|Adventure|**120**|                                            
|3|**B**|Fantasy|**120**|  

**How to remove repeation**
- This can be removed by creating two seperate tables

|Movies|||                                                 
|---|---|---|---|                                                    
|id|title|duration|                                              
|1|A|110|                                           
|2|B|120|                                            

|Genres||                                                 
|---|---|                                                   
|id|genre|                                             
|1|Romance|                                           
|2|Adventure|
|3|Fantasy|

**NFR2**

**Now we need to link this two tables in order**

|Movie_Genres||                                                 
|---|---|                                                   
|movie_id|genre_id|                                             
|1|1|                                           
|2|2|
|3|3|

**Updating the information**
```sql
Update movies SET duration= 150 WHERE id=2; 
```

**To add a genre to a movie**
```sql
INSERT INTO Movies_Genres(movie_id, genre_id) VALUES(2,1)
```

**How to find genre for B**
```sql
Select id FROM movie WHERE title='B';

Select genre_id FROM movie_genre WHERE movie_id=2;

Select name FROM genre WHERE id IN(2,3);
```

#### Three Different Types of Table Relationship:

*1)* One-to-One

*2)* One-to-Many

*3)* Many-to-Many

                                                                       