This class contains the methods to properly fill your object form a datareader or the DbCommand parameter collections from the object members. 

* AddParameterWithValue : Adds support to single value to be added. 
* AddParametersFromObjectMembers : Adds parameters to the IDbCommand from the object class definition and values, unless specified otherwise. Requires [DbAutoFill] attribute on the class. 
* FillObjectFromDataReader : Set the members values from the datareader with corresponding column name. 
```
//...
using(IDbCommand command = new SqlCommand(connString))
{
    command.Text = ...;

    // Add parameters to command from object members (public fields or properties). 
    DbAutoFillHelper.AddParametersFromObjectMembers(myInputObject); 

    // Execute statement.
    IDataReader dr = command.ExecuteReader();

    List<MyResultObjectType> lstResults = new List<MyResultObjectType>();

    while(dr.Read())
    {
        MyResultObjectType obj = new MyResultObjectType();

        // Fills the object properties and fields matching the column names. 
        DbAutoFill.FillObjectFromDataReader(obj, dr);
        lstResults.Add(obj);
    }
}
// ...
```