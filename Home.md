These changes are about a week away, going to be extremely powerful. This is actual working code ...

## Over methods coming 

```csharp
OrdersQuery q = new OrdersQuery("q");
q.Select
(
    q.Over.RowNumber().OrderBy(q.EmployeeID.Descending).As("RNUM1"),
    q.Over.RowNumber().PartitionBy(q.Freight.Sum() * 10).OrderBy(q.EmployeeID.Descending).As("RNUM2"),
    q.Over.Rank().OrderBy(q.EmployeeID.Descending).As("RNUM3"),
    q.Over.DenseRank().OrderBy(q.EmployeeID.Descending).As("RNUM4"),
    q.Over.Ntile(4).OrderBy(q.EmployeeID.Descending).As("RNUM5"),
    q.Over.Sum(q.Freight).PartitionBy(q.EmployeeID).OrderBy(q.EmployeeID.Descending).As("RNUM6")
);
q.GroupBy(q.EmployeeID, q.Freight);

OrdersCollection coll = new OrdersCollection();
if (coll.Load(q))
{


}
```

## SQL Generated

```sql
SELECT
    ROW_NUMBER() OVER(ORDER BY q.[EmployeeID] DESC) AS RNUM1,
    ROW_NUMBER() OVER(PARTITION BY (SUM(q.[Freight]) * 10) ORDER BY q.[EmployeeID] DESC) AS RNUM2,
    RANK() OVER(ORDER BY q.[EmployeeID] DESC) AS RNUM3,
    DENSE_RANK() OVER(ORDER BY q.[EmployeeID] DESC) AS RNUM4,
    NTILE(4) OVER(ORDER BY q.[EmployeeID] DESC) AS RNUM5,
    SUM (q.[Freight]) OVER(PARTITION BY q.[EmployeeID] ORDER BY q.[EmployeeID] DESC) AS RNUM6 
FROM [Orders] q 
GROUP BY q.[EmployeeID], q.[Freight] 
```
