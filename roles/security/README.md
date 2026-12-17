# security

Ensures the OpenSSH server is installed and writes a hardening drop-in at `/etc/ssh/sshd_config.d/10-sshd-hardening.conf`:

- root login is controlled by `PermitRootLogin`
- password and keyboard-interactive authentication are disabled by default

sshd is reloaded when the drop-in changes.

Provision SSH keys (for example with the `users` role) before disabling
password authentication, or logins will fail. When composing roles yourself,
apply `users` before `security`; the `common` role already does this.

## Variables

| Variable | Default |
| --- | --- |
| `security_sshd_permit_root_login` | `prohibit-password` |
| `security_sshd_password_authentication` | `false` |
| `security_sshd_kbd_interactive_authentication` | `false` |
| `security_sshd_conf_src` | `sshd.conf.j2` |
| `security_sshd_extra_options` | `{}` |

`security_sshd_permit_root_login` accepts `yes`, `prohibit-password`,
`without-password`, `forced-commands-only` or `no`, and other values fail role
validation. Unquoted YAML `yes`/`no` are accepted and rendered as `yes`/`no`.

`security_sshd_conf_src` replaces the bundled template entirely and must be an
absolute path or a path inside a role's `templates/` directory.

`security_sshd_extra_options` appends additional `Directive value` lines to the
drop-in. Managed directives cannot be overridden this way, since sshd uses the
first value it reads:

```yaml
security_sshd_extra_options:
  MaxAuthTries: 3
  ClientAliveInterval: 300
```
