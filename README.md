# unicode

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1485776070.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872169523&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Unicode 17 property queries and bidirectional ordering in freestanding x86-64
assembly. The library provides bidi classes, scripts, paired brackets,
mirroring, canonical decomposition/composition queries and UAX #9 ordering.
It has no terminal, font, window-system or runtime-library dependency.

## Build and use

```sh
asmr build --release --no-check
asmr test --no-check
```

Add `unicode = "0.1.1"` to `[dependencies]` in `asmr.toml`, run `asmr sync`,
include `unicode/unicode.inc` and link `libunicode.a`.
The public functions use the SysV x86-64 register convention:

| Function | Input and result |
| --- | --- |
| `unicode_bidi` | UTF-32 array, count, base direction, levels, order; returns ordered count and resolved base direction |
| `unicode_properties` | Unicode scalar to packed layout properties |
| `unicode_script` | Packed properties from `unicode_properties` to OpenType script tag |
| `unicode_mirror` | Scalar to mirrored scalar, retaining scalars without a mapping |
| `unicode_bracket` | Scalar to paired bracket and bracket type |
| `unicode_compose` | Canonical pair to composed scalar when available |
| `unicode_decompose` | Scalar to its canonical decomposition when available |

`unicode_bidi` accepts at most 16,384 scalars. The base direction is `-1` for
automatic, `0` for left-to-right or `1` for right-to-left. Removed X9 controls
receive level 255. Output arrays remain unchanged on rejected input. Bidi
ordering uses shared scratch storage and must be called serially; query
functions read immutable tables.

## Unicode data and verification

Latin-1 property queries use generated direct tables. Generated lower bounds
also skip composition and decomposition searches that cannot match. All paths
retain the same Unicode data, return values and register contracts.

The generated tables record SHA-256 hashes of their Unicode 17.0 UCD inputs.
With those files in a local directory, regenerate them with:

```sh
python3 tools/generate_unicode.py /path/to/ucd include/unicode/shaping_unicode.inc
```

The same generator owns the adjacent `shaping_indic_data.inc` table used by
layout consumers. Unicode data terms are in `include/unicode/UNICODE-LICENSE.txt`.
No Unicode data is downloaded during normal builds or tests.

The checked-in conformance fixture covers more than 500 UAX #9 cases and the
suite checks invalid inputs, unchanged outputs on failure and the 16,384-scalar
boundary. `python3 tests/core/test_bidi.py --ucd /path/to/ucd` additionally runs
the full official bidi conformance files. Python and a C linker are test tools.

Extracted from [ztty at `bbd2140bf670`](https://github.com/LIghtJUNction/ztty/tree/bbd2140bf670710344e0997c6e4b36cd64307636).
The public names use the `unicode_` prefix; the implementation remains assembly.
`--no-check` skips ASFF analysis of existing internal register contracts;
assembly and behavioral tests still run. Code is MIT licensed.
