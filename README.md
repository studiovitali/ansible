# Studio Vitali Ansible Collection

Opinionated roles for provisioning and hardening Debian and Ubuntu hosts: baseline configuration, user management, SSH hardening, and Docker. Supports Debian bookworm and trixie, and Ubuntu 22.04 (jammy), 24.04 (noble) and 26.04 (resolute). The roles assume `apt` and `systemd`; other Debian-family derivatives often work but are untested.

## Roles

| Role | Purpose |
| --- | --- |
| [common](roles/common/README.md) | Baseline: applies `base`, `users` and `security` |
| [base](roles/base/README.md) | Timezone, hostname, upgrades and common packages |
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

`common` applies `base`, `users` and `security` in that order. When composing roles yourself, apply `users` before `security` so keys exist before password authentication is disabled. `docker` requires the users in `docker_users` to exist already.

## Install

```yaml
# requirements.yml
collections:
  - name: git+https://github.com/studiovitali/ansible.git
    type: git
    version: 0.3.0
```

```sh
ansible-galaxy collection install -r requirements.yml
```

Requires ansible-core 2.15 or newer. Roles use `become`, so the connecting user needs passwordless sudo. Fact gathering must stay enabled: each host-managing role asserts the Debian family at startup (`docker` additionally asserts Debian or Ubuntu) and fails with a clear message on other platforms. `security` requires OpenSSH 8.7 or newer, which makes Ubuntu 22.04 the minimum supported Ubuntu release. `docker` also requires a distribution Docker publishes packages for.
