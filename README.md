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

For the usual setup, list only the top-level roles:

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
| `base_timezone` | `Europe/Zurich` | System timezone (empty skips) |
| `base_hostname` | `{{ inventory_hostname }}` | System hostname (empty skips) |
| `base_packages` | see role README | Packages installed on every host |
| `base_extra_packages` | `[]` | Packages added to `base_packages` |
| `base_upgrade` | `true` | Upgrade installed packages |
| `base_upgrade_type` | `dist` | `apt` upgrade mode (`dist`, `full`, `safe`) |
| `base_reboot` | `true` | Reboot when required |
| `base_reboot_delay` | `10` | Delay after the reboot |
| `base_reboot_timeout` | `600` | Reboot timeout |

### users

| Variable | Default | Description |
| --- | --- | --- |
| `users_accounts` | `[]` | List of account definitions (see [role README](roles/users/README.md)) |

### security

| Variable | Default | Description |
| --- | --- | --- |
| `security_sshd_permit_root_login` | `prohibit-password` | `PermitRootLogin` value in the sshd drop-in |
| `security_sshd_password_authentication` | `false` | Allow SSH password authentication |
| `security_sshd_kbd_interactive_authentication` | `false` | Allow keyboard-interactive authentication |
| `security_sshd_conf_src` | `sshd.conf.j2` | Template used for the sshd drop-in |
| `security_sshd_extra_options` | `{}` | Extra `Directive value` pairs appended to the drop-in |

### docker

| Variable | Default | Description |
| --- | --- | --- |
| `docker_users` | `[]` | Existing users that may use the Docker daemon |
