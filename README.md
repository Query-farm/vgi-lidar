<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">LiDAR heights and conductor clearance</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-lidar/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-lidar/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-lidar/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-lidar?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/lidar/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-lidar</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Building and canopy heights and vegetation-to-conductor clearance from classified LAS/LAZ point
clouds, in SQL. `height_metrics` returns height percentiles, point counts, ground-support status
and canopy coverage for your polygons, and `vegetation_clearance` returns the vegetation returns
within a set 3D distance of your conductor lines, so the results join directly to your existing
tables.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/lidar/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'lidar' AS lidar (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-lidar@v0.3.0 vgi-lidar-worker'
);

-- Estimate heights above a known flat ground surface
WITH site(feature_id, geometry_wkb) AS (
  VALUES (
    'site',
    ST_AsWKB(
      'POLYGON ((499995 4099995, 500045 4099995, 500045 4100045, 499995 4100045, 499995 4099995))'::GEOMETRY
    )
  )
) SELECT feature_id, round(building_p95_m, 1), canopy_max_m
FROM lidar.main.height_metrics((SELECT * FROM site))
ORDER BY feature_id;

-- Run height_metrics twice over the bundled site, at the default 2 m and at
-- a 15 m canopy threshold, and join the results: canopy cover is 0.077 and
-- 0.038, so half of the canopy cells hold vegetation at least 15 m tall
WITH site(feature_id, geometry_wkb) AS (
  VALUES (
    'site',
    ST_AsWKB(
      'POLYGON ((499995 4099995, 500045 4099995, 500045 4100045, 499995 4100045, 499995 4099995))'::GEOMETRY
    )
  )
), any_canopy AS (SELECT feature_id, canopy_cover_fraction AS cover_2m FROM lidar.main.height_metrics((SELECT * FROM site))), tall AS (SELECT feature_id, canopy_cover_fraction AS cover_15m FROM lidar.main.height_metrics(
  (SELECT * FROM site),
  canopy_height_m := 15
)) SELECT feature_id, round(cover_2m, 3) AS cover_2m, round(cover_15m, 3) AS cover_15m, round(cover_15m / cover_2m, 2) AS tall_share
FROM any_canopy
JOIN tall USING (feature_id)
ORDER BY feature_id;

-- Find a tree return two metres below a conductor
WITH conductor(feature_id, geometry_wkb) AS (
  VALUES (
    'line',
    ST_AsWKB(
      'LINESTRING Z (500025 4100030 120, 500040 4100030 120)'::GEOMETRY
    )
  )
) SELECT feature_id, round(clearance_m, 2)
FROM lidar.main.vegetation_clearance((SELECT * FROM conductor))
ORDER BY feature_id, point_index;
```

## Documentation

- **[Orchard: LiDAR heights and conductor clearance](https://query.farm/products/orchard/connectors/lidar/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/lidar/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
