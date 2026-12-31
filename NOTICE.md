# NOTICE

`whatlang` (`Blood-Libs/whatlang`) is an independent, clean-room pure Blood
implementation of natural language identification and Unicode writing system
detection for all 70 ISO 639-3 languages and 25 Unicode scripts.

## Upstream Reference Studied

- **Project:** `greyblake/whatlang-rs` (crate `whatlang` `0.18.0`, 6.92M+ downloads on crates.io)
  - **Repository:** <https://github.com/greyblake/whatlang-rs>
  - **Crates.io `whatlang 0.18.0` VCS SHA (`.cargo_vcs_info.json`):** `584009bbdbd715681fc1c144ac986814104bedbc`
  - **Original Author:** Sergey Potapov (Serhii Potapov) and `whatlang-rs` contributors
  - **Original License:** MIT License (`MIT`)

## Semantics Implemented

- **All 25 Unicode scripts (`scripts.blood`, `types.blood`):** exact Unicode code-point
  range coverage matching `whatlang 0.18.0` (`Arabic`, `Armenian`, `Bengali`, `Cyrillic`,
  `Devanagari`, `Ethiopic`, `Georgian`, `Greek`, `Gujarati`, `Gurmukhi`, `Hangul`,
  `Hebrew`, `Hiragana`, `Kannada`, `Katakana`, `Khmer`, `Latin`, `Malayalam`, `Mandarin`,
  `Myanmar`, `Oriya`, `Sinhala`, `Tamil`, `Telugu`, `Thai`) with SIMD-accelerated ASCII
  script counting.
- **All 70 ISO 639-3 languages (`types.blood`, `tables.blood`, `detect.blood`):**
  exact ISO 639-3 codes (`code()`, `from_code()`, `from_code_bytes()`), native autonyms
  (`name()`), English names (`eng_name()`), script associations, and 300-trigram profiles
  across the 5 multi-language scripts (`Latin` 37, `Cyrillic` 6, `Arabic` 3, `Devanagari` 3,
  `Hebrew` 2) stored as a compact static inverted bigram-bucket index (`89.65 KiB` total
  including alphabet bitmasks and Unicode 16.0 lowercase runs).
- **Scoring & confidence (`detect.blood`):** exact combined alphabet + trigram weighted
  scoring (`Method.Combined`), pure `Method.Trigram`, pure `Method.Alphabet`,
  Mandarin/Japanese kana-ratio heuristic, `calculate_confidence`, `RELIABLE_CONFIDENCE_THRESHOLD`
  (`> 0.9`), and zero-allocation 70-bit bitmask `Detector` allowlist/denylist filters.

All Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
