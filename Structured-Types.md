## Structured Type
* [Creating a Structured Type](https://github.com/VircomOpenSource/DbAutoFill/wiki/Custom-Structured-Type#creating-a-structured-type)
* [Other Database Structured Type](https://github.com/VircomOpenSource/DbAutoFill/wiki/Custom-Structured-Type#other-databases)

Structured types are types that does not fit basic sql types, such as arrays (MSSQL) or tables. In the .NET world, it would typically be DataTable or List. In fact, a set is a structured type.  
  
The library allows the implementation of your custom structured type for a given database. Note that, to support a structured type, **you might need to implement it in your database as well.**

### Creating a Structured Type
#### SQL Side (SQL Server Example)
A structured type must match a type on your database.   
Therefore, you'll need to have already or create it. Here's a table type in SQL Server for a Structured Human.
```
CREATE TYPE [myschema].[StructuredHuman] AS TABLE 
(
	[FirstName] NVARCHAR(64),
	[LastName] NVARCHAR(260)
);
```
#### .NET Side (C# Example)
On the .NET side, you'll need two (2) entities. The first one is the tuple (or record). In our example, it'd be a StructuredHuman: 
```
public class StructuredHuman
{
    public string FirstName;
    public string LastName;
}
```
  
Once your basic tuple is implemented, you'll need to implement the structured type itself. You'll need to override **FromSerializedString** and **GetEnumerator** to implement your custom type, where **FromSerializedString** is responsible of filling your structured type with data coming from the database serialized as string and **GetEnumator** is responsible to enumerate the DbRecords to save the object in the database.
```
public class StructuredHumanList : SqlStructuredType<StructuredHuman> 
{
    public override void FromSerializedString(string serialized)
    {
        if (string.IsNullOrWhiteSpace(serialized))
            return;
        string[] values = serialized.Split(';');
        foreach(string value in values)
        {
            // Unserialize and stock human.
            StructuredHuman obj = new StructuredHuman();
            string[] elements = value.Split('|'):
            obj.FirstName= elements[0];
            obj.LastName= elements[1];

            Add(obj);
        }
    }

    public override IEnumerator<SqlDataRecord> GetEnumerator()
    {
        // Note that you should NOT cache the SqlMedaData and records.
        foreach (StructuredHuman human in Records)
        {
            // Note that the first parameter is the column as it appears in your database type.
            // Unfortunately, SqlMetaData requires a length on NVarchar types.
            SqlMetaData mdFirstName= new SqlMetaData("FirstName", SqlDbType.NVarchar, 120);
            SqlMetaData mdLastName= new SqlMetaData("LastName", SqlDbType.NVarchar, 120);

            // Now you need to create a record.
            SqlDataRecord record = new SqlDataRecord(mdFirstName, mdLastName);
            record.SetSqlString(0, new SqlString(human.FirstName));
            record.SetSqlString(1, new SqlString(human.LastName));

            yield return record;
        }
    }
} 
```
Once it's done, you have your Structured Type. You can use it like any other property with the DbAutoFill, like below: 

```
[DbAutoFill]
public class MyObject 
{
    public int MyRandomProperty { get; set; }
    public StructuredHumanList { get; set; } // From here, DbAutoFill will take care of feeding and obtaining data.
}
```

## Other Databases
In case of other database, you'll need to derive from DbStructuredType.   
See how with the [SqlStructuredType source code](https://github.com/VircomOpenSource/DbAutoFill/blob/master/Types/SqlStructuredType.cs) (MSSQL).