# base

Applies the operating system baseline: timezone, hostname, a package upgrade and common utilities.

Timezones and hostnames can be skipped by setting an empty string. Packages
can be replaced through `base_packages` or added to with `base_extra_packages`.

A reboot is triggered after the upgrade when `base_reboot` is enabled and
`/var/run/reboot-required` exists.

## Example

```yaml
base_extra_packages:
  - jq
  - dnsutils
base_upgrade_type: safe
```

## Variables

| Variable | Default |
| --- | --- |
| `base_timezone` | `Europe/Zurich` |
| `base_hostname` | `{{ inventory_hostname }}` |
| `base_packages` | `acl`, `ca-certificates`, `git`, `htop`, `openssh-server`, `rsync`, `sudo`, `unattended-upgrades` |
| `base_extra_packages` | `[]` |
| `base_upgrade` | `true` |
| `base_upgrade_type` | `dist` (one of `dist`, `full`, `safe`) |
| `base_reboot` | `true` |
| `base_reboot_delay` | `10` |
| `base_reboot_timeout` | `600` |
