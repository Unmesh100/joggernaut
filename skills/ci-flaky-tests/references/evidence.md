# Evidence for ci-flaky-tests

We checked the first table on 23 Nov 2026. Later additions carry their
own dates. The figures come from the authors who reported them.

Grades: **A** measured, first person, named repository or company; **B**
measured, first person, unnamed; **C** vendor or company figures without a
measured CI result; **D** opinion, a prompt or a restatement.

| Source | What it reports | Grade |
|---|---|---|
| [Rocky Warren, Clipboard engineering blog, 21 Apr 2026](https://www.clipboard.com/resources/blog/agents-cant-iterate-against-tests-that-lie) | Given the error, the stack trace and the code, "nearly all will add a retry or increase timeouts". End-to-end flake rate went from 100% to under 15% in six weeks; the post credits deleting, converting and combining end-to-end tests (174 to 87) with the largest reduction; it also built custom error reports for agents (no figure given). | A |
| [Fritz Meissner, thoughtbot blog, 22 Jun 2026](https://thoughtbot.com/blog/what-it-took-to-use-this-overnight-ai-solution) | Claude Code ran a flaky test group hundreds of times, in growing batches, after prompting not to conclude early, steered by an engineer of over ten years who calls that experience necessary; 60% of CI runs had been failing on the group, which was taken out of CI meanwhile; it went back into CI with 0% failures on main three weeks later. | B |
| [pingdotgg/t3code pull request #22560, merged 21 Oct 2026](https://github.com/pingdotgg/t3code/pull/22560) | A lint rule bans per-test timeouts and unexplained skips; the PR description reports 58 overrides removed across 17 files, and that the genuinely flaky tests all waited on real time, scheduler budgets or renderer frames. Made with Claude Code. | A |

## Sources checked on 30 Dec 2026

These are the authors' results. We did not reproduce them.

| Source | What it reports | Grade |
|---|---|---|
| [tuios #316](https://github.com/Gaurav-Gosain/tuios/pull/316) | Replacing an ambiguous echo with a completion marker changed race-detector failures from 6/50 to 0/50 at `GOMAXPROCS=4`. Stress sample only. | A |

### How to check the result

- [ttt #565](https://github.com/eugenioenko/ttt/pull/565) — Its Go release loop replayed cached successes after iteration one. This is an execution defect with no measured speed claim.
- [Actions run attempts](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run-attempt) — The response can identify referenced workflows by path and SHA.
- [GitHub reusable workflow reruns](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations#behavior-of-reusable-workflows-when-re-running-jobs) — A full rerun uses the specified ref. A partial rerun uses the original called revision.
- [Go build and test caches](https://pkg.go.dev/cmd/go#hdr-Build_and_test_caching) — `-count=1` forces fresh tests. The build cache can miss external C library changes.
- [Turborepo cached outputs](https://turborepo.dev/docs/crafting-your-repository/caching) — A cache hit can restore terminal output and files listed as task outputs. Confirm that a test ran before counting a pass.
- [Gradle task outcomes](https://docs.gradle.org/current/userguide/gradle_optimizations.html) — Up-to-date and cached test tasks can skip execution.
- [Gradle task options](https://docs.gradle.org/current/userguide/command_line_interface.html) — A task can be forced to execute with `--rerun`.
- [Playwright retries](https://playwright.dev/docs/test-retries) — A failure replaces the worker and browser.
- [GitLab test debugging](https://docs.gitlab.com/development/testing_guide/unhealthy_tests/) — Keep the original seed and narrow an order-dependent RSpec failure with bisection.
