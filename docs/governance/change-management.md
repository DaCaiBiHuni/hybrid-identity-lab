# Change Management

## Purpose

Ensure infrastructure changes are planned, reversible, validated, and traceable.

## Scope

Configuration, architecture, identity, networking, security, and documentation changes that materially affect the lab.

## Change classes

| Class | Use | Minimum evidence |
|---|---|---|
| Standard | Low-risk, repeatable, pre-documented | Runbook/build guide and validation |
| Normal | Planned change with service impact or uncertainty | Issue, risk, implementation, rollback, validation |
| Emergency | Immediate recovery or containment | Incident record, actions, retrospective |

## Workflow

1. Raise a change issue.
2. Record scope, dependencies, risk, test plan, and rollback.
3. Confirm backups, snapshots, or a documented recovery path.
4. Implement during the planned window.
5. Validate service and security outcomes.
6. Update architecture, changelog, and related runbooks.
7. Close only after evidence and lessons are recorded.

## Success and rollback criteria

Success criteria must be observable before implementation. Trigger rollback when a critical validation fails, the security posture degrades, or the allowed change window expires without a stable result.
