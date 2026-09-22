---
layout: default
title: "human-flow Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# human-flow sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | Human Flow |
| Collection key | `human-flow` |
| imdb_id | [tt6573444](https://www.imdb.com/title/tt6573444/) |
| wikipedia_url | [Human Flow](https://en.wikipedia.org/wiki/Human_Flow) |
| Sample dates | 2018-04-09-to-2018-04-22 |
| Sample days | 14 |
| BTIH count | 39 |
| Unique BTIH count | 27 |
| Downloaders total | 67,795 |
| Uploaders total | 26,831 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20180422.tar.xz
- Required sample span: 2018-04-09 to 2018-04-22 (14 days)
- Cache Day products: 14
- Sparse Day indices: 0
- Post-release Day products: 0

### Sample archive discontinuities

None detected.

## 3. File sizes histogram *median[lowest, highest]*

![Human Flow collection size histogram](figures/human-flow-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/human-flow-downloads-by-week-human-flow-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![human-flow downloads by day](figures/human-flow-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/human-flow-cumulative-aggregate.geojson.gz" data-map-title="Human Flow — human-flow" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open Human Flow (human-flow) cumulative data map in new window" title="Opens interactive map for Human Flow (human-flow) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 5.64 | 16.25 | 28.71 | 23.96 | 2.30 | 1.92 |

### Network infrastructure

[![Human Flow cumulative map](figures/human-flow-carto.png)](figures/human-flow-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/human-flow-data-ge-1080p.webp)](figures/human-flow-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/human-flow-data-lt-1080p.webp)](figures/human-flow-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
