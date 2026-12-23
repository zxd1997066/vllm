---
name: ci-docker-overlay2
description: Use for Intel Buildkite CI Docker pull conflicts, containerd failed commit on ref / rename or UtimesNanoAt failures, and requests to switch a Linux CI host from the containerd image store to classic overlay2.
---

# Intel CI: diagnose Docker pulls and switch to overlay2

## Identify the failing operation

Open the exact Buildkite `jid` and attempt, not just the latest retry.
Record the agent host, image reference, timestamp and first fatal error.
For `intel-ci`, use the job's Log tab; the repository's `ci-fetch-log.sh`
targets the separate `ci` pipeline.

In [Intel CI 21988, (BMG) V1 Attention](https://buildkite.com/vllm/intel-ci/builds/21988/list?jid=01a29c8d-ef90-43d1-acc7-62668a011865&tab=output),
line 71 failed during pull, before pytest:

```text
failed commit on ref "layer-sha256:...": commit failed: rename
.../io.containerd.content.v1.content/ingest/.../data
.../io.containerd.content.v1.content/blobs/sha256/...: no such file or directory
```

The subsequent `CI timing upload skipped: HTTP Error 401` is separate.
Another symptom is `failed to extract layer ... to overlayfs` with
`UtimesNanoAt .../snapshots/.../fs/...: no such file or directory`.
Neither proves a concurrency bug. Check overlapping pulls, builds and scheduled
cleanup against daemon logs at the failure time. Investigate registry auth,
disk/inode exhaustion and filesystem errors separately.

For `no space left on device`, stop and use `ci-disk-space` instead.

## Confirm the backend before changing anything

On the affected Linux host, confirm the job uses the same rootful, systemd-managed
Docker daemon as these commands. Check the job's Docker context and `DOCKER_HOST`.

```bash
hostname
sudo docker info --format 'Driver={{.Driver}} DriverStatus={{json .DriverStatus}} Root={{.DockerRootDir}}'
sudo systemctl show docker -p ExecStart --no-pager
sudo docker ps -a
df -h
df -i
sudo journalctl -u docker -u containerd --since '2 hours ago' --no-pager
```

Adjust the log window to the incident. Stop if already on `overlay2`, if the
job uses Kubernetes/CRI directly, or if daemon identity is uncertain. Consider
this workaround only for `overlayfs` with `io.containerd.snapshotter.v1` and
a host that supports classic `overlay2`. Check space for re-pulling images.
Switching stores hides existing images and containers; it does not delete them.

## Switch during an approved maintenance window

Get operator approval. Pause all agents sharing the daemon, drain jobs, builds
and pulls, and avoid scheduled cleanup. Account for other running containers
and restart policies before restarting Docker. Stop if workloads cannot be drained.

Use the actual `--config-file` from `ExecStart` if set. Resolve conflicting
daemon flags or managed configuration with the host owner first.
Run in one Bash session; stop on any error.

```bash
config=/etc/docker/daemon.json
backup="$config.bak.$(date +%Y%m%d-%H%M%S)"
if sudo test -f "$config"; then
    sudo cp -a "$config" "$backup" && echo "Backup: $backup"
else
    echo "No original file; record this for rollback"
fi
```

Use `sudoedit "$config"` to merge the following key into `features`.
Preserve all other settings. Only use the full document for a new file.

```json
{
  "features": {
    "containerd-snapshotter": false
  }
}
```

```bash
sudo dockerd --validate --config-file="$config" &&
    sudo systemctl restart docker &&
    sudo docker info --format 'Driver={{.Driver}} DriverStatus={{json .DriverStatus}}'
```

During the switch, do not restart containerd, prune caches or delete storage directories.
If validation fails, restore the original config without restarting.

## Verify or roll back

Require `Driver=overlay2`. Pull the same trusted image using the job's normal
credentials and daemon. Retry the affected job on that host under controlled
dispatch. Report the driver, pull outcome and test outcome separately; a
successful restart alone does not verify the workaround.

If restart or verification fails, keep agents drained, inspect
`sudo journalctl -u docker -n 100 --no-pager` and restore the recorded backup
with `sudo cp -a "$backup" "$config"`. Validate the restored file before restarting.
If originally absent, move only the newly created file aside instead and use
the original daemon defaults. Restart Docker, confirm the original driver and
workloads, then resume agents only when healthy.
