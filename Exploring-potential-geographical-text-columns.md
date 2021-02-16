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
<tr>
<td align="right">15280</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">11224</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;birth_location&quot;]</td>
</tr>
<tr>
<td align="right">10184</td>
<td align="right">1</td>
<td>[&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">8024</td>
<td align="right">1</td>
<td>[&quot;location&quot;]</td>
</tr>
<tr>
<td align="right">6263</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">5144</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">5091</td>
<td align="right">2</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">4799</td>
<td align="right">1</td>
<td>[&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">4625</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Garden_location&quot;]</td>
</tr>
<tr>
<td align="right">4433</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;transect_location&quot;]</td>
</tr>
<tr>
<td align="right">4055</td>
<td align="right">1</td>
<td>[&quot;sample storage, location&quot;]</td>
</tr>
<tr>
<td align="right">3476</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;movetocurrentlocation&quot;]</td>
</tr>
<tr>
<td align="right">3098</td>
<td align="right">1</td>
<td>[&quot;sample_location&quot;]</td>
</tr>
<tr>
<td align="right">3019</td>
<td align="right">3</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">2846</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_location&quot;]</td>
</tr>
<tr>
<td align="right">2742</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;exercise location&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">2693</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;host_location_sampled&quot;]</td>
</tr>
<tr>
<td align="right">2652</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">2566</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">2498</td>
<td align="right">1</td>
<td>[&quot;anatomical location&quot;]</td>
</tr>
<tr>
<td align="right">2305</td>
<td align="right">4</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;physical_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">2196</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;platelocation&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1830</td>
<td align="right">2</td>
<td>[&quot;sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1728</td>
<td align="right">1</td>
<td>[&quot;Birth location accuracy&quot;]</td>
</tr>
<tr>
<td align="right">1643</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;biopsy_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1630</td>
<td align="right">2</td>
<td>[&quot;sd_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1536</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_sampled&quot;]</td>
</tr>
<tr>
<td align="right">1530</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">1487</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;na_plate_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1410</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Plate location (well #) required if samples will be provided in a plate.&quot;]</td>
</tr>
<tr>
<td align="right">1388</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;state_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1369</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;cage_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1337</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;wild_donor_collection_location&quot;]</td>
</tr>
<tr>
<td align="right">1294</td>
<td align="right">4</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">1236</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;exercise_location&quot;]</td>
</tr>
<tr>
<td align="right">1232</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_sampling&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1074</td>
<td align="right">1</td>
<td>[&quot;sampling_location&quot;]</td>
</tr>
<tr>
<td align="right">1041</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">967</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;Geographic location (latitude)&quot;,&quot;Geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">937</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_experiment&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">896</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">884</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_location&quot;]</td>
</tr>
<tr>
<td align="right">778</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sampling location&quot;]</td>
</tr>
<tr>
<td align="right">772</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;well_location&quot;,&quot;physical_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">734</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;collection_location&quot;]</td>
</tr>
<tr>
<td align="right">708</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">688</td>
<td align="right">7</td>
<td>[&quot;geo_loc_name&quot;,&quot;full_location&quot;,&quot;shelf_location&quot;,&quot;geographic_area&quot;,&quot;physical_sample_location&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">680</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;stool_dna_location&quot;,&quot;stool_in_pbs_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">645</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;plate_location&quot;]</td>
</tr>
<tr>
<td align="right">604</td>
<td align="right">1</td>
<td>[&quot;collection_location&quot;]</td>
</tr>
<tr>
<td align="right">587</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (latitude)*&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (longitude)*&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">580</td>
<td align="right">1</td>
<td>[&quot;biopsy location&quot;]</td>
</tr>
<tr>
<td align="right">564</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;sampled_location&quot;,&quot;location_plus_phase&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">555</td>
<td align="right">2</td>
<td>[&quot;ID_location&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">550</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;site.transect location(m)&quot;]</td>
</tr>
<tr>
<td align="right">539</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;name/location&quot;]</td>
</tr>
<tr>
<td align="right">529</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">522</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">522</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;site_location&quot;]</td>
</tr>
<tr>
<td align="right">504</td>
<td align="right">2</td>
<td>[&quot;sequencing_location&quot;,&quot;library_preparation_location&quot;]</td>
</tr>
<tr>
<td align="right">490</td>
<td align="right">1</td>
<td>[&quot;Body location&quot;]</td>
</tr>
<tr>
<td align="right">433</td>
<td align="right">1</td>
<td>[&quot;exercise_location&quot;]</td>
</tr>
<tr>
<td align="right">416</td>
<td align="right">1</td>
<td>[&quot;geography&quot;]</td>
</tr>
<tr>
<td align="right">413</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;cutting_location&quot;]</td>
</tr>
<tr>
<td align="right">400</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographical_region&quot;]</td>
</tr>
<tr>
<td align="right">380</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_text&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">377</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Ulcer_location&quot;]</td>
</tr>
<tr>
<td align="right">360</td>
<td align="right">4</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;physical location&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">357</td>
<td align="right">1</td>
<td>[&quot;machine location&quot;]</td>
</tr>
<tr>
<td align="right">346</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;well location&quot;,&quot;physical location&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">341</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_code&quot;]</td>
</tr>
<tr>
<td align="right">338</td>
<td align="right">1</td>
<td>[&quot;geographic location (country and/or sea&quot;]</td>
</tr>
<tr>
<td align="right">337</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sequencing_location&quot;]</td>
</tr>
<tr>
<td align="right">333</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;locationRemarks&quot;]</td>
</tr>
<tr>
<td align="right">322</td>
<td align="right">6</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">319</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;extraction_location&quot;,&quot;sequencing_location&quot;]</td>
</tr>
<tr>
<td align="right">316</td>
<td align="right">1</td>
<td>[&quot;exact location&quot;]</td>
</tr>
<tr>
<td align="right">311</td>
<td align="right">3</td>
<td>[&quot;disease_location&quot;,&quot;exercise_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">302</td>
<td align="right">1</td>
<td>[&quot;galk location&quot;]</td>
</tr>
<tr>
<td align="right">300</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_location_1&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">294</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;specific_location&quot;,&quot;specific_location_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">273</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;barcode_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">270</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;general_location&quot;]</td>
</tr>
<tr>
<td align="right">268</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_desc&quot;,&quot;jpl_location_area&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">268</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;]</td>
</tr>
<tr>
<td align="right">267</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_name&quot;]</td>
</tr>
<tr>
<td align="right">264</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;facility_or_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">261</td>
<td align="right">1</td>
<td>[&quot;mll translocation&quot;]</td>
</tr>
<tr>
<td align="right">261</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_in_microcosm&quot;]</td>
</tr>
<tr>
<td align="right">255</td>
<td align="right">2</td>
<td>[&quot;location_sample_id&quot;,&quot;birth_location_population&quot;]</td>
</tr>
<tr>
<td align="right">251</td>
<td align="right">3</td>
<td>[&quot;cd_location&quot;,&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">248</td>
<td align="right">1</td>
<td>[&quot;body weight before allocation&quot;]</td>
</tr>
<tr>
<td align="right">241</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name,sample_title,bioproject_accession,organism,host,isolation_source,collection_date,geo_loc_name,lat_lon&quot;]</td>
</tr>
<tr>
<td align="right">239</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;\&quot;geographic location (country and/or sea,region)\&quot;&quot;]</td>
</tr>
<tr>
<td align="right">236</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;moved to current location at age:&quot;,&quot;moved to current location (years ago):&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">234</td>
<td align="right">1</td>
<td>[&quot;tumor location&quot;]</td>
</tr>
<tr>
<td align="right">234</td>
<td align="right">1</td>
<td>[&quot;geographical_origin&quot;]</td>
</tr>
<tr>
<td align="right">230</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;study_location&quot;]</td>
</tr>
<tr>
<td align="right">226</td>
<td align="right">1</td>
<td>[&quot;tonotopic location&quot;]</td>
</tr>
<tr>
<td align="right">220</td>
<td align="right">7</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">220</td>
<td align="right">2</td>
<td>[&quot;sampling_location_region&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">213</td>
<td align="right">4</td>
<td>[&quot;location&quot;,&quot;geography&quot;,&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">212</td>
<td align="right">1</td>
<td>[&quot;chromosomal translocation&quot;]</td>
</tr>
<tr>
<td align="right">212</td>
<td align="right">1</td>
<td>[&quot;geo_loc&quot;]</td>
</tr>
<tr>
<td align="right">210</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;field_location_id&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">204</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location in column&quot;]</td>
</tr>
<tr>
<td align="right">199</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;gcms_run_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">197</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Sample_location&quot;]</td>
</tr>
<tr>
<td align="right">197</td>
<td align="right">1</td>
<td>[&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">196</td>
<td align="right">1</td>
<td>[&quot;Colon location&quot;]</td>
</tr>
<tr>
<td align="right">190</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geolocation name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">190</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (locality area)&quot;]</td>
</tr>
<tr>
<td align="right">190</td>
<td align="right">2</td>
<td>[&quot;location&quot;,&quot;biopsy location&quot;]</td>
</tr>
<tr>
<td align="right">189</td>
<td align="right">1</td>
<td>[&quot;geographic_location_region_and_locality&quot;]</td>
</tr>
<tr>
<td align="right">188</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;specific_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">185</td>
<td align="right">1</td>
<td>[&quot;location in epididymis&quot;]</td>
</tr>
<tr>
<td align="right">183</td>
<td align="right">2</td>
<td>[&quot;physical_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">181</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;birth_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">180</td>
<td align="right">2</td>
<td>[&quot;birth_location&quot;,&quot;plate_location&quot;]</td>
</tr>
<tr>
<td align="right">179</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geo_loc_name2&quot;]</td>
</tr>
<tr>
<td align="right">176</td>
<td align="right">3</td>
<td>[&quot;birth_location&quot;,&quot;birth location latitude&quot;,&quot;birth location longitude&quot;]</td>
</tr>
<tr>
<td align="right">175</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">174</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;location details&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">173</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Sample_location_in_relation_to_plant_centre&quot;]</td>
</tr>
<tr>
<td align="right">172</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_speciman_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">168</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (province)&quot;]</td>
</tr>
<tr>
<td align="right">167</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">159</td>
<td align="right">1</td>
<td>[&quot;collection location&quot;]</td>
</tr>
<tr>
<td align="right">157</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;site;veg_type;exp;location;plot_Id;unique_plotID;UMGC_sample.id;DNA_sample.id;unique_sampID;treatment;myc_assoc;incubated;sample_type;type;isolate;mel_status;incub_period.days&quot;]</td>
</tr>
<tr>
<td align="right">155</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_stool_in_pbs&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">153</td>
<td align="right">2</td>
<td>[&quot;male_birth_location&quot;,&quot;female_birth_location&quot;]</td>
</tr>
<tr>
<td align="right">150</td>
<td align="right">10</td>
<td>[&quot;sequencing_location&quot;,&quot;library_preparation_location&quot;,&quot;sequencing_location_latitude&quot;,&quot;sequencing_location_longitude&quot;,&quot;sequencing_location_latitude_units&quot;,&quot;sequencing_location_longitude_units&quot;,&quot;library_preparation_location_latitude&quot;,&quot;library_preparation_location_longitude&quot;,&quot;library_preparation_location_latitude_units&quot;,&quot;library_preparation_location_longitude_units&quot;]</td>
</tr>
<tr>
<td align="right">142</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">137</td>
<td align="right">1</td>
<td>[&quot;figure_location&quot;]</td>
</tr>
<tr>
<td align="right">135</td>
<td align="right">1</td>
<td>[&quot;tissue location&quot;]</td>
</tr>
<tr>
<td align="right">133</td>
<td align="right">1</td>
<td>[&quot;location_name&quot;]</td>
</tr>
<tr>
<td align="right">130</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;other_plate_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">128</td>
<td align="right">1</td>
<td>[&quot;location_of_metastasis&quot;]</td>
</tr>
<tr>
<td align="right">126</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (country and-or sea)&quot;]</td>
</tr>
<tr>
<td align="right">125</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">122</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_type&quot;]</td>
</tr>
<tr>
<td align="right">117</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;material_location&quot;]</td>
</tr>
<tr>
<td align="right">117</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Sample-location&quot;]</td>
</tr>
<tr>
<td align="right">114</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;patient_date_location&quot;]</td>
</tr>
<tr>
<td align="right">112</td>
<td align="right">2</td>
<td>[&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">110</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_details&quot;]</td>
</tr>
<tr>
<td align="right">109</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (altitude/elevation)&quot;]</td>
</tr>
<tr>
<td align="right">108</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sampling_location&quot;]</td>
</tr>
<tr>
<td align="right">106</td>
<td align="right">1</td>
<td>[&quot;cell culture well location&quot;]</td>
</tr>
<tr>
<td align="right">106</td>
<td align="right">4</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;location code&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">104</td>
<td align="right">1</td>
<td>[&quot;geo_loc_name_coord&quot;]</td>
</tr>
<tr>
<td align="right">98</td>
<td align="right">1</td>
<td>[&quot;Isolation location&quot;]</td>
</tr>
<tr>
<td align="right">96</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;soil_geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">95</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;gdna_plate_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">95</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;detail_geographic_locality&quot;]</td>
</tr>
<tr>
<td align="right">89</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;Subway_location&quot;,&quot;surface_location&quot;]</td>
</tr>
<tr>
<td align="right">89</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (Pressure dbar)&quot;]</td>
</tr>
<tr>
<td align="right">89</td>
<td align="right">4</td>
<td>[&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;\&quot;geographic location (country and/or sea,region)\&quot;&quot;]</td>
</tr>
<tr>
<td align="right">88</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">88</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;stool_dna_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">86</td>
<td align="right">2</td>
<td>[&quot;sampling location&quot;,&quot;geographical distribution&quot;]</td>
</tr>
<tr>
<td align="right">85</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;travel_locations_list&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">84</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;samplelocation&quot;]</td>
</tr>
<tr>
<td align="right">83</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;relative_location&quot;]</td>
</tr>
<tr>
<td align="right">81</td>
<td align="right">1</td>
<td>[&quot;Tumour_anatomical_location&quot;]</td>
</tr>
<tr>
<td align="right">80</td>
<td align="right">1</td>
<td>[&quot;bait location&quot;]</td>
</tr>
<tr>
<td align="right">78</td>
<td align="right">5</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;location_of_dna_extraction&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">75</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sub-location&quot;]</td>
</tr>
<tr>
<td align="right">75</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">74</td>
<td align="right">1</td>
<td>[&quot;isolation_location&quot;]</td>
</tr>
<tr>
<td align="right">74</td>
<td align="right">1</td>
<td>[&quot;donor geographic location of residence&quot;]</td>
</tr>
<tr>
<td align="right">74</td>
<td align="right">1</td>
<td>[&quot;Sample_location&quot;]</td>
</tr>
<tr>
<td align="right">73</td>
<td align="right">2</td>
<td>[&quot;gaplocation&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">1</td>
<td>[&quot;geographical area&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">1</td>
<td>[&quot;location of within colony sampling&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;swablocation&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">1</td>
<td>[&quot;grid_location&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">1</td>
<td>[&quot;group allocation&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">1</td>
<td>[&quot;Tumor location&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (country and/or sea&quot;]</td>
</tr>
<tr>
<td align="right">72</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_location_code&quot;,&quot;sample_location_detail&quot;]</td>
</tr>
<tr>
<td align="right">68</td>
<td align="right">1</td>
<td>[&quot;translocation t(4;14)&quot;]</td>
</tr>
<tr>
<td align="right">68</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_specimen_location&quot;,&quot;physical_specimen_location_specific&quot;]</td>
</tr>
<tr>
<td align="right">66</td>
<td align="right">1</td>
<td>[&quot;Capturing location&quot;]</td>
</tr>
<tr>
<td align="right">65</td>
<td align="right">1</td>
<td>[&quot;geo_loc_name_(samled_in_the_wild)&quot;]</td>
</tr>
<tr>
<td align="right">65</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (region and/or locality)&quot;]</td>
</tr>
<tr>
<td align="right">64</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name,sample_title,bioproject_accession,organism,host,isolation_source,collection_date,geo_loc_name,lat_lon,ref_biomaterial,rel_to_oxygen,samp_collect_device,samp_mat_process,samp_size,source_material_id,description&quot;]</td>
</tr>
<tr>
<td align="right">64</td>
<td align="right">3</td>
<td>[&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">63</td>
<td align="right">1</td>
<td>[&quot;translocation&quot;]</td>
</tr>
<tr>
<td align="right">60</td>
<td align="right">1</td>
<td>[&quot;transgene location&quot;]</td>
</tr>
<tr>
<td align="right">60</td>
<td align="right">1</td>
<td>[&quot;aneurysm location&quot;]</td>
</tr>
<tr>
<td align="right">59</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;plate_location_combined&quot;,&quot;forward_barcode_location&quot;,&quot;reverse_barcode_location&quot;]</td>
</tr>
<tr>
<td align="right">59</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_location_2&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">58</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;gut_location&quot;]</td>
</tr>
<tr>
<td align="right">58</td>
<td align="right">1</td>
<td>[&quot;location description&quot;]</td>
</tr>
<tr>
<td align="right">56</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location country and/or sea&quot;,&quot;geographic location region and locality&quot;]</td>
</tr>
<tr>
<td align="right">54</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_replicates&quot;]</td>
</tr>
<tr>
<td align="right">53</td>
<td align="right">5</td>
<td>[&quot;cat_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">53</td>
<td align="right">2</td>
<td>[&quot;geographic location country and/or sea&quot;,&quot;geographic location region and locality&quot;]</td>
</tr>
<tr>
<td align="right">51</td>
<td align="right">2</td>
<td>[&quot;geographic location (region and locality)&quot;,&quot;geographic location (country and/or atlantic ocean)&quot;]</td>
</tr>
<tr>
<td align="right">51</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_time_point_or_sediment_depth&quot;]</td>
</tr>
<tr>
<td align="right">50</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name,sample_title,organism,collection_date,broad_scale_environmental_context,local_scale_environmental_context,environmental_medium,geographic_location,host,latitude_and_longitude,isolation_source&quot;]</td>
</tr>
<tr>
<td align="right">50</td>
<td align="right">1</td>
<td>[&quot;Discovery_location&quot;]</td>
</tr>
<tr>
<td align="right">50</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (country 2)&quot;]</td>
</tr>
<tr>
<td align="right">49</td>
<td align="right">3</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;swab_location_code&quot;]</td>
</tr>
<tr>
<td align="right">49</td>
<td align="right">5</td>
<td>[&quot;dog_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">48</td>
<td align="right">2</td>
<td>[&quot;geo_loc&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">48</td>
<td align="right">6</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">47</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_location&quot;,&quot;citys_geographical_zone&quot;]</td>
</tr>
<tr>
<td align="right">47</td>
<td align="right">1</td>
<td>[&quot;well_location&quot;]</td>
</tr>
<tr>
<td align="right">46</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;name_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">44</td>
<td align="right">1</td>
<td>[&quot;Species_location&quot;]</td>
</tr>
<tr>
<td align="right">43</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">42</td>
<td align="right">3</td>
<td>[&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;Geogrphic location (country and/or sea, region)&quot;]</td>
</tr>
<tr>
<td align="right">42</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;plot_location&quot;]</td>
</tr>
<tr>
<td align="right">40</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">40</td>
<td align="right">1</td>
<td>[&quot;sampling location&quot;]</td>
</tr>
<tr>
<td align="right">40</td>
<td align="right">1</td>
<td>[&quot;resection location&quot;]</td>
</tr>
<tr>
<td align="right">38</td>
<td align="right">1</td>
<td>[&quot;generalized_location&quot;]</td>
</tr>
<tr>
<td align="right">38</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample depth or location&quot;]</td>
</tr>
<tr>
<td align="right">37</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_one_line&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">36</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;toothbrush_storage_location&quot;]</td>
</tr>
<tr>
<td align="right">36</td>
<td align="right">1</td>
<td>[&quot;geographical position&quot;]</td>
</tr>
<tr>
<td align="right">36</td>
<td align="right">1</td>
<td>[&quot;tumor_location&quot;]</td>
</tr>
<tr>
<td align="right">35</td>
<td align="right">1</td>
<td>[&quot;Geogrphic location (country and/or sea, region)&quot;]</td>
</tr>
<tr>
<td align="right">35</td>
<td align="right">2</td>
<td>[&quot;Map_location&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">34</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name_,organism,isolation_source,collection_data_,geographic_location_,latitude,longitude&quot;]</td>
</tr>
<tr>
<td align="right">33</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_coordinates&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">33</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;gps location&quot;]</td>
</tr>
<tr>
<td align="right">33</td>
<td align="right">1</td>
<td>[&quot;location_code&quot;]</td>
</tr>
<tr>
<td align="right">33</td>
<td align="right">1</td>
<td>[&quot;affected genomic location&quot;]</td>
</tr>
<tr>
<td align="right">33</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;\&quot;geographic location (country and/or sea,region)\&quot;&quot;]</td>
</tr>
<tr>
<td align="right">32</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;cultured_location&quot;]</td>
</tr>
<tr>
<td align="right">32</td>
<td align="right">6</td>
<td>[&quot;cat_location&quot;,&quot;dog_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">30</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;environment location&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">2</td>
<td>[&quot;Geographic location (latitude)&quot;,&quot;Geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">2</td>
<td>[&quot;disease_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">1</td>
<td>[&quot;anatomic location&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">1</td>
<td>[&quot;parsf location&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">6</td>
<td>[&quot;dog_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;travel_locations_list&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">29</td>
<td align="right">1</td>
<td>[&quot;donor geograhic location of residence&quot;]</td>
</tr>
<tr>
<td align="right">28</td>
<td align="right">1</td>
<td>[&quot;location in tissue&quot;]</td>
</tr>
<tr>
<td align="right">27</td>
<td align="right">1</td>
<td>[&quot;location/altitude&quot;]</td>
</tr>
<tr>
<td align="right">27</td>
<td align="right">1</td>
<td>[&quot;geo_location&quot;]</td>
</tr>
<tr>
<td align="right">26</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;field_location&quot;]</td>
</tr>
<tr>
<td align="right">26</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;pipe_location&quot;,&quot;sample_location&quot;]</td>
</tr>
<tr>
<td align="right">26</td>
<td align="right">1</td>
<td>[&quot;needle location&quot;]</td>
</tr>
<tr>
<td align="right">26</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;stream_location&quot;]</td>
</tr>
<tr>
<td align="right">26</td>
<td align="right">2</td>
<td>[&quot;doi_location&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">25</td>
<td align="right">3</td>
<td>[&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">25</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Soil location&quot;]</td>
</tr>
<tr>
<td align="right">24</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;pond location&quot;]</td>
</tr>
<tr>
<td align="right">24</td>
<td align="right">1</td>
<td>[&quot;source location&quot;]</td>
</tr>
<tr>
<td align="right">24</td>
<td align="right">1</td>
<td>[&quot;subcellular location&quot;]</td>
</tr>
<tr>
<td align="right">24</td>
<td align="right">2</td>
<td>[&quot;replocation&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">24</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (elevation)&quot;]</td>
</tr>
<tr>
<td align="right">23</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name,sample_title,bioproject_accession,organism,collection_date,env_biome,env_feature,env_material,geo_loc_name,host,lat_lon,,&quot;]</td>
</tr>
<tr>
<td align="right">22</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location country and/or sea&quot;,&quot;geographic location region and locality&quot;]</td>
</tr>
<tr>
<td align="right">21</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;country_location&quot;]</td>
</tr>
<tr>
<td align="right">21</td>
<td align="right">6</td>
<td>[&quot;cat_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;travel_locations_list&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">21</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_in_lake&quot;]</td>
</tr>
<tr>
<td align="right">20</td>
<td align="right">2</td>
<td>[&quot;geographic.location..country.and.or.sea.&quot;,&quot;geographic.location..region.and.locality.&quot;]</td>
</tr>
<tr>
<td align="right">20</td>
<td align="right">1</td>
<td>[&quot;geographic location (altitude)&quot;]</td>
</tr>
<tr>
<td align="right">20</td>
<td align="right">1</td>
<td>[&quot;fat tissue location&quot;]</td>
</tr>
<tr>
<td align="right">19</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sub_location&quot;]</td>
</tr>
<tr>
<td align="right">19</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;physical location&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">18</td>
<td align="right">1</td>
<td>[&quot;plate_location&quot;]</td>
</tr>
<tr>
<td align="right">18</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;detailed_location&quot;]</td>
</tr>
<tr>
<td align="right">17</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;local_location_notes&quot;]</td>
</tr>
<tr>
<td align="right">16</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;garden_location&quot;]</td>
</tr>
<tr>
<td align="right">16</td>
<td align="right">1</td>
<td>[&quot;geographic&quot;]</td>
</tr>
<tr>
<td align="right">15</td>
<td align="right">1</td>
<td>[&quot;Collection location&quot;]</td>
</tr>
<tr>
<td align="right">15</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;filter_location&quot;]</td>
</tr>
<tr>
<td align="right">15</td>
<td align="right">2</td>
<td>[&quot;2nd_geo_loc&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">14</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographiclocation(latitude)&quot;,&quot;gographic location (longitud)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">14</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;source location&quot;]</td>
</tr>
<tr>
<td align="right">13</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic_feature&quot;]</td>
</tr>
<tr>
<td align="right">12</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample location&quot;]</td>
</tr>
<tr>
<td align="right">12</td>
<td align="right">1</td>
<td>[&quot;GeolocationName&quot;]</td>
</tr>
<tr>
<td align="right">12</td>
<td align="right">1</td>
<td>[&quot;library_location&quot;]</td>
</tr>
<tr>
<td align="right">12</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;experiment_location1&quot;,&quot;experiment_location2&quot;]</td>
</tr>
<tr>
<td align="right">11</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;plasmid_location&quot;]</td>
</tr>
<tr>
<td align="right">11</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and/or locality)&quot;]</td>
</tr>
<tr>
<td align="right">11</td>
<td align="right">1</td>
<td>[&quot;host_location&quot;]</td>
</tr>
<tr>
<td align="right">11</td>
<td align="right">1</td>
<td>[&quot;biopsy_location&quot;]</td>
</tr>
<tr>
<td align="right">10</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;Geographical location (Depth)&quot;,&quot;Geographic location (Latitude)&quot;,&quot;Geographic location (Longitude)&quot;,&quot;Geographical location (elevation)&quot;]</td>
</tr>
<tr>
<td align="right">10</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Sequencing_company_and_location&quot;]</td>
</tr>
<tr>
<td align="right">10</td>
<td align="right">1</td>
<td>[&quot;geographical location (depth)&quot;]</td>
</tr>
<tr>
<td align="right">10</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;exact_location&quot;]</td>
</tr>
<tr>
<td align="right">10</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;reservoir_location&quot;]</td>
</tr>
<tr>
<td align="right">9</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;voucher location&quot;]</td>
</tr>
<tr>
<td align="right">9</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Collection location&quot;]</td>
</tr>
<tr>
<td align="right">9</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;sample_name,organism,host,isolation_source,collection_date,geo_loc_name,lat_lon&quot;]</td>
</tr>
<tr>
<td align="right">9</td>
<td align="right">7</td>
<td>[&quot;cat_location&quot;,&quot;dog_location&quot;,&quot;geo_loc_name&quot;,&quot;exercise_location&quot;,&quot;travel_locations_list&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">8</td>
<td align="right">1</td>
<td>[&quot;original location of the cell&quot;]</td>
</tr>
<tr>
<td align="right">8</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;nick_location&quot;]</td>
</tr>
<tr>
<td align="right">7</td>
<td align="right">2</td>
<td>[&quot;umi base location&quot;,&quot;cell barcode base location&quot;]</td>
</tr>
<tr>
<td align="right">7</td>
<td align="right">1</td>
<td>[&quot;sample location&quot;]</td>
</tr>
<tr>
<td align="right">7</td>
<td align="right">1</td>
<td>[&quot;geographic location (country and/or sea\t region)&quot;]</td>
</tr>
<tr>
<td align="right">7</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;stool_dna_location&quot;,&quot;location_stool_in_pbs&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">7</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">1</td>
<td>[&quot;location generated&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">1</td>
<td>[&quot;location isolated&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">5</td>
<td>[&quot;location&quot;,&quot;geo_loc_name&quot;,&quot;location code&quot;,&quot;gcms_run_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">1</td>
<td>[&quot;gps location&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">1</td>
<td>[&quot;derivation location&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">1</td>
<td>[&quot;locations&quot;]</td>
</tr>
<tr>
<td align="right">6</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Injury type and sample location&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">4</td>
<td>[&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Collection locations&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">2</td>
<td>[&quot;Map location&quot;,&quot;geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">1</td>
<td>[&quot;exact seed sampling location&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">4</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location latitude&quot;,&quot;geographic location longitude&quot;,&quot;geographic location region and locality&quot;]</td>
</tr>
<tr>
<td align="right">5</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Geographic locations of isolates&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">1</td>
<td>[&quot;ChromosomalTranslocation&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">1</td>
<td>[&quot;geo_loc_missingme&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic locations of isolates&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (altitude)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">1</td>
<td>[&quot;crispr/cas9 insertion location&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">1</td>
<td>[&quot;country/location&quot;]</td>
</tr>
<tr>
<td align="right">4</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographical biosample&quot;]</td>
</tr>
<tr>
<td align="right">3</td>
<td align="right">5</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (longitude)&quot;,&quot;moved to current location at age:&quot;,&quot;geographic location (region and locality)&quot;]</td>
</tr>
<tr>
<td align="right">3</td>
<td align="right">6</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;,&quot;geographic location region and/or locality)&quot;]</td>
</tr>
<tr>
<td align="right">3</td>
<td align="right">2</td>
<td>[&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">3</td>
<td align="right">1</td>
<td>[&quot;t(4;14) translocation&quot;]</td>
</tr>
<tr>
<td align="right">3</td>
<td align="right">1</td>
<td>[&quot;geological_location_name&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">3</td>
<td>[&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;location_text&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">1</td>
<td>[&quot;location on panicle&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;Geographic location (depth)&quot;,&quot;Geographic location (altitude/elevation)&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">1</td>
<td>[&quot;specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">2</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Geographic location (area)&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;culture_location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">3</td>
<td>[&quot;birth_location&quot;,&quot;matrilineal_origin_geo_loc_name&quot;,&quot;patrilineal_origin_geo_loc_name&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;collection location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">26</td>
<td>[&quot;location Stn 4&quot;,&quot;location Stn 8&quot;,&quot;location Stn 9&quot;,&quot;location Stn 14&quot;,&quot;location Stn 16&quot;,&quot;location Stn 18&quot;,&quot;location Stn 20&quot;,&quot;location Stn 22&quot;,&quot;location Stn 24&quot;,&quot;location Stn 27&quot;,&quot;location Stn 31&quot;,&quot;location Stn 34&quot;,&quot;location Stn 36&quot;,&quot;location Stn 38&quot;,&quot;location Stn 39&quot;,&quot;location Stn 40&quot;,&quot;location Stn 41&quot;,&quot;location Stn A1&quot;,&quot;location Stn A2&quot;,&quot;location Stn A3&quot;,&quot;location Stn A4&quot;,&quot;location Stn A5&quot;,&quot;location Stn A6&quot;,&quot;location Stn B1&quot;,&quot;location Stn B2&quot;,&quot;location Stn B3&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">6</td>
<td>[&quot;cat_location&quot;,&quot;dog_location&quot;,&quot;geo_loc_name&quot;,&quot;travel_locations_list&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">1</td>
<td>[&quot;Tissue location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Investigation location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">1</td>
<td>[&quot;geographic origin of sample&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">3</td>
<td>[&quot;geographic location (latitude)&quot;,&quot;geographic location (elevation)&quot;,&quot;geographic location (longitude)&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">1</td>
<td>[&quot;geographic location (depth)&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">3</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographic location (depth)&quot;,&quot;geographic location (elevation)&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geographical origin&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;sample location&quot;,&quot;geographic coordinates&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;separation-location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Voucher location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">4</td>
<td>[&quot;dog_location&quot;,&quot;exercise_location&quot;,&quot;physical_sample_location&quot;,&quot;physical_specimen_location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;exercise location&quot;,&quot;physical specimen location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Culture_location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;Material for culture geographical location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">2</td>
<td>[&quot;geo_loc_name&quot;,&quot;geo_loc_name_continent&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">1</td>
<td>[&quot;organ location&quot;]</td>
</tr>
<tr>
<td align="right">1</td>
<td align="right">1</td>
<td>[&quot;animal_location&quot;]</td>
</tr>
</tbody></table>