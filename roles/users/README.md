# users

Manages local accounts, supplementary groups, SSH authorized keys and optional passwordless sudo.

`users_groups` lists groups to create before accounts. `users_accounts` lists accounts; provide `ssh_authorized_keys` unless `state: absent`. Unlisted accounts are not removed, and `state: absent` leaves the home directory in place.

## Example

```yaml
users_groups:
  - name: docker
    system: true

users_accounts:
  - name: sysadmin
    groups: [sudo]
    sudo_nopasswd: true
    ssh_authorized_keys:
      - "ssh-ed25519 AAAA... admin@laptop"
  - name: deployment
    groups: [adm]
    ssh_authorized_keys:
      - "ssh-ed25519 AAAA... ci@runner"
  - name: olduser
    state: absent
```

## Entry fields

| Field | Default | Description |
| --- | --- | --- |
| `name` | required | Login name |
| `state` | `present` | `present` or `absent`; `absent` leaves the home directory in place |
| `groups` | none | Supplementary groups, e.g. `[sudo, adm]`; when set, authoritative and unlisted memberships are removed |
| `shell` | system default | Login shell |
| `create_home` | `true` | Create the home directory |
| `system` | `false` | Create a system account |
| `ssh_authorized_keys` | none | Public keys; when non-empty, authoritative and unlisted keys are removed |
| `sudo_nopasswd` | `false` | Grant full passwordless sudo via `/etc/sudoers.d/user-nopasswd` |

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `users_accounts` | `[]` | Accounts to manage. |
| `users_groups` | `[]` | Supplementary groups to create before managing accounts, referenced in `users_accounts[].groups`. Entries require `name` and accept `system: true` (default `false`). |

Groups listed in `users_groups` are created if missing; all other groups referenced by `users_accounts[].groups` must already exist. To grant Docker daemon access, add `docker` to `users_groups` with `system: true` and to the account's `groups`.

Accounts without a non-empty `ssh_authorized_keys` list are skipped and keep their existing keys. `sudo_nopasswd: true` writes `<name> ALL=(ALL) NOPASSWD: ALL` to `/etc/sudoers.d/user-nopasswd`, which is rewritten each run and removed when no account needs it; membership in `sudo` is not required.
