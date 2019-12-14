I am making EntitySpaces a much more fluent API. See what you think about this. These changes are coming on the next check-in 

## Easy way to load an Entity

```csharp
Employees emp = new EmployeesQuery("e", out var q)
    .Select(q.EmployeeID, q.FirstName, q.LastName)
    .Where(q.EmployeeID == 5)
    .ToEntity<Employees>();
```

## Easy way to load a collection

```csharp
EmployeesCollection coll = new EmployeesQuery("e", out var q)
    .Select(q.EmployeeID, q.FirstName, q.LastName)
    .ToCollection<EmployeesCollection>();
```
