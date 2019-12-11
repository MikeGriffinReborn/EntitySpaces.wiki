Syntax enhancement proposal.

```csharp
EmployeesQuery q = new EmployeesQuery("e");
q.Select(q.EmployeeID, q.LastName).OrderBy(q.LastName.Descending).es.Top(20);

EmployeesCollection coll = new EmployeesCollection();
if(coll.Load(q))
{
    // Then it was loaded
}
```
