# amplitude-injection-poc

Scratch repo to understand why `amplitude/Amplitude-Node`'s `jira-issue-create.yml` workflow does not appear to run on issue open, despite `on: issues: types: [opened]` and 24 open issues.

Workflows:
- `.github/workflows/jira-issue-create.yml` — mirror of Amplitude's caller, modified to call the LOCAL template (so cross-repo reusable-workflow permissions don't confound the test)
- `.github/workflows/jira-issue-create-template.yml` — verbatim copy of Amplitude's reusable template @ c832303a
- `.github/workflows/control.yml` — bare-bones `on: issues` trigger as a control

Not for execution outside this test. Secrets (`JIRA_*`) are intentionally absent.
