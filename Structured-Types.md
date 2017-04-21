## Structured Type
* [Creating a Structured Type](https://github.com/VircomOpenSource/DbAutoFill/wiki/Custom-Structured-Type#creating-a-structured-type)
* [Other Database Structured Type](https://github.com/VircomOpenSource/DbAutoFill/wiki/Custom-Structured-Type#other-databases)

Structured types are types that does not fit basic sql types, such as arrays (MSSQL) or tables. 
You need to override FromSerializedString and GetEnumerator to implement your custom type. 
### Creating a Structured Type
```
public class MyStructuredType : SqlStructuredType<MyObject> 
{
    public override void FromSerializedString(string serialized)
    {
        if (string.IsNullOrWhiteSpace(serialized))
            return;
        string[] values = serialized.Split(';');
        foreach(string value in values)
        {
            MyObject obj = new MyObject();
            string[] elements = value.Split('|'):
            obj.Property = elements[0];
            obj.SecondProperty = elements[1];
            obj.ThirdProperty = elements[2]; 
            // ...
            Add(obj);
        }
    }

    public override IEnumerator<SqlDataRecord> GetEnumerator()
    {
        foreach (MyObject value in Records)
        {
            SqlMetaData mdProperty = new SqlMetaData("PropertyColumnName", SqlDbType.NVarchar, 120);
            SqlMetaData mdSecondProperty = new SqlMetaData("SecondPropertyColumnName", SqlDbType.NVarchar, 120);
            SqlMetaData mdThirdProperty = new SqlMetaData("ThirdPropertyColumnName", SqlDbType.NVarchar, 120); 
            // ... 
            SqlDataRecord record = new SqlDataRecord(mdProperty, mdSecondProperty, mdThirdProperty);
            record.SetSqlString(0, new SqlString(value.Property));
            record.SetSqlString(1, new SqlString(value.SecondProperty));
            record.SetSqlString(2, new SqlString(value.ThirdProperty)); 
            // ... 
            yield return record;
        }
    }
} 
```

## Other Databases
In case of other database, you'll need to derive from DbStructuredType.   
See how with the [SqlStructuredType source code](https://github.com/VircomOpenSource/DbAutoFill/blob/master/Types/SqlStructuredType.cs) (MSSQL).