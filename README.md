<p align="center"><img src="assets/banner.svg" width="100%" alt="Belgium: 6,388 API endpoints for AI agents. agentpopulation.com."></p>

# Belgium API endpoints

**6,388 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 85 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Belgium_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,388.

Selection rule: rows where `country` is `BE` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Belgium_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,388 |
| `data/Belgium_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Belgium_API_Services_AgentPopulation.csv` | 85 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geoservices.wallonie.be | geoservices.wallonie.be | 1,637 |
| Stad Antwerpen (ArcGIS Online) | services.arcgis.com | 678 |
| geo.api.vlaanderen.be | geo.api.vlaanderen.be | 312 |
| Centre d'enseignement Saint-Joseph de Chimay (ArcGIS Online) | services4.arcgis.com | 247 |
| Esri BeLux (ArcGIS Online) | services.arcgis.com | 239 |
| Institut Sainte Marie Jambes (ArcGIS Online) | services4.arcgis.com | 206 |
| PROVINCE DU BRABANT WALLON (ArcGIS Online) | services2.arcgis.com | 206 |
| data.mobility.brussels | data.mobility.brussels | 167 |
| Stad Brugge (ArcGIS Online) | services9.arcgis.com | 145 |
| Lokaal Bestuur Geraardsbergen (ArcGIS Online) | services5.arcgis.com | 132 |

## Examples

- [INSPIRE - Contour line](https://geoservices-vector.irisnet.be/geoserver/inspirevector/ows?Service=WMS&Version=1.3.0&Request=GetCapabilities&Language=eng) · geoservices-vector.irisnet.be · 2026-12-16
- [CHGMT\_CLIMAT/AWAC\_BIODIVERSITE\_HABITATS / +2°C](https://geoservices.wallonie.be/arcgis/rest/services/CHGMT_CLIMAT/AWAC_BIODIVERSITE_HABITATS/MapServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · geoservices.wallonie.be · 2026-12-16
- [WFS/SIGEC\_PARC\_AGRI\_ANON / Parcelles agricoles (2017)](https://geoservices.wallonie.be/arcgis/rest/services/WFS/SIGEC_PARC_AGRI_ANON/MapServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · geoservices.wallonie.be · 2026-12-16
- [Viewer1584 2 Owner Occupation](https://services7.arcgis.com/g9cHhZWPsz4gaphl/arcgis/rest/services/Viewer1584_2_Owner_Occupation/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GIStorical Antwerp (ArcGIS Online) · 2026-12-19
- [Wegen](https://services-eu1.arcgis.com/pcXqbX0VfeFgOQuS/arcgis/rest/services/BosuitbreidingMuziekbosLees_DEV_WFL1/FeatureServer/10/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Agentschap Natuur en Bos (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,333, xml 568, geojson 481, csv 5, gtfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
