# docker

Installs Docker Engine, the compose plugin, buildx and containerd from Docker's
official APT repository and creates the compose directory owned by user and
group `docker_compose_user`.

The `users` role runs first as a dependency, but `docker` creates no accounts:
if `docker_compose_dir` is non-empty, `docker_compose_user` must already exist,
or the role fails.

Docker daemon access is managed by the `users` role so there is a single source
of truth for group membership. List `docker` in `users_groups` with
`system: true` and in the `groups` of accounts that need access.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `docker_compose_dir` | `/opt/docker` | Directory to create; an empty value skips creation. |
| `docker_compose_user` | `deployment` | Existing user and group that own the compose directory. |
