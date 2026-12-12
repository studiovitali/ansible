# docker

Installs Docker Engine, the compose plugin, buildx and containerd from Docker's
official APT repository, and adds existing users to the `docker` group.

The `users` role runs first as a dependency, but `docker` creates no accounts:
every name in `docker_users` must already exist, or the role fails.

## Variables

| Variable | Default |
| --- | --- |
| `docker_users` | `[]` |
