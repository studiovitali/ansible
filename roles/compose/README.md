# compose

Deploys a Docker Compose project from Git.

For every `<stack>/compose.yaml` (or `compose.yml`) found in the checkout, the role runs `docker compose up` with the configured user. Shared Compose bases outside that convention are ignored, so stacks can be added or removed without changing Ansible.

Before deploying, the role creates the checkout directory, ensures the external networks in `compose_networks` exist, and optionally creates the unprivileged app user.

The `compose_user` must already exist and be a member of the `docker` group. List it in `docker_users` and let the `docker` role apply the group.

## SOPS

With `compose_sops` enabled, the role reads `*.sops.env` files from the host, decrypts them on the controller and installs the plaintext as sibling `.env` files. This requires the `sops` binary and the `community.sops` collection on the controller, plus `SOPS_AGE_KEY` in the controller environment. No sops binary or age key is installed on the target.

## Variables

| Variable | Default |
| --- | --- |
| `compose_repo` | `""` |
| `compose_version` | `main` |
| `compose_dir` | `/opt/docker` |
| `compose_user` | `{{ deployment_user \| default('deployment') }}` |
| `compose_networks` | `[traefik]` |
| `compose_manage_app_user` | `true` |
| `compose_app_user` | `appuser` |
| `compose_app_uid` | `9999` |
| `compose_app_gid` | `9999` |
| `compose_sops` | `false` |
| `compose_sops_age_key` | `{{ lookup('env', 'SOPS_AGE_KEY') }}` |

Depends on `users` and `docker`.
