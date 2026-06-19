# Documentation Standard

## Purpose

Establish a consistent structure and quality bar for technical documentation.

## Scope

Applies to architecture documents, build guides, runbooks, troubleshooting records, and knowledge-base articles.

## Required metadata

Every controlled technical document should begin with:

| Field | Description |
|---|---|
| Document owner | Accountable role or person |
| Status | Draft, In Review, Approved, Superseded, or Retired |
| Version | Semantic document version |
| Last reviewed | ISO date (`YYYY-MM-DD`) |
| Next review | Planned review date |
| Related change | Issue, change, or pull request reference |

## Required sections

Technical documents include Purpose, Scope, Prerequisites, Architecture, Configuration, Validation, Troubleshooting, References, Security Considerations, Rollback, and Revision History. Use `Not applicable` with a reason instead of silently omitting a section.

## Writing standard

- Use direct, testable instructions and numbered steps for procedures.
- Separate commands from expected results.
- State assumptions, risks, dependencies, and rollback criteria.
- Use vendor terminology consistently; define acronyms on first use.
- Use ISO dates, UTC when recording events, and sanitized example values.
- Link to authoritative vendor documentation and record an access date when its version matters.
- Store screenshots only when they add evidence; redact identities and secrets.

## Naming and versioning

- Files use lowercase kebab-case, for example `entra-connect-installation.md`.
- Ordered build guides use a two-digit prefix, for example `05-entra-connect.md`.
- Architecture decisions use `ADR-NNNN-short-title.md`.
- Weekly logs use `YYYY-Www.md`; monthly logs use `YYYY-MM.md`.

## Validation

A document is ready for approval when links work, steps are reproducible, expected results are recorded, sensitive data is removed, and the revision history is updated.

## References

- [Microsoft Writing Style Guide](https://learn.microsoft.com/style-guide/welcome/)
- [Semantic Versioning](https://semver.org/)
