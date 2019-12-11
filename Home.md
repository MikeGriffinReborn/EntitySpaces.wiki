I am proposing making EntitySpaces a much more fluent API. See what you think about this ...

## Current Way

```csharp
EmployeesQuery q = new EmployeesQuery("e");
q.Select(q.EmployeeID, q.LastName).OrderBy(q.LastName.Descending).es.Top(20);

EmployeesCollection coll = new EmployeesCollection();
if(coll.Load(q))
{
    // Then it was loaded
}
```

## Additional New Way

```csharp
EmployeesCollection coll = new EmployeesQuery("e", out var q)
    .Select(q.EmployeeID, q.LastName).OrderBy(q.LastName.Descending).es.Top(20)
    .LoadCollection();

if(coll.Count > 0)
{
    // Then it was loaded
}
```



