# e429n-authoritative-payloads-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Integrity is a pinned hash, not a vote.

| | |
|---|---|
| OMEGA seal | OMEGA-000000601 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T17:18:20Z |
| Merkle root | `5fd0c6d0ab2d44ec81db11cbad453f17d9baf245853c4694a38b71e425aed1a8` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PAYLOAD_HASH_INTEGRITY_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e429n-authoritative-payloads-2026-11-27/`.

## Contents

- `E429N_ACCEPTANCE_REGISTRY.json`
- `E429N_DEVIATIONS.json`
- `E429N_EXTERNAL_REVIEW_STATUS.json`
- `E429N_FINAL_REPORT.md`
- `E429N_LIMITATIONS.md`
- `E429N_MANIFEST.json`
- `E429N_NEXT_PLAN.md`
- `E429N_OMEGA_SEAL.json`
- `E429N_PREREGISTRATION.json`
- `E429N_PREREGISTRATION_FREEZE.json`
- `E429N_PUBKEY.pem`
- `E429N_PUBLIC_SUMMARY.md`
- `E429N_RUN_REPORT.json`
- `E429N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e429n_offline.py`
