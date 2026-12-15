# Payment engineering PoC

- Read the acceptance criteria in .claude/rules/payment.md and the review matrix in README.md.
- Use synthetic records from mock/ only. No live transfers or production credentials.
- Draft a small plan for one issue and confirm the business rules before implementation.
- Keep payment rules independent of HTTP and persistence in the proposed .NET API.
- Include success and rejection tests. Check the persisted state and audit log.
- Report tests actually run and any missing evidence. Never weaken checks to pass CI.
- Leave merge and release decisions to independent human reviewers.
