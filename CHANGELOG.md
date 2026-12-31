# Changelog

All notable changes to `whatlang` (`Blood-Libs/whatlang`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Metadata (`types.blood`):** all 25 `Script` variants (`all`, `id`,
  `from_id`, `name`, `from_name`, `from_name_bytes`, `langs`, zero-alloc `lang_count`/
  `lang_at`), all 70 ISO 639-3 `Lang` variants (`all`, `id`, `from_id`, `code`, `name`,
  `eng_name`, `script`, `from_code`, zero-alloc `from_code_bytes`), `Method` (`Combined`,
  `Trigram`, `Alphabet`), `Info` (`script`, `lang`, `confidence`, `is_reliable`), and
  zero-allocation 70-bit bitmask `Detector` (`new`, `with_allowlist`, `with_denylist`,
  `allow_lang`, `deny_lang`, `with_method`, `is_allowed`).
- **SIMD-Accelerated Script Detector (`scripts.blood`):** `detect_script_bytes` and
  `detect_script`, `is_stop_char`, all 25 `is_*_char` Unicode range predicates, and
  32-byte SIMD ASCII scanning with zero heap allocations.
- **Compact Static Tables (`tables.blood`):** unified 5-script inverted trigram index
  (7,016 unique trigrams, 15,300 postings across 51 languages in 85.1 KiB), Latin &
  Cyrillic alphabet bitmasks, and compressed Unicode 16.0 lowercase mapping runs
  (89.65 KiB total).
- **Zero-Allocation Detection Engine (`detect.blood`):** `detect`, `detect_bytes`,
  `detect_lang`, `detect_lang_bytes`, `calculate_confidence`, fused single-pass UTF-8
  decoding/lowercasing/alphabet/trigram counting with Tier 1 (`<= 256B`) and Tier 2
  (`<= 1024B`) zero-alloc stack hash tables, Tier 3 dynamic fallback (`> 1024B`),
  in-place partial introsort, and Mandarin/Japanese kana heuristic.
- **Verification Suite:** 60 tests across `whatlang_tests.blood` and
  `budget_property_tests.blood` covering all 70 languages, all 25 scripts, exact IEEE-754
  confidence parity against `whatlang 0.18.0`, 5 `@budget(max_heap_allocs: 0)` proofs,
  5 `std.Tape` property tests, and 2 zero-trap fuzz suites.
