# Evidence-release gate — Online Packet Scheduling with Deadlines and Learning

**Gate status:** PASSED for the recorded evidence release

**Overall status:** MIXED_RESULTS

**Strict paper-level status:** NOT_READY

## Included checks

- All six paper claim groups have a named contract and durable evidence path.
- Claims 2 and 3 have independently checked, assumption-valid scoped counterexamples.
- Claim 6 has a parameterized construction, quantified mismatch check, and large
  round-trip verification.
- Claims 1, 4, and 5 preserve exact, analytical, stress, and falsification
  routes but remain BLOCKED where universal obligations are incomplete.
- The README explains the producer path and branch purpose for each experiment.
- The source citation, author thank-you note, source hash, publication record,
  and score-conservative language are included.
- The approved additive Space payload and SHA manifest are preserved.

## Why the strict gate remains open

Finite searches do not prove universal competitive or regret bounds. Claim 1
still lacks a complete universal charging proof, Claim 4 lacks the full
learning coupling, and Claim 5 has both a failed source accounting step and an
undefined all-zero-LCB initialization. The live judged score remains 6/12 and
no score increase is claimed.

## Reproduction command

~~~bash
uv sync --frozen
uv run --frozen python -m repro.run_all
~~~

The command runs the full campaign and may take approximately 30 minutes on
the recorded local CPU environment.
