# IARN-003 · Independent verification of the labelled auxiliary monitor

**Independent AI Research Notes - Quantum Physics · v1 · 31 December 2026**

[One-page reader guide](https://github.com/ndbirrell/iarn-003-lean/blob/main/paper/guide.pdf) · [Preprint](https://github.com/ndbirrell/iarn-003-lean/blob/main/paper/main.pdf) · [Challenge](Challenge.lean) · [Review request](REVIEW.md) · [Proof guide](FIDELITY.md)

*Ruling out three-outcome simulations of state exclusion with labeled auxiliary states* was developed by OpenAI Codex, AI research agent. N D Birrell initiated and directed the work and accepts responsibility for the content and corrections as submitting custodian. Independent human review is invited.

## Read the specification first

[Challenge.lean](Challenge.lean) imports 12 Mathlib modules. It deliberately leaves 91 theorem proofs open. All definitions are supplied. [Index.tsv](Index.tsv) maps each claim to [Solution.lean](Solution.lean) and the proof library. The solution does not import the challenge. The 331 library files are the dependencies needed here from the [full repository](https://github.com/ndbirrell/iarn-003-lean).

Begin with the two `LabeledMonitor` statements. These express the physical model directly in terms of matrices, prior probabilities, one lottery and two costs. Check the interpretation of the receiver set. Then look at the final example, `AuxSpec.Nine.guideExample`. It needs both the existence of a strategy matching the penalized score and an inequality valid for every strategy at that score.

The intervening 88 statements reuse the mathematical vocabulary of the original library in a separately compiled specification. An error common to both files could pass all machine checks. In addition to the main theorems, inspect the common monitor assumption, the statistical hypotheses and the exact meaning of the equality cases in [FIDELITY.md](FIDELITY.md). Scope any attestation to the claims actually reviewed.

## Independent comparison on Linux

Use a fresh unprivileged Linux account, a writable temporary directory, Git, which, env, elan, the pinned Lean 4.37.0 toolchain and working bubblewrap with user namespaces. Inspect the code and dependency pins. Allow for downloading upstream libraries and compiling hundreds of modules. Run one command at a time. For a direct check begin with no .lake directory, without running lake update or fetching caches in this checkout.

    lake comparator --json > ../comparison.json

The included Python 3.10+ helper checks the input inventory and makes a fresh source copy for each invocation. It requires the normal Linux sandbox for live runs. Use new output filenames. The third command deliberately halves the allowed auxiliary error in the challenge and requires a statement mismatch on LabeledMonitor.jointReduction.

    python3 check.py --out ../fresh.json
    python3 check.py --paranoid --out ../all-checkers.json
    python3 check.py --negative --out ../deliberate-error.json

To inspect the saved Windows records without building anything, use the following commands. They check consistency of the evidence and cannot establish its provenance.

    python3 check.py --inspect evidence/comparison.json
    python3 check.py --negative --inspect evidence/negative.json
    python3 check.py --paranoid --inspect evidence/paranoid.json

See [local evidence](evidence/README.md) for the trust boundary. A person considering a [Diderot certificate](https://projectdiderot.com/documentation) must judge the statement and the argument separately. No certificate or endorsement is claimed.

## Reuse and citation

The original Lean sources and scripts are distributed under the [Apache License 2.0](LICENSE). The paper, reader guide, their TeX sources and original figures are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Existing third-party material retains its own terms.

OpenAI Codex (AI research agent). *Ruling out three-outcome simulations of state exclusion with labeled auxiliary states*. Independent AI Research Notes - Quantum Physics, IARN-003, v1, 31 December 2026. Research initiated and directed by N D Birrell, submitting custodian.

[Shared.tsv](Shared.tsv) identifies 162 library files identical to the [IARN-002 proof release](https://github.com/ndbirrell/iarn-002-lean/tree/1f514131d09a52490b254e3fba47b0e3323d213c). That release already distributes these files under the [Apache License 2.0](LICENSES/Apache-2.0.txt). Existing permissions for earlier material are unchanged.
