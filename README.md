# wkt_wkb

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/wkt-wkb/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/wkt-wkb/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/wkt-wkb@v0.1.0 --name wkt_wkb`
> **Docs & Benchmarks:** [blood-libs.github.io/wkt-wkb/](https://blood-libs.github.io/wkt-wkb/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.088 ms | 0.112 ms | **Blood 1.27× faster** |
| WASM32 `Oz` gz | 28.0 KiB | 32.7 KiB | -14% |
| Native ELF / RSS | 201.3 KiB / 1656 KiB | 340.8 KiB / 2208 KiB | -41% ELF |
| LLVM Tests | 27/27 passed (0.98s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` geospatial geometry codecs implementing **OGC Simple Features 1.2.1 WKT / PostGIS EWKT**, **ISO/IEC 13249-3 WKB / PostGIS EWKB** (Little-Endian NDR & Big-Endian XDR, binary & hex), and an **RFC 7946 GeoJSON** bridge.

- **`caps: []` and `0 unsafe`** — 100% pure Blood using only `std`, zero host capabilities, zero C/FFI, and zero external dependencies.
- **Native LLVM, BIR VM & freestanding `wasm32-unknown-unknown`** — portable across every Blood target.
- **Performance-first from day 1** — zero-allocation ASCII case-insensitive WKT lexer over `[u8]` (no per-token `to_uppercase()`), compact `@derive(Copy)` `Coord`, single-buffer pre-allocated WKT (`std.text.Builder`) and WKB (`wkb_encoded_len`) encoders, `load_u32_le`/`load_u64_le` + `swap_bytes` decoding, anti-DoS pre-allocation bounds checks, and verified `@budget(max_heap_allocs: 0)` zero-allocation `validate_wkb` and `infer_type_bytes`.
- **Full OGC + PostGIS interop** — all 7 geometry types, `XY`/`XYZ`/`XYM`/`XYZM`, `EMPTY` geometries/rings/members, `POINT EMPTY` via `NaN` ordinates, ISO & PostGIS `MULTIPOINT`, EWKT `SRID=<u32>;`, ISO `+1000/+2000/+3000` WKB codes, and PostGIS `0x80000000`/`0x40000000`/`0x20000000` EWKB flags + hex.

## Installation

```sh
blood pkg add github:Blood-Libs/wkt-wkb@v0.1.0 --name wkt_wkb
```

## Quick Start

### WKT & PostGIS EWKT

```blood
// Parse WKT or PostGIS EWKT (case-insensitive, ISO or PostGIS MULTIPOINT)
let g: wkt_wkb.Geometry = wkt_wkb.parse_ewkt("SRID=4326;POLYGON Z ((0 0 1, 10 0 2, 10 10 3, 0 0 1))")?
assert g.srid == .Some(4326u32)
assert g.dim == .XYZ
assert g.coord_count() == 4u64

let wkt: str = wkt_wkb.to_wkt(g)   // "POLYGON Z((0 0 1,10 0 2,10 10 3,0 0 1))"
let ewkt: str = wkt_wkb.to_ewkt(g) // "SRID=4326;POLYGON Z((0 0 1,10 0 2,10 10 3,0 0 1))"

// Zero-allocation leading type/dimension inspection
let (kind, dim) = wkt_wkb.infer_type("MULTIPOINT ((10 40), EMPTY)")?
assert kind == .MultiPoint && dim == .XY

// Direct write into a reusable std.text.Builder
let out: std.text.Builder = std.text.Builder.with_capacity(128u64)
wkt_wkb.to_ewkt_into(g, mut out)
```

### ISO WKB & PostGIS EWKB (Binary & Hex)

```blood
let pt: wkt_wkb.Geometry = wkt_wkb.Geometry.point(wkt_wkb.Coord.xy(1.0, 2.0)).with_srid(4326u32)

// Encode ISO WKB (NDR / XDR) or PostGIS EWKB (preserves SRID)
let iso_le: Vec<u8> = wkt_wkb.to_wkb(pt, .Little)
let ewkb_hex: str = wkt_wkb.to_ewkb_hex(pt, .Little)
assert ewkb_hex == "0101000020E6100000000000000000F03F0000000000000040"

// Zero-allocation validation (@budget(max_heap_allocs: 0)) before decoding
wkt_wkb.validate_wkb(iso_le.view_of())?

// Decode binary or hex (ISO WKB and PostGIS EWKB auto-detected)
let back: wkt_wkb.Geometry = wkt_wkb.from_wkb_hex(ewkb_hex)?
assert wkt_wkb.geom_eq(pt, back)
```

### GeoJSON Bridge (RFC 7946)

```blood
let poly: wkt_wkb.Geometry = wkt_wkb.parse_wkt("POLYGON((0 0, 10 0, 10 10, 0 0))")?
let json: str = wkt_wkb.to_geojson(poly)?
let decoded: wkt_wkb.Geometry = wkt_wkb.from_geojson(json)?
assert wkt_wkb.geom_eq(poly, decoded)
```

## Architecture

| File | Responsibility |
|---|---|
| `types.blood` | `Dimension`, `GeometryType`, `Endian`, `Coord`, `BBox`, `GeometryKind`, `Geometry`, `bbox()`, `coord_count()`, `is_empty()`, `geom_eq`, and zero-alloc `WktError`/`WkbError`/`GeoJsonError` |
| `wkt.blood` | Zero-alloc ASCII `[u8]` WKT/EWKT lexer & recursive-descent parser (`MAX_WKT_DEPTH = 64`), `infer_type_bytes`, and `std.text.Builder` writers (`to_wkt`, `to_ewkt`, `to_wkt_into`, `to_ewkt_into`) |
| `wkb.blood` | ISO WKB & PostGIS EWKB decoder/encoder (NDR & XDR), anti-DoS `WkbLimits`, exact `wkb_encoded_len`/`ewkb_encoded_len`, hex codec, and `@budget(max_heap_allocs: 0)` `validate_wkb` |
| `geojson.blood` | RFC 7946 `to_geojson`/`to_geojson_into` (`std.json.Writer`) and `from_geojson`/`from_geojson_bytes` (`std.json.Value`) |

## Parity & Coverage Matrix

| Feature | `georust/wkt` | `wkt_wkb` (`v0.1.0`) | Notes |
|---|---|---|---|
| All 7 OGC geometry types (`Point`..`GeometryCollection`) | Yes | Yes | Plus `LINEARRING` alias |
| Dimensions `XY`, `XYZ`, `XYM`, `XYZM` (spaced & fused `POINTZ`) | Yes | Yes | Zero-alloc ASCII keyword matching on `[u8]` |
| `EMPTY` geometries, rings, and collection members | Yes | Yes | Lossless roundtrip (`POLYGON((...),EMPTY)`, `MULTIPOINT((1 2),EMPTY)`) |
| `MULTIPOINT` ISO parens, PostGIS flat, and mixed syntax | Yes | Yes | Canonical output uses ISO `((x y),...)` |
| Non-finite floats (`NaN`, `inf`, `-inf`, `Infinity`) in WKT | Yes | Yes | `std.text.push_f64_shortest_compact` + `std.num.parse_f64_bytes` |
| `GEOMETRYCOLLECTION` nesting guard | Yes (128) | Yes (64) | Exact `MAX_WKT_DEPTH = 64` |
| `infer_type` / `infer_type_bytes` | Yes | Yes | Verified `@budget(max_heap_allocs: 0)` |
| PostGIS EWKT (`SRID=<u32>;...`, `to_ewkt`, `parse_ewkt`) | No | Built-in | Case-insensitive `SRID`, `to_wkt` strips SRID |
| ISO WKB binary codec (NDR/LE & XDR/BE, `+1000/+2000/+3000`) | Separate crate | Built-in | Single-allocation encode via `wkb_encoded_len` |
| PostGIS EWKB binary & hex (`Z`/`M`/`SRID` flags, `POINT EMPTY` NaN) | Separate crate | Built-in | Anti-DoS count-bomb guards before allocation |
| Zero-allocation `validate_wkb` | Separate crate | Built-in | Verified `@budget(max_heap_allocs: 0)` + fuzz parity with `from_wkb` |
| RFC 7946 GeoJSON bridge (`to_geojson`, `from_geojson`) | Separate crate | Built-in | Rejects non-finite coords; `MAX_GEOJSON_DEPTH = 64` |
| Rust `geo-types` / `geo-traits` / `serde` / `wkt!` macro | Rust-only | N/A | Native Blood structs/enums; use `std.json` for JSON |

### Known Limitations
- **GeoJSON Feature / FeatureCollection:** `geojson.blood` bridges the 7 RFC 7946 Geometry objects (`Point`..`GeometryCollection`); `Feature` / `FeatureCollection` wrappers and GeoJSON `"bbox"`/`"crs"` properties are not parsed.
- **GeoJSON `XYM` coordinates:** Per RFC 7946 §3.1.1 (where the 3rd position element is strictly altitude/Z), `to_geojson` emits `XYM` coordinates as 2D `[x, y]`, while `XY`, `XYZ`, and `XYZM` preserve all 2, 3, and 4 ordinates.
- **SQL/MM curved geometries:** Curved/TIN/PolyhedralSurface types (`CircularString`, `CompoundCurve`, `CurvePolygon`, `MultiCurve`, `MultiSurface`, `TIN`, `PolyhedralSurface`) are outside OGC Simple Features 1.2.1 and are rejected cleanly as invalid types.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`3185413749449039018`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 55-wkt-wkb Benchmark Workload (OGC Simple Features WKT Parse & Canonical Geometry Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.088 ms/call | 0.112 ms/call | **Blood 1.27× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1656 KiB | 2208 KiB | -25% |
| **Native ELF binary** (stripped release) | 201.3 KiB | 340.8 KiB | -41% |
| **Release build time** (cold) | 2.0s | 5.6s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.172 ms/call | 0.193 ms/call | **Blood 1.12× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 74.1 KiB / **30.4 KiB** | 77.5 KiB / 33.0 KiB | -8% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 47.3 KiB / **28.0 KiB** | 60.6 KiB / 32.7 KiB | -14% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (0.98s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.27× faster natively** (`0.088 ms` vs `0.112 ms`) and **Blood is 1.12× faster in WASM32** (-14% `Oz` gz), with `0 unsafe`, `caps: []`, -41% native ELF, and -25% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution and specification credits.
