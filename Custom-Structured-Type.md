## Structured Type
Structured types are types that does not fit basic sql types, such as arrays (MSSQL) or tables. 
You need to override FromSerializedString and GetEnumerator to implement your custom type. 
### Example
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
            SqlMetaData mdProperty = new SqlMetaData("Property", SqlDbType.NVarchar, 120);
            SqlMetaData mdSecondProperty = new SqlMetaData("SecondProperty", SqlDbType.NVarchar, 120);
            SqlMetaData mdThirdProperty = new SqlMetaData("ThirdProperty", SqlDbType.NVarchar, 120); 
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
In case of other database, you'll need to derive from DbStructuredType. See how with the SqlStructuredType source code (MSSQL).