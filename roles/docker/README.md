# docker

Installs Docker Engine, the compose plugin, buildx and containerd from Docker's
official APT repository and creates the compose directory owned by
`docker_compose_user` and `docker_compose_group`.

The `users` role runs first as a dependency, but `docker` creates no accounts:
if `docker_compose_dir` is non-empty, `docker_compose_user` and
`docker_compose_group` must already exist, or the role fails. Both default to
`root`, so ownership only needs to be set when another account should own the
compose directory.

Docker daemon access is managed by the `users` role so there is a single source
of truth for group membership. List `docker` in `users_groups` with
`system: true` and in the `groups` of accounts that need access.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `docker_compose_dir` | `/opt/docker` | Directory to create; an empty value skips creation. |
| `docker_compose_user` | `root` | Existing user that owns the compose directory. |
| `docker_compose_group` | `root` | Existing group that owns the compose directory. |
