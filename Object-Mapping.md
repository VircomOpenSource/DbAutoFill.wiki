## Object Mapping
Mapping objects is the basis of DbAutoFill. The concept is pretty straightforward. For an object, define how its members are to be bound in an SQL query.

### Default Mapping (Minimal Mapping)
The example below maps an object used for an database transaction. With default settings, it means that:
* When sent as an input object for a query sent to the database, there will be a parameter named `MyProperty` with the value corresponding to the object current `MyProperty`'s value.
* When receiving data from a database query, a `MyClass` object will be instanciated for **each row returned** and `MyProperty` will hold value corresponding to the current dataset's row column that is named `MyProperty`.
```
// C# class
[DbAutoFill]
public class MyClass 
{
    public int MyProperty { get; set; }
}
```

## Advanced Mapping
For an advanced use, additionnal settings are available:
```
// C# Class 
[DbAutoFill(ParameterPrefix = "@p_")]
public class MyComplexClass
{
    [DbAutoFill(FillBehavior = FillBehavior.FromDB)]
    public int Id { get; set; } 

    public MyStructuredType MyStructuredObj { get; set; } // extends SqlStructuredType

    [DbAutoFill(DbType = DbType.DateTime2)]
    public DateTime NewFormatDateTime { get; set; } 

    [DbAutoFill(Alias = "DifferentColumnName")]
    public int ValueWithDifferentSqlName { get; set; }
} 
```
Indeed, you can define the `FillBehavior`:
* `FillBehavior.FromDB` means that the object will only receive from query results (won't send its data in the query sent to database). 
* `FillBehavior.ToDB` means that the object will only send its data to the database, but won't fill it from the result sent by the database.
* `FillBehavior.Both` (default) means that the object will receive from and send to the database.
* `FillBehavior.None` means that the object will get totally ignored by DbAutoFill. 
  
You can also define its `DbType` manually.
  
You can choose a different alias to map to with `Alias`option. 
  
You can allow missing values (e.g. nullable) if you are not guaranteed to receive the data from the database. This can be done by setting `AllowMissing` to true.
  
### Parameters Prefixes and Suffixes
Some coding conventions in the database world (e.g. SQL world) will require parameters to have a prefix and / or a suffix. Without modifying the name of the property and modifying the columns' names returned from a query, you can support this functionnality (useful for stored procedures). It is achieved by adding `ParameterPrefix` and / or `ParameterSuffix`.

e.g. 
```
[DbAutoFill(ParameterPrefix = "@p_")]
public class MyTransactionObject 
{
    [DbAutoFill(ParameterSuffix = "_OUT")]
    public int Id { get; set; }
    public string Name { get; set; }
}
```
