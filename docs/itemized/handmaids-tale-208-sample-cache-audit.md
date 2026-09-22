---
layout: default
title: "handmaids-tale-208 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# handmaids-tale-208 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | The Handmaid's Tale |
| Collection key | `handmaids-tale-208` |
| imdb_id | [tt5834204](https://www.imdb.com/title/tt5834204/) |
| wikipedia_url | [The Handmaid's Tale (TV series)](https://en.wikipedia.org/wiki/The_Handmaid%27s_Tale_(TV_series)) |
| Sample dates | 2018-06-06-to-2018-06-08 |
| Sample days | 3 |
| BTIH count | 48 |
| Unique BTIH count | 37 |
| Downloaders total | 420,574 |
| Uploaders total | 120,992 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20180608.tar.xz
- Required sample span: 2018-06-06 to 2018-06-08 (3 days)
- Cache Day products: 3
- Sparse Day indices: 0
- Post-release Day products: 0

### Sample archive discontinuities

None detected.

## 3. File sizes histogram *median[lowest, highest]*

![The Handmaid's Tale collection size histogram](figures/handmaids-tale-208-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/handmaids-tale-208-downloads-by-week-handmaids-tale-208-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![handmaids-tale-208 downloads by day](figures/handmaids-tale-208-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/handmaids-tale-208-cumulative-aggregate.geojson.gz" data-map-title="The Handmaid&#x27;s Tale — handmaids-tale-208" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open The Handmaid&#x27;s Tale (handmaids-tale-208) cumulative data map in new window" title="Opens interactive map for The Handmaid&#x27;s Tale (handmaids-tale-208) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 4.00 | 23.99 | 9.37 | 30.00 | 5.19 | 0.20 |

### Network infrastructure

[![The Handmaid's Tale cumulative map](figures/handmaids-tale-208-carto.png)](figures/handmaids-tale-208-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/handmaids-tale-208-data-ge-1080p.webp)](figures/handmaids-tale-208-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/handmaids-tale-208-data-lt-1080p.webp)](figures/handmaids-tale-208-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
