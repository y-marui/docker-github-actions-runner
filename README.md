# docker-github-actions-runner

> **This is the reference (English) version.**
> The canonical (Japanese) version is [README-jp.md](README-jp.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/ci.yml)
[![Charter Check](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/dev-charter-check.yml/badge.svg)](https://github.com/y-marui/docker-github-actions-runner/actions/workflows/dev-charter-check.yml)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/y-marui?style=social)](https://github.com/sponsors/y-marui)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow.svg)](https://www.buymeacoffee.com/y.marui)

Linux self-hosted GitHub Actions runner as a Docker image, plus the script that registers it.
The image is published to GHCR for linux/amd64 and linux/arm64 (Raspberry Pi), so a new host
only needs Docker and `gh`; nothing is built locally.

~~~text
ghcr.io/y-marui/actions-runner:latest
~~~

The image is Ubuntu 26.04 with the runner, `git`, `gh`, `curl`, `jq`, `zip`, python (`pip`, `uv`),
node, `shellcheck`, `gitleaks`, `swiftlint`, and the shared libraries Qt and headless Chromium tests load. It contains
no secrets: the registration token is passed at run time. It does not mount the Docker socket,
and the runner user has no sudo. `uv` interpreters are stored in the shared `ar-cache` volume
(`UV_PYTHON_INSTALL_DIR=/runner/.cache/uv-python`). Rootless `podman` is included for building images in jobs.

SwiftLint includes the libxml2 ABI and ICU libraries from its official image because Ubuntu 26.04
uses a newer libxml2 ABI. CI smoke-tests the exported image as the runner user. Publication first
pushes a candidate, verifies SwiftLint and shared libraries natively on amd64 and arm64, then
promotes the verified manifest to `latest` and the runner-version tag.

## Headless Chromium tests

The image preinstalls Chromium shared libraries and Liberation fonts so browser jobs need no
sudo. It does not bundle a browser or Playwright. After selecting the project's Node.js version
and installing its locked dependencies, run `npx playwright install chromium`, then the tests.
This downloads the browser version matching that project's Playwright dependency.
Use runner architecture labels to keep large browser downloads off storage-constrained hosts.
When recreating a container, use an image with these libraries and verify a real browser test
as the non-root runner user; changes made inside an old container do not survive recreation.

## Runners per OS

| OS | How | Registration |
|---|---|---|
| macOS | native (LaunchDaemon) | dotfiles `macos/setup_actions_runner.sh` |
| Windows | native (Windows service) | dotfiles `windows/setup_actions_runner.ps1` |
| Linux | Docker, one or more containers per repository | `setup.sh` in this repository |

## Security: never register a runner on a public repository

A self-hosted runner executes whatever the workflows of its repository say. On a public
repository, a pull request from a fork can run arbitrary code on your machine. `setup.sh install`
refuses public repositories. Register runners only on private repositories whose workflows only
you can edit.

## Setup: adding a host

Requirements: Docker, and `gh` authenticated with admin access to the repositories.

~~~sh
git clone https://github.com/y-marui/docker-github-actions-runner
cd docker-github-actions-runner
bash setup.sh pull
bash setup.sh install OWNER/REPO...      # add --dry-run to preview
bash setup.sh status OWNER/REPO...
~~~

Runners are registered per repository (a personal account has no account-level runners). Each
container is named `ar-<repo>` and keeps its registration in the Docker volume `ar-<repo>`.
The volume holds only the registration and the job workspace; the runner itself is the one in the
image, so 24 runners on a host do not need 24 copies of it (~450 MB each). The pre-commit cache
(`~/.cache/pre-commit`) is a second per-container volume, `ar-<repo>-pre-commit`, so concurrent jobs
on different runners do not race on it; the rest of `~/.cache` is the shared `ar-cache`.
Workflows select the runner with `runs-on: [self-hosted, linux-sh]`.

Environment variables for `setup.sh`:

| Variable | Default | Meaning |
|---|---|---|
| `RUNNER_LABEL` | `linux-sh` | label added to the runner |
| `RUNNER_HOST` | `hostname -s` | prefix of the runner name |
| `RUNNER_IMAGE` | `ghcr.io/y-marui/actions-runner:latest` | image to run |
| `RUNNER_CPUS` / `RUNNER_MEMORY` | unset | per-container limits, e.g. `2` / `4g` |
| `RUNNER_REPLICAS` | `1` | containers per repository (see below) |
| `RUNNER_PODMAN` | `0` | `1` enables building images in jobs (see below) and adds the label `linux-podman` |

### More than one runner per repository

A runner handles one job at a time, so a repository's concurrency equals the number of runners
registered for it across all hosts. For a repository whose CI queues behind a few runners, raise
`RUNNER_REPLICAS` on the main host:

~~~sh
RUNNER_REPLICAS=3 bash setup.sh install OWNER/REPO
~~~

The first container keeps the name `ar-<repo>`; the others are `ar-<repo>-2`, `ar-<repo>-3` (the
runner names get the same suffix), each with its own volume. `install` skips containers that
already exist, so raising the count on an installed repository only adds the new ones, and
`status` and `uninstall` cover all replicas. `runner-ctl.sh` (see [Idle stop and on-demand start](docs/runner-operations.md#idle-stop-and-on-demand-start)) stops idle containers, starts them when
jobs queue up, and on the primary host can leave `ar-<repo>` running and manage only the extras.
Avoid repository names that end in `-<number>` (`foo` with
replicas and `foo-2` would share a container name).

## Usage

Once a runner is registered, select it in a workflow with `runs-on: [self-hosted, linux-sh]`
(add `linux-podman` for runners installed with `RUNNER_PODMAN=1`). Manage the runners of a host
with `setup.sh`:

~~~sh
bash setup.sh status OWNER/REPO...       # state of the runners
bash setup.sh pull                       # fetch the latest image (see "Updating the image on a host")
bash setup.sh uninstall OWNER/REPO       # see "Removing a runner" below
~~~

## Building images in jobs (rootless podman)

The image contains rootless `podman`, so a job can `podman build` a `Dockerfile` and
`podman run` the result without a Docker socket. This needs user namespaces and mounts, which
Docker's default capabilities, seccomp and AppArmor profiles block, so it is opt-in per runner:

~~~sh
RUNNER_PODMAN=1 bash setup.sh install OWNER/REPO
~~~

That container is started with `--device /dev/fuse`, `--cap-add SYS_ADMIN` and
`seccomp=unconfined`/`apparmor=unconfined` (not `--privileged`, and still without the socket) and gets the extra label `linux-podman`; runners
installed without the option are unchanged. Select it with
`runs-on: [self-hosted, linux-sh, linux-podman]`. Image storage lives in the runner's own
volume, so layers are cached across jobs.

~~~sh
podman build -t app:ci .
podman run -d --name app app:ci
podman healthcheck run app   # needs HEALTHCHECK in the Dockerfile and `podman build --format docker`
~~~

## Updating the image on a host

~~~sh
bash setup.sh pull
docker stop -t 30 ar-<repo>
docker rm ar-<repo>
bash setup.sh install OWNER/REPO
~~~

Do not use `docker rm -f`: stop the container first so the runner can finish its job. The
registration lives in the volume, so a re-created container does not need a new token.
A volume made before the runner was shared still holds a full copy of it; the first start with the
new image deletes that copy and keeps the registration.
A normal stop (`docker stop`) lets the runner close its session, so the new container is online
within seconds. After a crash or a kill, the runner may log "A session for this runner already
exists" for a couple of minutes while GitHub expires the old session; it then reconnects on its own.

## Idle stop and on-demand start

Optional. `runner-ctl.sh` stops idle `ar-*` containers and starts them again when jobs queue up, so
that small hosts (such as Raspberry Pis) do not take jobs from an always-on primary host. On the
primary host set `RUNNER_CTL_KEEP_PRIMARY=1` to leave `ar-<repo>` running and manage only the extra
replicas. It needs `jq`, `curl` and a read-only *Actions* token, and runs from a systemd user timer.
The policy (stop, start, keepalive, priority), setup steps, variables and the delay tuning are in
[docs/runner-operations.md](docs/runner-operations.md#idle-stop-and-on-demand-start).

## Removing a runner

`bash setup.sh uninstall OWNER/REPO` deregisters every replica from GitHub, removes the containers
and deletes their volumes. To drop only extra replicas, or for the rest, see
[docs/runner-operations.md](docs/runner-operations.md#removing-a-runner).

## Publishing

`.github/workflows/publish.yml` builds and pushes the image to GHCR (`latest` and the runner
version) on changes to `Dockerfile` / `entrypoint.sh` on `main`, and weekly to pick up Ubuntu
updates. Pull requests only check that it builds.

The first push creates the package as private. Set it to public once under
*Packages > actions-runner > Package settings* so hosts can pull it without logging in.

## Versions

- `RUNNER_VERSION` in the `Dockerfile` pins the runner. The runner also updates itself at run
  time, so a stale pin is harmless; bump it now and then. A self-update is written to the container
  layer (~450 MB per container), which re-creating the container with a fresh image discards.
- Dependabot (`.github/dependabot.yml`) updates the Docker base image and the GitHub Actions
  used by the workflow. `SWIFTLINT_VERSION`, `GITLEAKS_VERSION` and `RUNNER_VERSION` are plain
  build arguments and are bumped by hand.

## License

[MIT](LICENSE)

---
*This document has a Japanese canonical version [README-jp.md](README-jp.md). Update both in the same commit when editing.*
