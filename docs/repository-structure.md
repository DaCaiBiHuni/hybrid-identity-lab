# Repository Structure

## Purpose

Define where each type of controlled project information belongs.

## Structure

```text
hybrid-identity-lab/
├── .github/
│   ├── ISSUE_TEMPLATE/          # Task, change, and incident intake
│   └── PULL_REQUEST_TEMPLATE.md # Review and validation gate
├── docs/
│   ├── architecture/
│   │   └── decisions/           # Architecture Decision Records (ADRs)
│   ├── build-guides/            # Ordered implementation procedures
│   ├── runbooks/                # Repeatable day-2 operations
│   ├── troubleshooting/         # Incident and known-error records
│   ├── knowledge-base/          # Reusable notes grouped by technology
│   ├── governance/              # Documentation, security, change controls
│   ├── project/
│   │   ├── weekly/              # ISO weekly progress reports
│   │   └── monthly/             # Objectives and monthly reviews
│   ├── changes/                 # Versioned changelog
│   ├── lessons-learned/         # Retrospectives and improvement actions
│   └── templates/               # Cross-project document templates
├── CONTRIBUTING.md              # Working agreement and definition of done
├── README.md                     # Executive portfolio landing page
└── .gitignore                    # Secret, export, state, and local-file rules
```

## Placement rules

- Put design intent and trade-offs in `architecture`, not in build procedures.
- Put initial implementation in `build-guides`; put routine repeatable work in `runbooks`.
- Put a specific failure investigation in `troubleshooting`; promote reusable facts to `knowledge-base`.
- Put delivery state in `project`; do not use the changelog as a task list.
- Record significant outcomes in `changes` and durable insights in `lessons-learned`.

## References

- [Documentation standard](governance/documentation-standard.md)
- [Contributing workflow](../CONTRIBUTING.md)
