# Selective Forgetting Certificates

Exact recognition of affine flats attaining the 5V/12 bound in linear four-matching systems, and logarithmic search under a near-extremal promise.

## Main results

1. **Exact recognition of the 5V/12 bound**  
   Deterministic polynomial-time algorithm that decides exact attainment, constructs an extremal flat when one exists, and counts the distinct extremal flats. Equality is literal. Verified on the 300-point extremizer (one flat of dimension 125) and the 48-point cube (three flats of dimension 20).

2. **Logarithmic search under a near-extremal promise**  
   If every satisfiable input is promised a flat within O(log V) of the universal bound 5V/12, a deterministic polynomial-time algorithm recovers a valid coloring by extracting small autarkies and searching a residual of size O(k). A polynomial guarantee for any efficiently testable super-logarithmic allowance would give a subexponential-time algorithm for sparse 3-SAT. That is ruled out if the Exponential Time Hypothesis holds; two October 2026 preprints claim it does not, and if either is correct the converse rules nothing out. Whether the guarantee extends beyond O(log V) is open.

3. **Residual-certificate protocols**  
   Constant-round residual-name exchange excludes the three-way pattern “B and C but not A” on the explicit overlapping family, including the connected 11,645-vertex instances replayed by `code/verify.py --prior`. Independent residuals admit zero exclusions.

## Open problem

The Residual Exclusion Problem (one false nonempty pattern on every colorable seven-source compiler input) remains open. It has a deterministic polynomial-time solution if and only if P = NP.

## Contents

- `paper/Selective_Forgetting_Certificates.md` — markdown source of the Zenodo working paper (corrected file, November 2026)
- `paper/Safe_Forgetting_Exact_and_Near_Extremizers.md` — detailed recognition and search note
- `results/` — development summaries; the larger scaling runs and barriers listed in `results/MAXIMUM_COMPLEXITY_PUSH.md` have no programs or output records in this repository and are not claimed by the paper
- [Verification package](code/README.md) — Python implementations, proofs, recorded results, and both prior replay archives

## Reproduce the results

From a fresh clone, use Python 3.10 or later. The verifier uses only the Python standard library and runs offline.

```sh
git clone https://github.com/darbybailey/selective-forgetting-certificates.git
cd selective-forgetting-certificates
python3 code/verify.py
```

The command reruns 12 suites and compares their output with the recorded JSON. Run `python3 code/verify.py --prior` to also replay the 18 three-actor suites and six weighted-coloring suites.

| Recognition case | Points | Extremal dimension | Distinct extremal flats |
|---|---:|---:|---:|
| Connected extremizer (`connected_25`) | 300 | 125 | 1 |
| Cube (`cube`) | 48 | 20 | 3 |

To inspect the regenerated counts for these cases, run `python3 code/recognition/run.py` and look for `sharp_flats_by_weighted_count` in the two named records. Each attains dimension exactly `5V/12`. [Recorded results](code/recognition/RESULTS.json) · [Recognition proof](code/overlap/RECOGNITION.md)

## Citation

Version 1.0 of the working paper is published on Zenodo: [https://zenodo.org/records/24490104](https://zenodo.org/records/24490104).

- Version DOI (v1.0): [10.5281/zenodo.24490104](https://doi.org/10.5281/zenodo.24490104)
- Concept DOI (all versions): [10.5281/zenodo.24490103](https://doi.org/10.5281/zenodo.24490103)

Darby Bailey McDonough, Pip Projects, Inc. / Digital Sidewalk Lab. ORCID [0000-0003-4072-6191](https://orcid.org/0000-0003-4072-6191). Released 2026-11-23. The deposit cites commit `1f5d5be2044f027cc0ca17d4d94ba71054211fbf`.

Paper and documentation are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Companion code and the verification harness are [MIT](LICENSE). Machine-readable metadata is in [`CITATION.cff`](CITATION.cff).

```bibtex
@misc{mcdonough2026selective,
  author       = {McDonough, Darby Bailey},
  title        = {Selective Forgetting Certificates: Exact Recognition of Affine Flats Attaining the 5V/12 Bound in Linear Four-Matching Systems},
  year         = {2026},
  month        = nov,
  publisher    = {Zenodo},
  version      = {1.0},
  doi          = {10.5281/zenodo.24490104},
  url          = {https://doi.org/10.5281/zenodo.24490104},
  note         = {Darby Bailey McDonough, ORCID: 0000-0003-4072-6191}
}
```

## Status

Working paper. Independent review and priority checking remain open. P versus NP remains open.
