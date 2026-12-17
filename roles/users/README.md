# users

Manages a declarative list of local accounts: creates or removes users, assigns supplementary groups, installs SSH authorized keys, and can grant per-user passwordless sudo.

Accounts are supplied as a list of dictionaries via `users_accounts`. Each entry requires a `name` and, unless `state: absent`, at least one SSH public key in `ssh_authorized_keys`.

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
| `state` | `present` | `present` or `absent` |
| `groups` | none | Authoritative supplementary groups, e.g. `[sudo, adm]`; memberships not listed are removed |
| `shell` | system default | Login shell |
| `create_home` | `true` | Create the home directory |
| `system` | `false` | Create a system account |
| `ssh_authorized_keys` | required unless absent | List of public keys; authoritative when non-empty |
| `sudo_nopasswd` | `false` | Write a drop-in granting this user full passwordless sudo |

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `users_accounts` | `[]` | Accounts to manage. |
| `users_groups` | `[]` | Supplementary groups to create before managing accounts, referenced in `users_accounts[].groups`. All other groups must already exist. |

Groups are authoritative: list every supplementary group a user needs. Groups listed in `users_groups` are created if missing; all other groups referenced by `users_accounts[].groups` must already exist. `users_groups` entries require a non-empty `name` and accept `system: true` to create a system group (default `false`). Unlisted accounts are not removed, and `state: absent` leaves the home directory in place.

To grant Docker daemon access, list `docker` in `users_groups` with `system: true` and in the `groups` of accounts that need it. The `docker` role no longer manages membership in the `docker` group, so this works regardless of role order and on hosts where Docker is not installed.

`sudo_nopasswd: true` adds `<name> ALL=(ALL) NOPASSWD: ALL` to `/etc/sudoers.d/user-nopasswd`, which grants full sudo without requiring membership in the `sudo` group. The file is rewritten each run, so a rule disappears when its entry sets `sudo_nopasswd: false` or `state: absent`, and the file is removed when no entry needs it. Keys are authoritative: for every account with a non-empty `ssh_authorized_keys` list, `authorized_key` runs with `exclusive: true`, so keys not listed are removed. Entries with no keys are skipped and their `authorized_keys` is left untouched.
