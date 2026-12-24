# ansible-rhel-admin

![CI](https://github.com/muyiwa-fafowora/ansible-rhel-admin/actions/workflows/ci.yml/badge.svg)

A baseline Ansible project for configuring Red Hat based Linux servers (RHEL and Rocky Linux 9). It automates common system administration tasks and validates itself automatically on every commit using GitHub Actions.

## Overview

This project uses Ansible to bring a fresh server to a known baseline state. The playbook is idempotent, so running it again makes no further changes once the server already matches the desired configuration.

## What the playbook does

The `setup.yml` playbook performs three tasks:

- Installs baseline packages: `vim`, `git`, and `htop`
- Creates an administrative user and adds it to the `wheel` group for sudo access
- Prints a confirmation message showing the target host name

## Repository structure

| File | Purpose |
|------|---------|
| `setup.yml` | The main Ansible playbook |
| `inventory.ini` | Inventory defining the target hosts |
| `.github/workflows/ci.yml` | The CI pipeline definition |

## How to run it

Requirements: Ansible installed on the control node.

```bash
ansible-playbook -i inventory.ini setup.yml -K
```

The `-K` flag prompts for the sudo password, which the playbook needs to install packages and create the user.

## Continuous integration

Every push triggers a GitHub Actions pipeline that:

- Installs Ansible and ansible-lint
- Runs a syntax check on the playbook
- Runs ansible-lint to enforce best practices and style

This catches mistakes automatically before the playbook is ever run against a real server.

## Skills demonstrated

- Linux system administration on RHEL and Rocky Linux 9
- Configuration management and Infrastructure as Code with Ansible
- Writing idempotent, reusable playbooks
- Continuous integration with GitHub Actions

## Author

Oluwamuyiwa Fafowora
RHCSA and AWS Certified Cloud Practitioner
LinkedIn: https://www.linkedin.com/in/muyiwa-fafowora/