Welcome to the CodeHelper.Core.Database.SqlServer wiki!
# Example linking SQL Server Database to C# Classes

## Table of Content
1. Pre-requisites
> 1.1 Create Table Countries
> 1.2 Create SP GetByID
> 1.3 Create SP GetListCountries
> 1.4 Create SP CountrySave
2. C# Code
> 2.1 Code BaseClass (Save)
> 2.2 Code Country Class
> 2.3 Code Save Normal code

## 1. Pre-requisites
The following code is the pre-requisites to follow the example.
You are free to skip this part and use the C# code with your own SQL server database, Stored Procedures and Code

The example will showcase how to use CodeHelper.Core.Database.SQLServer to reduce time spent filling up Objects in our code.
The example will reduce the lines of code needed so you can focus on the real stuff

## 1.1 Create Table Countries
Copy and execute the following code inside your SQL Server Database
It will create the Table Country and fill it in with 4 countries

`CREATE TABLE [dbo].[Countries](
	[ID] [nchar](2) NOT NULL,
	[Name] [nvarchar](50) NOT NULL,
 CONSTRAINT [PK_Countries] PRIMARY KEY CLUSTERED 
(
	[ID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO


INSERT INTO dbo.Countries VALUES('US', 'United States');
INSERT INTO dbo.Countries VALUES('FR', 'France');
INSERT INTO dbo.Countries VALUES('CA', 'Canada');
INSERT INTO dbo.Countries VALUES('IT', 'Italy');`

