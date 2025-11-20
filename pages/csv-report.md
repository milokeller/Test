# CSV Data Report

```sql orders_by_category
select category, sum(value) as total_value
from my_data.data
group by category
```

<BarChart 
    data={orders_by_category}
    x=category
    y=total_value
/>

## Raw Data

```sql all_data
select * from my_data.data
```

<DataTable data={all_data} />
