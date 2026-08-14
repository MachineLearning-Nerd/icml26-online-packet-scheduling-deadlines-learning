# Audit report — Online Packet Scheduling with Deadlines and Learning

**Audit date:** 2026-08-14

**Paper:** *Online Packet Scheduling with Deadlines and Learning*

**Authors:** Gianmarco Genalti, Achraf Azize, and Vianney Perchet

**Source:** [arXiv 2606.00835v1](https://arxiv.org/abs/2606.00835)

**OpenReview:** [rZTiFcDihH](https://openreview.net/forum?id=rZTiFcDihH)

## Executive decision

The repository is ready for an evidence release under MIXED_RESULTS. Claims 2
and 3 have independent, assumption-valid scoped counterexamples. Claim 6 has
a parameterized scoped verification. Claims 1, 4, and 5 remain BLOCKED because
their universal proof or literal algorithm contract is incomplete. The strict
paper-level gate is NOT_READY.

## What was inspected

- The paper title, authors, abstract, model, theorem statements, and algorithm
  source in the pinned arXiv v1 TeX tree.
- README, STATUS, methods, baseline outputs, approved claim summaries,
  illustrated report, publication approval, and upload manifest.
- Every route named by the campaign: direct, proof, exact-model, stress, and
  falsification.
- The original eight public refs and their experiment roles.

## Claim findings

| Claim | Final finding | Evidence |
| --- | --- | --- |
| C1 | BLOCKED_UNIVERSAL_PROOF | 6,817 exact states; T=65,536 stress; 20,000-instance search; no valid counterexample, but charging proof incomplete |
| C2 | FALSIFIED_SCOPED_COUNTEREXAMPLE | K=3 valid six-packet cell: OPT=8, ALG=5, ratio 1.6 > theta_3=1.5; independent DP passes |
| C3 | FALSIFIED_SCOPED_COUNTEREXAMPLE | bounded rewards in [0,1], T=65,536, theta-regret 2,163.3, tail rate 0.0330093, slope 1.151 |
| C4 | BLOCKED_UNIVERSAL_PROOF | ratio-1.25 tight core, 16 SMT obligations, 10,000 exact cells, 80-seed stress, 10,000 search instances |
| C5 | BLOCKED_SPECIFICATION_GAP | source inequality fails for counts (9999,1); zero-LCB initialization is undefined; no valid theorem counterexample claimed |
| C6 | VERIFIED_SCOPED_PARAMETERIZED_REDUCTION | quantified mismatch query UNSAT; K=257,T=1000 round trip and reward coupling pass |

## Production chain

The fixed entrypoint is uv run --frozen python -m repro.run_all. It first
runs the committed pytest suite, then writes the baseline audit and runs the
direct, proof-certificate, stress, exact-model, falsification, and release
routes. The release gate combines route outputs into final claim bundles with
independent checker output, negative control, environment, limitations, and
EVAL files.

## Limitations

1. A blocked universal claim is not a positive verification.
2. The C2 and C3 labels are scoped to the exact source-rule components and
   assumption-valid counterexamples recorded in their bundles.
3. C3 also exposes a source lower-bound proof domain mismatch, but the stronger
   bounded-reward counterexample is the primary falsification evidence.
4. C5's repaired pathwise accounting does not define the source algorithm when
   all lower confidence bounds are zero.
5. The campaign does not claim a new judge score. The published candidate is
   awaiting reevaluation from the previous 6/12 live score.
6. The authors did not provide an implementation; all code in repro/ is an
   unofficial clean-room implementation or checker.

## Final labels

- Evidence-release gate: PASSED.
- Overall repository status: MIXED_RESULTS.
- Strict paper-level claim gate: NOT_READY.
- Claims: 1 blocked, 2 falsified, 3 falsified, 4 blocked, 5 blocked, 6 verified.
- External score increase claimed: no.
