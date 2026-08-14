# Evidence and methods — Online Packet Scheduling with Deadlines and Learning

This document defines the scope behind the MIXED_RESULTS release. The paper
source is [arXiv 2606.00835v1](https://arxiv.org/abs/2606.00835), OpenReview
rZTiFcDihH, and the pinned source tar SHA-256 is
cfecbd50bdaa81a774e044f8ce568ddd25880f39debeb3d81d796f7d05f5534f.

## Model

The audit follows the paper's Online Packet Scheduling with Deadlines model:
packets have release times, deadlines, types, and stochastic weights; a
scheduler chooses at most one feasible packet each time; the realized weight
is observed only after service. Claims compare an online algorithm with an
offline optimum through alpha-regret or a competitive ratio.

The implementation is split into a baseline packet model, direct claim
campaigns, exact finite-state model checks, proof certificates, faithful
long-horizon stress, dedicated falsification searches, and a release gate.
The single cumulative entrypoint is repro/run_all.py.

## Verdict semantics

- VERIFIED_SCOPED means the declared finite or parameterized contract passed;
  it does not prove a universal theorem.
- FALSIFIED_SCOPED_COUNTEREXAMPLE means an independently checked,
  assumption-valid instance contradicts the declared claim component.
- BLOCKED_UNIVERSAL_PROOF means the evidence is aligned but the universal
  proof obligation or learning coupling is incomplete.
- BLOCKED_SPECIFICATION_GAP means a literal algorithm or proof step is
  underspecified or false, but no assumption-valid theorem counterexample is
  claimed.

## Claim routes

| Claim | Direct route | Independent route | Negative control or limitation |
| --- | --- | --- | --- |
| C1 EDF_Phi^L | Exact model, source-rule stress through T=65,536 | Pathwise width certificate, mutated bound, 20,000-instance search | No valid counterexample; universal 3-bounded charging bijection remains open |
| C2 ALG^theta | Finite K=3 enumeration and literal algorithm | Subset-state offline DP and theta residual | Gain mutation rejected; OPT/ALG=1.6 > 1.5 |
| C3 ALG^theta,U | Literal UCB algorithm on repeated bounded-reward cells | Independent per-block regret lower bound | Zero-regret mutation rejected; bounded support [0,1] is respected |
| C4 ALG^R2 | Source p-hat rule, exact core, long-horizon randomized stress | 16 SMT obligations, exact recursion, 10,000-instance search | No counterexample; full potential coupling unresolved |
| C5 ALG^Rs | Source confidence rule, exact expectation, 80-seed stress | Pathwise accounting check, 12,000-instance search | Source inequality fails for counts (9999,1); all-zero-LCB start undefined |
| C6 reduction | Constructive sleeping-bandit to packet map | Quantified mismatch query, K=257,T=1000 round trip, coupled rewards | Deadline mutation is rejected; result is a parameterized equivalence |

## Recorded metrics

### C1

The exact route covers 6,817 finite states and the faithful stress route reaches
T=65,536. The dedicated search covers 20,000 instances and finds no valid
counterexample. The best finite ratios are recorded in outputs and the final
claim bundle. These checks support BLOCKED, not VERIFIED, because the universal
charging argument is not mechanized.

### C2

The valid K=3 packet cell has algorithm gain 5 and offline gain 8. The ratio is
8/5 = 1.6, while the source system gives theta_3 = 1.5. The independent
offline dynamic program and residual check both pass.

### C3

The repeated cell uses K=3, means 0.9, 0.6, and 0.3, deterministic rewards
supported on [0,1], and an oblivious 2-bounded arrival pattern. At horizon
65,536 the theta_3-regret is approximately 2,163.3, with regret/T
0.033009338379119124 and last-doubling slope 1.1513747564294028. The separate
per-block lower bound confirms the observed growth.

### C4

The exact tight core uses means 0.4 and 0.8, p-hat 0.4, expected algorithm
gain 0.96, and optimum 1.2, giving ratio 1.25. Sixteen SMT obligations,
10,000 exact probability cells, 80-seed stress, and 10,000 falsification
instances pass their controls. The universal learning proof remains incomplete.

### C5

The exact route covers 4,096 states and the stress route uses 80 seeds. The
source step claiming max_i 1/sqrt(N_i,t) ≤ sqrt(K/t) fails for counts
(9999,1): the actual left side is 1 while the claimed right side is
0.01414213562373095. The pathwise accounting repair is recorded, but the
literal algorithm samples a log ratio with all LCBs equal to zero, so the
theorem contract is not fully defined.

### C6

The constructive reduction maps each sleeping action at time t to a type-matched
packet with release and deadline t. The quantified action-set mismatch query
is UNSAT, a K=257,T=1000 round trip passes, and coupled reward checks pass.
This is a parameterized construction, not only the old finite K≤6 enumeration.

## Evidence locations

- outputs/claim_audit.json and outputs/audit_stdout.json — baseline audit.
- release/hf_space_update/evidence/2026-07-23/claim-1.json through claim-6.json —
  approved public claim summaries.
- reports/packet-scheduling-claim-audit-2026-07-23/report.md — illustrated
  claim-by-claim narrative.
- repro/src/ — route implementations and release gate.
- source/ — pinned arXiv source.
- release/upload_manifest.sha256 — approved payload integrity.

The generated .openresearch/artifacts/final_claims/ directory contains contract,
source audit, method, raw result, independent checker, negative control,
environment, limitation, and EVAL files for each claim after the fixed command
runs.

## Scope and cost

The accepted campaign used local Apple arm64 CPU only, Python 3.12.11, uv, and
the committed lock. No GPU, paid cloud compute, or author implementation was
used. Accepted formal routes took approximately 30m07s; the full record
including early verifier-control failures is approximately 30m52s.
