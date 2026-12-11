# base

Applies the operating system baseline: timezone, hostname, a full package upgrade and common utilities.

A reboot is triggered after the upgrade when `/var/run/reboot-required` exists.

## Variables

| Variable | Default |
| --- | --- |
| `base_timezone` | `Europe/Zurich` |
| `base_hostname` | `{{ inventory_hostname }}` |
| `base_packages` | `acl`, `ca-certificates`, `curl`, `git`, `htop`, `openssh-server`, `python3-debian`, `rsync`, `sudo`, `unattended-upgrades` |
