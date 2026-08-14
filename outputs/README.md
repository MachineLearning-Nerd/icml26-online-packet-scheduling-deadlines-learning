# Recorded outputs

These files are committed campaign and release records.

- audit_stdout.json — compact baseline audit output.
- claim_audit.json — baseline finite audit with the C2 counterexample and C6 reduction.
- publication_gate.json — compatibility copy of the machine-readable release gate.
- source_sha256.txt — SHA-256 of the pinned arXiv source tarball.

The approved claim summaries and public payload live under release/hf_space_update/.
The full generated final claim bundles are written under
.openresearch/artifacts/final_claims/ when the fixed command runs. They are
evidence for the scoped labels in docs/EVIDENCE.md, not universal proof
certificates.
