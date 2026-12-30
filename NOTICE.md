# Third-Party Notices and Attribution

This package (`wkt_wkb`) is an independent, clean-room implementation of **OGC Simple Features
WKT / PostGIS EWKT**, **ISO/IEC 13249-3 WKB / PostGIS EWKB** (NDR little-endian and XDR big-endian,
binary and hexadecimal), and an **RFC 7946 GeoJSON** bridge written in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM
targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `georust/wkt`
- **Repository:** <https://github.com/georust/wkt>
- **Commit studied:** `113555c4053c74c48a8eba6033ab8e2eaab86e5c`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright 2014–2026 The GeoRust Developers

WKT grammar edge cases (fused dimension tags such as `POINTZ`/`LINESTRINGZM`, `LINEARRING` alias,
both ISO `MULTIPOINT ((10 40), EMPTY)` and PostGIS `MULTIPOINT (10 40, 40 30)` syntax, `EMPTY`
rings and collection members, non-finite coordinate roundtrips, `infer_type`, trailing-token
rejection, and `GEOMETRYCOLLECTION` depth limits) and unit tests from `georust/wkt` were studied
and re-implemented idiomatically in pure Blood.

## Public Specifications Implemented Clean-Room

- **OGC Simple Feature Access — Part 1: Common Architecture (OGC 06-103r4 / ISO/IEC 13249-3)** —
  WKT and ISO WKB geometry model (`XY`, `XYZ`, `XYM`, `XYZM`, type codes `1..7` and `+1000`/`+2000`/`+3000`,
  `XDR`/`NDR` byte orders, `POINT EMPTY` via `NaN` ordinates).
- **PostGIS EWKT & EWKB Extensions** — `SRID=<u32>;` text prefix, bitmask flags `0x80000000` (Z),
  `0x40000000` (M), `0x20000000` (SRID + `u32`), and canonical uppercase hexadecimal WKB/EWKB text.
- **RFC 7946 (The GeoJSON Format)** — Geometry objects (`Point`, `LineString`, `Polygon`,
  `MultiPoint`, `MultiLineString`, `MultiPolygon`, `GeometryCollection`).
