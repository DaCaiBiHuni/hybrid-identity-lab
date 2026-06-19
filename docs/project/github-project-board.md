# GitHub Project Board Recommendation

## Purpose

Provide a portfolio-friendly delivery system that connects roadmap outcomes to issues, pull requests, documentation, and evidence.

## Recommended setup

Create one GitHub Projects (v2) project named **Hybrid Identity Lab Delivery** using a table as the source of truth and these saved views:

1. **Board — Delivery:** grouped by Status and sorted by Priority.
2. **Roadmap:** grouped by Phase with target dates.
3. **Current sprint:** filtered to the current iteration.
4. **Security:** filtered to the Security workstream or `security` label.
5. **Documentation debt:** filtered to Documentation type and non-Done status.
6. **Milestones:** table grouped by Milestone.

## Workflow

`Backlog` → `Ready` → `In progress` → `Blocked` or `Validation` → `Done`

Do not move an item to Done until configuration, validation evidence, documentation, and changelog updates are complete where applicable.

## Custom fields

| Field | Type | Suggested values |
|---|---|---|
| Status | Single select | Backlog, Ready, In progress, Blocked, Validation, Done |
| Type | Single select | Epic, Feature, Task, Change, Incident, Documentation, Research |
| Workstream | Single select | AD DS, Network, Azure, Entra, M365, Intune, Security, Operations |
| Phase | Single select | Foundation, Connectivity, Hybrid Design, Identity Pilot, Devices, Productivity, Security, Operations |
| Priority | Single select | P0 Critical, P1 High, P2 Medium, P3 Low |
| Risk | Single select | High, Medium, Low |
| Effort | Number | Story points or estimated hours |
| Target date | Date | Delivery target |
| Iteration | Iteration | Two-week cadence |
| Evidence | Text | Link to guide, test, screenshot, commit, or PR |

## Labels

Use labels for stable classification, not workflow duplication:

- `area/ad-ds`, `area/network`, `area/azure`, `area/entra`, `area/intune`, `area/security`
- `type/change`, `type/incident`, `type/docs`, `type/research`
- `risk/high`, `blocked`, `good-first-lab`

## Issue hierarchy

- Create one epic issue per roadmap phase.
- Link implementation, documentation, testing, and retrospective tasks to the epic.
- Use task lists for small acceptance criteria, not as a substitute for separately owned work.
- Link pull requests to issues with `Closes #NN` when the issue is fully satisfied.

## Automation recommendations

- New issues and pull requests: add to project, Status = Backlog.
- Assigned item: Status = Ready or In progress after owner confirmation.
- Pull request opened: Status = Validation.
- Pull request merged: Status = Done only if acceptance criteria are satisfied.
- Reopened issue: Status = In progress.

GitHub does not create the board from repository files automatically; configure these fields and views in the GitHub Project UI after the repository is published.
