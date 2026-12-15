# AI-assisted payment engineering PoC

**Proposed engineering policy.** These tables describe the proposed GitHub workflow. Repository rules and deployments have not been configured. DEV and PROD are simulated environments using synthetic payment data.

**Delivery path** · Branch from `Dev` → work on `Feature/*` → open a PR to `Dev` → test the release candidate in DEV → open a PR from `Dev` to `PROD` → approve promotion of the tested image.

## Branch Protection Policy

Each column describes the target branch. A developer can push to a feature branch, but merging that work into `Dev` requires the checks and approvals in the `Dev` column.

| Policy | `Feature/*` | `Dev` | `PROD` |
|---|---|---|---|
| Purpose | Develop one feature or fix | Integrate changes and test the candidate | Release an approved candidate |
| Direct push | Allowed for authorized contributors | Blocked | Blocked |
| Accepted PR source | No PR required for feature commits | `Feature/*` | `Dev` only |
| Required status checks | Run CI on push | Require passing PR checks before merge | Require release evidence and source validation before merge |
| Minimum human approvals | None for a push | 1 independent reviewer for routine work | 2 independent reviewers |
| Payment logic changes | Flag for domain review | 2 reviewers in total, including the payment domain owner | Include the payment domain owner among the 2 reviewers |
| Workflow or policy changes | Flag for owner review | Require the relevant policy owner | Require the relevant policy owner |
| Author or AI self-approval | No approval rights for AI | Cannot count toward approval | Cannot count toward approval |
| Changes after approval | Not applicable | Dismiss stale approvals and rerun checks | Revalidate the candidate and renew approvals |
| Force push | Restricted to authorized branch owners | Blocked | Blocked |
| Deployment | None | Automatic DEV simulation after merge and passing checks | Separate release-owner approval before PROD simulation |

Request payment reviews in parallel. Both reviewers must approve. The release owner authorizes deployment separately from PR approval. In a solo demo, label simulated approvals explicitly.

## Quality Gate Matrix

**Run** means execute the check. **Verify** means inspect a passing result for the same candidate. **—** means the check does not apply at that stage. A missing or mismatched required result blocks progression.

| Quality gate | `Feature/*` push or PR to `Dev` | `Dev` after merge | `PROD` release |
|---|---|---|---|
| Build and coding standards | Run build and formatting checks | Run on merged code | Verify |
| Unit and architecture tests | Run all required tests | Run again | Verify |
| Integration tests | Run critical payment scenarios | Run full suite against isolated PostgreSQL | Verify |
| Payment approval rules | Reject self-approval, allow an authorized second user, verify audit records | Run regression suite | Verify |
| Duplicate payment prevention | Test retries and concurrent submissions | Repeat against the test database | Verify |
| New code coverage | Require ≥ 80% of changed executable lines on PRs | Verify PR evidence against merged changes | Verify |
| Static analysis | Run Roslyn analyzers | Run analyzers and configured SonarQube gate | Verify |
| Secret detection | Block detected secrets | Rescan merged code | Verify |
| Dependency vulnerabilities | Block high or critical findings | Rescan dependencies | Verify |
| Container security | — | Scan image before publishing. Block high or critical findings | Verify scan against image digest |
| Release artifact | — | Build once and record commit, image digest and test results | Verify approved digest and promote without rebuilding |
| Smoke tests | — | Run after DEV deployment | Run after PROD deployment |
| Regression tests and UAT | — | Run regression tests and capture UAT sign-off | Verify both before promotion |
| Release readiness | — | Record monitoring checks and previous known-good digest | Require rollback plan, monitoring and release approval |

### Failure handling

- **Before merge** — Fix the change and rerun required checks. A missing or skipped mandatory test blocks the PR.
- **In DEV** — Stop promotion if the candidate fails validation. Rebuild and retest changed code.
- **Before PROD** — Stop if the release content differs from the tested candidate or the image digest does not match.
- **After PROD deployment** — If smoke tests fail, simulate rollback to the previous known-good image and verify recovery.

### Implementation notes

- Configure protected branches, required checks, owner reviews and environment approvals separately. Use an additional policy check for source-branch restrictions and risk-based reviewer counts.
- Keep AI agents and PR authors from approving their own policy changes. Protect workflow files, test policies and `CODEOWNERS`.
- Use `Feature/*`, `Dev` and `PROD` with the capitalization shown. The [reference workflow](docs/examples/payment-quality-gate.yml) targets `main` and needs adaptation before it can implement this plan.
