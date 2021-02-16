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

<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">count</th>
<th title="Field #2">cardinality</th>
<th title="Field #3">keys</th>
</tr></thead>
<tbody><tr>
<td align="right">10800153</td>
<td align="right">0</td>
<td>[]</td>
</tr>
<tr>
<td align="right">4354430</td>
<td align="right">1</td>
<td>[&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">506631</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">266751</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">122121</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">39069</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">27052</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">22157</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">22025</td>
<td align="right">1</td>
<td>[&quot;birth_location&quot;]</td>
</tr>
<tr>
<td align="right">16192</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
</tbody></table>