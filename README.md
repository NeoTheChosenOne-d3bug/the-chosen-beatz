# the-chosen-beatz-and-music

## GitHub Maintenance Playbook

This repository now includes a lightweight playbook for the requested workflow:

- inspect pull requests
- triage issues
- debug failing checks
- prepare code changes for review

### 1) Inspect pull requests

Use this checklist for each open PR:

1. Confirm scope and linked issue.
2. Review changed files for correctness and style.
3. Verify CI status and required checks.
4. Leave a structured review summary:
   - ✅ What looks good
   - ⚠️ Risks or blockers
   - 🔧 Required changes before merge

### 2) Triage issues

For each new issue:

1. Reproduce (or mark as not reproducible).
2. Label by type (`bug`, `enhancement`, `question`) and priority (`P0`–`P3`).
3. Route ownership.
4. Add a next action and target milestone.

Suggested triage outcomes:

- **Needs info**: request reproduction details.
- **Confirmed**: add severity and assignee.
- **Duplicate**: link canonical issue and close.
- **Not planned**: document rationale before closing.

### 3) Debug failing checks

When checks fail on a PR:

1. Read CI logs end-to-end and identify first failing step.
2. Re-run failing commands locally.
3. Isolate whether failure is:
   - deterministic code failure,
   - flaky infrastructure/test,
   - environment/config mismatch.
4. Push minimal fix commit with a clear message.
5. Re-run checks and confirm green status.

### 4) Prepare code changes for review

Before requesting review:

1. Keep commits focused and atomic.
2. Write clear commit messages with intent.
3. Update documentation for behavior changes.
4. Include a concise PR description:
   - problem
   - approach
   - validation steps
   - rollout/risks

### Suggested PR template snippet

```md
## Summary
- 

## Validation
- [ ] local tests
- [ ] CI checks

## Risks
- 
```
