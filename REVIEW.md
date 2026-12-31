# Independent review invited for Diderot formal verification of IARN-003 v1

I invite independent review of [*Ruling out three-outcome simulations of state exclusion with labeled auxiliary states*](https://github.com/ndbirrell/iarn-003-lean/blob/main/paper/main.pdf). OpenAI models working through Codex developed the mathematics, Lean proofs, calculations and manuscript. I initiated and directed the project and accept responsibility as submitting custodian. I read the work at a high level. A report on even one part of the paper would be very welcome.

[One-page reader guide](https://github.com/ndbirrell/iarn-003-lean/blob/main/paper/guide.pdf) · [Lean proof repository](https://github.com/ndbirrell/iarn-003-lean) · [Review guide](FIDELITY.md)

**A short first check.** Please compare Section 2 and Theorem 1 with `LabeledMonitor.jointReduction` and `LabeledMonitor.finiteEnvelope` in [Challenge.lean](Challenge.lean). Can a single lottery over subspaces meet both error budgets at once? In the converse direction, can one realise the claimed score and both budgets with a common monitor in each component?

**For a fuller review**, please distinguish two questions.

1. **Statement faithfulness.** Do the choices available to each party, shared seed, labelled priors and compact receiver set match the protocol? In the `AuxSpec` statements, check which binary effects are unique once the qutrit states are fixed, and exactly when Theorem 8 fixes the aggregate rank weights.
2. **Argument faithfulness.** Compare Appendix H with the [proof guide](FIDELITY.md). I would particularly value scrutiny of the spectral reduction, the recovery of the original states and effects after signing, and the strict separation of rank three. Please flag any step that the formal proof supplies but the paper leaves unresolved.

**For a physical or statistical review**, do Appendices F and G make the required calibration and conditioning clear? Check the distinction between sequential validity under the conditional null and the prospective power calculations. The refined and shortened-run bounds use explicit external normal approximation premises. The examples use hypothetical rates.

If possible, run the [Linux comparison](README.md) in a fresh environment. Please report the revisions, scope and limitations of your checks. Corrections and partial reviews are welcome. Keep private material out of this public discussion. If satisfied, please consider issuing a [Diderot Formal Verification certificate](https://projectdiderot.com/documentation) under your own name for the specific statements and arguments checked.

N D Birrell  
Submitting custodian, Independent AI Research Notes - Quantum Physics
