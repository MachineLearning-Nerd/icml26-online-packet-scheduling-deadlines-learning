# ICML 2026 reproduction — Online Packet Scheduling with Deadlines and Learning

**Collection status:** MIXED_RESULTS

**Evidence-release gate:** PASSED

**Strict paper-level gate:** NOT_READY. The release contains two scoped
counterexamples and one scoped verification, while three universal claims remain
blocked by unresolved proof or specification obligations.

**Owner and attribution:** MachineLearning-Nerd

This repository audits *Online Packet Scheduling with Deadlines and Learning* by
Gianmarco Genalti, Achraf Azize, and Vianney Perchet. The authoritative paper
record is [arXiv 2606.00835v1](https://arxiv.org/abs/2606.00835), with ICML 2026
as the competition venue. The OpenReview identifier is rZTiFcDihH.

The original repository was
icml26-repro-rZTiFcDihH-packet-scheduling. The target public name is
icml26-online-packet-scheduling-deadlines-learning.

## What the paper is doing

The paper studies Online Packet Scheduling with Deadlines under partial or
bandit feedback. A scheduler receives packets with deadlines and observable
types, but sees a packet's realized weight only after serving it. Type-specific
stochastic weight distributions create a learning problem on top of the
classical online scheduling problem. The paper connects the setting to
sleeping bandits and measures performance with alpha-regret: a competitive-ratio
term plus a statistical learning term.

It proposes deterministic and randomized algorithms for different slackness
regimes. The six audited claim groups cover the deterministic EDF/Phi rule,
the finite-K theta rule, its learned UCB version, randomized 5/4 and e/(e−1)
rules, and a parameterized reduction to sleeping bandits.

This repository is a clean-room audit. It preserves exact finite models,
independent checkers, proof-obligation checks, long-horizon stress tests,
counterexample searches, and the release payload. A BLOCKED result means the
universal statement was not completed; it is not a positive result.

## Claim ledger

| Claim | Paper target | Scoped status | How the result is produced |
| --- | --- | --- | --- |
| C1 | EDF_Phi^L: soft-O(sqrt(KT)) Phi-regret | BLOCKED_UNIVERSAL_PROOF | repro/src/packet_audit.py, model_check_campaign.py, proof_certificates.py, stress_campaign.py, and falsification_campaign.py run exact cells, proof obligations, long-horizon stress, and 20,000 search instances. No valid counterexample was found, but the universal charging proof is incomplete. |
| C2 | ALG^theta: theta_K-competitive in 2-bounded instances | FALSIFIED_SCOPED_COUNTEREXAMPLE | packet_audit.py enumerates valid finite cells and compares literal ALG^theta with an independent offline dynamic program. For K=3, OPT=8 and ALG=5, so OPT/ALG=1.6 > theta_3=1.5. |
| C3 | ALG^theta,U: theta_K-regret O-tilde(sqrt(KT)) | FALSIFIED_SCOPED_COUNTEREXAMPLE | claim_campaign.py::verify_claim_3 repeats an assumption-valid six-packet cell with bounded deterministic rewards in [0,1]. At T=65,536, theta_3-regret is 2,163.3, tail regret/T is 0.0330093, and the last-doubling slope is 1.151. An independent lower-bound checker confirms the growth. |
| C4 | ALG^R2: expected 5/4-regret O-tilde(sqrt(KT)) | BLOCKED_UNIVERSAL_PROOF | proof_certificates.py, model_check_campaign.py, stress_campaign.py, and falsification_campaign.py check 16 SMT obligations, 10,000 exact probability cells, an exact 1.25-tight core, 80-seed stress through T=32,768, and 10,000 searches. The full learning coupling remains unresolved. |
| C5 | ALG^Rs: expected e/(e−1)-regret O-tilde(sqrt(KT)) | BLOCKED_SPECIFICATION_GAP | proof_certificates.py finds a source inequality failure for counts (9999,1), while model and stress routes otherwise align. The literal all-zero-LCB initialization is undefined, so no explicit assumption-valid theorem counterexample is claimed. |
| C6 | Sleeping-bandit reduction | VERIFIED_SCOPED_PARAMETERIZED_REDUCTION | claim_campaign.py::verify_claim_6 constructs the map, checks a quantified action-set mismatch query as UNSAT, round-trips K=257,T=1000, and independently checks coupled rewards. |

The campaign therefore records 1 verified scoped claim, 3 blocked claims, and
2 falsified scoped claim components. The labels are intentionally narrower than
universal paper-level theorem labels.

## Claim-to-evidence production paths

| Claim | Producer path | Canonical evidence |
| --- | --- | --- |
| C1 | packet_audit.py::audit; model_check_campaign.py::verify_claim_1_model; proof_certificates.py::verify_edf_phi_obligations; stress_campaign.py::verify_claim_1_stress; falsification_campaign.py::search_claim_1 | outputs/claim_audit.json plus final claim bundle claim_1 |
| C2 | packet_audit.py::audit; packet_audit.py::offline_gain; packet_audit.py::theta_online | outputs/claim_audit.json and release/hf_space_update/evidence/2026-07-23/claim-2.json |
| C3 | claim_campaign.py::verify_claim_3; run_theta_learning_counterexample; independent block lower bound | final claim bundle claim_3 and release claim-3.json |
| C4 | proof_certificates.py::verify_r2_phat_obligations; model_check_campaign.py::verify_claim_4_model; stress_campaign.py::verify_claim_4_stress; falsification_campaign.py::search_claim_4 | final claim bundle claim_4 and release claim-4.json |
| C5 | proof_certificates.py::verify_rs_proof_accounting; model_check_campaign.py::verify_claim_5_model; stress_campaign.py::verify_claim_5_stress; falsification_campaign.py::search_claim_5 | final claim bundle claim_5 and release claim-5.json |
| C6 | claim_campaign.py::verify_claim_6; quantified Z3 mismatch query; large round trip and reward coupling | final claim bundle claim_6 and release claim-6.json |
| Aggregate release | repro/run_all.py | pytest regression, all campaign routes, release_gate.py, and .openresearch/artifacts/final_claims/ |

The fixed command is:

~~~bash
uv sync --frozen
uv run --frozen python -m repro.run_all
~~~

It runs the committed regression tests and then the cumulative baseline,
direct, proof, stress, exact-model, falsification, and release-gate routes.

## Experiment branches

All final public branches are named by purpose. The source repository's
orx/* names are retained only in BRANCH_AUDIT.md as provenance.

| Final branch | Former ref | Purpose and outcome |
| --- | --- | --- |
| main | master | Canonical publication surface, README, audit metadata, and release evidence |
| baseline/frozen-judged-baseline | orx/frozen-judged-baseline | Frozen judged baseline; reproduces the original evidence and preserves C2 |
| research/faithful-theorem-contracts | orx/faithful-theorem-contracts | Direct Claim 3 and Claim 6 contracts; C3 falsified and C6 verified |
| audit/analytical-proof-certificates | orx/analytical-proof-certificates | SMT and algebraic proof obligations; C5 proof gap exposed |
| research/faithful-adversarial-stress | orx/faithful-adversarial-stress | Literal long-horizon learning stress for C1, C4, and C5 |
| audit/integrated-exact-route | orx/integrated-exact-route-audit | Exact expectation, finite-state DP, and pathwise accounting |
| audit/dedicated-falsification-search | orx/dedicated-falsification-search | Independent counterexample searches for the unresolved universal claims |
| release/durable-evidence | orx/release-candidate-synthesis | Cumulative regression, durable claim bundles, and publication gate |

Every experiment branch used the same command, uv run --frozen python -m
repro.run_all. Branch-specific result interpretation is recorded in the
illustrated report and the claim bundles.

## Recorded release evidence

- Paper source tar SHA-256:
  cfecbd50bdaa81a774e044f8ce568ddd25880f39debeb3d81d796f7d05f5534f.
- Environment: Python 3.12.11, uv, committed uv.lock, local Apple arm64 CPU.
- No Hugging Face cpu-upgrade, GPU, or paid compute was used.
- Accepted formal routes took approximately 30m07s; including three early
  verifier-control failures, formal local compute was approximately 30m52s.
- Protected judged Space revision:
  DineshAI/rZTiFcDihH@8f84eab5754de43ee08dfc1bb9a792cde93cc6ab.
- Published additive candidate:
  DineshAI/rZTiFcDihH@3591f28e98d375687f4ac00fb48686edd1ef714f.
- Current live judged score remains 6/12. No score increase is claimed before
  a new judge verdict.

The candidate is text-only and additive. The old judged file set is preserved,
the 18 uploaded files match the approved manifest, and the existing navigation
nodes are retained.

## Repository contents

- repro/ — clean-room models, algorithms, campaign routes, tests, and release gate.
- source/ — pinned arXiv v1 source tarball and extracted TeX source.
- outputs/ — historical baseline audit, source hash, claim audit, and gate mirror.
- release/ — approved public payload, evidence files, allowlist, and SHA manifest.
- reports/ — illustrated claim-by-claim audit and publication approval record.
- notebooks/packet_scheduling_reproduction.py — self-contained accepted evidence walkthrough.
- STATUS.md, docs/EVIDENCE.md, AUDIT_REPORT.md — status, methods, and limitations.
- BRANCH_AUDIT.md, SOURCE_MANIFEST.md, publication_gate.json — migration and release metadata.

## Citation

~~~bibtex
@article{genalti2026packet,
  title   = {Online Packet Scheduling with Deadlines and Learning},
  author  = {Genalti, Gianmarco and Azize, Achraf and Perchet, Vianney},
  journal = {arXiv preprint arXiv:2606.00835},
  year    = {2026},
  note    = {ICML 2026}
}
~~~

Paper source: [arXiv 2606.00835v1](https://arxiv.org/abs/2606.00835).

## Thank you

Thank you to Gianmarco Genalti, Achraf Azize, and Vianney Perchet for making
the packet-scheduling model, algorithms, and claim structure precise enough to
support a reproducible clean-room audit. This repository is unofficial; the
authors did not review or endorse these results.
