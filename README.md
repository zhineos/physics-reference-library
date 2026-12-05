# physics-reference-library

A curated bibliography for exact and strong-coupling work on the Hubbard model, with an index of the machine-checked (Lean 4) proofs that build on it.

| Path | Contents |
|---|---|
| [`catalog.md`](catalog.md) | Every reference: citation, DOI and arXiv links, topics, the released works that cite it, and related formal proofs. Generated |
| [`formalizations.md`](formalizations.md) | Lean theorems, the claims they prove, and related references, linked to source lines at a pinned commit. Generated |
| [`references.bib`](references.bib) | Master BibTeX file. Generated |
| [`topics/`](topics/) | Short reading indexes by subject |
| [`equation-checks/`](equation-checks/) | Coefficient-level comparisons of our results with published formulas, with scripts |
| [`literature-audits/`](literature-audits/) | Where the prior-art audits of each paper are kept |
| [`sources/`](sources/) | Hand-maintained inputs: BibTeX sets, Crossref DOI list, citation and formalization tables |
| [`tools/`](tools/) | The two build scripts |

## Formal proofs

The Lean proofs live in their own repositories, each pinned to Lean 4.35.0 and Mathlib, so every release keeps a reproducible build. The public releases with machine-checked proofs:

- [`zhineos/hubbard-spectral-moments`](https://github.com/zhineos/hubbard-spectral-moments), release v1.1.0 — 51 theorems for *Spectral Moments of the Projected Hubbard Configuration Graph* ([arXiv:2611.19929](https://arxiv.org/abs/2611.19929); software DOI [10.5281/zenodo.24244236](https://doi.org/10.5281/zenodo.24244236)).
- [`zhineos/hubbard-graph-theorems`](https://github.com/zhineos/hubbard-graph-theorems), release [v1.0.0](https://github.com/zhineos/hubbard-graph-theorems/tree/v1.0.0) — 83 audited declarations for *Weighted Triangle Identities* and *Excess-Doublon Spectral Selection*; statement-to-proof map in [`EVIDENCE.md`](https://github.com/zhineos/hubbard-graph-theorems/blob/v1.0.0/EVIDENCE.md) (DOI [10.5281/zenodo.24723204](https://doi.org/10.5281/zenodo.24723204)).
- [`zhineos/interaction-controlled-pair-dynamics`](https://github.com/zhineos/interaction-controlled-pair-dynamics), release [v1.0.0](https://github.com/zhineos/interaction-controlled-pair-dynamics/tree/v1.0.0) — 67 audited declarations for *Interaction-Controlled Pair Dynamics in a Molecular Hubbard Model*; theorem map in [`PAIR_MOTION_VERIFICATION.md`](https://github.com/zhineos/interaction-controlled-pair-dynamics/blob/v1.0.0/bloch_math/lean/PAIR_MOTION_VERIFICATION.md) (DOI [10.5281/zenodo.24863709](https://doi.org/10.5281/zenodo.24863709)).

The headline theorems of hubbard-spectral-moments are indexed line by line in [`formalizations.md`](formalizations.md); the later repositories document their declarations in their own theorem maps.

Further repositories are added as they are released.

## Rebuilding

```sh
python3 -B tools/build_references.py   # references.bib from sources/ (fetches Crossref records)
python3 -B tools/build_catalog.py      # catalog.md and formalizations.md (fetches the pinned Lean files from GitHub)
```

Both scripts use only the Python standard library and `curl`. They fail on duplicate keys, leftover markup, unresolved DOIs, unknown keys in the tables, and theorems without a stated claim.

## Rules

1. **Check before adding.** Every entry is checked against its DOI record, arXiv record or the reviewed bibliography of a released paper. Anything unverified is noted in the entry's `note` field.
2. **Edit the sources, not the outputs.** `references.bib`, `catalog.md` and `formalizations.md` are generated.
3. **Cite released work only.** `sources/cited-in.tsv` and `sources/formalizations.tsv` list released papers and public repositories. A work's rows are added when it is released.
4. **Papers keep frozen snapshots.** Each released manuscript keeps its own bibliography, copied from this file when the paper is frozen, and never depends on this mutable file.

## License

Bibliographic metadata is factual and may be reused freely. The scripts are released under Apache-2.0, as for the related software repositories.
