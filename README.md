# Studio Vitali Ansible Collection

Opinionated roles for provisioning and hardening Debian hosts: baseline configuration, user management, SSH hardening, and Docker. Supports Debian bookworm and trixie.

## Roles

| Role | Purpose |
| --- | --- |
| [common](roles/common/README.md) | Baseline: applies `base`, `users` and `security` |
| [base](roles/base/README.md) | Timezone, hostname, upgrades and common packages |
| [users](roles/users/README.md) | Declarative user accounts and SSH keys |
| [security](roles/security/README.md) | SSH hardening |
| [docker](roles/docker/README.md) | Docker Engine and compose plugin |

Dependencies are declared in each role's `meta/main.yml`: `security` pulls in `users`. For the usual setup, list only the top-level roles:

```yaml
- hosts: all
  roles:
    - studiovitali.ansible.common
```

## Install

```yaml
# requirements.yml
collections:
  - name: git+https://github.com/studiovitali/ansible.git
    type: git
    version: 0.2.0
```

```sh
ansible-galaxy collection install -r requirements.yml
```

Requires ansible-core 2.15 or newer. Roles use `become`, so the connecting user needs passwordless sudo.

## Variables

Set variables in `group_vars` or pass them as role vars. Defaults are shown.

### base

| Variable | Default | Description |
| --- | --- | --- |
| `base_timezone` | `Europe/Zurich` | System timezone |
| `base_hostname` | `{{ inventory_hostname }}` | System hostname |
| `base_packages` | see role README | Packages installed on every host |

### users

| Variable | Default | Description |
| --- | --- | --- |
| `users_accounts` | `[]` | List of account definitions (see [role README](roles/users/README.md)) |

### security

| Variable | Default | Description |
| --- | --- | --- |
| `security_sshd_permit_root_login` | `prohibit-password` | `PermitRootLogin` value in the sshd drop-in |

### docker

| Variable | Default | Description |
| --- | --- | --- |
| `docker_users` | `[]` | Existing users that may use the Docker daemon |
