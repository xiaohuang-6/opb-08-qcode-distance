# Discovery & Verification Log — Problem 8 (`qcode-distance-lb`)

All runs executed locally with custom C++17 / OpenMP code (no generator matrices downloaded or copied from any existing submission, website, or ancillary archive).

## 1. Prior Record Check (`#823`, Discovery D6, `data/tasks.json`, and `#57`)

Checked `OpenRSI-Foundation/physics-commons` (`--state all`, `[Problem 8]`) and the OpenRSI-Physics website data (`data/tasks.json`, discovery `D6`):
- **#823** (`CLOSED`, `accepted`, `checker-passed`): 12 gains over `rule1126`: `[[17,5,5]]`, `[[20,7,5]]`, `[[21,8,5]]`, `[[23,10,5]]`, `[[24,4,7]]`, `[[24,7,6]]`, `[[24,8,6]]`, `[[25,7,6]]`, `[[25,8,6]]`, `[[27,6,7]]`, `[[27,10,6]]`, `[[28,7,7]]`.
- **#805** (`CLOSED`, `needs-review`): subset of `#823`.
- **#1518** (`CLOSED`, `accepted`): classification of `[[23,10,5]]` with prime-order symmetry > 7.
- **Discovery [D6](https://openrsi.foundation/openrsi-physics/discoveries/D6/) & [`data/tasks.json`](https://openrsi.foundation/openrsi-physics/data/tasks.json)** (already listed by 2026-12-08; earliest run finished 2026-11-03): covers 20 Grassl-table improvements, including `[[22,9,5]]` from the **Claude Opus 5.5** run `m1-qcode-claude-1` (13 improved cells, 8 independent constructions) and `[[30,6,8]]` from the **GPT-6.2 Astra** run `as1-qcode-astra-1` (6 further cells: `[[26,9,6]]`, `[[27,10,6]]`, `[[27,6,7]]`, `[[28,7,7]]`, `[[29,8,7]]`, `[[30,6,8]]`), plus `[[24,4,7]]` from **Claude Sonnet 5.5** (`sn1-qcode-claude-1`; Opus pilot also independently verified per D6) and overlapping cells from GPT-6.1 Sol, Gemini 4 Carbon, GPT-6.2 Astra, Fable 5.2, Gemini 4 Neon, and GPT-6.2 Sol.
- **#57** (`OPEN`, opened 2026-12-02): status/audit issue reviewing the 20 D6 cells (listing the 8 upper-bound matches including `[[22,9,5]]`) and the six later `as1-qcode-astra-1` cells (including `[[30,6,8]]`). All 11 codes in this repository are accordingly claimed as an **independent reproduction**, not a record improvement.

## 2. Successful From-Scratch Reproductions

1. **Binary-symplectic CRT (`GF(2)[x]/(x^m - 1)`)**:
   - Produced `[[17,5,5]]` (`m=5`), `[[20,7,5]]` (`m=5, s=4, f=0`), `[[21,8,5]]` (`m=7`), and `[[23,10,5]]` (`m=11, s=2, f=1`).
   - Also reproduced `[[20,7,5]]` via `sa_symp` (1.90 s, `rs=16, st=689`) and `[[23,10,5]]` via `sa_symp` (3.11 s, `rs=11, st=286`).
   - **`[[30,6,8]]`** (`m=15, s=2, f=0, r=24`, `d=8`): found by `symp_crt_v2` at trial `182,412` (`205,337` codes checked in `101.002 s`, `2,033 codes/s`). Verified solo with unmodified `check.py`: `valid: true, score: 37.0, gain: 1, cells: {"30,6": 8}`.
2. **Repeated-root `GF(4)[x]/(x^6 - 1)` SA (`sa_qcode_m6`)**:
   - **`[[24,8,6]]`** (`s=4`): `rs=5, st=370`, `1.00 s`.
   - **`[[24,4,7]]`** (`s=4`): `rs=1, st=114`, `3.39 s`.
   - (Also independently reproduced earlier via `crt_gf4_v2`, `gf4_rr_m6`, and `gf4_rr_gen`.)
3. **Generalized `GF(4)` CRT SA (`sa_qcode_crt`)**:
   - **`[[25,7,6]]`** (`m=3, lam=1, s=8, f=1, r=18`): `ai=7, rs=7, rh=0, st=218`, `1.39 s` (per-assignment bests: `a0=29, a1=1, a2=1, a3=2, a4=0, a5=2, a6=4, a7=0`).
4. **Local-move binary-symplectic CRT SA with reheating (`sa_symp_local`)**:
   - On `[[22,9,5]]` (`m=7, s=3, f=1, r=13`), `sa_symp` first reached `bestE=1 (raw=1)` in `13.99 s` (`256 x 3000`); `sa_symp_local` on `m=7` isolated `a3=1` (`a0=6, a1=9, a2=144, a3=1, a4=38`).
   - On `[[22,9,5]]` (`m=5, s=4, f=2, r=13`), `sa_symp` first reached `bestE=4 (raw=4)` in `18.39 s`; `sa_symp_local` dropped it to `bestE=1 (raw=1)` in `397.19 s` and revealed `a0=197, a1=1`.
   - Focusing `sa_symp_local` exclusively on `assign_idx=1` (`rs=4096, st=5000, rh=2, Ts=6.0`) found **`[[22,9,5]]`** at `ai=1, rs=412, rh=1, st=4565` in **`108.709 s`**.
   - Verified solo with unmodified `check.py`: `valid: true, score: 37.0, gain: 1, cells: {"22,9": 5}`.
5. **Derivations from our `[[24,8,6]]`**:
   - `[[24,7,6]]`: adjoined one nontrivial logical operator (1-check subcode).
   - `[[25,8,6]]`: appended an ancilla qubit in state stabilized by `I^24 Z`.

## 3. Notable Near-Hits & Negative Results

- Puncturing/shortening `[[30,6,8]]`: 1-qubit puncturing passed `[[29,7,7]]` (`ok=1`), while 2-qubit puncturing/shortening yielded no `[[28,8,7]]` or `[[28,7,7]]`. Shortening on `q in {0,15}, P in {X,Z,Y}` yielded `220` weight-<=7 bad operators in every case (`adj1` failed, `nv=12`).
- `[[19,3,6]]` (`m=3, s=6, f=(1,0,0), r=16`): `sa_qcode_m3` reached `bestE=3 (raw=3)` (`9` bad `GF(4)` lines = `27` Paulis). Symmetry-breaking `sa_polish` stepped it down `27 -> 15 -> 11 -> 10` across four rounds; `sa_polish_gf4` moved it `9 -> 8` `GF(4)` lines; `exact_1gen_fix` found no single-generator fix.
- `[[18,3,6]]` (`m=9, s=2, f=0, r=15`): `sa_symp` and `sa_symp_local` reached `bestE=5 (raw=5)` (`18` weight-5 Paulis on full check). `exact_1gen_fix` exhausted all `15 x 16` full-bad-set 1-generator replacements with no hit.
- `[[21,9,5]]` (`m=7, lam=1,2, s=3, f=0, r=12`): `sa_qcode_crt` reached `bestE=3 (raw=1, 21` Paulis = 1 `Z_7 x GF(4)*` weight-3 orbit) on `ai=0` (`a1=39`); binary-symplectic `sa_symp_local` (`m=7`) reached `bestE=6 (raw=6)`.
- `[[20,8,5]]` (`m=5, lam=1,2, s=4, f=0, r=12`): both `sa_qcode_crt` (`ai=2`) and `sa_symp_local` (`ai=0`) reached `bestE=5 (raw=5)`.
- `[[23,3,7]]` (`m=3, s=7, f=(1,1,0), d=(4,4,2)`): `sa_qcode_m3` reached `bestE=3 (raw=3)`.
- `[[19,7,5]]` (`m=3, s=6, f=(1,0,0), d=(2,2,2)`): `sa_qcode_m3` reached `bestE=3 (raw=3)` (`27` weight-4 Paulis).
- `[[26,9,6]]` (`m=5, s=5, f=1, r=17`): `sa_symp` reached `bestE=9 (raw=9)`.
- `[[27,10,6]]` (`m=9, lam=1, s=3, f=0, r=16, adj=1`): `sa_qcode_crt` reached `bestE=9 (raw=9)`.
- `[[25,13,5]]` (`m=5, lam=2, s=5, f=0, r=12`): `sa_qcode_crt` reached `bestE=9 (raw=9, ai=0)`.
- `[[22,0,8]]` found via dihedral `D_11` binary-symplectic search (`dm_symp_search`), not an open cell improvement (closed at `d=8`).

## 4. Final Verification

Assembled the 11 codes into `submission/codes.json` (`7,267` bytes, SHA-256 `76c838070600114c5e9ddb208979be07e693d75f0f0fb4307d5e97555ddfbd83`, `2,391,044` total supports) and ran the unmodified OpenPhysics-Bench `check.py` (Python 3.13):

```json
{"valid": true, "level": "A", "milestone": "L4", "score": 100.0, "message": "11 codes verified; 11 open cells reached; improves the record at [[17,5,5]] (record 4), [[20,7,5]] (record 4), [[21,8,5]] (record 4), [[22,9,5]] (record 4), [[23,10,5]] (record 4), [[24,4,7]] (record 6), [[24,7,6]] (record 5), [[24,8,6]] (record 5), [[25,7,6]] (record 5), [[25,8,6]] (record 5), [[30,6,8]] (record 7); distance gain 11", "raw_score": 11.55, "gain": 11, "cells_reached": 11, "gain_table": 11, "record_version": "rule1126", "cells": {"17,5": 5, "20,7": 5, "21,8": 5, "22,9": 5, "23,10": 5, "24,4": 7, "24,7": 6, "24,8": 6, "25,7": 6, "25,8": 6, "30,6": 8}}
```
