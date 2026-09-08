# Djibouti Administrative Divisions / جيبوتي



## Overview

| Item | Details |
|------|---------|
| Region | 6 |
| District | 20 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/dj](https://openadmindata.org/dj/) |
| API | [openadmindata.org/api/dj](https://openadmindata.org/api/dj/) |
| Flag | [PNG](https://onlygames.me/flags-png/dj/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Djibouti National Anthem MP3](https://onlygames.me/national-anthems/dj/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/dji) · [Population](https://nationdata.org/population/country/dji) — via [NationData.org](https://nationdata.org) |

## Browse by Region

| # | Region | Districts | Link |
|---|----|----|------|
| 1 | إقليم أوبوخ (Obock) | 5 | [Browse](divisions/obock/) |
| 2 | إقليم تاجورة‎ (Tadjoura) | 6 | [Browse](divisions/tadjoura/) |
| 3 | إقليم دخيل (Dikhil) | 4 | [Browse](divisions/dikhil/) |
| 4 | مدينة جيبوتي (Djiboutii) | 1 | [Browse](divisions/djiboutii/) |
| 5 | إقليم على صبيح (Ali Sabieh) | 3 | [Browse](divisions/ali-sabieh/) |
| 6 | إقليم عرتا (Arta) | 1 | [Browse](divisions/arta/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-region.json](data/all-region.json) | JSON | All 6 region records |
| [all-district.json](data/all-district.json) | JSON | All 20 district records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-region.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-region.json", "utf-8"));
console.log(`Total: ${data.length} regions`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=region, 2=district |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{region-slug}/
```

Districts are listed inline in each region's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-region links
- [Per-region data](docs/llms-full/) — Full data by region

## Citation

```
Djibouti Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/djibouti-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
