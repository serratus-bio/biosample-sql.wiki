### number of biosamples: 16,452,587

```
$ curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/einfo.fcgi?db=biosample" 
...
	<DbName>biosample</DbName>
	<DbBuild>Build210216-1946m.1</DbBuild>
	<Count>16452587</Count>
	<LastUpdate>2021/02/16 23:12</LastUpdate>
```

### potential coverage after geocoding: 0.31154606946983546618

```sql
select x.count::decimal/y.count
from (
    select count(*) from biosample5
    where not (geo_coord_extracted is null and geo_text_extracted is null)
) x
join (
    select count(*) from biosample5
) y on 1=1
```

### biosamples to be geocoded: 2,490,233

```sql
select count(*) from biosample5
where geo_coord_extracted is null and geo_text_extracted is not null
```

### size of text domain to be geocoded: 49,578

```sql
select count(distinct geo_text_extracted) from biosample2
```