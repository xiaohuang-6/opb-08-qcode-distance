# OpenPhysics-Bench Problem 8 (`qcode-distance-lb`)

Independent reproduction and exact verification from scratch of 11 small qubit stabilizer codes (`[[n, k, d]]`, `n <= 30`) exceeding the frozen `rule1126` benchmark baseline (derived from Markus Grassl's `codetables.de`, fetched 2026-11-01). **No improvement over the published project record is claimed:** nine of the eleven cells are in accepted Physics Commons submission [`#823`](https://github.com/OpenRSI-Foundation/physics-commons/issues/823), and the remaining two (`[[22,9,5]]` and `[[30,6,8]]`) were already listed in the project website's public Problem 8 data ([`data/tasks.json`](https://openrsi.foundation/openrsi-physics/data/tasks.json)) by 2026-12-08 and in discovery [D6](https://openrsi.foundation/openrsi-physics/discoveries/D6/) (`[[22,9,5]]` from the Claude Opus 5.5 run `m1-qcode-claude-1`, and `[[30,6,8]]` from the GPT-6.2 Astra run `as1-qcode-astra-1`).

Citing [OpenPhysics-Bench Problem 8](https://openrsi.foundation/openrsi-physics/#task-qcode-distance-lb), [Discovery D6](https://openrsi.foundation/openrsi-physics/discoveries/D6/), [Problem 8 public data (`data/tasks.json`)](https://openrsi.foundation/openrsi-physics/data/tasks.json), and [Grassl's Code Tables](https://www.codetables.de/QECC/Tables_color.php?q=4&n0=17&n1=30&k0=3&k1=10).

## Official Checker Verdict

Exact output of the unmodified OpenPhysics-Bench `check.py` (saved in [`check_output.txt`](check_output.txt)):

```json
{"valid": true, "level": "A", "milestone": "L4", "score": 100.0, "message": "11 codes verified; 11 open cells reached; improves the record at [[17,5,5]] (record 4), [[20,7,5]] (record 4), [[21,8,5]] (record 4), [[22,9,5]] (record 4), [[23,10,5]] (record 4), [[24,4,7]] (record 6), [[24,7,6]] (record 5), [[24,8,6]] (record 5), [[25,7,6]] (record 5), [[25,8,6]] (record 5), [[30,6,8]] (record 7); distance gain 11", "raw_score": 11.55, "gain": 11, "cells_reached": 11, "gain_table": 11, "record_version": "rule1126", "cells": {"17,5": 5, "20,7": 5, "21,8": 5, "22,9": 5, "23,10": 5, "24,4": 7, "24,7": 6, "24,8": 6, "25,7": 6, "25,8": 6, "30,6": 8}}
```

*(The checker message above compares against the frozen `rule1126` baseline; all 11 cells are already covered by accepted submission `#823` and/or discovery [D6](https://openrsi.foundation/openrsi-physics/discoveries/D6/) (`data/tasks.json`), so this submission is claimed as an independent reproduction rather than a record improvement.)*

- **Submission file**: [`submission/codes.json`](submission/codes.json) (7,267 bytes, SHA-256 `76c838070600114c5e9ddb208979be07e693d75f0f0fb4307d5e97555ddfbd83`)
- **Total supports checked**: `sum C(n, d-1) = 2,391,044` (limit `60,000,000`)

## Summary of Verified Codes

| Code `[[n,k,d]]` | `rule1126` lower | Grassl upper | Checks `r=n-k` | `C(n,d-1)` | Construction (from scratch) | Prior status (`#823`, D6 & `data/tasks.json`) |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| `[[17,5,5]]` | 4 | 5 | 12 | 2,380 | Binary-symplectic CRT (`m=5`) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5; closes upper bound 5) |
| `[[20,7,5]]` | 4 | 5 | 13 | 4,845 | Binary-symplectic CRT (`m=5, s=4, f=0`) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5; closes upper bound 5) |
| `[[21,8,5]]` | 4 | 5 | 13 | 5,985 | Binary-symplectic CRT (`m=7`) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5) & GPT-6.1 Sol (closes upper bound 5) |
| `[[22,9,5]]` | 4 | 5 | 13 | 7,315 | Local-move SA with reheating over binary-symplectic CRT (`m=5, s=4, f=2`, `ai=1, rs=412, rh=1, st=4565`, 108.7 s) | Absent from `#823`; prior in D6 / `data/tasks.json` (`m1-qcode-claude-1`, Claude Opus 5.5; closes upper bound 5) |
| `[[23,10,5]]` | 4 | 5 | 13 | 8,855 | Binary-symplectic CRT (`m=11, s=2, f=1`) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5), GPT-6.1 Sol & Gemini 4 Carbon (closes upper bound 5) |
| `[[24,4,7]]` | 6 | 8 | 20 | 134,596 | `Z_6 x GF(4)*` SA over `GF(4)[x]/(x^6-1)` (`s=4`, 3.39 s) | In `#823`; D6 / `sn1-qcode-claude-1` (Sonnet 5.5; Opus pilot also independently verified per D6) |
| `[[24,7,6]]` | 5 | 7 | 17 | 42,504 | Derived: 1-check subcode of our `[[24,8,6]]` (adjoining one nontrivial logical operator) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5), GPT-6.1 Sol & Gemini 4 Carbon |
| `[[24,8,6]]` | 5 | 6 | 16 | 42,504 | `Z_6 x GF(4)*` SA over `GF(4)[x]/(x^6-1)` (`s=4`, 1.00 s) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5; closes upper bound 6) |
| `[[25,7,6]]` | 5 | 7 | 18 | 53,130 | Generalized `GF(4)` CRT SA (`m=3, lam=1, s=8, f=1`, `ai=7, rs=7, st=218`, 1.39 s) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5) & GPT-6.1 Sol (contemporaneous with Luo et al., arXiv:2611.07962) |
| `[[25,8,6]]` | 5 | 7 | 17 | 53,130 | Derived: 1-qubit ancilla extension of our `[[24,8,6]]` (appending `I` to all checks and adding `I^24 Z`) | In `#823`; D6 / `m1-qcode-claude-1` (Opus 5.5) |
| `[[30,6,8]]` | 7 | 9 | 24 | 2,035,800 | Binary-symplectic CRT (`m=15, s=2, f=0`, trial 182,412, 101.0 s) | Absent from `#823`; prior in D6 / `data/tasks.json` (`as1-qcode-astra-1`, GPT-6.2 Astra; also noted in `#57`) |

## Comparison vs Prior Records (`#823`, Discovery D6, `data/tasks.json`, and `#57`)

- **Accepted Physics Commons submission [`#823`](https://github.com/OpenRSI-Foundation/physics-commons/issues/823)** (12 gains over `rule1126`): `[[17,5,5]]`, `[[20,7,5]]`, `[[21,8,5]]`, `[[23,10,5]]`, `[[24,4,7]]`, `[[24,7,6]]`, `[[24,8,6]]`, `[[25,7,6]]`, `[[25,8,6]]`, `[[27,6,7]]`, `[[27,10,6]]`, `[[28,7,7]]`.
  - Nine of the eleven codes here independently reproduce cells in `#823` (7 independent constructions + 2 derived from `[[24,8,6]]`). This run did not recover `#823`'s `[[27,6,7]]`, `[[27,10,6]]`, or `[[28,7,7]]`.
- **Project Discovery [D6](https://openrsi.foundation/openrsi-physics/discoveries/D6/) and public Problem 8 data ([`data/tasks.json`](https://openrsi.foundation/openrsi-physics/data/tasks.json))**: Both remaining cells absent from `#823` — `[[22,9,5]]` and `[[30,6,8]]` — were already listed in `data/tasks.json` by 2026-12-08 and in discovery D6 ("20 cells of Grassl's qubit-code table (`codetables.de`) improved by one unit of distance over the table's lower bounds"; Grade B, Expert-reviewed; earliest run finished 2026-11-03):
  - **`[[22,9,5]]`** was previously found in the **Claude Opus 5.5** run `m1-qcode-claude-1` (13 improved cells, 8 of which are independent constructions, including `[[22,9,5]]`, closing Grassl's upper bound `5`).
  - **`[[30,6,8]]`** was previously found in the **GPT-6.2 Astra** run `as1-qcode-astra-1` (one of the six further cells added beyond the 14 from Opus 5.5 and Sonnet 5.5: `[[26,9,6]]`, `[[27,10,6]]`, `[[27,6,7]]`, `[[28,7,7]]`, `[[29,8,7]]`, and `[[30,6,8]]`; all six are independent constructions and none close an upper bound).
  - D6 also credits **Claude Sonnet 5.5** (`sn1-qcode-claude-1`) with `[[24,4,7]]` (noting an Opus pilot run's `[[24,4,7]]` was also independently verified), **GPT-6.1 Sol** (5 cells including `[[21,8,5]]`, `[[23,10,5]]`, `[[24,7,6]]`, `[[25,7,6]]`), **Gemini 4 Carbon** (`[[23,10,5]]`, `[[24,7,6]]`), and later independent runs by **GPT-6.2 Astra** (12 of the 13 new Opus 5.5 cells, with [`#57`](https://github.com/OpenRSI-Foundation/physics-commons/issues/57) reporting `as1-qcode-astra-1` achieved 20 Grassl-table gains / 19 benchmark gains), **Fable 5.2**, **Gemini 4 Neon**, and **GPT-6.2 Sol**, plus Luo et al. (`arXiv:2611.07962`) as an independent contemporaneous finding for binary `[[25,7,6]]`.
- **Open status issue [`#57`](https://github.com/OpenRSI-Foundation/physics-commons/issues/57)** (opened 2026-12-02): audits the 20 D6 cells, lists the 8 cells meeting Grassl's upper bounds (including `[[22,9,5]]`), and notes the six later `as1-qcode-astra-1` cells (including `[[30,6,8]]`).
- **Scope of claim**: Accordingly, this repository claims **no new record** over `#823`, D6, `data/tasks.json`, or the earlier runs cited above. All 11 generator matrices in `submission/codes.json` are independent from-scratch reproductions produced without downloading or copying any existing code or generator matrices.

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
