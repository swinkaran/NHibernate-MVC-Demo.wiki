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

Create the Project
Let’s start with creating a project in Visual studio. Add an MVC 6 project, named Swinkaran.Nhbnt.Web. Throughout this tutorial we will add new libraries and files. Following screenshot shows the files those will be added to the project, later in this tutorial we will talk about each of these file.

Installing NHibernate 
NHibernate can be installed using the NuGet package. There are different ways to install NuGet .Net framework. I will show two most common practices for installing Nhibernare via NuGet. 
NuGet package manager 
Go to NuGet package manager and install as shown below,

Package manager console 
Go to the package manager console and type the following 
PM> install-package NHibernate

To read more about the NuGet package and installation got to NuGet documentation https://docs.microsoft.com/en-us/nuget/guides/install-nuget 
Other than above method using NuGet package, developers can also be downloaded the NHibernate libraries from the http://nhibernate.info/. 
That’s it. We are now don e with including the NHibernate into our MVC6 project. 
Creating the NHibernate configuration file 
Now, we have created the database and tables, Installed the necesary librarries to work on NHibernate. Lets wire up the .Net application to the database, so that the application can connect to the database. I am using the NHibernate configuration file to achieve this. This configuration file contains the information required to connect the application to the database. 
Create a XML or config file under the Models folder, named hibernate.cfg.xml 

