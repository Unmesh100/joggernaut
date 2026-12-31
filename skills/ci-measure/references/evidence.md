# Evidence for ci-measure

We checked the first table on 23 Nov 2026. Later additions carry their
own dates. The figures come from the authors who reported them.

Grades: **A** measured, first person, named repository or company; **B**
measured, first person, unnamed; **C** vendor or company figures without a
measured CI result; **D** opinion, a prompt or a restatement.

| Source | What it reports | Grade |
|---|---|---|
| [Victor Mota (@vimota), 25 Mar 2026](https://x.com/vimota/status/2036931300956021159) | Used local unit-test time as the target: 163 s → about 100 s locally, but 14 → 13 minutes on real CI. The local proxy misled. | B |
| [Sean Ireton (@sireton_builds), Sidelab, 4 Nov 2026](https://x.com/sireton_builds/status/2117864723404451924) | The agent wrote a baseline file with the numbers and the commands to measure them again before changing anything, and proved each fix with a CI run; full CI run 68 minutes (median) → 15 minutes. | A |
| [Shopify/ruby-lsp pull request #4004 (@_st0012), merged 13 Mar 2026](https://github.com/Shopify/ruby-lsp/pull/4004) | CI about 30 → 20 minutes; the test plan states 18,329 tests, the same count, with the same two pre-existing failures (a count, not a by-name list). | A |

## How the platform behaves, from its own docs

Not results: what the vendor documents, re-read on 23 Nov 2026. A claim
marked "GitHub docs" or "Go's docs" in `SKILL.md` rests on one of these.

- [GitHub Docs: events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows): for `pull_request`, `GITHUB_SHA` is the last merge commit on `refs/pull/N/merge`, and the default activity types are opened, synchronize and reopened, so a push to a pull request can start every workflow subscribed to `synchronize` (the default), unless a filter skips it, the pull request has a merge conflict, or a run from a fork waits for approval ("Workflows will not run on pull_request activity if the pull request has a merge conflict").
- [GitHub Docs: REST API rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api): 5,000 requests an hour for a signed-in user.

## Sources checked on 30 Dec 2026

### How to check the result

- [Pytest subtests](https://docs.pytest.org/en/stable/how-to/subtests.html) — A test can run multiple subtests inside its body.
- [Pytest 9.0.3 JUnit reporter](https://github.com/pytest-dev/pytest/blob/9.0.3/src/_pytest/junitxml.py) — The suite total comes from outcome counters. The number of named cases may differ.
- [Node JUnit reporter](https://github.com/nodejs/node/blob/main/lib/internal/test_runner/reporter/junit.js) — A report can mix top-level test cases and nested suites. Check both.
- [GitHub CLI artifact downloads](https://cli.github.com/manual/gh_run_download) — Select the run, artifact name and destination for each report.

- [Actions workflow runs](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow) — The `created` filter selects runs within a date range.
- [GitHub date filters](https://docs.github.com/en/search-github/getting-started-with-searching-on-github/understanding-the-search-syntax) — Ranges can use dates or explicit times with UTC offsets.
- [Actions job results](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run) — Each job has its own conclusion, start and finish.
- [GitHub hosted images](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners#preinstalled-software-for-github-owned-images) — Preinstalled software changes during a rollout. The job links to the actual image it used.
- [Actions runner images](https://github.com/actions/runner-images#latest-migration-process) — A `-latest` migration can span different operating system versions.
- [Git ancestry checks](https://git-scm.com/docs/git-merge-base) — The command distinguishes a negative answer from an error.
- [Git shallow boundaries](https://git-scm.com/docs/shallow) — A shallow history cuts the ancestry walk short.
