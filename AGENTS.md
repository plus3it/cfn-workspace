# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository holds a CloudFormation template and support scripts that deploy a STIG-hardened Enterprise Linux 7 "workstation" (developer desktop) on an EC2 instance. The README calls the project a prototype and says its status is incomplete; `Linux-workstation-prototype-status.md` describes it in detail.

It is a set of CloudFormation, shell, and Jenkins pipeline files. It has no application code, no Terraform, and no released artifacts.

### What not to run

Do not deploy `Templates/make_workspace_linux_EC2.tmplt.json` or run `Deployment/EC2-Instance.groovy`. The pipeline script creates a real CloudFormation stack in AWS. A person does that.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets.
- `make json/lint`: validates the JSON files, including the template.
- `make cfn/lint`: runs cfn-lint on the template.
- `make sh/lint`: lints `SupportFiles/ws-tools.sh`.

### Files

- `Templates/make_workspace_linux_EC2.tmplt.json` — the CloudFormation template. Its name does not match tardigrade-ci's `*.template.cfn.*` pattern, so the `Makefile` sets `FIND_CFN` to add `Templates/*.tmplt.json`, and `make cfn/lint` checks it.
- `SupportFiles/ws-tools.sh` — script the template writes to `/etc/cfn/scripts/ws-tools.sh` and runs on the instance
- `SupportFiles/*.desktop` — desktop entries for Anaconda, Eclipse, IntelliJ, and PyCharm; `ws-tools.sh` copies them into place
- `Deployment/EC2-Instance.groovy` — Jenkins pipeline script that creates the stack
- `Linux-workstation-prototype-status.md` — prototype documentation: tools, parameters, and deployment steps
- `.gitlab/` — issue and merge request templates

### Testing

There are no tests an agent can run, and no `tests` directory. Run `make lint`, which includes `cfn/lint`, `json/lint`, and `sh/lint`. Testing the template in AWS is a person's job.

### CI/CD

- `.github/workflows/lint.yml` runs on every pull request. It calls the reusable `lint.yml` workflow in `plus3it/actions-workflows`, which runs the tardigrade-ci lint checks.
- There is no `.gitlab-ci.yml`; `.gitlab/` holds only templates.
- Dependabot (`.github/dependabot.yml`) watches GitHub Actions and the root `Dockerfile` weekly. Mergify (`.mergify.yml`) approves and merges its pull requests.

### Releases

This repository is not versioned or released: it has no release workflow, `.bumpversion.cfg`, `CHANGELOG.md`, or git tags. Skip the version-bump steps in "Before you finish".
