# ma-verify-e156

An E156 micro-paper: **automated internal-consistency verification of
meta-analysis outputs**, demonstrated by independently re-verifying 850 published
Cochrane meta-analysis comparisons.

- **Paper (7-sentence E156 body):** [`E156-PROTOCOL.md`](E156-PROTOCOL.md)
- **Page:** `index.html` (GitHub Pages)
- **Tool:** `ma-verify`, part of [overmind](https://github.com/mahmood726-cyber/overmind)
  (`overmind/intelligence/ma_verify.py`) — open, deterministic, offline.

## What it shows
`ma-verify` checks nine prespecified statistical invariants on a table of
meta-analysis results (CI contains the estimate; significance ⇔ CI excludes the
null; `conclusion_changed` flag correctness; I²/τ² coherence; HKSJ CI-width
monotonicity; SE-ratio integrity; …). Run over 850 random-effects comparisons
from the MAFI corpus (4,424 Cochrane meta-analyses), every applicable
internal-consistency invariant held, and the tool flagged 182 small-study
comparisons where the Hartung–Knapp SE degenerated to zero.

## Honest scope
This contributes the **verification tool and independent re-check**, not the
underlying effect estimates or the standard-vs-HKSJ comparison — those are from
the source MAFI study (accepted, *Research Synthesis Methods*). The checker
verifies *internal statistical consistency*, **not** data fabrication, study
eligibility, or clinical validity.

## Reproduce
Data (not duplicated here): `github.com/mahmood726-cyber/pairwise70` →
`analysis/comparison_output/MA4_HKSJ_comparison.csv`.
```
overmind ma-verify --csv <pairwise70>/analysis/comparison_output/MA4_HKSJ_comparison.csv
```

MIT.
