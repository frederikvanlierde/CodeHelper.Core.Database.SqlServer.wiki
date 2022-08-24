## Table of Content
1. **Pre-requisites**
* 1.1 Create Table Countries
* 1.2 Create SP GetByID
* 1.3 Create SP GetListCountries
* 1.4 Create SP CountrySave
* 1.5 Create SP CountryDelete
2. **C# Code**
* 2.1 Code BaseClass (Save)
* 2.2 Code Country Class
* 2.3 Using inside your Code

## 1. Pre-requisites
The following code is the pre-requisites to follow the example.
You are free to skip this part and use the C# code with your own SQL server database, Stored Procedures and Code

The example will showcase how to use CodeHelper.Core.Database.SQLServer to reduce time spent filling up Objects in your code.
The example will reduce the lines of code needed so you can focus on the real stuff

## 1.1 Create Table Countries
Copy and execute the following code inside your SQL Server Database
It will create the Table Country and fill it in with 4 countries

```C#

```SQL
CREATE TABLE [dbo].[Countries](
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
INSERT INTO dbo.Countries VALUES('IT', 'Italy');
```
## 1.1 Create Table Countries
Copy and execute the following code inside your SQL Server Database
It will create the Table Country and fill it in with 4 countries

```SQL
CREATE TABLE [dbo].[Countries](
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
INSERT INTO dbo.Countries VALUES('IT', 'Italy');
```

## 1.2 Create Stored Procedure CountryGetById
The stored procedure will return the Country Info

```SQL
-- =============================================
-- Get the country information for the given ID
-- =============================================
CREATE PROCEDURE [dbo].[CountryGetById]
	@CountryID as nchar(2)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	SELECT dbo.Countries.ID as CountryID,
		dbo.Countries.[Name] as CountryName
	FROM Countries (NOLOCK)
	WHERE dbo.Countries.ID = @CountryID;
END
```

## 1.3 Create Stored Procedure CountriesGetList
The stored procedure will return the list of available countries

```SQL
-- =============================================
-- Returns the list of available countries
-- =============================================
ALTER PROCEDURE [dbo].[CountriesGetList]
AS
BEGIN
	SET NOCOUNT ON;
	SELECT dbo.Countries.ID as CountryID,
		dbo.Countries.[Name] as CountryName
	FROM dbo.Countries (NOLOCK)
	ORDER BY dbo.Countries.[Name] Desc;
END
```

## 1.4 Create Stored Procedure CountrySave
The stored procedure will insert ot update the country information

```SQL
-- =============================================
-- Insert or Updates the country information
-- =============================================
CREATE PROCEDURE [dbo].[CountrySave]
	@CountryID as nchar(2),
	@CountryName as nvarchar(50)
AS
BEGIN
	SET NOCOUNT ON;

	IF EXISTS(SELECT 1 FROM dbo.Countries WHERE dbo.Countries.ID = @CountryID)
	BEGIN	
		UPDATE dbo.Countries 
		SET dbo.Countries.[Name] = @CountryName
		WHERE dbo.Countries.ID = @CountryID;
	END
	ELSE
	BEGIN
		INSERT INTO dbo.Countries (ID, [Name])
		VALUES (@CountryID, @CountryName);
	END
END
```
## 1.5 Create Stored Procedure CountryDelete
The stored procedure will delete the data in the database, based on the DBField.Iskey Fields

```SQL
-- =============================================
-- Deleted the country information
-- =============================================
CREATE PROCEDURE [dbo].[CountryDelete]
	@CountryID as nchar(2)
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;

	DELETE FROM dbo.Countries WHERE dbo.Countries.ID = @CountryID;
END

```

## 2. C# Code
The following code will showcase how easy you can link database fields to any of your classes

## 1.1 Create The Base Class
The base class will make it easy to reduce code when you have many classes to link.
The base class will contain the Save function.

```C#
using CodeHelper.Core.Database.SqlServer;

public class BaseClass
    {
        #region Properties
        public static string DBConnString { get { return Environment.GetEnvironmentVariable("DbConnString"); } }
        #endregion

        #region Public Methods
        public virtual void Save()
        {
            Database.Save(this, DBConnString);            
        }
        public virtual void Delete()
        {
            Database.Delete(this, DBConnString);            
        }

        #endregion        
    }
```

## 2.2 Create the Country Class
The country class will contain the properties, constructors and the Static Method
As you can see, the code is very straightforward

The most important thing to add is the **DBField** attribute to your fields and the **DBInfo** attribute to your class

**DBInfo Attribute**: Add your Save Stored Procedure
**DBField Attribute**: Add the name you will use in all your Stored Procedures that represents your field

The following reduced code will Save the country information, let you return a list of countries and Get the country information later in your code

```C#
using CodeHelper.Core.Database.Attributes;
using CodeHelper.Core.Database.SqlServer;
using System.Collections.Generic;
using System.Linq;

namespace CodeHelperExamples
{
    [DBInfo("dbo.CountrySave","","dbo.CountryDelete")]
    public class Country : BaseClass
    {
        #region Properties
        [DBField("CountryID",true,true)]  public string ID { get; set; } = "";
        [DBField("CountryName")]          public string Name { get; set; } = "";
        #endregion

        #region Constructors
        public Country(){}

        public Country(string countryID) {
            Database.GetData(this, DBConnString, "dbo.CountryGetByID", new object[] { "CountryID", countryID });
        }
        #endregion

        #region static Public Methods
        public static List<Country> GetList() {
            return Database.GetList(typeof(Country), DBConnString, "[dbo].[CountriesGetList]", null).Cast<Country>().ToList();
        }
        #endregion
    }
}
```

**You are ready to use the classes**  Just make sure the **DBField** and used in the Stored Procedures [SELECT databasesfield AS **DBfield_ **.....]

**DBInfo** accepts Save Stored Procedure, the return field the Save Stored Procedure and the Delete Stored Procedure
**DBField** accepts the Column Name used in the Stored Procedures, if yes or no the field has to be used in the Save Function and if the field is a Key Field or not (used with the Delete Function)
