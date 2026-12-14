# base

Applies the operating system baseline: timezone, hostname, a package upgrade and common utilities.

Timezones and hostnames can be skipped by setting an empty string. Packages
can be replaced through `base_packages`, added to with `base_extra_packages`,
or removed with `base_removed_packages`.

A reboot is triggered after the upgrade when `base_reboot` is enabled and
`/run/reboot-required` exists.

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
| `base_timezone` | `UTC` |
| `base_hostname` | `{{ inventory_hostname }}` |
| `base_packages` | `acl`, `ca-certificates`, `openssh-server`, `sudo`, `unattended-upgrades` |
| `base_extra_packages` | `[]` |
| `base_removed_packages` | `[]` |
| `base_upgrade` | `true` |
| `base_upgrade_type` | `full` (one of `full`, `dist`, `safe`) |
| `base_reboot` | `true` |
| `base_reboot_delay` | `10` |
| `base_reboot_timeout` | `600` |
