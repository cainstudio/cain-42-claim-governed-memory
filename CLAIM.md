# Claim

> At equal total experience, one governed shared memory lets a team hold and combine content that no single agent holds — while at equal content it does not raise the ceiling.

**Why it matters.** This is the owner's central product claim. The line measures both the upside (content access, verified reuse) and the null (headcount is not the lever), which is what makes it credible.

## What would falsify it

A colony beating a single agent with identical total experience and identical available content on a held-out task, or a governed memory admitting a false record that changes the promoted result.

## Supporting sealed bundles

- KSR-28P: persistent governed-memory RSI across four missions in four OS processes; capacity, not the search rule, is the binding constraint.
- E419-S: shared memory 40/40 vs best private 9/40 on sealed tasks — and a SOLO agent with the same total experience also 40/40, so the lever is the memory, not the team size.
- E420-M: the content exception — a specialist colony beats a generalist given 8× compute on six-step composition.
- E403-M / E408-R / E412-M / E413-M / E416-R / E417-M / E418-M: shared-memory RSI, poison boundaries, cross-host and partition recovery.
- E380-M … E402-R: the memory mechanics — verified writes, no authority from memory, scoped disclosure, compaction, equivocation anchors.

## Contradicting or limiting sealed bundles

These are kept in the same repository on purpose. A claim that hides its counter-evidence is marketing, not evidence.

- `e425-ledger-2026-11-27` — parity 3/3 at equal experience: the memory is a coordination fabric, not a free capability multiplier.
- `e424n-working-set-2026-11-27` — at equal content the retrieval index, not the headcount, is the mechanism.
- `e413m-verified-memory-2026-11-27` — verification stops contagion but does not compound; the selection signal is the bottleneck.
- `e412m-verified-memory-2026-11-27` — contamination collapsed the trusting arm; verification preserved parity, not a lift.
- `e414q-byzantine-tolerance-2026-11-27`, `e389-correlated-failures-2026-11-26` — correlated failure breaks the colony.

## What this does not prove

Constructed microcosms; deterministic agents, not LLM agents; one host (except the named two/three-host studies, which share one administrative domain); no customer workload; no external reviewer.

## How to check one bundle

```bash
python3 verify_all.py <bundle-name>     # full verifier for one bundle
```

Every bundle's `*_RUN_REPORT.json` (or equivalent) carries its own verdict and limits. The verdict shown in `INDEX.md` is copied as-is; it is never upgraded.
