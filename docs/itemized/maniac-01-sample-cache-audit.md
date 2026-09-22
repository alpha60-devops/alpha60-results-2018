---
layout: default
title: "maniac-01 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# maniac-01 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | Maniac |
| Collection key | `maniac-01` |
| imdb_id | [tt5580146](https://www.imdb.com/title/tt5580146/) |
| wikipedia_url | [Maniac (miniseries)](https://en.wikipedia.org/wiki/Maniac_(miniseries)) |
| Sample dates | 2018-09-21-to-2019-01-10 |
| Sample days | 112 |
| BTIH count | 329 |
| Unique BTIH count | 319 |
| Downloaders total | 14,616,922 |
| Uploaders total | 1,729,568 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20190110.tar.xz
- Required sample span: 2018-09-21 to 2019-01-10 (112 days)
- Cache Day products: 109
- Sparse Day indices: 3
- Post-release Day products: 0

### Sample archive discontinuities

- missing Day index: 12
- missing Day index: 13
- missing Day index: 14

## 3. File sizes histogram *median[lowest, highest]*

![Maniac collection size histogram](figures/maniac-01-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/maniac-01-downloads-by-week-maniac-01-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![maniac-01 downloads by day](figures/maniac-01-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/maniac-01-cumulative-aggregate.geojson.gz" data-map-title="Maniac — maniac-01" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open Maniac (maniac-01) cumulative data map in new window" title="Opens interactive map for Maniac (maniac-01) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 2.96 | 37.54 | 19.88 | 22.59 | 1.57 | 12.42 |

### Network infrastructure

[![Maniac cumulative map](figures/maniac-01-carto.png)](figures/maniac-01-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/maniac-01-data-ge-1080p.webp)](figures/maniac-01-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/maniac-01-data-lt-1080p.webp)](figures/maniac-01-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
