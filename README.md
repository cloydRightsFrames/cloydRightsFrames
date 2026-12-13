# Charlie Loyd

I build **RightsFrames**, a tamper-evident ledger whose records anyone can check without having to trust me.

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/cloydRightsFrames/RightsFrames-Termux/badge)](https://scorecard.dev/viewer/?uri=github.com/cloydRightsFrames/RightsFrames-Termux)
[![Verify Ledger Integrity](https://github.com/cloydRightsFrames/RightsFrames-Termux/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/cloydRightsFrames/RightsFrames-Termux/actions/workflows/verify.yml)

## RightsFrames

**Code:** [cloydRightsFrames/RightsFrames-Termux](https://github.com/cloydRightsFrames/RightsFrames-Termux) · **Website:** [rightsframes.online](https://rightsframes.online)

Every event is hash-chained. Each day's anchor is signed with Ed25519 plus post-quantum
ML-DSA (FIPS 204) and SLH-DSA (FIPS 205), and time-stamped by independent RFC 3161
authorities (DigiCert, Sectigo). A separate, MIT-licensed verifier that imports nothing
from the rest of the project checks all of it offline.

- RFC 9162 Merkle inclusion and consistency proofs
- Key rotation to keys committed in advance
- Support for C2SP witness cosignatures
- Releases with SLSA Build Level 3 provenance and reproducible builds
- CodeQL, Semgrep and fuzzing on every change

**See it fail an attacker:** `python tools/rf_demo.py` builds a ledger, then tries to forge it,
including with stolen keys and simulated post-quantum attacks. The verifier rejects every forgery.

**Read first:** [Threat model](https://github.com/cloydRightsFrames/RightsFrames-Termux/blob/main/docs/THREAT_MODEL.md) ·
[Independent review scope](https://github.com/cloydRightsFrames/RightsFrames-Termux/blob/main/docs/INDEPENDENT-REVIEW-SCOPE.md) ·
[Security policy](https://github.com/cloydRightsFrames/RightsFrames-Termux/blob/main/SECURITY.md)

**Status:** an early commercial project. It has not had an independent security audit yet;
the review scope is public and I'm looking for reviewers.

**Contact:** charlieloydrightsframes2027@gmail.com
