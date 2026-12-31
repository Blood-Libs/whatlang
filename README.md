# `whatlang` — Pure Blood Natural Language & Unicode Script Detection

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/whatlang@v0.1.0 --name whatlang` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
