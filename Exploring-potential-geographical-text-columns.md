## Search pattern

[keywords](https://github.com/serratus-bio/biosample-sql/blob/509331fdac971330ddbe0a6c6ac27566cd511cd1/src/worker/biosample_parse_config.py#L28):

```py
potential_geo_text_keywords = {'location', 'geogra', 'geoloc', 'geo_loc'}
```

Searching under [`harmonized_name`, `attribute_name`](https://github.com/serratus-bio/biosample-sql/blob/509331fdac971330ddbe0a6c6ac27566cd511cd1/src/worker/biosample.py#L21-L24).

## Results

```sql
select count(*), cardinality(keys), keys
from (
	select array(select jsonb_object_keys(geo_text)) as keys
	from biosample3
) as subquery
group by keys
order by count(*) desc
```

## Search pattern

[keywords](https://github.com/serratus-bio/biosample-sql/blob/509331fdac971330ddbe0a6c6ac27566cd511cd1/src/worker/biosample_parse_config.py#L28):

```py
potential_geo_text_keywords = {'location', 'geogra', 'geoloc', 'geo_loc'}
```

Searching under [`harmonized_name`, `attribute_name`](https://github.com/serratus-bio/biosample-sql/blob/509331fdac971330ddbe0a6c6ac27566cd511cd1/src/worker/biosample.py#L21-L24).

## Results

```sql
select count(*), cardinality(keys), keys
from (
	select array(select jsonb_object_keys(geo_text)) as keys
	from biosample3
) as subquery
group by keys
order by count(*) desc
```

[results CSV](assets/geo_text_search.csv)
