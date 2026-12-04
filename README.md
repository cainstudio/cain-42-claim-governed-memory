# Claim dossier — many agents, one governed memory: what does it actually buy?

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Claim under test:** At equal total experience, one governed shared memory lets a team hold and combine content that no single agent holds — while at equal content it does not raise the ceiling.

This is the owner's central product claim. The line measures both the upside (content access, verified reuse) and the null (headcount is not the lever), which is what makes it credible.

This is a **claim dossier**, not a theme folder: the bundles that support the claim and the bundles that limit or contradict it are published together, each with its signed `MANIFEST`, `MERKLE_ROOT.txt` and standalone verifier.

- **Falsifier:** A colony beating a single agent with identical total experience and identical available content on a held-out task, or a governed memory admitting a false record that changes the promoted result.
- **What it does not prove:** Constructed microcosms; deterministic agents, not LLM agents; one host (except the named two/three-host studies, which share one administrative domain); no customer workload; no external reviewer.

Read [CLAIM.md](CLAIM.md) for the support/contradiction split, then [INDEX.md](INDEX.md) for all 116 sealed bundles and [SEAL_INDEX.json](SEAL_INDEX.json) for the seals.

## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-claim-governed-memory && cd cain-42-claim-governed-memory
pip install cryptography
python3 verify_all.py          # hashes + Merkle roots + fast verifiers + a random sample
python3 verify_all.py --full   # every bundle verifier
```

The verifier imports no CAIN code and never modifies the repository. External reviewer attestations: **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
