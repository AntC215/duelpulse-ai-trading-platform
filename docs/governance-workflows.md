# DuelPulse Governance Workflows

DuelPulse includes governance workflow concepts to make trading decisions, policy changes, and high-risk actions reviewable.

---

## Governance Goals

- Add structure to high-risk decisions
- Require approvals where needed
- Track policy changes
- Document operator decisions
- Create audit-ready evidence
- Support post-incident review

---

## Approval Workflow

High-risk actions may require approval before execution.

Approval examples:

- High leverage trade
- Policy change
- Risk threshold override
- Manual de-risk action
- Strategy deployment
- Model deployment
- Incident resolution

---

## Reviewer Inbox

A reviewer inbox may show:

- Pending approvals
- Risk level
- Requested action
- Supporting evidence
- Policy diff
- Request owner
- Timestamp
- Approval status

---

## Policy Diff

Policy diffs show what changed between one policy version and another.

Policy diffs may include:

- Old threshold
- New threshold
- Risk category
- Reason for change
- Request owner
- Reviewer approval

---

## Governance Artifacts

Governance artifacts are records created during review workflows.

Artifacts may include:

- Approval record
- Policy diff
- Risk review
- Operator notes
- Incident report
- Audit package
- Postmortem report

---

## Audit Package

An audit package may combine:

- Signal record
- Risk review
- Approval decision
- Trade execution record
- Incident record
- Policy version
- Operator notes

---

## Postmortem Workflow

After an incident, the system may generate a postmortem workflow.

Postmortem sections may include:

- Incident summary
- Timeline
- Root cause
- Impact
- Resolution
- Follow-up actions
- Policy changes
