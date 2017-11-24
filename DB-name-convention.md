# Standar

## Basic notations
* This convention use a basic principle: Simplify naming convention and data architecture to avoid the maximum number of error createds very often for a bad initial data structure.
* Each project/app must use it own DB. The goal is to isolate each dataset and avoid data cross between differents projects. Is feasible to group app in a single DB, but it must be evaluated in each specified case.
* Encoding has to be UTF8_General_CI (DB and tables)
* Entities always must be in lower case, splitted with underscore an single names, or in other case the name of the collective that represents those. Also is must include a prefix with the object type. 
* Entities name core must be very descriptive. It must identify the class that we reference.
* Column names must be lower case and use under score. Also these should be single names, and is important to try to keep the column name in a single word. For example: table _user _could use a field named _name_, and it is not necessary to use _user_name_. But in case that field name can generate confussion must be first of all evaluated the clarity of the name, and then you could use a a compose column name. Example: Id of the table must be _id_table_name_
* When a PK, FK ,UK or IX is created must be used a lowercase name, with a prefix of restriccion type (_PK,FK,UK,IX_). This class of DB objects references an specified field of an specified table, then the name convetion for these is:
 prefix_table_name_field_name 
     pk_customer_customer_id
     uk_customer_email



## Exception
* Centralized DB object name: If this name convention must be applied to a DWH it should add to the object name three chars identifying the real db/project that provide the data.
* Centralized DB schema: DWH gather a lot of information. My personal recommendation is to use a snowflake or star schema to distribute data between functional business schemas. For example: Accountability, Commercial, Marketing. But also we can add and IT schema with the data provided with an app that mix some of the functional areas. Then, this can be splitted to the other schemas, or simply processed with the original format.

## Relation Object type and prefix for name convention
**Object type --> Prefix**
1. Table --> no prefix (these are the master structures in a DB)
1. Relational table --> r
1. View --> v
1. Materialized view --> m
1. Function --> f
1. Procedure --> p
1. Trigger --> t
1. Primary Key --> pk
1. Foreign Key --> fk
1. Unique Key --> uk
1. Index --> ix
 
## Some recommendations to improve data flow control and performance
* Avoid triggers: These are very useful in some cases, but if the first option is always a trigger the data flow will be difficult. These tend to darken and complicate the code in debugging tasks and future developments. Normally, the developer tend to forgot or do not know how a field is updated in a table due to a trigger that depens to other table.
* Avoid composed primary keys: This help to reduce index space, and make easier the code.
* Use column properties: This means that we should check the checkboxes of null, primary key, AI, etc.. in case that the specified column must accomplish some of this properties. Is important to help the control of the data with DB native validations and not only with self coded validations.

## Typping recommendations
* SQL keywords must be writted in uppercase in SQL statements. This is to help readability.

## Notes
The developers must take a look of the char limit for each RDBMS.
* SQL Server - 128 chars
* MySQL - 64 chars
* PostgreSQL - 64 chars
