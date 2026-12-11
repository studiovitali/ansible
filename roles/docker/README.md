# docker

Installs Docker Engine, the compose plugin, buildx and containerd, and adds existing users to the `docker` group.

Users must exist before they are added. The role does not create accounts; use `users` for that.

## Variables

| Variable | Default |
| --- | --- |
| `docker_users` | `[]` |
