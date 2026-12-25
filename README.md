# OpenPhysics-Bench Problem 8 (`qcode-distance-lb`)

From-scratch discovery and exact verification of 11 record-improving small qubit stabilizer codes (`[[n, k, d]]`, `n <= 30`) beating the `rule1126` benchmark baseline (derived from Markus Grassl's `codetables.de`, fetched 2026-11-01) — including **two codes (`[[22,9,5]]` and `[[30,6,8]]`) not present in the live accepted Physics Commons record `#823`**.

Citing [OpenPhysics-Bench](https://openrsi.foundation/openrsi-physics/#task-qcode-distance-lb) and [Grassl's Code Tables](https://www.codetables.de/QECC/Tables_color.php?q=4&n0=17&n1=30&k0=3&k1=10).

## Official Checker Verdict

Exact output of the unmodified OpenPhysics-Bench `check.py` (saved in [`check_output.txt`](check_output.txt)):

```json
{"valid": true, "level": "A", "milestone": "L4", "score": 100.0, "message": "11 codes verified; 11 open cells reached; improves the record at [[17,5,5]] (record 4), [[20,7,5]] (record 4), [[21,8,5]] (record 4), [[22,9,5]] (record 4), [[23,10,5]] (record 4), [[24,4,7]] (record 6), [[24,7,6]] (record 5), [[24,8,6]] (record 5), [[25,7,6]] (record 5), [[25,8,6]] (record 5), [[30,6,8]] (record 7); distance gain 11", "raw_score": 11.55, "gain": 11, "cells_reached": 11, "gain_table": 11, "record_version": "rule1126", "cells": {"17,5": 5, "20,7": 5, "21,8": 5, "22,9": 5, "23,10": 5, "24,4": 7, "24,7": 6, "24,8": 6, "25,7": 6, "25,8": 6, "30,6": 8}}
```

- **Submission file**: [`submission/codes.json`](submission/codes.json) (7,267 bytes, SHA-256 `76c838070600114c5e9ddb208979be07e693d75f0f0fb4307d5e97555ddfbd83`)
- **Total supports checked**: `sum C(n, d-1) = 2,391,044` (limit `60,000,000`)

## Summary of Verified Codes

| Code `[[n,k,d]]` | `rule1126` lower | Grassl upper | Checks `r=n-k` | `C(n,d-1)` | Origin (from scratch) | Status vs `#823` & `#57` |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| `[[17,5,5]]` | 4 | 5 | 12 | 2,380 | Binary-symplectic CRT (`m=5`) | In `#823` (closes upper bound 5) |
| `[[20,7,5]]` | 4 | 5 | 13 | 4,845 | Binary-symplectic CRT (`m=5, s=4, f=0`) | In `#823` (closes upper bound 5) |
| `[[21,8,5]]` | 4 | 5 | 13 | 5,985 | Binary-symplectic CRT (`m=7`) | In `#823` (closes upper bound 5) |
| **`[[22,9,5]]`** | **4** | **5** | **13** | **7,315** | **Local-move SA with reheating over binary-symplectic CRT (`m=5, s=4, f=2`, `ai=1, rs=412, rh=1, st=4565`, 108.7 s)** | **NOT in `#823`** (in `#57` / `as1-qcode-astra-1`; closes upper bound 5) |
| `[[23,10,5]]` | 4 | 5 | 13 | 8,855 | Binary-symplectic CRT (`m=11, s=2, f=1`) | In `#823` (closes upper bound 5) |
| `[[24,4,7]]` | 6 | 8 | 20 | 134,596 | `Z_6 x GF(4)*` SA over `GF(4)[x]/(x^6-1)` (`s=4`, 3.39 s) | In `#823` |
| `[[24,7,6]]` | 5 | 7 | 17 | 42,504 | Derived: 1-check subcode of our `[[24,8,6]]` (adjoining one nontrivial logical operator) | In `#823` |
| `[[24,8,6]]` | 5 | 6 | 16 | 42,504 | `Z_6 x GF(4)*` SA over `GF(4)[x]/(x^6-1)` (`s=4`, 1.00 s) | In `#823` (closes upper bound 6) |
| `[[25,7,6]]` | 5 | 7 | 18 | 53,130 | Generalized `GF(4)` CRT SA (`m=3, lam=1, s=8, f=1`, `ai=7, rs=7, st=218`, 1.39 s) | In `#823` (also note Luo et al., arXiv:2611.07962, cited in `#823`) |
| `[[25,8,6]]` | 5 | 7 | 17 | 53,130 | Derived: 1-qubit ancilla extension of our `[[24,8,6]]` (appending `I` to all checks and adding `I^24 Z`) | In `#823` |
| **`[[30,6,8]]`** | **7** | **9** | **24** | **2,035,800** | **Binary-symplectic CRT (`m=15, s=2, f=0`, trial 182,412, 101.0 s)** | **NOT in `#823`** (in `#57` / `as1-qcode-astra-1`) |

## Comparison vs Live GitHub Records

- **Accepted record `#823`** (12 gains over `rule1126`): `[[17,5,5]]`, `[[20,7,5]]`, `[[21,8,5]]`, `[[23,10,5]]`, `[[24,4,7]]`, `[[24,7,6]]`, `[[24,8,6]]`, `[[25,7,6]]`, `[[25,8,6]]`, `[[27,6,7]]`, `[[27,10,6]]`, `[[28,7,7]]`.
  - This submission matches 9 of those 12 cells (7 independent constructions + 2 derived from `[[24,8,6]]`) and **adds 2 independent cells absent from `#823`: `[[22,9,5]]` (closing Grassl's `[[22,9]]` cell at its proven upper bound `5`) and `[[30,6,8]]` (distance 8 on 30 qubits)**.
  - We did not recover `#823`'s `[[27,6,7]]`, `[[27,10,6]]`, or `[[28,7,7]]` in this run, so `#823` still holds 3 cells not included here while this submission adds 2 cells not included in `#823`.
- **Open status issue `#57`** (discussing the earlier `as1-qcode-astra-1` OpenPhysics-Bench run): notes 6 cells outside `#823` (`[[18,3,6]]`, `[[19,3,6]]`, `[[22,9,5]]`, `[[26,9,6]]`, `[[29,8,7]]`, `[[30,6,8]]`). Both new cells here (`[[22,9,5]]` and `[[30,6,8]]`) are among those 6; neither is claimed as novel relative to `as1-qcode-astra-1`. All generator matrices were discovered independently from scratch with no code or generator matrices downloaded from any existing submission or table.

## Methodology

All codes were found from scratch using custom C++17 / OpenMP search engines with exact meet-in-the-middle distance screening (open-addressing hash chaining with exact degeneracy verification) followed by exact support-rank verification and final independent verification by the unmodified OpenPhysics-Bench `check.py`:

1. **Binary-symplectic CRT search** over `GF(2)[x]/(x^m - 1)` with fixed qubits (`s` cyclic `m`-blocks + `f` fixed qubits), canonicalized by `Z_m` shifts — directly produced `[[17,5,5]]`, `[[20,7,5]]`, `[[21,8,5]]`, `[[23,10,5]]`, and `[[30,6,8]]` (`m=15, s=2, f=0, r=24`, trial 182,412, 101.0 s).
2. **Local-move CRT Simulated Annealing with reheating and per-assignment tracking** (`sa_symp_local`, `sa_qcode_crt`, `sa_qcode_m6`):
   - Single-vector mutations inside isotropic `S`-slot bases and symmetrically orthogonal `(C1, C2)` `P`-slot bases, plus occasional full-slot resamples, sawtooth reheating from local minima, and per-dimension-assignment energy tracking.
   - `sa_symp_local` on `GF(2)[x]/(x^5 - 1)` with `s=4, f=2, r=13` found `[[22,9,5]]` at `assign_idx=1` (`rs=412, rh=1, st=4565`, 108.7 s) after an earlier two-assignment run exposed `a0=197` vs `a1=1`.
   - `sa_qcode_m6` on `GF(4)[x]/(x^6 - 1)` found `[[24,8,6]]` (1.00 s) and `[[24,4,7]]` (3.39 s).
   - `sa_qcode_crt` on `GF(4)[x]/(x^3 - 1)` (`s=8, f=1, r=18`) found `[[25,7,6]]` (1.39 s, `ai=7, rs=7, st=218`).
3. **Standard stabilizer derivations**:
   - `[[24,7,6]]` from `[[24,8,6]]` by adjoining one nontrivial logical operator (1-check subcode).
   - `[[25,8,6]]` from `[[24,8,6]]` by appending an ancilla qubit in a fixed `Z` stabilizer (`I^24 Z`).

## Contents

- `submission/codes.json` — 11 stabilizer codes in the checker JSON schema.
- `check_output.txt` — exact stdout of unmodified `check.py`.
- `log.md` — concise chronological discovery and verification log (including key near-hits and negative runs).
- `README.md` — this summary.

No benchmark task files, target tables, or checker scripts are redistributed in this repository.

## License

Text and data under CC BY 4.0.
