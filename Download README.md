# Copado-ccep | Salesforce CI/CD

> **Status:** Example implementation / configuration in progress. This README documents the intended GitHub + Jenkins + Salesforce deployment process. It does not mean deployments have been tested or approved.

## Overview

This repository stores Salesforce metadata managed alongside Copado workflows. The planned Jenkins pipeline promotes an identified Git commit sequentially through DEV, QA and UAT sandboxes, with validation and approval gates.

**Proposed release path:** GitHub (`main` or an approved release branch) → Jenkins → DEV → QA → UAT.

## Repository layout

The original repository screenshot shows these folders:

```text
Copado-ccep/
├── objects/
├── profiles/
├── standardValueSets/
└── .gitignore
```

For the proposed Jenkins pipeline, add or maintain:

```text
Copado-ccep/
├── objects/
├── profiles/
├── standardValueSets/
├── .gitignore
├── Jenkinsfile                 # Pipeline definition
├── README.md                   # This document
├── sfdx-project.json           # Required by Salesforce CLI project commands
└── manifest/
    └── package.xml            # Explicit deployment component selection
```

Other metadata directories may be present on different branches or in other repositories. Do not assume all components exist on `main`.

## Tooling and prerequisites

- Git and GitHub repository access from Jenkins.
- Jenkins Pipeline and Credentials Binding support.
- A Linux Jenkins agent with Git and Salesforce CLI (`sf`) installed.
- Salesforce sandbox integration users and appropriately configured OAuth/JWT authentication.
- Jenkins credentials for private key, client ID and sandbox usernames (or an organization-approved alternative).
- A reviewed `manifest/package.xml` matching the metadata actually stored in the repository.
- Permission to deploy to DEV, QA and UAT, and named approvers for promotion gates.

**Never commit** private keys, access tokens, passwords or org authorization files.

## Metadata format and manifest

The folders `objects/`, `profiles/` and `standardValueSets/` appear to use Metadata API-style organization. The Jenkins pipeline must use a deployment method appropriate to the actual file contents.

For Metadata API deployments, assemble a deployment directory containing the metadata folders and a `package.xml` at its root, then use Salesforce CLI with `--metadata-dir`. The manifest must list the **actual components** intended for release. A wildcard is not valid for every metadata type; review and test all entries. The example manifest prepared from screenshots is **not verified against the repository**.

The original `.gitignore` excludes a root-level `package.xml`; storing a reviewed manifest at `manifest/package.xml` avoids that particular ignore rule. Confirm Git tracks the intended manifest.

## Planned pipeline stages

1. **Checkout:** Check out the approved Git commit; record its SHA for traceability.
2. **Preflight:** Verify `sf`, project configuration, metadata folders and manifest.
3. **Package:** Assemble Metadata API deployment directory from the approved components.
4. **DEV validation:** Perform a non-destructive deployment validation with appropriate Apex tests.
5. **DEV deployment:** Deploy only after validation passes.
6. **QA approval:** Authorized reviewer approves promotion.
7. **QA validation and deployment:** Validate, then deploy the same Git commit/package.
8. **UAT approval:** Authorized reviewer approves promotion.
9. **UAT validation and deployment:** Validate, then deploy the same Git commit/package.
10. **Record results:** Preserve Jenkins build number, commit SHA, target org, approver, deployment results and test outcomes.

**Failure policy:** A failed validation or deployment must block subsequent promotions. A successful DEV deployment is not automatically rolled back if QA later fails; handle recovery through the team's release process.

## Configure Jenkins

1. Create a Jenkins **Pipeline** job.
2. Set **Pipeline script from SCM** and choose **Git**.
3. Supply the GitHub repository URL and access credentials if required.
4. Select the approved branch (for example, `*/main`) and script path `Jenkinsfile`.
5. Provision the required Jenkins agent and Salesforce CLI.
6. Store sandbox authentication material in Jenkins Credentials, with least-privilege access.
7. Configure approval restrictions and deployment protections.
8. Validate the package in a safe sandbox before allowing promotion.

The pipeline may refer to Salesforce aliases `DEV`, `QA` and `UAT`. These aliases must be authenticated within the Jenkins execution environment; names alone do not grant access.

## Local verification examples

```bash
sf --version
git rev-parse HEAD
# After Salesforce authentication and package preparation:
sf project deploy start --metadata-dir mdapi --target-org DEV --dry-run --test-level RunLocalTests --wait 60
```

Do not run a real deployment until the manifest, target org and permissions have been reviewed.

## Copado coordination

If Copado already controls promotions, decide whether Jenkins is responsible for deployment or only validation/scanning. Avoid having both tools independently deploy the same release without an agreed source of truth, change controls and rollback procedure.

## Troubleshooting

| Symptom | Check |
|---|---|
| Git checkout fails | Repository URL, branch, credentials and Jenkins network access |
| `sf: command not found` | Salesforce CLI installation and agent PATH |
| Org authentication fails | JWT key, OAuth client ID, username, approved app and sandbox login URL |
| `package.xml` missing | `manifest/package.xml`, `.gitignore` rules and package assembly stage |
| Metadata deployment fails | Manifest members, missing dependencies, metadata format, API version and org permissions |
| Apex tests fail | Test logs, changed metadata dependencies and target-org differences |
| Pipeline pauses | QA/UAT approval gate and authorized approvers |

## Release checklist

- [ ] Correct Git branch and commit SHA selected
- [ ] Manifest reviewed against actual files
- [ ] Sandbox authentication verified
- [ ] DEV validation and deployment successful
- [ ] QA approval, validation and deployment successful
- [ ] UAT approval, validation and deployment successful
- [ ] Test results and deployment IDs recorded
- [ ] Release notes and recovery plan reviewed

## Ownership and change control

- **Repository:** `Copado-ccep`
- **Environments:** DEV, QA, UAT (planned)
- **Pipeline owner:** To be assigned
- **Approvers:** To be assigned
- **Production deployment:** Not included in this example

Update this document whenever deployment stages, branches, environments or credentials management change.
