## Basic Binding
Bind a class and map its members automatically. 
```
// C# class
[DbAutoFill]
public class MyClass 
{
    public int MyProperty { get; set; }
}
```

## Advanced Binding 
Additionnal settings can be specified. 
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
} 
```
