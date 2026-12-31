# Local comparison record

The comparison input comprises the two Lean files in the parent directory, the listed Birrell library modules and the pinned Mathlib dependencies. [Index.tsv](../Index.tsv) gives all 91 target names and source lines. The only proof placeholders are the 91 intended exercises in Challenge.lean. No definition is left open.

The challenge was compiled separately without the Birrell library on its search path. The solution imports the proof modules and never imports the challenge. Reusing the proof library's original names directly in a single-file specification caused a comparison failure because Lean shared generated auxiliary terms differently. The released interface instead spells out the definitions and proves the translations in Solution.lean. The challenge defines the base matrix and state predicates, two enumerations and the game, channel and test-plan data types locally under the original names. The other definitions use LabeledMonitor or AuxSpec. In the prior specification of nextPr, an automatically generated helper proof failed comparison. The final definition supplies the index bound directly from the assumption that at least two labels exist. No comparator equality check was removed.

## Results

- [comparison.json](comparison.json) records matching statements and dependencies, permitted axioms and successful default kernel replay.
- [negative.json](negative.json) records the expected rejection at LabeledMonitor.jointReduction. The only change to the challenge halved the auxiliary error allowance in the joint reduction. Both tests used exactly the same solution export.
- The six kernel reports in paranoid.json accepted the common export. These are additional checks of one proof, with no independent mathematical authorship implied.

## Trust boundary

The host was Windows x86-64 with Lean 4.37.0, commit 8ace68f13a4e75a6379035dc8cb6366221ca8c1d. The local check used the trusted, already built project library and the Mathlib lock. Challenge and solution were compiled and exported separately with the bundled leanexport and the ordered targets in targets.txt. The local Lake comparator read these exports, so dependency resolution, building, exporting and the Linux sandbox are marked skipped or false in its reports. The raw exports are large. Their hashes and sizes are recorded in exports.json. The final interface files were checked with automatic implicit variables disabled.

Local records can be inspected without trusting them as evidence of provenance. For independent reproduction use fresh source, the pinned toolchain and the normal Linux sandbox as described in the parent README. Do not rely on the local procedure for untrusted inputs. A human still needs to assess the claims and arguments in the paper.
