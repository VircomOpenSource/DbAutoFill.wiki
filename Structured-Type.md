## Structured Type
* [Adding Vendor Support (Other Databases)](https://github.com/VircomOpenSource/DbAutoFill/wiki/Structured-Type/_edit#adding-vendor-support)
* [Creating a Structured Type](https://github.com/VircomOpenSource/DbAutoFill/wiki/Structured-Type#creating-a-structured-type)


A structured type is a type that is too complex to be automatically recognized by the ADO.NET framework. Such types are typically:
* `List<>`
* `T[]`
* `MyCustomObject`
  
To permit the usage of these, you'll need to wrap them in a structure. DbAutoFill allows extending receiving types through the inheritance of a DbStructuredType child. 

### Adding Vendor Support
If you're not using MSSQL, you will need to implement a `DbStructuredType` to define how to add a parameter to the and what kind of `DataRecord` you'll be using (according to your driver / adapter). 
To achieve so, look how `SqlStructuredType<T>` is achieved (MSSQL):
```
    /// <summary>
    /// SqlStructuredType for MSSQL
    /// </summary>
    /// <typeparam name="TData">Inner CLR datatype</typeparam>
    public abstract class SqlStructuredType<TData> : DbStructuredType<TData, SqlDataRecord>
    {
        public override void SetParameterValue(IDbDataParameter parameter)
        {
            if (parameter == null)
                throw new ArgumentNullException("parameter");

            if (!(parameter is SqlParameter))
                throw new ArgumentException("Parameter must be of SqlParameter type for SqlStructuredType.", "parameter");

            SqlParameter p = parameter as SqlParameter;

            p.Value = this;
            p.SqlDbType = SqlDbType.Structured;
        }
}
```
### Implementing a Structured Type
#### On The Database (MSSQL)
A structured type might need to be mapped on the database (depending how data is communicated). If you're not serializing through strings, but using the "native" approach, you might need to define the type in your database. On MSSQL, this approach requires to create a custom type within your schema / database. Typically, your type would correspond to a table-type. Below is an example of a MSSQL custom type, implementing the StructuredHuman type.
```
CREATE TYPE [myschema].[StructuredHuman] AS TABLE 
(
	[FirstName] NVARCHAR(64),
	[LastName] NVARCHAR(260)
);
```
#### In The .NET Code
On the .NET side, you'll need two (2) entities. The first one is the tuple (or record). It needs to correspond exactly to the type definition (fields type and name). For a `StructuredHuman`, you'd have the class below:
```
// Code: C#
public class StructuredHuman
{
    public string FirstName;
    public string LastName;
}
```
  
Once your basic tuple is implemented, you'll need to implement the structured type itself, which is usually a set of tuples. You'll need to implement:
* **FromSerializedString** : Defines how the collection is filled from a serialized set as string. Not mandatory if you're never pulling data from the database. 
* **GetEnumerator** : Required to get the elements encoded as proper data records (e.g. For MSSQL, it'd be `SqlDataRecord`).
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