---
layout: default
title: "narcos-mexico-01 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# narcos-mexico-01 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | Narcos Mexico |
| Collection key | `narcos-mexico-01` |
| imdb_id | [tt8714904](https://www.imdb.com/title/tt8714904/) |
| wikipedia_url | [Narcos: Mexico](https://en.wikipedia.org/wiki/Narcos:_Mexico) |
| Sample dates | 2018-11-16-to-2019-01-24 |
| Sample days | 70 |
| BTIH count | 320 |
| Unique BTIH count | 298 |
| Downloaders total | 14,859,079 |
| Uploaders total | 3,143,442 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20190124.tar.xz
- Required sample span: 2018-11-16 to 2019-01-24 (70 days)
- Cache Day products: 69
- Sparse Day indices: 1
- Post-release Day products: 0

### Sample archive discontinuities

- missing Day index: 48

## 3. File sizes histogram *median[lowest, highest]*

![Narcos Mexico collection size histogram](figures/narcos-mexico-01-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/narcos-mexico-01-downloads-by-week-narcos-mexico-01-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![narcos-mexico-01 downloads by day](figures/narcos-mexico-01-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/narcos-mexico-01-cumulative-aggregate.geojson.gz" data-map-title="Narcos Mexico — narcos-mexico-01" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open Narcos Mexico (narcos-mexico-01) cumulative data map in new window" title="Opens interactive map for Narcos Mexico (narcos-mexico-01) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 4.27 | 30.60 | 27.44 | 22.15 | 1.49 | 8.96 |

### Network infrastructure

[![Narcos Mexico cumulative map](figures/narcos-mexico-01-carto.png)](figures/narcos-mexico-01-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/narcos-mexico-01-data-ge-1080p.webp)](figures/narcos-mexico-01-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/narcos-mexico-01-data-lt-1080p.webp)](figures/narcos-mexico-01-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
