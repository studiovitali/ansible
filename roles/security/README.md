# security

Installs the OpenSSH server and hardens SSH with a drop-in configuration:

- root login is limited to key-based authentication
- password and keyboard-interactive authentication are disabled

sshd is reloaded when the drop-in changes.

## Variables

| Variable | Default |
| --- | --- |
| `security_sshd_permit_root_login` | `prohibit-password` |

Depends on `users`.
