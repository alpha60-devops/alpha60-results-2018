---
layout: default
title: "glow-02 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# glow-02 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | GLOW |
| Collection key | `glow-02` |
| imdb_id | [tt5770786](https://www.imdb.com/title/tt5770786/) |
| wikipedia_url | [GLOW (TV series)](https://en.wikipedia.org/wiki/GLOW_(TV_series)) |
| Sample dates | 2018-06-29-to-2018-07-26 |
| Sample days | 28 |
| BTIH count | 245 |
| Unique BTIH count | 224 |
| Downloaders total | 2,578,064 |
| Uploaders total | 324,794 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20180726.tar.xz
- Required sample span: 2018-06-29 to 2018-07-26 (28 days)
- Cache Day products: 28
- Sparse Day indices: 0
- Post-release Day products: 0

### Sample archive discontinuities

None detected.

## 3. File sizes histogram *median[lowest, highest]*

![GLOW collection size histogram](figures/glow-02-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/glow-02-downloads-by-week-glow-02-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![glow-02 downloads by day](figures/glow-02-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/glow-02-cumulative-aggregate.geojson.gz" data-map-title="GLOW — glow-02" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open GLOW (glow-02) cumulative data map in new window" title="Opens interactive map for GLOW (glow-02) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 2.72 | 37.77 | 20.60 | 23.18 | 1.99 | 11.56 |

### Network infrastructure

[![GLOW cumulative map](figures/glow-02-carto.png)](figures/glow-02-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/glow-02-data-ge-1080p.webp)](figures/glow-02-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/glow-02-data-lt-1080p.webp)](figures/glow-02-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
