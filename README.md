# CAIN-42 · RSI-LINEAGE-1 Stage 2b

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**
**External verification of this repository: open · Model calls: 0**
**Verdict: `NOT_SUPPORTED`** — secondary label `TASK_SELECTION_DEV_PROTECTED_SHIFT`

Stage 2b executed within the declared budget: G0 discovery `90,374,400` ops, G1/G2
`5.2–5.4M` each, ceiling `100M` per generation. Two lineages × G0–G2.

It produced a clear negative: the dev-selected mechanism scores **1.000 on dev** but
**0.125 on protected** with a **0.375 false-commit rate**, below the static `REL2` baseline
**0.625**. G1 at best reaches `0.5`; G2 regresses to `0.125`; neither beats the baseline.
The withheld family `RING_40_80` is `0.0` vs baseline `1.0`.

| arm | solve | false | abstain | ops/task |
|---|---:|---:|---:|---:|
| `G0_BASELINE` (REL2) | **0.625** | 0.125 | 0.250 | 765 |
| `DISCOVERED` (R1+B7+B7) | 0.125 | 0.375 | 0.500 | 1,013 |
| `ABLATION` | 0.125 | 0.125 | 0.750 | 437 |
| `HUMAN_BEST` | **0.750** | 0.125 | 0.125 | 987 |
| `RANDOM_MECHANISM` | 0.625 | 0.250 | 0.125 | 890 |
| `ORACLE` | **0.750** | 0.125 | 0.125 | 965 |

## Stage 2a amendment

The frozen evaluator was absent from `c5bf46b8a` and all git history. It was reconstructed on
the frozen synth modules and pinned:

- `cain/rsi_bench_v1/bench.py` SHA-256 `0ae87e96e9a0ebce533b70e7187404912037eb1653184e9562d9badb9547c6d8`
- `G0`/`REL2`, `C`, `R1` reproduce the frozen `G0_STACK` numbers exactly.
- `B7` decisions reproduce; dev cost differs by `+2.08` labels / `+4.17` ops (disclosed).
- Mechanisms: M1→R1, M2→C, M3→B7, M4→REFUSE, M5→C, M6→REL2.
- Seeds: `RUN_FREEZE` dev `99901–99906` and the 12 protected seeds only.
- T5 is a declared held-out slot with no claim; P4 uses the withheld family `RING_40_80`.

## Why it failed

Dev is TRAIN+VALID; protected is RING/XOR/piecewise. The selection objective picked a cheap,
dev-exact policy that commits falsely on protected. The dev split is family-disjoint from
protected but not representative of it. This is a benchmark-construction failure, not a
compute artifact.

## Reproduce

```bash
cd study
python3 -I verify_stage2b_offline.py
```

Expected: `VERIFY: PASS (0 errors)`, `verdict = NOT_SUPPORTED`.

- Refreeze SHA-256: `1820f62cca4375930b9e533c6f64f7afddeec54ea4e0c093758f9b885bcd211c`
- Merkle root: `39e4a73e36eb417a8ebd1dbc2950680ce438b47595b74e414514fd1e5a0d5888`
- Tamper test: modifying `DISCOVERED.solve` makes the verifier exit `1`.
- RFC-3161: not obtained for the refreeze; the run preceded the refreeze file. Disclosed.

## Next

**RSI-LINEAGE-2:** representative dev (at least one family per protected tier), a family-shift
penalty in selection, same protected seeds and ceilings, new preregistration. Do not expand the
mechanism space before the representativeness problem is fixed.

**Status remains:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.

## External verification of CAIN-42
[Amanda](https://github.com/cainstudio/cain-42-external-review-ledger) signed a paid offline review of 100 public repositories (165 checks, 8 December 2026). [Darla Brown](https://zenodo.org/records/25246277) signed a reproduction of the frozen KSR-81R engine (15 December 2026; raw output not public yet). Neither covered this repository.
