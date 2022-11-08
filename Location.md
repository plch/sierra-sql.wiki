## Find Stat Group Info by Branch Names

```sql
select 
bn."name" as branch_name,
sgn."name" as stat_group_name,
sg.code_num, 
location_code 
from 
sierra_view.statistic_group sg 
join sierra_view.statistic_group_name sgn on sgn.statistic_group_id = sg.id 
join sierra_view."location" as l on l.code = sg.location_code 
join sierra_view.branch b on b.code_num = l.branch_code_num 
join sierra_view.branch_name as bn on bn.branch_id = b.id  
where bn."name" in ('Hyde Park', 'Walnut Hills')
order by 1
````