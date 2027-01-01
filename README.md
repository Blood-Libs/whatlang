# `whatlang` — Pure Blood Natural Language & Unicode Script Detection

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/whatlang/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/whatlang/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/whatlang@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/whatlang/](https://blood-libs.github.io/whatlang/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 5.319 ms | 35.084 ms | **Blood 6.60× faster** |
| WASM32 `Oz` gz | 62.5 KiB | 72.1 KiB | -13% |
| Native ELF / RSS | 268.9 KiB / 2204 KiB | 556.6 KiB / 2664 KiB | -52% ELF |
| LLVM Tests | 60/60 passed (0.79s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, high-performance **natural language and Unicode writing system detection library**
in pure **Blood `v0.0.26`** with full semantic parity against
[`greyblake/whatlang-rs`](https://github.com/greyblake/whatlang-rs) (`whatlang` `0.18.0`,
6.92M+ downloads, `MIT`).

## Capabilities & Scope

- **All 25 Unicode Scripts (`scripts.blood`, `types.blood`):**
  - `Script` (`@derive(Copy, Eq, Hash, Show)`) covering `Arabic`, `Armenian`, `Bengali`,
    `Cyrillic`, `Devanagari`, `Ethiopic`, `Georgian`, `Greek`, `Gujarati`, `Gurmukhi`,
    `Hangul`, `Hebrew`, `Hiragana`, `Kannada`, `Katakana`, `Khmer`, `Latin`, `Malayalam`,
    `Mandarin`, `Myanmar`, `Oriya`, `Sinhala`, `Tamil`, `Telugu`, and `Thai`.
  - Zero-allocation `detect_script_bytes` / `detect_script` with 32-byte SIMD ASCII fast
    path and range-dispatched non-ASCII classifier (`@budget(max_heap_allocs: 0)`).
  - Case-insensitive `Script.from_name` / `Script.from_name_bytes`, `Script.name`,
    `Script.langs`, zero-alloc `Script.lang_count` / `Script.lang_at`, `Script.all`.
- **All 70 ISO 639-3 Languages (`types.blood`, `tables.blood`, `detect.blood`):**
  - `Lang` (`@derive(Copy, Eq, Hash, Show)`) with `code()`, `name()`, `eng_name()`,
    `script()`, `id()`, `from_id()`, `all()`, and zero-allocation `from_code()` /
    `from_code_bytes()`.
  - Full `whatlang 0.18.0` combined model (`Method.Combined` weighting character alphabets
    and 300-trigram frequency profiles), plus `Method.Trigram` and `Method.Alphabet`.
  - Mandarin vs. Japanese kana-percentage heuristic (`> 20%`, `> 5%`, `> 2%`), single-language
    script fast paths, and exact `calculate_confidence` / `Info.is_reliable()` (`> 0.9`).
- **Zero-Allocation Bitmask `Detector` (`types.blood`, `detect.blood`):**
  - `Detector` (`@derive(Copy, Eq, Show)`) stores allow/deny filters in a 70-bit bitmask
    (`mask_lo` + `mask_hi`, 0 heap allocations) with `Detector.new()`,
    `Detector.with_allowlist(...)`, `Detector.with_denylist(...)`, `allow_lang`, `deny_lang`,
    `with_method`, `detect`, `detect_bytes`, `detect_lang`, `detect_lang_bytes`,
    `detect_script`, and `detect_script_bytes`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Compact static inverted trigram index (`tables.blood`, 89.65 KiB total):**
  - Instead of scanning all 37 × 300 = 11,100 Latin profile trigrams against a heap `HashMap`,
    all 15,300 profile entries across 51 multi-language script languages (7,016 unique
    trigrams) are compiled into a flat `(id1, id2)` direct-indexed bigram bucket table with
    sorted 1-byte `id3` leaves (avg 2–4 bytes) and packed `u16` `(lang_idx << 9) | rank`
    postings.
  - Fused single-pass UTF-8 decoding, exact Unicode 16.0 lowercasing (including Turkish
    `U+0130` `'İ' -> 'i' + '\u{0307}'`), alphabet bitmask counting, and trigram counting.
  - **Tiered zero-allocation execution:** stack open-addressing hash tables for inputs
    `<= 256` bytes (Tier 1, ~4 KiB) and `257..=1024` bytes (Tier 2, ~16 KiB) — verified
    under `@budget(max_heap_allocs: 0)` — with automatic dynamic growth (Tier 3) for
    multi-kilobyte documents and partial introsort truncated at `TEXT_TRIGRAMS_SIZE = 600`.
- **Verified & fuzz-hardened:** 60 tests across `whatlang_tests.blood` and
  `budget_property_tests.blood` covering all 70 languages, all 25 scripts, exact IEEE-754
  `confidence` parity (`1e-12`), allowlist/denylist regression cases, Tier 1/2/3 boundaries
  and rehashing, 5 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property tests, and
  2 zero-trap fuzz suites.

## Installation

Add `whatlang` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "whatlang", git: "https://github.com/Blood-Libs/whatlang", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Detect Language, Script & Confidence

```blood
let info: whatlang.Info = whatlang.detect(
    "Ĉu vi ne volas eklerni Esperanton? Bonvolu! Estas unu de la plej bonaj aferoj!"
) ?? whatlang.Info.new(.Latin, .Eng, 0.0)

assert info.lang == .Epo
assert info.script == .Latin
assert info.is_reliable()
assert info.lang.code() == "epo"
assert info.lang.eng_name() == "Esperanto"
```

### Zero-Allocation Filtered Detection

```blood
let allow: [whatlang.Lang; 2] = [.Eng, .Rus]
let det: whatlang.Detector = whatlang.Detector.with_allowlist(allow)
assert det.detect_lang_bytes("There is no reason not to learn Esperanto.") == .Some(.Eng)

let deny: [whatlang.Lang; 2] = [.Eng, .Ita]
let det2: whatlang.Detector = whatlang.Detector.with_denylist(deny)
assert det2.detect_lang_bytes("Jen la trinkejo fermitis, ni iras tra mallumo kaj pluvo.") == .Some(.Epo)

assert whatlang.detect_script_bytes("Привет всем!") == .Some(.Cyrillic)
```

## Parity & Coverage vs Upstream `whatlang 0.18.0`

| Capability | Upstream `whatlang 0.18.0` | `whatlang` `v0.1.0` |
|---|---|---|
| 25 Unicode `Script` variants + exact code-point ranges | Yes | Yes (SIMD ASCII fast path) |
| 70 ISO 639-3 `Lang` variants (`code`, `name`, `eng_name`, `from_code`) | Yes | Yes (`+ script()`, zero-alloc `from_code_bytes`) |
| `detect`, `detect_lang`, `detect_script` | Yes | Yes (`+ *_bytes` zero-alloc APIs) |
| `Info { script, lang, confidence, is_reliable }` | Yes | Yes (`@derive(Copy, Eq, Show)`) |
| `Detector::with_allowlist` / `with_denylist` | Yes (`Vec<Lang>`) | Yes (70-bit bitmask, 0 allocs) |
| Combined Alphabet + Trigram scoring (`Method`) | Yes | Yes (`Combined`, `Trigram`, `Alphabet`) |
| Mandarin / Japanese kana-percentage heuristic | Yes | Yes (exact thresholds) |
| `serde` / `enum-map` / `arbitrary` optional derives | Optional features | Out of scope (zero external deps) |

## Known Limitations

- Optional third-party Rust ecosystem trait derives (`serde`, `enum-map`, `arbitrary`) are
  intentionally omitted to keep `whatlang` dependency-free (`std` only).
- Inputs larger than 1,024 bytes automatically fall back from the zero-allocation stack
  trigram tables (Tiers 1 & 2) to a dynamically grown open-addressing table (Tier 3) to
  preserve exact parity on arbitrarily large documents without stack-size limits.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `whatlang` 0.18.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`14763891770693036224`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 281-whatlang Benchmark Workload (Multilingual Natural Language & Script Identification)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 5.319 ms/call | 35.084 ms/call | **Blood 6.60× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2204 KiB | 2664 KiB | -17% |
| **Native ELF binary** (stripped release) | 268.9 KiB | 556.6 KiB | -52% |
| **Release build time** (cold) | 2.5s | 4.7s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 6.101 ms/call | 50.791 ms/call | **Blood 8.32× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 126.5 KiB / **65.8 KiB** | 283.7 KiB / 76.4 KiB | -14% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 109.6 KiB / **62.5 KiB** | 256.1 KiB / 72.1 KiB | -13% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0` (0.79s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 6.60× faster natively** (`5.319 ms` vs `35.084 ms`) and **Blood is 8.32× faster in WASM32** (-13% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -17% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
