Task: publish plan version 3 of docs/pass_rule.md. Documentation and one test only. Do not touch src/, frozen/, or any gate, threshold, count rule or measure. Do not bump the version. Do not commit or push.

Why: a host lab that removes stimulation artifact with SALPA does not blank a fixed window. Each electrode is blind for as long as its signal is saturated, plus a hold. That blind time is longest near the stimulation electrode and grows with pulse amplitude. Plan version 2 already says the artifact blank must cover the period in which the sorter loses spikes. Plan version 3 names that period, makes the host lab report it per electrode, and gives the blank a starting value of 0.020 s. The final value and the way blind time is measured are left open on purpose, to be settled with the first host lab.

Use the wording below exactly. Replace YYYY-MM-DD with today's date.

1. docs/pass_rule.md, top of file. Replace the paragraph that starts "**Plan version 2.**" with:

**Plan version 3.** Published in release v0.3.1 of the Recovery Reliability Benchmark, before any site was registered and before any stimulated recording was made. Results are published whether the gates pass or fail.

2. docs/pass_rule.md, top of file. Replace the paragraph that starts "Plan version 1 was published in release v0.2.1" with the lines below. The three existing bullets stay, unchanged, directly under the line "Changes in version 2, made 2026-11-23:".

Plan version 1 was published in release v0.2.1. Plan version 2 was published in release v0.3.0. Both stay on record there.

Changes in version 3, made YYYY-MM-DD:

- The site plan in section 5 registers the artifact-removal method with its settings, and the blind time of each electrode.
- The artifact blank in section 5 has a starting value of 0.020 s. The final value is an open item, settled with the first host lab at site registration.
- Two items were added to the reporting list in section 7.

Changes in version 2, made 2026-11-23:

3. docs/pass_rule.md, top of file. Replace the sentence "No threshold, count rule or measure changed." with:

No threshold, count rule or measure changed in version 2 or version 3. No frozen function or constant changed in version 3.

4. docs/pass_rule.md, section 1. Replace the "**Code.**" bullet with:

- **Code.** Recovery Reliability Benchmark v0.3.1, SPEC v1.1. The frozen functions and constants are unchanged from v0.3.0. The functions and constants that score R and S are unchanged from v0.2.0. Version 0.3.0 added the across-day comparison that scores D. A change to frozen code before scoring means a new version of this plan.

5. docs/pass_rule.md, section 5. Replace the bullet that starts "The spike sorter, its version and settings" and the bullet that starts "The analysis parameters, as written in `analysis.json`" with these four bullets, in this order:

- The spike sorter, its version and settings, and how units are matched across days.
- How stimulation artifact is removed before sorting: the method, the software and its version, and every setting. For SALPA (Wagenaar and Potter 2002) the settings are the half-width of the fit, the rule that marks a sample as saturated, and the hold after the last saturated sample.
- The blind time of each recorded electrode at the higher load, read from the screening run. The blind time of an electrode is the period after the last pulse of a load in which the artifact-removal method cannot report a spike on that electrode. The site plan lists every electrode that is left out because its blind time is too long. Units on a listed electrode are declared in `preparation.json` under `exclusions`.
- The analysis parameters, as written in `analysis.json`, with the fingerprint. One artifact blank, `artifact_blank_s`, is used for both loads and both days. It is at least as long as the longest blind time, at the higher load, on any electrode whose units are scored. Its starting value is 0.020 s, in place of the default 0.003 s. The 0.020 s is a margin, not a measured value. `bin_edges_s` starts at or after `artifact_blank_s`.

6. docs/pass_rule.md, section 5. Add this paragraph after the last bullet of section 5, with one blank line before it:

**Open item.** Two things are not fixed in this version and are settled with the first host lab, on that lab's instrument, before that site is registered: how blind time is measured, and the final value of `artifact_blank_s`. The registered site plan records both, with a date.

7. docs/pass_rule.md, section 7. Append these two bullets after the existing bullets:

- The artifact-removal method and settings as used, and the blind time of each electrode that carries a scored unit, at each load, in each scored session.
- Every scored session in which the blind time of an electrode that carries a scored unit was longer than `artifact_blank_s`. This is a deviation. The result is also reported with the blank raised to cover that blind time.

8. SPEC.md, section "Measures computed by the benchmark". Find the paragraph that starts "Spikes in the first `B` seconds after the load (default 0.003 s) are not counted by any measure". Append this sentence to the end of that paragraph and change nothing else in SPEC.md:

The default is for spike times that carry no stimulation artifact; a stimulated recording declares `B` in `analysis.json` at least as long as the blind time of its artifact-removal method (docs/pass_rule.md, section 5).

9. GLOSSARY.md. Directly after the entry "**Artifact blank (`artifact_blank_s`).**", add this entry:

**Blind time.** The period after the last pulse of a load in which a site's artifact-removal method cannot report a spike on an electrode. It differs by electrode and grows with pulse amplitude. The benchmark does not compute it; the site reports it, and `artifact_blank_s` is set at least as long (docs/pass_rule.md, section 5).

10. CHANGELOG.md, under "## Unreleased", add:

- docs/pass_rule.md is now plan version 3, published before any site was registered: the site plan registers the artifact-removal method with its settings and the blind time of each electrode; `artifact_blank_s` has a starting value of 0.020 s and covers the longest blind time on any electrode whose units are scored; blind times and any blind time longer than the blank are reported. How blind time is measured and the final blank are an open item, settled with the first host lab. SPEC and GLOSSARY say that the 0.003 s default is for spike times without stimulation artifact. No threshold, count rule, measure or frozen code changed. Plan versions 1 and 2 stay on record in v0.2.1 and v0.3.0.

11. tests/test_docs.py::test_pass_rule_doc. Add these phrases to the phrase tuple: "Plan version 3", "blind time", "starting value is 0.020 s", "**Open item.**", "Wagenaar and Potter 2002". Add an assertion that "blind time" appears in SPEC.md and an assertion that "**Blind time.**" appears in GLOSSARY.md. Keep every existing assertion.

12. Finish. Run ruff check ., ruff format --check ., and pytest. Every test must pass. Report the test count and the list of files changed. If any test under tests/test_frozen.py fails, stop and report it; do not edit frozen/.
