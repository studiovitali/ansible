# Studio Vitali Ansible Collection

Opinionated roles for provisioning and hardening Debian hosts: baseline configuration, user management, SSH hardening, Docker, and Compose deployments. Supports Debian bookworm and trixie.

## Roles

| Role | Purpose |
| --- | --- |
| [common](roles/common/README.md) | Baseline: applies `base`, `users` and `security` |
| [base](roles/base/README.md) | Timezone, hostname, upgrades and common packages |
| [users](roles/users/README.md) | Sysadmin and deployment accounts |
| [security](roles/security/README.md) | SSH hardening |
| [docker](roles/docker/README.md) | Docker Engine and compose plugin |
| [compose](roles/compose/README.md) | Git-based compose deployments |

Dependencies are declared in each role's `meta/main.yml`: `security` and `compose` pull in `users`, and `compose` pulls in `docker`. For the usual setup, list only the top-level roles:

```yaml
- hosts: all
  roles:
    - studiovitali.ansible.common
    - studiovitali.ansible.compose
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
| `users_setup_sysadmin` | `true` | Create the sysadmin account |
| `users_setup_deployment` | `false` | Create the deployment account |
| `sysadmin_user` | `sysadmin` | Sysadmin account name |
| `sysadmin_public_ssh_key` | required if enabled | Sysadmin SSH public key |
| `deployment_user` | `deployment` | Deployment account name |
| `deployment_public_ssh_key` | required if enabled | Deployment SSH public key |

### security

| Variable | Default | Description |
| --- | --- | --- |
| `security_sshd_permit_root_login` | `prohibit-password` | `PermitRootLogin` value in the sshd drop-in |

### docker

| Variable | Default | Description |
| --- | --- | --- |
| `docker_users` | `[]` | Existing users that may use the Docker daemon |

### compose

| Variable | Default | Description |
| --- | --- | --- |
| `compose_repo` | `""` | Git repository to deploy; required |
| `compose_version` | `main` | Git branch, tag or commit |
| `compose_dir` | `/opt/docker` | Checkout directory |
| `compose_user` | `{{ deployment_user }}` | Owner of the checkout and user running compose |
| `compose_networks` | `[traefik]` | External Docker networks to create |
| `compose_manage_app_user` | `true` | Create the unprivileged container app user |
| `compose_app_user` | `appuser` | App user name |
| `compose_app_uid` | `9999` | App user UID |
| `compose_app_gid` | `9999` | App user GID |
| `compose_sops` | `false` | Decrypt `*.sops.env` files on the controller |
| `compose_sops_age_key` | `{{ lookup('env', 'SOPS_AGE_KEY') }}` | Age private key used for decryption |

`compose_user` must already exist and be a member of the `docker` group, so include it in `docker_users`. `common` has no variables.
