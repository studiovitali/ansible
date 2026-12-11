# Changelog

Notable changes to the `studiovitali.ansible` collection. Releases are tagged; version pins are listed per release.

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
