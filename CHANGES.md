# Release notes

## v1.1.0 / 2026-12-18
- filter_keyword / filter_keywords: match after NFKC normalization and lowercasing, so "SF" also matches "ＳＦ" and "sf"
- sort_by_attr / sort_by_text: 'str' mode compares with Intl.Collator('ja', { numeric: true }), so volume numbers sort as numbers ("2" < "10") and hiragana/katakana are interleaved

## v1.0.0 / 2024-06-24
- github release



