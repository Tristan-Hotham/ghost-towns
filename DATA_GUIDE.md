# Ghost Towns of the World · Reuse by source

Tristan Hotham, 2026 · https://doi.org/10.5281/zenodo.23857615

Choose the layer you need. Keep its credit record, indicate changes and follow its terms. No blanket licence applies.

* **Hull.** england_dmv.csv and points-hull.json contain 2,074 cleaned and classified records from [Beresford’s Lost Villages](https://dmv.wordpress.hull.ac.uk/), University of Hull, from the gazetteer of M. Beresford and J. Hurst. Adapted via [The Villages That Vanished](https://github.com/Tristan-Hotham/lost-villages). Record numbers identify entries. [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Non-commercial use and ShareAlike apply.
* **English Wikipedia contributors.** wikipedia_list_entries.csv, wikipedia_list_handplaced.csv and points-wikipedia.json use list entries extracted, grouped, shortened, matched, coded by reason and date, and in 44 cases placed approximately. See [List of ghost towns by country](https://en.wikipedia.org/wiki/List_of_ghost_towns_by_country), [contributors and changes](https://en.wikipedia.org/w/index.php?title=List_of_ghost_towns_by_country&action=history) and [Ghost town](https://en.wikipedia.org/wiki/Ghost_town). The linked article identifies the place. [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
* **Wikidata.** points-wikidata.json contains the 3,374 ghost towns and 4,249 ancient sites. The map omits copied article excerpts for these points. Links use each Wikidata Q identifier. Structured facts remain [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The duplicate flag in ghost_towns.csv indicates a match without including the Hull entry. Any adapted Wikipedia content retains CC BY-SA 4.0, with the credit above.
* **Analysis.** Hotham’s original contributions to ghost_towns.csv, classifications and aggregate tables use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Natural Earth geography is public domain. Hotham’s original prose and figures use CC BY-NC-SA 4.0. All underlying material keeps its terms. Original code is MIT.

The viewer draws independent layers together and counts visible points. It offers no combined file. Counts are unchanged.

---

# Data guide: Ghost Towns of the World: Where Places Were Abandoned, and Why, in Wikidata, Wikipedia and England's Deserted Medieval Villages

This guide describes the data files offered alongside the PDF and the data-and-code archive in this record. The files are the same as those in the archive's `data/` folder, unchanged. Each section gives the row count and, for every column, its type and an example value taken from the file. A column description is given only where the study's README or code documents it; otherwise it is left blank.

## Files

- `by_country.csv`
- `england_dmv.csv`
- `ghost_towns.csv`
- `us_states.csv`
- `wikipedia_list_entries.csv`
- `wikipedia_list_handplaced.csv`

## by_country.csv

What it is (from the README): Counts by country and reason, and by US state with mining and density. CC BY 4.0.

Rows: 53 (plus a header row). Columns: 14.

| Column | Type | Example | Description |
|---|---|---|---|
| country | text | United States |  |
| continent | text | North America |  |
| wikidata_ghost_towns | integer | 2700 |  |
| reason_nuclear | integer | 0 |  |
| reason_war | integer | 0 |  |
| reason_disaster | integer | 4 |  |
| reason_reservoir | integer | 6 |  |
| reason_mining | integer | 79 |  |
| reason_medieval | integer | 0 |  |
| reason_economic | integer | 7 |  |
| reason_unknown | integer | 2604 |  |
| wikidata_ancient | integer | 3 |  |
| wikipedia_list_entries | integer | 0 |  |
| england_dmv | integer | 0 |  |

## england_dmv.csv

What it is (from the README): England's 2,074 deserted medieval villages and hamlets from Beresford's gazetteer, with county, parish, point, presumed depopulation and causes mentioned. CC BY-NC-SA 4.0.

Rows: 2,074 (plus a header row). Columns: 18.

| Column | Type | Example | Description |
|---|---|---|---|
| id | integer | 2 |  |
| name | text | Cainhoe |  |
| type | text | DMV |  |
| historic_county | text | Bedfordshire |  |
| county_now | text | Central Bedfordshire |  |
| parish_modern | text | Clophill |  |
| lat | number | 52.02416 |  |
| lon | number | -0.401142 |  |
| presumed_depopulation | text | 1350-1400 |  |
| depop_start_year | number | 1350.0 |  |
| depop_end_year | number | 1400.0 |  |
| depop_period | text | 1348 to 1449 |  |
| cause_mentions | text | enclosure or pasture, plague |  |
| scheduled_status | text | scheduled |  |
| full_record | boolean | True |  |
| reason | text | medieval |  |
| confidence | text | high |  |
| rule | text | Beresford's gazetteer of deserted medieval villages |  |

## ghost_towns.csv

What it is (from the README): 3,374 Wikidata ghost towns and 4,249 ancient sites (column scope): Wikidata ID, name, country, continent, region, point, reason, confidence, the rule that gave it, all reasons matched, dissolution year, classes, description, whether a Wikipedia list entry was matched. CC BY 4.0.

Rows: 7,624 (plus a header row). Columns: 19.

| Column | Type | Example | Description |
|---|---|---|---|
| wikidata | text | Q1092639 |  |
| name | text | Alexandria Arachosia |  |
| scope | text | ancient |  |
| country | text | Afghanistan |  |
| continent | text | Asia |  |
| region | text | Orenburg |  |
| lat | number | 31.6022 |  |
| lon | number | 65.6589 |  |
| reason | text | unknown |  |
| confidence | text | none |  |
| reason_rule | text | Wikidata description: 'military' |  |
| reasons_all | text | war |  |
| dissolved_year | number | -400.0 |  |
| wikidata_classes | text | ancient city |  |
| wikidata_description | text | ancient Greek city, site of modern-day Kandahar, Afghanistan |  |
| wikidata_country | text | Afghanistan |  |
| sitelinks | integer | 15 |  |
| duplicate_of_beresford | boolean | False |  |
| wikipedia_list_entry | text | yes |  |

## us_states.csv

What it is (from the README): Counts by country and reason, and by US state with mining and density. CC BY 4.0.

Rows: 48 (plus a header row). Columns: 6.

| Column | Type | Example | Description |
|---|---|---|---|
| state | text | Texas |  |
| west | boolean | False |  |
| ghost_towns | integer | 335 |  |
| mining | integer | 5 |  |
| mining_high_or_medium | integer | 0 |  |
| per_10000_km2 | number | 4.89 |  |

## wikipedia_list_entries.csv

What it is (from the README): Every entry of Wikipedia's 'List of ghost towns by country' with its text, reason, year and Wikidata match. CC BY-SA 4.0.

Rows: 498 (plus a header row). Columns: 15.

| Column | Type | Example | Description |
|---|---|---|---|
| continent | text | Africa |  |
| list_section | text | Angola |  |
| subsection | text | West Bank |  |
| country | text | Angola |  |
| name | text | Saint Martin of the Tigers |  |
| linked_article | text | Saint Martin of the Tigers |  |
| kind | text | list item |  |
| reason | text | disaster |  |
| reason_rule | text | Wikipedia list: 'rising sea' |  |
| reason_from | text | own text |  |
| year | number | 2005.0 |  |
| year_from | text | year |  |
| wikidata_match | text | Q819123 |  |
| text | text | Saint Martin of the Tigers (in Portuguese: São Martinho d... |  |
| group_sentence | text | From 1884 to 1915, Namibia was under the rule of the Germ... |  |

## wikipedia_list_handplaced.csv

What it is (from the README): 44 well-known list entries placed by hand (approximate positions). CC BY-SA 4.0.

Rows: 44 (plus a header row). Columns: 10.

| Column | Type | Example | Description |
|---|---|---|---|
| name | text | Dhanushkodi |  |
| country | text | India |  |
| lat | number | 9.18 |  |
| lon | number | 79.42 |  |
| reason | text | disaster |  |
| rule | text | Wikipedia list: 'cyclone' |  |
| year | number | 1767.0 |  |
| text | text | Dhanushkodi , on Pamban Island , was a flourishing touris... |  |
| context | text | After the Chernobyl nuclear disaster in 1986, hundreds of... |  |
| link | text | Dhanushkodi |  |

## Source

From the record description:
