Welcome to the movielens-etl wiki!
# Introduction
The application's purpose is to migrate movielens data from any RDBMS to MongoDB.

SQL scripts to create the tables and insert the required data into an RDBMS is available in the repository in the SQL script: [movielens-sql](https://github.com/varmagtm/movielens-etl/blob/master/movielens.sql)
Please note that this SQL script has been written for MySQL, if it's not working with your choice of RDBMS, please change the SQL as per your underlying RDBMS semantics.
# Movielens RDBMS schema
The movielens dataset has the below schema in an RDBMS:
![Movielens dataset](https://drive.google.com/file/d/0B6IrB-eTjQULOHRDZEYybEdxeEk/view?usp=sharing)
