# Changelog

Notable changes to the `studiovitali.ansible` collection. Releases are tagged; version pins are listed per release.

## [Unreleased]

### Added

- `users`: `users_groups` creates supplementary groups before managing accounts. Each entry requires a non-empty `name` and accepts optional `system` (default `false`).
- `docker`: `docker_compose_dir`, `docker_compose_user` and `docker_compose_group` create the compose directory owned by an existing user and group; an empty `docker_compose_dir` skips it.

### Changed

- `docker`: `docker_compose_user` and new `docker_compose_group` default to `root` instead of `deployment`, removing the implicit dependency on an existing `deployment` account.
- `users`: removed task-level assertions; rely on role argument specs and module validation, matching the other roles.
- `users`, `docker`: variable descriptions live in the READMEs and argument specs instead of inline comments in `defaults/main.yml`.
- `base`, `security`, `users`, `docker`: corrected and trimmed role documentation; variable descriptions now match role behavior, including optional `groups`, `docker_compose_user` ownership and security constraints.
- `users`: the `users` role is now the single source of truth for Docker group access; list `docker` in `users_groups` (with `system: true`) and in `users_accounts[].groups` to grant access. This works regardless of role order and on hosts without Docker installed.

### Removed

- `docker`: removed `docker_users` and the task that added users to the `docker` group. Manage Docker access through `users` instead.

## [0.3.2] - 2026-12-17

### Changed

- `base`: `base_upgrade_type` now defaults to `full` instead of `dist`.
- `base`: `base_timezone` now defaults to `UTC` instead of `Europe/Zurich`.
- `base`: reboot-required check uses `/run/reboot-required` instead of the legacy `/var/run` path.
- `base`: removed `git`, `htop` and `rsync` from the default `base_packages`; add them via `base_extra_packages` if a host needs them.

### Pins

- Collection version: `0.3.2`.
- ansible-core: `>=2.15.0`.
- Collections: `ansible.posix >=1.5.4`, `community.docker >=3.0.0`, `community.general >=8.0.0`.

## [0.3.1] - 2026-12-14

### Added

- `base`, `docker`, `security`, `users`: role argument specs.

### Changed

- Added Ubuntu 22.04 (jammy), 24.04 (noble) and 26.04 (resolute) to the supported platforms of `base`, `common`, `docker`, `security` and `users`. Ubuntu 22.04 is the minimum because `security` requires OpenSSH 8.7 or newer.
- `users`: `groups` now replaces the account's supplementary groups instead of appending to them.

### Removed

- `users`: removed the `append` entry option, since `groups` is now always authoritative.
- `users`: removed the 0.3.0 migration shim that deleted the legacy group-wide `/etc/sudoers.d/sudo-nopasswd` drop-in. Hosts still carrying that file should remove it manually before upgrading.

### Pins

- Collection version: `0.3.1`.
- ansible-core: `>=2.15.0`.
- Collections: `ansible.posix >=1.5.4`, `community.docker >=3.0.0`, `community.general >=8.0.0`.

## [0.3.0] - 2026-12-12

### Added

- `users`: `users_accounts`, a declarative list of accounts that replaces the fixed sysadmin/deployment setup. Each entry supports `name`, `state`, `groups`, `append`, `shell`, `create_home`, `system`, `ssh_authorized_keys` and `sudo_nopasswd`.
- `users`: per-user passwordless sudo via `sudo_nopasswd`, written to `/etc/sudoers.d/user-nopasswd`.
- `base`: `base_extra_packages` adds packages without replacing `base_packages`.
- `base`: `base_upgrade` and `base_upgrade_type` control the distribution upgrade.
- `base`: `base_reboot`, `base_reboot_delay` and `base_reboot_timeout` control the reboot handler.
- `base`: empty `base_timezone` and `base_hostname` skip those tasks.

### Changed

- `users`: authorized keys are authoritative for accounts with a non-empty `ssh_authorized_keys` list, so keys not listed are removed.
- `users`: removes the legacy group-wide `/etc/sudoers.d/sudo-nopasswd` drop-in on upgrade. Passwordless sudo is now granted per user instead of to everyone in the `sudo` group.
- `security`: `PasswordAuthentication` and `KbdInteractiveAuthentication` are now variable-driven (`security_sshd_password_authentication`, `security_sshd_kbd_interactive_authentication`).
- `security`: added `security_sshd_conf_src` to replace the drop-in template and `security_sshd_extra_options` to append additional directives.
- `docker`: declares the `users` role dependency so accounts exist before Docker access is granted.
- `security`: dropped the `users` role dependency, so the role can be applied on its own. Apply `users` before `security` when managing accounts and keys yourself; `common` already does this.
- Documentation: role READMEs are the source of truth for variables, the top-level README is trimmed, and the collection description is updated.

### Removed

- `compose`: removed the role pending a stable contract, along with its `community.sops` dependency.
- `users`: removed `users_setup_sysadmin`, `users_setup_deployment`, `sysadmin_user`, `deployment_user`, `sysadmin_public_ssh_key` and `deployment_public_ssh_key` in favor of `users_accounts`.
- `base`: dropped `curl` and `python3-debian` from `base_packages`; the `docker` role installs its own copies of both.

### Pins

- Collection version: `0.3.0`.
- ansible-core: `>=2.15.0`.
- Collections: `ansible.posix >=1.5.4`, `community.docker >=3.0.0`, `community.general >=8.0.0`.

## [0.2.0] - 2026-12-11

### Added

- `compose` role: checks out a Git repository, optionally decrypts `*.sops.env` files on the controller, creates external Docker networks, and deploys every discovered `<stack>/compose.yaml` with `community.docker.docker_compose_v2`.
- `common` role: composes `base`, `users` and `security` as the standard baseline.
- `meta/main.yml` for every role, including role dependencies (`security` and `compose` depend on `users`, `compose` depends on `docker`).
- Per-role READMEs and a top-level README with variables grouped by role.

### Changed

- `base`: timezone and packages are variable-driven; added `base_hostname`; packages now include `acl`, `ca-certificates`, `openssh-server`, `python3-debian` and `sudo`; removed `unzip`; reboot check registered as `base_reboot_required_file`.
- `users`: split sysadmin and deployment setup into separate task files guarded by `users_setup_sysadmin` (default `true`) and `users_setup_deployment` (default `false`); added `deployment_user`; enabled accounts require an SSH key; passwordless sudo is written for the `sudo` group again.
- `security`: installs `openssh-server`; renamed `sshd_permit_root_login` to `security_sshd_permit_root_login`.
- `docker`: no longer creates the deployment user, the checkout directory or the app user; accepts existing users via `docker_users` and verifies they exist; installs `python3-requests` for `community.docker` modules.
- `compose`: owns the checkout directory and app user; `compose_user` must be listed in `docker_users` instead of being managed by the role.

### Pins

- Collection version: `0.2.0`.
- ansible-core: `>=2.15.0`.
- Collections: `ansible.posix >=1.5.4`, `community.docker >=3.0.0`, `community.general >=8.0.0`, `community.sops >=1.4.0`.

## [0.1.4] - 2026-11-19

### Changed

- `users`: sudoers content uses a YAML literal block so the file always ends with a newline.

### Pins

- Collection version: `0.1.4`.
- ansible-core: `>=2.15.0`.

## [0.1.3] - 2026-11-18

### Fixed

- `base`: reboot handler reads the reboot-required result correctly and reboots only when the file exists.

### Pins

- Collection version: `0.1.3`.
- ansible-core: `>=2.15.0`.

## [0.1.2] - 2026-11-03

### Added

- `security`: default for `sshd_permit_root_login`.
- `base`: reboot handler using `/var/run/reboot-required`.

### Changed

- `security`: drop-in renamed to `10-sshd-hardening.conf`, sshd reloaded instead of restarted, and keyboard-interactive authentication disabled.
- `users`: passwordless sudo scoped to `sysadmin_user`.
- README notes that roles use `become` and need passwordless sudo.

### Removed

- `security`: fail2ban installation, which was never configured.

### Pins

- Collection version: `0.1.2`.
- ansible-core: `>=2.15.0`.

## [0.1.1] - 2026-09-04

### Added

- `base`: reboot when `/var/run/reboot-required` exists after the upgrade.

### Changed

- `security`: validate the sshd drop-in with `sshd -t` and run the restart handler with `become`.
- General: package and comment cleanup.

### Pins

- Collection version: `0.1.1` (previous metadata was `0.0.1`).
- ansible-core: `>=2.15.0`.

## [0.1.0] - 2026-09-03

### Added

- Initial collection with `base`, `users`, `security` and `docker` roles.
- `base`: timezone, distribution upgrade and common packages.
- `users`: sysadmin and deployment accounts with SSH keys and passwordless sudo.
- `security`: sshd drop-in with root login and password authentication disabled, plus fail2ban.
- `docker`: Docker Engine, compose plugin and optional deployment/app users.

### Pins

- Collection metadata version: `0.0.1` (released as tag `v0.1.0`).
- ansible-core: `>=2.15.0`.

[Unreleased]: https://github.com/studiovitali/ansible/compare/0.3.2...HEAD
[0.3.2]: https://github.com/studiovitali/ansible/compare/0.3.1...0.3.2
[0.3.1]: https://github.com/studiovitali/ansible/compare/0.3.0...0.3.1
[0.3.0]: https://github.com/studiovitali/ansible/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/studiovitali/ansible/compare/0.1.4...0.2.0
[0.1.4]: https://github.com/studiovitali/ansible/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/studiovitali/ansible/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/studiovitali/ansible/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/studiovitali/ansible/compare/v0.1.0...0.1.1
[0.1.0]: https://github.com/studiovitali/ansible/releases/tag/v0.1.0
