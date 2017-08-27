An object marked with this attribute is allowed to be used by the DbAutoFillHelper to automatically fill either a DbCommand's parameters or fill itself from a IDataReader. 
The attributes works just like a CSS selector: the attribute on the children have priority on the parents. It does mean you can decide what fields/properties get filled or not. Available options:
* **Alias** : The column (in case of the filling the object from the DataReader) and parameter names (in case of filling parameter collection from the object).
* **ParameterPrefix** (inherited by child by default) : Prefix of the parameter.
* **ParameterSuffix** (inherited by child by default) : Suffix of the parameter.
* **DbType** : Some types needs to be explicitely specified. For example, DateTime could be either DbType.DateTime or DbType.DateTime2.
* **FillBehavior** (inherited) : Defines the fill mode. FromDB means that the object/property/field can only be filled. ToDB means it can only fill the parameters collection from it. Both allows both behavior.
* **AllowMissing** (false by default) : When true, it won't throw an error if a property is missing from the IDataReader result.