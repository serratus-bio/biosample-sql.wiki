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

|count|cardinality|keys|
|---|---|---|
|10800153                                                 |0          |[]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|4354430                                                  |1          |["geo_loc_name"]                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|506631                                                   |3          |["geo_loc_name","geographic location (latitude)","geographic location (longitude)"]                                                                                                                                                                                                                                                                                                                                                                                               |
|266751                                                   |2          |["geo_loc_name","geographic location (region and locality)"]                                                                                                                                                                                                                                                                                                                                                                                                                      |
|122121                                                   |2          |["geo_loc_name","physical_specimen_location"]                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|39069                                                    |5          |["geo_loc_name","geographic location (depth)","geographic location (latitude)","geographic location (elevation)","geographic location (longitude)"]                                                                                                                                                                                                                                                                                                                               |
|27052                                                    |4          |["geo_loc_name","geographic location (depth)","geographic location (latitude)","geographic location (longitude)"]                                                                                                                                                                                                                                                                                                                                                                 |
|22157                                                    |4          |["geo_loc_name","geographic location (latitude)","geographic location (longitude)","geographic location (region and locality)"]                                                                                                                                                                                                                                                                                                                                                   |
|22025                                                    |1          |["birth_location"]                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|16192                                                    |3          |["geo_loc_name","exercise_location","physical_specimen_location"]                                                                                                                                                                                                                                                                                                                                                                                                                 |
