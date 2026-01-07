# EOS_ROOT_SELF_POLICING

This repository hosts **sealed, verifiable EOS baseline artifacts**.

## Status
- **Stable baseline:** v9.04
- **Seal:** Final, authoritative
- **Change policy:** No modification without explicit authorization, verification, and version increment

## Structure
- Baselines are distributed as **ZIP artifacts** via GitHub Releases.
- Each release includes:
  - the sealed container
  - verification reports
  - hashes for integrity checking

## Verification
All baselines are subject to:
- MECH-01
- META-01 / META-02 / META-03
- TCRP-01
- VER-01
- TMP-01 (“Coherence is the only clock”)

If coherence cannot be demonstrated, advancement is blocked.

## Notes
This repository is not a tutorial or a discussion forum.
It exists to make structure **inspectable and falsifiable**.
 
