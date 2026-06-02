# E156 — Automated internal-consistency verification of meta-analysis outputs

- **Project:** ma-verify (meta-analysis invariant checker)
- **Date:** 2026-06-02
- **GitHub user:** mahmood726-cyber
- **Dashboard:** index.html (GitHub Pages)
- **Tool:** `overmind ma-verify --csv <results.csv>` (open, deterministic, offline)
- **Demonstration corpus:** the published per-comparison results of the MAFI study
  (4,424 Cochrane meta-analyses / 473 systematic reviews; standard vs Hartung–Knapp
  comparison table, 850 comparisons). Data source is an existing, peer-accepted
  analysis; this work contributes the *independent verification*, not the underlying
  effect estimates or the HKSJ comparison (which are the source study's).

## CURRENT BODY

Can AI-assisted evidence-synthesis outputs be automatically verified for internal statistical consistency at scale, rather than trusted or manually audited? We examined 850 random-effects comparisons from 4,424 Cochrane meta-analyses, each reporting pooled effect, standard and Hartung-Knapp errors, intervals, heterogeneity, and significance. A deterministic open tool, ma-verify, tested nine prespecified invariants per comparison, including interval containment, significance–interval agreement, conclusion-change flags, and I-squared–tau-squared coherence. The primary estimand, the proportion of comparisons satisfying every applicable invariant, was complete: all 850 passed interval and significance checks, and no conclusion-flag or heterogeneity-coherence contradiction was found. Robustness probing flagged 182 comparisons where the Hartung-Knapp error degenerated to zero at small study counts, reflecting known small-sample instability rather than transcription error. Machine-checkable invariants can independently confirm published synthesis outputs cohere, converting reproducibility from manual audit into a fast, deterministic, repeatable gate. The checker verifies internal statistical consistency, not data fabrication, study eligibility, or clinical validity, and was demonstrated on a single curated corpus.

## YOUR REWRITE

(blank — Mahmood)

## SUBMITTED: [ ]

## Reproduce

Data lives in the public source repo (not duplicated here):
`github.com/mahmood726-cyber/pairwise70` → `analysis/comparison_output/MA4_HKSJ_comparison.csv`.

```
overmind ma-verify --csv <pairwise70>/analysis/comparison_output/MA4_HKSJ_comparison.csv
```

Checks: k≥2; finite SE/τ²; CI contains θ; significance ⇔ CI excludes null (std + HKSJ);
conclusion_changed ⇔ sig_std≠sig_hksj; I²/τ² coherence; HKSJ CI-width monotonicity;
se_ratio integrity. Source: overmind/intelligence/ma_verify.py.
