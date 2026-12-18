---
description: "Operations guide for the runner containers: idle stop and on-demand start with runner-ctl.sh (variables, systemd timer, delay tuning) and removing a runner (English reference version of runner-operations-jp.md)"
read_when: "Setting up or tuning runner-ctl.sh, or removing a runner or its extra replicas"
---

# Runner operations

> **This is the reference (English) version.**
> The canonical (Japanese) version is [runner-operations-jp.md](runner-operations-jp.md).

Part of the [README](../README.md).

## Idle stop and on-demand start

Optional. When one always-on host and smaller hosts (such as Raspberry Pis) register the same
repositories, GitHub gives a job to any idle runner with the label, so the small hosts take jobs
at random and every container keeps a listener running. `runner-ctl.sh` keeps the small hosts
quiet. On the primary host, set `RUNNER_CTL_KEEP_PRIMARY=1`: the first container of each repository
(`ar-<repo>`) stays up, and only the extra replicas (`ar-<repo>-2`, ... from `RUNNER_REPLICAS`) are
stopped when idle and started when jobs queue up.

- **Stop**: a running `ar-*` container with no job for `RUNNER_CTL_IDLE_MINUTES` is stopped with
  `docker stop -t 30`. Containers are never removed; the registration stays in the volume.
- **Start**: a stopped container is started when a job for its repository that this host can run
  (labels `self-hosted`, `linux`, the architecture, `RUNNER_LABEL`) has been queued for at least
  `RUNNER_CTL_START_DELAY` seconds, up to `RUNNER_CTL_MAX_RUNNING` running containers. One stopped
  container is started per waiting job, so a single job does not wake every replica.
- **Keepalive**: GitHub deletes the registration of a non-ephemeral runner that has not connected for
  14 days. A container stopped for `RUNNER_CTL_KEEPALIVE_DAYS` (default 7) is started even with no
  job, oldest first and within `RUNNER_CTL_MAX_RUNNING`; the idle stop then stops it again. The
  last connection is taken from the container's last stop time (its creation time if it never ran),
  so it needs no state file.
- **Priority**: give each host a different `RUNNER_CTL_START_DELAY` (for example 60 and 120
  seconds, or a few seconds on the primary host's extra replicas). A delay shorter than the timer
  interval has no effect, because a start is only decided at a tick. The primary host takes a job at once; the host with the shorter delay is the next
  choice; the other starts a runner only if nobody took the job.

It touches only the `ar-*` containers of the repositories you list, and checks the queue with
conditional requests (a `304` does not count against the rate limit).

~~~sh
sudo apt-get install -y jq curl                  # docker is already there
mkdir -p ~/.config/runner-ctl
cp systemd/runner-ctl.env.example ~/.config/runner-ctl/env     # edit the paths and numbers
printf '%s\n' OWNER/REPO ... > ~/.config/runner-ctl/repos     # the repositories of this host
install -m 600 /dev/null ~/.config/runner-ctl/token            # then paste the token into it
bash runner-ctl.sh status
bash runner-ctl.sh tick --dry-run                              # prints what it would do
~~~

The token is a fine-grained personal access token with read-only *Actions* permission on those
repositories. Keep it, the repository list and the env file outside any repository. To run it every
minute, copy `systemd/runner-ctl.service` and `systemd/runner-ctl.timer` to `~/.config/systemd/user/`,
fix the path in the service, then:

~~~sh
systemctl --user daemon-reload && systemctl --user enable --now runner-ctl.timer
loginctl enable-linger "$USER"                    # keep the timer running without a login
~~~

| Variable | Default | Meaning |
|---|---|---|
| `RUNNER_CTL_REPOS_FILE` / `RUNNER_CTL_REPOS` | required | repositories (`OWNER/REPO`), one per line in the file, or space-separated |
| `RUNNER_CTL_TOKEN_FILE` | required | file with the token (mode 600) |
| `RUNNER_CTL_IDLE_MINUTES` | `15` | stop a runner after this many idle minutes |
| `RUNNER_CTL_START_DELAY` | `60` | start a runner for a job queued at least this many seconds |
| `RUNNER_CTL_MAX_RUNNING` | `4` | upper bound on running containers that this script manages |
| `RUNNER_CTL_KEEPALIVE_DAYS` | `7` | start a container stopped this long even with no job (`0` disables) |
| `RUNNER_CTL_KEEP_PRIMARY` | `0` | `1` leaves `ar-<repo>` (the first container) alone; for the primary host |
| `RUNNER_CTL_STATE_DIR` | `~/.local/state/runner-ctl` | state and API cache |
| `RUNNER_LABEL` | `linux-sh` | the label of this host's runners (as for `setup.sh`) |

A stopped runner is offline, so a job waits for it. After a normal stop the runner is online again
within seconds of the start (see "A session for this runner already exists" in
[Updating the image on a host](../README.md#updating-the-image-on-a-host) for the case of
a crash or a kill).

### Tuning the delays

GitHub gives a queued job to any idle runner with the label and does not tell you which one; the
only way to prefer a host is to keep the others from starting early. A measured example (11 jobs per
run, one repository, 4 replicas on an amd64 primary host, two Raspberry Pis as overflow):

- A Pi start delay of 60 s let a Raspberry Pi pick up a job that the primary host would have
  finished in about 35 s; it took 206 s there, and the Pi stayed online for its idle time and also
  took the next job. The run took 496 s instead of about 100 s.
- With the Pi delay at 240 s and its idle stop at 5 minutes, every job ran on the primary host and
  the run took 89 to 101 s.

So: keep the delay of the slower hosts well above the cold start of the faster host's extra
replicas (roughly 20 to 60 s with a 20 s timer), and a short idle stop on the slower hosts. For the
extra replicas of the primary host, a short delay (a few seconds) and a longer idle stop (about 10
minutes; an idle runner is about 90 MiB) keep them warm for bursts of pushes; a cold start adds
roughly 15 to 60 s to the first job. Run the timer more often on the primary host (for example every
20 s) than on the secondary hosts.

## Removing a runner

~~~sh
bash setup.sh uninstall OWNER/REPO
~~~

This deregisters the runners from GitHub (every replica, starting a stopped container first), stops
and removes the containers, and deletes their volumes. To drop only the extra replicas of a
repository, deregister each one by hand and keep `ar-<repo>`:

~~~sh
token=$(gh api -X POST repos/OWNER/REPO/actions/runners/remove-token --jq .token)
docker start ar-<repo>-2 && sleep 3
docker exec ar-<repo>-2 ./config.sh remove --token "$token"
docker stop -t 30 ar-<repo>-2 && docker rm ar-<repo>-2 && docker volume rm ar-<repo>-2 ar-<repo>-2-pre-commit
~~~

If you only stop `runner-ctl` instead, the stopped extras are harmless; GitHub deletes their
registration after 14 days.

---
*This document has a Japanese canonical version [runner-operations-jp.md](runner-operations-jp.md). Update both in the same commit when editing.*
