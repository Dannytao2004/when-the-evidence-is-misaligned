# When the Evidence Is Misaligned: Which RAG System Comparisons Survive Annotation Errors?

**Haojie Tao (陶浩杰)** · Preprint · 27 December 2026 (UTC) · Version 1.0.1 · Not peer reviewed

[Read the paper](paper.pdf) · [Version 1.0.1](https://github.com/Dannytao2004/when-the-evidence-is-misaligned/releases/tag/v1.0.1) · [Citation](CITATION.cff)

How much of a retrieval-augmented generation leaderboard can we trust when the evidence shown to assessors is wrong?

Five of the 17 public TREC 2025 RAG assessment sheets display the wrong passage on a total of 1,222 rows. We let every affected label vary over its allowed values and check whether each pair of systems keeps its original order in weighted recall.

| Released score gap | Comparisons that keep their order | Share |
| --- | ---: | ---: |
| Below 0.05 | 36 of 160 | 22.5% |
| At least 0.10 | 652 of 690 | 94.5% |
| All nonzero gaps | 775 of 989 | 78.4% |

The main analysis keeps the original set of scored rows fixed. The 214 unresolved comparisons may still retain their original order. If we also treat missing passages and their previously unlabelled rows as uncertain, 584 comparisons retain their order and first place is no longer guaranteed.

## Supporting results

- [Supplement](supplement.pdf) covers the audit, matching decisions, assumptions, and sensitivity analyses.
- [Weighted-recall comparisons](comparisons.csv) gives counts by score gap and system type. The scenarios cover misalignment (MIS), missing passage text (TXT), both issues (BOTH), and both issues with previously unlabelled missing-text rows added (BLANK). The kept_share column is a fraction.
- [Alternative run matches](sensitivity.csv) changes one assignment at a time. A shared uncertain row with identical weights cancels in the score difference. Each row includes the one released tie.

## Citation

Tao, Haojie (2026). *When the Evidence Is Misaligned: Which RAG System Comparisons Survive Annotation Errors?* Preprint, version 1.0.1. https://github.com/Dannytao2004/when-the-evidence-is-misaligned/releases/tag/v1.0.1

[SHA-256 checksums](SHA256SUMS) cover the files in this release.
