## Stored Procedure Mapper
The mapper is a quick utility to map .NET functions' name to a database's stored procedures. So if the function called is `CreateUser`, it will automatically look for the stored procedure `CreateUser`.  
  
This allows **easy refactoring** and **easy maintenance**. Since it is based on `DbAutoFill`, the use becomes ridiculously **few lines of codes** and in **lower potential bugs**. 

### Example 
```
public DbResponse<ReturnType> MyStoredProcedureName(InputType model)
{
    SqlCommandHelper _objDbHelper = new  SqlCommandHelper(connectionString, "my_schema");
    return _objDbHelper.ExecuteDbProcedureNamedAsCallerName<InputType, ReturnType>(model);
}
```
In this example, the stored procedure "MyStoredProcedureName" will be called on the database. The usefulness of this resides in the fact it allows easy **refactoring** and easier interfacing with the database, all while allowing a stricter type check.
  
It is **required** that `model` possesses a `[DbAutoFill]` attribute for this to works.