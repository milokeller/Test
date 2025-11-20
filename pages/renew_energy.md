# Renew Energy Portfolio

```sql renew_energy
select * from my_data."Renew Output"
```

<ScatterPlot 
    data={renew_energy} 
    x=total_gross_project_cost 
    y=payback_period 
    title="Project Cost vs Payback Period"
/>

<DataTable data={renew_energy} />
