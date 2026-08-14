# Status — Online Packet Scheduling with Deadlines and Learning

**Audit date:** 2026-08-14

**Owner and attribution:** MachineLearning-Nerd

**Paper:** *Online Packet Scheduling with Deadlines and Learning*, arXiv 2606.00835v1, OpenReview rZTiFcDihH

## Current state

The campaign is complete and the approved additive Hugging Face candidate is
published. The repository status is MIXED_RESULTS: Claims 2 and 3 have
assumption-valid scoped counterexamples, Claim 6 has a parameterized scoped
verification, and Claims 1, 4, and 5 remain blocked rather than being promoted
to verification.

The evidence-release gate is PASSED. The strict paper-level gate is NOT_READY.

| Claim | Status | Confidence | Recorded basis |
| --- | --- | --- | --- |
| C1 | BLOCKED_UNIVERSAL_PROOF | LOW | 6,817 exact states, T=65,536 stress, 20,000-instance search, no valid counterexample; universal charging proof incomplete |
| C2 | FALSIFIED_SCOPED_COUNTEREXAMPLE | HIGH | valid K=3 six-packet cell has OPT/ALG = 8/5 = 1.6 > theta_3 = 1.5 |
| C3 | FALSIFIED_SCOPED_COUNTEREXAMPLE | HIGH | bounded rewards in [0,1] produce theta_3-regret 2,163.3 at T=65,536 and positive linear tail rate |
| C4 | BLOCKED_UNIVERSAL_PROOF | LOW | exact 1.25-tight core, 16 SMT obligations, stress and 10,000-instance search; full coupling incomplete |
| C5 | BLOCKED_SPECIFICATION_GAP | LOW | accounting route finds a proof-step gap and the literal zero-LCB initialization is undefined |
| C6 | VERIFIED_SCOPED_PARAMETERIZED_REDUCTION | HIGH | quantified bijection, large round trip, coupled gain, and independent checker pass |

## Publication record

- Previous live judged score: 6/12.
- Published candidate: DineshAI/rZTiFcDihH at revision
  3591f28e98d375687f4ac00fb48686edd1ef714f.
- The candidate is awaiting judge reevaluation.
- No score increase is claimed.
- No GPU or paid Hugging Face compute was used.

## Reproduce

~~~bash
uv sync --frozen
uv run --frozen python -m repro.run_all
~~~

This is a full campaign command and can take approximately 30 minutes on the
recorded local CPU environment. The committed evidence and approved release
payload can be inspected without rerunning it.
