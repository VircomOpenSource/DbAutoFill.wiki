## Stored Procedure Mapper
The stored procedure mapper maps the caller function's name to an equivalent stored procedure name on the database. 

### Example 
```
public DbResponse<ReturnType> MyStoredProcedureName(InputType model)
{
    SqlCommandHelper _objDbHelper = new  SqlCommandHelper(connectionString, "my_schema");
    return _objDbHelper.ExecuteDbProcedureNamedAsCallerName<InputType, ReturnType>(model);
}
```
In this example, the stored procedure "MyStoredProcedureName" will be called on the database. The usefulness of this resides in the fact it allows easy **refactoring** and easier interfacing with the database, all while allowing a stricter type check.