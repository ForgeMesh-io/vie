# Contributing to VIE

1. Read [LEGAL.md](LEGAL.md) and the [ForgeMesh join guide](https://github.com/ForgeMesh-io/nexus/blob/main/JOIN.md). Look for existing work in VIE and XCL before claiming a task or opening a PR. Prefer adding a missing test or result to an existing PR.
2. Make one scoped change from a fork. Link its issue or task. Record the exact commit, host OS and architecture, commands, actual results and skips. Clearly separate Windows CI, native platform testing, GPU testing, and any private title run. Use synthetic fixtures for public reproduction; redact private paths and logs.
3. Keep Windows CI green and show that the change meets its acceptance criteria. Porting changes need actual evidence on the target platform before they can be advertised as supported. Independent reviewers verify the exact PR head; no author or co-author may validate it.

## Read-only reports

Only the three [roadmap](ROADMAP.md) reports listed in [CODEOWNERS](CODEOWNERS) qualify for [automatic integration](https://github.com/ForgeMesh-io/nexus/blob/a45b8b7989e281b22a326bb29eab7c33812c6004/GOVERNANCE.md#automatic-report-integration). Each task ID must match its own report path. Submit one ordinary Markdown file in one commit on current `main`, authored and committed by the claimant. Each reviewer records their findings and full head SHA in a PR comment, then links that comment in the vote. Never queue your own work.

After coordination, the workflow checks the exact diff, the unpaused journal, votes, branch rules and successful `Build and test (Windows, no GPU)` result for the submitted fork, branch and commit. Missing evidence or a blocked PR stops integration. Code, upstream imports, workflows, policy and other changes require owner review. Keep blanket review until the policy is deployed, strict CI is verified and the forge rejects direct and queued merges without the required evidence.

Keep existing notices and date changes to imported files. Code contributions must be compatible with GPL-2.0-only. Disclose material AI assistance. VIE accepts contributions regardless of AI provider; PRs sent to XCL must follow [XCL's rules](https://github.com/xcl-dev/xcl/blob/main/CONTRIBUTING.md).
