# Branch audit

**Audit date:** 2026-08-14

## Observed legacy state

| Legacy ref | Tip before migration | Role |
| --- | --- | --- |
| master | a9c1b520ff160eec8ba1660f58060035418cb737 | Publication surface |
| orx/frozen-judged-baseline | 37de35fa21ee96f07c7a9bb133a3f957b29c8aeb | Frozen judged baseline |
| orx/faithful-theorem-contracts | 92347623748e052785837b9f30c8ce7ad1f433be | Direct theorem contracts |
| orx/analytical-proof-certificates | ab75a6260ac29877ad67a38490838553d58950f4 | Analytical certificates |
| orx/faithful-adversarial-stress | 12fdbbd84715fef8eb3946cee3282a1ada6a5dcd | Long-horizon stress |
| orx/integrated-exact-route-audit | 60cac649e4a0206c72fe319372b509bbe57399a5 | Exact route |
| orx/dedicated-falsification-search | 578c98fa12fb3ec389021b962c4b27207640deaf | Falsification route |
| orx/release-candidate-synthesis | 17c7d29447d7843ae1ee88f6ae28ee1e9e2abc3d | Release candidate |

## Final branch policy

| Final ref | Former ref | Role |
| --- | --- | --- |
| main | master | Canonical publication surface |
| baseline/frozen-judged-baseline | orx/frozen-judged-baseline | Frozen judged baseline |
| research/faithful-theorem-contracts | orx/faithful-theorem-contracts | Direct theorem contracts |
| audit/analytical-proof-certificates | orx/analytical-proof-certificates | Analytical certificates |
| research/faithful-adversarial-stress | orx/faithful-adversarial-stress | Faithful stress |
| audit/integrated-exact-route | orx/integrated-exact-route-audit | Exact route |
| audit/dedicated-falsification-search | orx/dedicated-falsification-search | Falsification route |
| release/durable-evidence | orx/release-candidate-synthesis | Durable evidence and release gate |

The final policy keeps all eight experiment histories while making branch
purpose readable. The old names remain only as provenance in this file.

## Identity policy

All reachable final commits are rewritten to:

MachineLearning-Nerd <MachineLearning-Nerd@users.noreply.github.com>

The original Dinesh Jinjala identity is retained here only as migration
provenance. It is not the final commit identity.

## Cleanup invariant

After migration, the public remote must have exactly the eight final branches,
default branch main, no master ref, no orx/* refs, and only
MachineLearning-Nerd identities in reachable final history.
