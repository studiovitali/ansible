# users

Creates the sysadmin and deployment accounts, installs their SSH keys and grants passwordless sudo to the `sudo` group.

Account creation is controlled by feature flags. An SSH key must be set for any enabled account.

## Variables

| Variable | Default |
| --- | --- |
| `users_setup_sysadmin` | `true` |
| `users_setup_deployment` | `false` |
| `sysadmin_user` | `sysadmin` |
| `sysadmin_public_ssh_key` | required if enabled |
| `deployment_user` | `deployment` |
| `deployment_public_ssh_key` | required if enabled |
