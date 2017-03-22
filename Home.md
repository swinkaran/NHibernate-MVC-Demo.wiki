## Introduction to NHibernate
NHibernate is an open source object relational mapping technology for .Net Framework.  It provides the framework required for mapping domain model(classes) to a traditional relational databases and generate queries. To read more about NHibernate http://nhibernate.info/ 
This tutorial is more of a practical exercise of how to get the NHibernate framework included to the MVC6 .Net environment and the demonstration will include the following parts:
* Installing NHibernate
* Defining a simple business object class.
* Create an NHibernate mapping to load and save the business object.
* Configure NHibernate to talk to your local database.
* Automatically generate a database 
* Writing simple CRUD code using the Repository pattern.

### The sample project
The sample MVC 6 project I will be creating, contains a single table in SQL sever local DB and we will perform CRUD operation using the NHibernate. (Scope of this tutorial is to setup and environment with MVC 6 and NHibernate, hence in order to keep it simple, we will be having a single table with no relationship. If you are looking for little adbavaced to this sample, please see other NHibernate related articles.)
Database
Create a new database in SQL Server local db, named BookStoreDB. Create a table called Book as shown below,

`CREATE TABLE [dbo].[Book] (`
    `[Id]          BIGINT        IDENTITY (1, 1) NOT NULL,`
    `[Title]       VARCHAR (50)  NULL,`
    `[Author]      VARCHAR (50)  NULL,`
    `[Genre]       VARCHAR (50)  NULL,`
    `PRIMARY KEY CLUSTERED ([Id] ASC)`
`);`
