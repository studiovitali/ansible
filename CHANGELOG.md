# Changelog

Notable changes to the `studiovitali.ansible` collection. Releases are tagged; version pins are listed per release.

## 0.3.0

### Added

- `users`: `users_accounts`, a declarative list of accounts that replaces the fixed sysadmin/deployment setup. Each entry supports `name`, `state`, `groups`, `append`, `shell`, `create_home`, `system`, `ssh_authorized_keys` and `sudo_nopasswd`.
- `users`: per-user passwordless sudo via `sudo_nopasswd`, written to `/etc/sudoers.d/user-nopasswd`.
- `base`: `base_extra_packages` adds packages without replacing `base_packages`; `base_upgrade`/`base_upgrade_type` control the upgrade; `base_reboot`, `base_reboot_delay` and `base_reboot_timeout` control the reboot handler; empty `base_timezone`/`base_hostname` skip those tasks.
- Role argument specs for `base`, `security` and `users`.

### Changed

- `users`: authorized keys are authoritative for accounts with a non-empty `ssh_authorized_keys` list, so keys not listed are removed.
- `users`: removes the legacy group-wide `/etc/sudoers.d/sudo-nopasswd` drop-in on upgrade. Passwordless sudo is now granted per user instead of to everyone in the `sudo` group.
- `security`: `PasswordAuthentication` and `KbdInteractiveAuthentication` are now variable-driven (`security_sshd_password_authentication`, `security_sshd_kbd_interactive_authentication`); added `security_sshd_conf_src` to replace the drop-in template and `security_sshd_extra_options` to append additional directives. The argument spec validates `security_sshd_permit_root_login`, and unquoted YAML `yes`/`no` are normalized in the drop-in.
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

## 0.2.0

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

## 0.1.4

### Changed

- `users`: sudoers content uses a YAML literal block so the file always ends with a newline.

### Pins

- Collection version: `0.1.4`.
- ansible-core: `>=2.15.0`.

## 0.1.3

### Fixed

- `base`: reboot handler reads the reboot-required result correctly and reboots only when the file exists.

### Pins

- Collection version: `0.1.3`.
- ansible-core: `>=2.15.0`.

## 0.1.2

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

## 0.1.1

### Added

- `base`: reboot when `/var/run/reboot-required` exists after the upgrade.

### Changed

- `security`: validate the sshd drop-in with `sshd -t` and run the restart handler with `become`.
- Package and comment cleanup.

### Pins

- Collection version: `0.1.1` (previous metadata was `0.0.1`).
- ansible-core: `>=2.15.0`.

## 0.1.0

### Added

- Initial collection with `base`, `users`, `security` and `docker` roles.
- `base`: timezone, distribution upgrade and common packages.
- `users`: sysadmin and deployment accounts with SSH keys and passwordless sudo.
- `security`: sshd drop-in with root login and password authentication disabled, plus fail2ban.
- `docker`: Docker Engine, compose plugin and optional deployment/app users.

### Pins

- Collection metadata version: `0.0.1` (released as tag `v0.1.0`).
- ansible-core: `>=2.15.0`.
