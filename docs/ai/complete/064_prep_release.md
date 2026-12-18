Task: release v0.3.1 with the release skill in .agents/skills/release/SKILL.md. This is a documentation release. No file under src/ changed since v0.3.0 and no frozen function or constant changed.

1. Before step 1 of the skill, check two things. The working tree is clean and the plan version 3 change to docs/pass_rule.md is committed on main. `git diff v0.3.0 -- src/ frozen/` prints nothing. If either check fails, stop and report.

2. Run step 1 of the skill with version 0.3.1 and this scope line:

Scope of this release: documentation only. docs/pass_rule.md becomes plan version 3, published before any site registration: the host lab registers its artifact-removal method, the settings and the blind time of each electrode, and the artifact blank has a starting value of 0.020 s. How blind time is measured and the final blank are left open, to be settled with the first host lab. The frozen layer is unchanged from 0.3.0.

3. The prepare step runs frozen_manifest --update. It must print "Updated frozen manifest at 0.3.1." with no frozen item listed under that line. If it lists any frozen item, stop and report the list. Do not add a "Frozen:" line.

4. The prepare step rewrites README.md "## Citing" and tests/test_docs.py::test_zenodo_doi_recorded. Do not edit either by hand. Confirm that the citation line names v0.3.1 with the Concept DOI 10.5281/zenodo.24020731, and that the sentence listing the earlier Version DOIs is still there. If not, stop and report.

5. Continue with the skill from step 2. Stop at the skill's confirmation gate and show the commit SHA, the CI status and the release notes.
