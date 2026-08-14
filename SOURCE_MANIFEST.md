# Source manifest

**Audit date:** 2026-08-14

## Paper source

| Item | Value |
| --- | --- |
| Title | *Online Packet Scheduling with Deadlines and Learning* |
| Authors | Gianmarco Genalti; Achraf Azize; Vianney Perchet |
| Competition venue | ICML 2026 |
| OpenReview | [rZTiFcDihH](https://openreview.net/forum?id=rZTiFcDihH) |
| arXiv record | [2606.00835v1](https://arxiv.org/abs/2606.00835) |
| Source artifact | source/arxiv-2606.00835v1.tar |
| Source SHA-256 | cfecbd50bdaa81a774e044f8ce568ddd25880f39debeb3d81d796f7d05f5534f |
| Source retrieval record | 2026-07-23, as recorded by the repository release |

The paper API record remains v1. The audit uses the pinned arXiv source tarball
and extracted TeX source; no author implementation was released or required.

## Repository provenance

| Item | Value |
| --- | --- |
| Original repository | MachineLearning-Nerd/icml26-repro-rZTiFcDihH-packet-scheduling |
| Final repository | MachineLearning-Nerd/icml26-online-packet-scheduling-deadlines-learning |
| Original default branch | master |
| Final default branch | main |
| Original tip | a9c1b520ff160eec8ba1660f58060035418cb737 |
| Original commit identity | Dinesh Jinjala <dinesh.jinjala@mareana.com> |
| Final attribution | MachineLearning-Nerd <MachineLearning-Nerd@users.noreply.github.com> |

## Publication provenance

| Item | Value |
| --- | --- |
| Protected judged Space | DineshAI/rZTiFcDihH@8f84eab5754de43ee08dfc1bb9a792cde93cc6ab |
| Published candidate | DineshAI/rZTiFcDihH@3591f28e98d375687f4ac00fb48686edd1ef714f |
| Previous live score | 6/12 |
| Score increase claimed | No |

## Evidence sources

- repro/src/packet_audit.py — baseline packet model and finite audit.
- repro/src/claim_campaign.py — direct C3 counterexample and C6 reduction.
- repro/src/proof_certificates.py — independent SMT and proof-gap checks.
- repro/src/model_check_campaign.py — exact finite-state checks.
- repro/src/stress_campaign.py — faithful long-horizon stress.
- repro/src/falsification_campaign.py — independent search routes.
- repro/src/release_gate.py — durable claim bundles and upload validation.
- release/upload_manifest.sha256 — approved payload integrity.
