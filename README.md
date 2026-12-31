<p align="center"><img src="assets/banner.svg" width="100%" alt="Poland: 17,828 API endpoints for AI agents. agentpopulation.com."></p>

# Poland API endpoints

**17,828 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 50 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Poland_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 17,828.

Selection rule: rows where `country` is `PL` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Poland_API_Endpoints_AgentPopulation_part01.csv.gz` | 17,828 |
| `data/Poland_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Poland_API_Services_AgentPopulation.csv` | 50 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Wydział Inżynierii Lądowej i Geodezji WAT (ArcGIS Online) | services5.arcgis.com | 5,115 |
| Politechnika Wrocławska (ArcGIS Online) | services3.arcgis.com | 2,681 |
| Gdansk University of Technology (ArcGIS Online) | services3.arcgis.com | 2,669 |
| api-dbw.stat.gov.pl | api-dbw.stat.gov.pl | 1,375 |
| Jagiellonian University (ArcGIS Online) | services6.arcgis.com | 1,202 |
| Zespół Edukacji Esri Polska (ArcGIS Online) | services.arcgis.com | 1,004 |
| Uniwersytet Warszawski (ArcGIS Online) | services6.arcgis.com | 514 |
| Centrum UNEP/GRID-Warszawa (ArcGIS Online) | services8.arcgis.com | 453 |
| administracja (ArcGIS Online) | services1.arcgis.com | 318 |
| Zintegrowana Platforma GIS - Gmina Miejska Kraków (ArcGIS Online) | services-eu1.arcgis.com | 316 |

## Examples

- [Paleolimnological Data from Lake Czarny Staw pod Rysami, Tatra Mountains, Poland](https://dataportal.ing.pan.pl/api/datasets/:persistentId/?persistentId=doi:10.60871/INGPAN/AYJQHL) · dataportal.ing.pan.pl · 2026-12-16
- [E:\\Praca\\Projekty\\Visual Pollution\\test25\\e1f025df5e1c4010ade202842dad38cf.gdb\\f](https://services6.arcgis.com/4PbrDNbzBnY3pWnh/arcgis/rest/services/UrbanQ1_Q7_2017_02_23/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Uniwersytet Warszawski (ArcGIS Online) · 2026-12-17
- [bdot0010 441](https://services5.arcgis.com/uID8wkC2Vn7MxK6S/arcgis/rest/services/bdot0010_441/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Wydział Inżynierii Lądowej i Geodezji WAT (ArcGIS Online) · 2026-12-17
- [KOD10K 0010 143 KK](https://services5.arcgis.com/uID8wkC2Vn7MxK6S/arcgis/rest/services/KOD10K_0010_143_KK/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Wydział Inżynierii Lądowej i Geodezji WAT (ArcGIS Online) · 2026-12-17
- [Kwartały - najczęściej](https://services-eu1.arcgis.com/EtNHgNsG522BYQIJ/arcgis/rest/services/Uwagi_WFL1/FeatureServer/28/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Gmina Miasta Gdyni (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 17,741, xml 65, geojson 22.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
