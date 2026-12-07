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
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 112 of 116 PASS, 2 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 2 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `clr-continual-governed-memory-2026-11-29` | FAIL | its verifier recomputes from the vendor's private traffic database, so nobody outside can run it |
| `ksr25l-long-horizon-memory-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |
| `ksr25m-memory-retention-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |
| `ksr5b-self-written-witnesses-2026-12-01` | FAIL | verifier_exit_1 |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

