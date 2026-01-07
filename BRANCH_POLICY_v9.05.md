# BRANCH_POLICY_v9.05

## Status
- **Branch:** v9.05-working
- **Parent baseline:** v9.04 (sealed, authoritative)
- **Authority:** Non-authoritative working branch
- **Seal:** None (must not be treated as stable or authoritative)

> This document defines **what the v9.05 working branch is allowed to touch** and, by exclusion, what it is forbidden to change.

---

## Purpose
The v9.05 working branch exists to:
- Increase **mechanization** and **automation**
- Reduce reliance on memory, interpretation, or social convention
- Improve **verification, auditing, and packaging** workflows

The v9.05 branch **does not exist** to change meaning, reinterpret law, or evolve philosophy.

---

## Absolute Constraints (Fail-Closed)
The following constraints are binding. Violation requires BLOCK and explicit re-authorization.

### 1) Kernel Immutability
The following **must not be modified** in v9.05:
- `kernel/MECH-01.txt`
- `kernel/META-01.txt`
- `kernel/META-02.txt`
- `kernel/META-03.txt`
- `kernel/TCRP-01.txt`
- `kernel/VER-01.txt`
- `kernel/TMP-01.txt`

Any change to kernel law constitutes **kernel evolution**, not working-branch activity.

---

### 2) Meaning Preservation
Existing artifacts **must not change meaning**.

Forbidden actions include:
- Reinterpretation
- "Clarifying" edits that alter behavior
- Scope narrowing or broadening
- Rigor downgrades
- Changing fail-closed semantics

Append-only annotations are allowed **only** if they do not alter effect.

---

### 3) No Silent Deletions
- No file may be deleted without explicit authorization.
- Cleanup, pruning, or consolidation is a **change class** and requires verification.

---

### 4) No Authority Elevation
- Legacy or historical artifacts must not be promoted to authoritative status.
- Working-branch artifacts are **non-authoritative by default**.

---

## Permitted Change Classes
The following change classes are explicitly allowed in v9.05:

### A) Additive Modules
- New protocols
- New tooling
- New checkers or auditors
- New documentation clearly marked **NON-AUTHORITATIVE**

No existing files are altered.

---

### B) Mechanization Improvements
Changes that convert "remembered rules" into **enforced mechanisms**, including:
- Automated compliance sweeps
- Marker detection tools
- Verification scripts
- Diff and integrity checkers

Must preserve behavior exactly.

---

### C) Proven No-Op Refactors
Allowed only if **all** are true:
- No semantic change
- No deletions
- VER-01 verification passes
- Diff is auditable and reversible

---

## Verification Requirements (Mandatory)
All v9.05 changes must:
1. Declare **SOURCE-OF-TRUTH** (baseline vs candidate)
2. Declare **CHANGE CLASS**
3. Pass **VER-01** verification (100% coverage)
4. Produce explicit reports (diffs, inventories, hashes)

Failure of any step → **BLOCK**.

---

## Explicit Non-Goals
The following are **out of scope** for v9.05:
- New philosophical principles
- Ethical expansion or reinterpretation
- Performance optimization that trades correctness for speed
- Deadline-driven advancement

> TMP-01 applies: **Coherence is the only clock.**

---

## Promotion Rule
Nothing produced in v9.05 becomes authoritative unless:
1. Explicitly authorized
2. Fully verified
3. Versioned
4. Sealed in a future baseline (e.g., v9.06+)

Until then, all outputs remain **working artifacts only**.

---

## Closing Constraint
This policy exists to prevent drift **before** it happens.
If ambiguity arises, the correct action is to **BLOCK and ask**, not to proceed.

