# e250-synth-checkpoints-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000198 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T10:45:08Z |
| Merkle root | `47d013f60d4c4e6f37553013c3017607504fbdf5d6d625e56554e76e1c18ac15` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 34 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e250-synth-checkpoints-2026-11-25/`.

## Contents

- `E250_ACCEPTANCE_REGISTRY.json`
- `E250_EXTERNAL_REVIEW_STATUS.json`
- `E250_FINAL_REPORT.md`
- `E250_LIMITATIONS.md`
- `E250_MANIFEST.json`
- `E250_NEXT_RESEARCH_PLAN.md`
- `E250_OMEGA_SEAL.json`
- `E250_PREREGISTRATION.json`
- `E250_PREREGISTRATION_FREEZE.json`
- `E250_PUBLIC_SUMMARY.md`
- `E250_REVIEWER_INVITATION.md`
- `E250_RUN_REPORT.json`
- `E250_SALT_REVEALED.json`
- `E250_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/best.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `checkpoints/gen1/best.json`
- `checkpoints/gen1/candidates.json`
- `checkpoints/gen1/chain.json`
- `checkpoints/gen1/scores.json`
- `checkpoints/gen2/best.json`
- `checkpoints/gen2/candidates.json`
- `checkpoints/gen2/chain.json`
- `checkpoints/gen2/scores.json`
- `checkpoints/gen3/best.json`
- `checkpoints/gen3/candidates.json`
- `checkpoints/gen3/chain.json`
- `checkpoints/gen3/scores.json`
- `verify_e250_offline.py`
