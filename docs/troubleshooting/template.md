# [Symptom or Incident Title]

| Field | Value |
|---|---|
| Record owner | [Role/name] |
| Status | Investigating / Resolved / Known Error |
| Severity | SEV-1 / SEV-2 / SEV-3 / SEV-4 |
| First observed | YYYY-MM-DD HH:MM UTC |
| Resolved | YYYY-MM-DD HH:MM UTC |
| Affected service | [Service] |
| Related change | [Reference] |

## Purpose

[Why this record exists and what future reader it should help.]

## Scope and impact

- **Affected:** [Users/systems/functions]
- **Not affected:** [Confirmed exclusions]
- **Business/lab impact:** [Impact]

## Prerequisites

[Access, tools, logs, and safety constraints required for diagnosis.]

## Architecture

[Relevant request, identity, or network flow and suspected boundary.]

## Symptoms

- **Observed behavior:** [Exact behavior]
- **Expected behavior:** [Expected state]
- **Error text/code:** `[Exact sanitized error]`
- **Last known good:** [Timestamp/change]

## Configuration and evidence

| Time (UTC) | Source | Observation | Interpretation |
|---|---|---|---|
| YYYY-MM-DD HH:MM | [Log/test] | [Fact] | [Meaning] |

## Investigation

| Step | Hypothesis | Test | Result | Conclusion |
|---|---|---|---|---|
| 1 | [Cause] | [Command/check] | [Output] | Confirmed/rejected |

## Resolution

1. [Corrective action]
2. [Configuration changed]

## Validation

| Test | Expected | Actual | Pass/fail |
|---|---|---|---|
| [Test] | [Expected] | [Actual] | [Result] |

## Root cause

[Technical root cause, contributing factors, and why controls did not prevent/detect it earlier.]

## Troubleshooting summary

- **Workaround:** [Temporary mitigation or none]
- **Permanent fix:** [Resolution]
- **Prevention:** [Monitoring, documentation, architecture, or process change]

## Security considerations

[Potential compromise indicators, access exposure, or secret/log sanitization actions.]

## Rollback

[How to reverse the resolution if it causes regression.]

## References

- [Relevant runbook, vendor article, event ID, or issue]

## Revision history

| Version | Date | Author | Summary |
|---|---|---|---|
| 0.1.0 | YYYY-MM-DD | [Name] | Initial record |
