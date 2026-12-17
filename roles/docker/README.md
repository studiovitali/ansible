# docker

Installs Docker Engine, the compose plugin, buildx and containerd from Docker's
official APT repository, adds existing users to the `docker` group and creates
the compose directory owned by an existing user.

The `users` role runs first as a dependency, but `docker` creates no accounts:
every name in `docker_users` and `docker_compose_user` must already exist, or
the role fails.

## Variables

| Variable | Default |
| --- | --- |
| `docker_users` | `[]` |
| `docker_compose_dir` | `/opt/docker` |
| `docker_compose_user` | `deployment` |

An empty `docker_compose_dir` skips directory creation.
