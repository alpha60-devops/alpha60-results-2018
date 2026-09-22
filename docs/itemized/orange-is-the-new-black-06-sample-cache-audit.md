---
layout: default
title: "orange-is-the-new-black-06 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# orange-is-the-new-black-06 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | Orange Is The New Black |
| Collection key | `orange-is-the-new-black-06` |
| imdb_id | [tt2372162](https://www.imdb.com/title/tt2372162/) |
| wikipedia_url | [Orange Is the New Black](https://en.wikipedia.org/wiki/Orange_Is_the_New_Black) |
| Sample dates | 2018-07-27-to-2018-09-14 |
| Sample days | 50 |
| BTIH count | 422 |
| Unique BTIH count | 383 |
| Downloaders total | 7,680,227 |
| Uploaders total | 1,953,473 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20180914.tar.xz
- Required sample span: 2018-07-27 to 2018-09-14 (50 days)
- Cache Day products: 50
- Sparse Day indices: 0
- Post-release Day products: 0

### Sample archive discontinuities

None detected.

## 3. File sizes histogram *median[lowest, highest]*

![Orange Is The New Black collection size histogram](figures/orange-is-the-new-black-06-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/orange-is-the-new-black-06-downloads-by-week-orange-is-the-new-black-06-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![orange-is-the-new-black-06 downloads by day](figures/orange-is-the-new-black-06-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/orange-is-the-new-black-06-cumulative-aggregate.geojson.gz" data-map-title="Orange Is The New Black — orange-is-the-new-black-06" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open Orange Is The New Black (orange-is-the-new-black-06) cumulative data map in new window" title="Opens interactive map for Orange Is The New Black (orange-is-the-new-black-06) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 4.53 | 35.24 | 19.90 | 25.20 | 2.97 | 9.54 |

### Network infrastructure

[![Orange Is The New Black cumulative map](figures/orange-is-the-new-black-06-carto.png)](figures/orange-is-the-new-black-06-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/orange-is-the-new-black-06-data-ge-1080p.webp)](figures/orange-is-the-new-black-06-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/orange-is-the-new-black-06-data-lt-1080p.webp)](figures/orange-is-the-new-black-06-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
