# ksr34-open-ended-rsi-2026-12-03

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Open-ended RSI: the recursive-compounding claim, the sealed test and the published correction.

| | |
|---|---|
| OMEGA seal | OMEGA-000001681 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-03T17:26:34Z |
| Merkle root | `65818a3306b659a348d0a197746077d5fe70f841e082676e88c55ea1033bbd55` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CONFIRMED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr34-open-ended-rsi-2026-12-03/`.

## Contents

- `KSR34_ANALYSIS_CORRECTION.json`
- `KSR34_ARCHITECTURE_COMPARISON.json`
- `KSR34_CAPABILITY_GAPS.json`
- `KSR34_DEVIATIONS.json`
- `KSR34_FORENSIC_BASELINE.md`
- `KSR34_FREEZE.json`
- `KSR34_GATES.json`
- `KSR34_HYPOTHESES.json`
- `KSR34_LINEAGE_GRAPH.json`
- `KSR34_PREREGISTRATION.json`
- `KSR34_REPORT.json`
- `KSR34_REPORT.md`
- `KSR34_REPORT.v1.json`
- `KSR34_ROWS.json`
- `KSR34_RUN.log`
- `KSR34_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `VERIFICATION_RESULTS.json`
- `verify_ksr34_offline.py`
