# Studio Vitali Ansible Collection

Opinionated roles for provisioning and hardening Debian and Ubuntu hosts: baseline configuration, user management, SSH hardening, and Docker. Supports Debian bookworm and trixie, and Ubuntu 22.04 (jammy), 24.04 (noble) and 26.04 (resolute).

## Roles

| Role | Purpose |
| --- | --- |
| [common](roles/common/README.md) | Baseline: applies `base`, `users` and `security` |
| [base](roles/base/README.md) | Timezone, hostname, package upgrades and common utilities |
| [users](roles/users/README.md) | Declarative user accounts and SSH keys |
| [security](roles/security/README.md) | SSH hardening |
| [docker](roles/docker/README.md) | Docker Engine and compose plugin |

Each role README documents its variables, defaults and behavior.

## Usage

For the usual setup, list only the top-level role:

```yaml
- hosts: all
  roles:
    - studiovitali.ansible.common
```

`common` applies `base`, `users` and `security` in that order. When composing roles yourself, apply `users` before `security` so keys exist before password authentication is disabled. `docker` creates the compose directory owned by `docker_compose_user` and `docker_compose_group` (both default to `root`); set them only when existing accounts should own it. Manage Docker group access through `users` by listing `docker` in `users_groups` (with `system: true`) and `users_accounts[].groups`.

## Install

```yaml
# requirements.yml
collections:
  - name: git+https://github.com/studiovitali/ansible.git
    type: git
    version: 0.3.2
```

```sh
ansible-galaxy collection install -r requirements.yml
```

Requires ansible-core 2.15 or newer. Roles use `become`, so the connecting user needs passwordless sudo. `security` requires OpenSSH 8.7 or newer, which makes Ubuntu 22.04 the minimum supported Ubuntu release.
