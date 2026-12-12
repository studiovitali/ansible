# docker

Installs Docker Engine, the compose plugin, buildx and containerd from Docker's
official APT repository, and adds existing users to the `docker` group.

The `users` role runs first as a dependency, but `docker` creates no accounts:
every name in `docker_users` must already exist, or the role fails.

Docker packages come from Docker's official repository, built from the target's
`distribution` fact, so the host must be a distribution Docker publishes
packages for. Debian and Ubuntu are supported here and the role asserts one of
them before making changes; other Debian-family derivatives may not have a
matching repository.

## Variables

| Variable | Default |
| --- | --- |
| `docker_users` | `[]` |
