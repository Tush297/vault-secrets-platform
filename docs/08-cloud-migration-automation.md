# 08 · Cloud Migration Automation

Alongside the secrets platform, I worked across several workstreams of an **IBM Cloud Classic → VPC migration**.

## Ansible automation

| Area | What was built |
|---|---|
| Image migration | Playbooks to move images via Cloud Object Storage (COS) |
| Migration tooling tests | Automated test phases (1–4) for a server-migration tool |
| Discovery / prechecks | Playbooks to gather source-host facts and validate readiness |
| Linux source prep | Preparing source VMs before migration |
| Project structure | Full Ansible layout with roles, group vars, static and dynamic inventory, a **custom callback plugin**, and in-playbook reporting |

```
ansible/
├── inventories/
│   ├── static/
│   └── dynamic/
├── group_vars/
├── roles/
│   ├── discovery/
│   ├── precheck/
│   ├── source_prep/
│   └── image_migration/
├── callback_plugins/
│   └── migration_report.py
└── playbooks/
```

## Infrastructure as code (Terraform)

- VPC networking on IBM Cloud with manually managed address prefixes and subnets
- Resource-group lookups by ID through data sources
- Team-wide pinned Terraform version

## Monitoring

- Rolled out IBM Cloud Monitoring (Sysdig) agents to VSIs
- Documented agent key retrieval and log locations for troubleshooting

## Tracker → GitHub sync

Built a low-code pipeline that kept a spreadsheet task tracker in sync with **GitHub Issues and a GitHub Project board**:

```mermaid
flowchart LR
    X[Spreadsheet tracker] -->|Power Automate| GA[GitHub Actions workflow]
    GA --> GI[GitHub Issues]
    GA --> GP[GitHub Project board]
```

Bugs found and fixed during debugging and handover:

| Bug | Fix |
|---|---|
| Duplicate issues created | Idempotency check on Task ID before creating |
| Dates showing as serial numbers | Converted spreadsheet date serials to ISO dates |
| Workflow triggering itself in a loop | Guarded against self-triggered events |
| Failures on blank rows | Skipped empty rows explicitly |
| Duplicate Task ID conflicts | Validation and clear error reporting |

## Documentation

- Migration runbooks generated programmatically as Word documents (Node.js `docx`)
- Storage migration assessment, reformatted to house style
- Contributed to a migration capability matrix covering Compute, Storage and Networking
