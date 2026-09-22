---
layout: default
title: "star-trek-discovery-110 Sample Cache Audit"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Cache coverage and visualization audit for one media object."
---

# star-trek-discovery-110 sample cache audit

## 1. Media object

| Field | Value |
| --- | --- |
| Media object | Star Trek Discovery |
| Collection key | `star-trek-discovery-110` |
| imdb_id | [tt5171438](https://www.imdb.com/title/tt5171438/) |
| wikipedia_url | [Star Trek: Discovery](https://en.wikipedia.org/wiki/Star_Trek:_Discovery) |
| Sample dates | 2018-01-08-to-2018-01-31 |
| Sample days | 24 |
| BTIH count | 83 |
| Unique BTIH count | 75 |
| Downloaders total | 2,914,249 |
| Uploaders total | 531,951 |
| Data version | `2026-08-05` |
| IP geolocation version | `6:1777968300` |

## 2. Coverage report

- Generated: 2026-09-06T17:18:29Z
- Evidence: read-only Day-member stream of the selected cache archive; no raw sample contents were opened
- Selected archive: cache.20180131.tar.xz
- Required sample span: 2018-01-08 to 2018-01-31 (24 days)
- Cache Day products: 23
- Sparse Day indices: 1
- Post-release Day products: 0

### Sample archive discontinuities

- missing Day index: 18

## 3. File sizes histogram *median[lowest, highest]*

![Star Trek Discovery collection size histogram](figures/star-trek-discovery-110-cumulative-detail-btiha-itemized-by-bytes.svg)

## 4. Graphs

### Downloads by week cumulative (normalized start)

<script type="text/javascript" crossorigin="anonymous" id="graph-hover"
	src="../../resources/izzi-graph-hover-txt-polyline-red.js">
</script>

<div class="media-object-audit-week-graph" style="max-width: 100%;">
{% include_relative figures/star-trek-discovery-110-downloads-by-week-star-trek-discovery-110-week.svg %}
</div>
<style>
.media-object-audit-week-graph svg {
  display: block;
  width: 100%;
  height: auto;
}
</style>

### Downloads by day, Saturday and Sunday in gray

![star-trek-discovery-110 downloads by day](figures/star-trek-discovery-110-downloads-by-day-day.svg)

## 5. Cumulative Maps

<script defer type="text/javascript" crossorigin="anonymous" id="geojson-map"
        src="../../resources/izzi-map-leaflet-geojson-v7.8.js"></script>

<!-- https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/ -->

### <a href="https://raw.githubusercontent.com/alpha60-devops/alpha60-results-2018/refs/heads/main/data/geojson.cumulative/star-trek-discovery-110-cumulative-aggregate.geojson.gz" data-map-title="Star Trek Discovery — star-trek-discovery-110" onclick="leaflet_map_open_window(this.href, this.dataset.mapTitle); return false;" class="table-link" aria-label="Open Star Trek Discovery (star-trek-discovery-110) cumulative data map in new window" title="Opens interactive map for Star Trek Discovery (star-trek-discovery-110) data">Swarm Detail</a>

### Geographic Regions

| Africa | Americas | Asia | Europe | Oceania | Unknown |
| --- | --- | --- | --- | --- | --- |
| 3.26 | 36.41 | 17.45 | 24.51 | 2.35 | 9.49 |

### Network infrastructure

[![Star Trek Discovery cumulative map](figures/star-trek-discovery-110-carto.png)](figures/star-trek-discovery-110-carto-4k.webp){:target="_blank" rel="noopener"}

### Resolution >= 1080p

[![Cumulative >= 1080p](figures/star-trek-discovery-110-data-ge-1080p.webp)](figures/star-trek-discovery-110-data-ge-1080p-4k.webp){:target="_blank" rel="noopener"}

### Resolution < 1080p

[![Cumulative < 1080p](figures/star-trek-discovery-110-data-lt-1080p.webp)](figures/star-trek-discovery-110-data-lt-1080p-4k.webp){:target="_blank" rel="noopener"}
