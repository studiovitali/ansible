Opinionated set of roles to configure reasonable defaults for newly provisioned hosts. The repository provides a ready-to-use Ansible Collection (`studiovitali.ansible`) containing reusable roles.

Currently only supports Debian-based systems. All roles use `become`, so the connecting user needs passwordless sudo.

## Role order

Use `common` for the standard baseline. It composes the lower-level roles in order:

1. `common` - applies `base`, then `users`, then `security`.
   - `base` - OS baseline, shared packages, upgrades and reboot.
   - `users` - sysadmin and deployment accounts (`users_setup_sysadmin`, `users_setup_deployment`).
   - `security` - SSH hardening; depends on `users`.
2. `docker` - Docker Engine, compose plugin, and optional `docker_users` group membership.
3. `compose` - deploy a compose project and optionally create the container app user; depends on `users` and `docker`.

For the usual setup, list only the roles you need at the top level:

```yaml
roles:
  - studiovitali.ansible.common
  - studiovitali.ansible.compose
```

Hard prerequisites are declared in each role's `meta/main.yml`, so `users` is pulled in by `security` and `compose`, and `docker` by `compose`. The lower-level roles remain available directly for hosts that only need part of the baseline.

## Variable contract

The roles share these variables. Set them in `group_vars` or pass them as role vars:

```yaml
sysadmin_user: sysadmin
sysadmin_public_ssh_key: "ssh-ed25519 AAAA..."

deployment_user: deployment
deployment_public_ssh_key: "ssh-ed25519 AAAA..."

users_setup_sysadmin: true
users_setup_deployment: true # required before using the compose role

# existing users that may use the Docker daemon (required for compose)
docker_users:
  - "{{ deployment_user }}"

compose_repo: "git@example.com:team/app.git"

# optional: unprivileged host user for container execution (UID/GID 9999)
compose_manage_app_user: true

# optional: decrypt *.sops.env files in the checkout (controller-side)
compose_sops: true
```

`compose` creates its checkout directory (default `/opt/docker`), ensures the external networks in `compose_networks` exist (default `traefik`), then deploys every `<stack>/compose.yaml` it finds. Shared bases live outside that convention (e.g. `_common/base.yaml`), so adding or removing stacks needs no Ansible changes and deploy order does not matter. `compose_user` must already exist (the `users` role manages it) and be a member of the `docker` group, which is why `docker_users` must include it.

With `compose_sops`, the role decrypts `*.sops.env` files to sibling `.env` files **on the controller** and copies only the plaintext to the host. This requires the `sops` binary and the `community.sops` collection on the controller, plus `SOPS_AGE_KEY` (the age private key) in the controller environment. No sops binary or age key is installed on the target host.
