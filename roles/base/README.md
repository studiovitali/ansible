# base

Applies the operating system baseline: timezone, hostname, a package upgrade and common utilities. A reboot runs at the end of the play when an upgrade changes packages, `base_reboot` is enabled and `/run/reboot-required` exists.

An empty timezone or hostname skips that task. `base_packages` replaces the default package list; `base_extra_packages` adds to it.

## Example

```yaml
base_extra_packages:
  - jq
  - dnsutils
base_upgrade_type: safe
```

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `base_timezone` | `UTC` | Timezone name; empty skips. |
| `base_hostname` | `{{ inventory_hostname }}` | Hostname; empty skips. |
| `base_packages` | `acl`, `ca-certificates`, `openssh-server`, `sudo`, `unattended-upgrades` | Packages installed on every host. |
| `base_extra_packages` | `[]` | Packages added to `base_packages`. |
| `base_upgrade` | `true` | Upgrade installed packages. |
| `base_upgrade_type` | `full` | `apt` upgrade mode: `full`, `dist` or `safe`. |
| `base_reboot` | `true` | Reboot when an upgrade changes packages and the reboot marker exists. |
| `base_reboot_delay` | `10` | Seconds to wait after the reboot before checking connectivity. |
| `base_reboot_timeout` | `600` | Seconds to wait for the host to return. |
