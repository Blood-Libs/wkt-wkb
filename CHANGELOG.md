# Changelog

All notable changes to `wkt_wkb` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **OGC Simple Features 1.2.1 Geometry Model (`types.blood`):**
  - `Dimension` (`XY`, `XYZ`, `XYM`, `XYZM`), `GeometryType` (7 OGC types), compact `@derive(Copy)`
    `Coord { x, y, z, m }`, `BBox { min_x, min_y, max_x, max_y }`, `Endian` (`Big`/XDR, `Little`/NDR),
    `GeometryKind`, and `Geometry { dim, srid, kind }`.
  - Structural utilities: `bbox()`, `coord_count()`, `is_empty()`, `geometry_type()`, `coord_eq`,
    `geom_eq` (NaN-reflexive), and zero-allocation `@derive(Copy)` error types (`WktError`,
    `WkbError`, `GeoJsonError`) with byte offsets and `.format()`.
- **WKT & PostGIS EWKT Parser, Type Inferrer & Writer (`wkt.blood`):**
  - Zero-allocation ASCII case-insensitive lexer/parser over `[u8]` (`parse_wkt`, `parse_wkt_bytes`,
    `parse_ewkt`, `parse_ewkt_bytes`), supporting all 7 OGC geometry types, `LINEARRING` alias,
    spaced (`POINT Z`) and fused (`POINTZ`) dimension suffixes, `EMPTY` geometries/rings/members,
    both ISO `MULTIPOINT ((10 40), EMPTY)` and PostGIS `MULTIPOINT (10 40, 40 30)` syntax, EWKT
    `SRID=<u32>;` prefix, scientific/signed/non-finite numbers, and `MAX_WKT_DEPTH = 64` guard.
  - Zero-allocation `infer_type` / `infer_type_bytes` verified with `@budget(max_heap_allocs: 0)`.
  - Canonical compact WKT/EWKT writer (`to_wkt`, `to_ewkt`, `to_wkt_into`, `to_ewkt_into`) writing
    directly into a pre-allocated `std.text.Builder`.
- **ISO WKB & PostGIS EWKB Binary & Hex Codecs (`wkb.blood`):**
  - Full NDR (Little-Endian `0x01`) and XDR (Big-Endian `0x00`) decoder (`from_wkb`,
    `from_wkb_with_limits`, `from_wkb_prefix`, `from_wkb_hex`, `from_wkb_hex_bytes`) supporting
    both ISO WKB codes (`1..7`, `+1000`/`+2000`/`+3000`) and PostGIS EWKB flags (`0x80000000` Z,
    `0x40000000` M, `0x20000000` SRID + `u32`), plus hybrid ISO+EWKB combinations and `POINT EMPTY`
    via canonical `NaN` ordinates.
  - Anti-DoS bounds checking (`WkbLimits { max_depth: 64, max_coords: 16_777_216 }`) validating
    counts against remaining bytes *before* any `Vec.with_capacity` allocation.
  - Single-allocation encoders (`to_wkb`, `to_ewkb`, `to_wkb_into`, `to_ewkb_into`, `to_wkb_hex`,
    `to_ewkb_hex`) backed by exact `wkb_encoded_len` / `ewkb_encoded_len`.
  - Zero-allocation binary validator (`validate_wkb`, `validate_wkb_with_limits`) verified with
    `@budget(max_heap_allocs: 0)` and differential parity against `from_wkb`.
- **RFC 7946 GeoJSON Bridge (`geojson.blood`):**
  - `to_geojson`, `to_geojson_into` (via `std.json.Writer`), and `from_geojson`, `from_geojson_bytes`
    (via `std.json.Value`) covering all 7 OGC geometry types, `XY`/`XYZ`/`XYZM` positions, empty
    geometries, non-finite coordinate rejection, and `MAX_GEOJSON_DEPTH = 64` guard.
- **Verification & Test Suite:**
  - 27 unit, conformance, security, zero-allocation (`@budget(max_heap_allocs: 0)`), and `std.Tape`
    property/fuzz tests porting key cases from `georust/wkt` plus full ISO WKB / PostGIS EWKB and
    GeoJSON test coverage.
