---
name: ci-disk-space
description: Use for Intel CI hosts reporting low disk space, no space left on device (ENOSPC), a full Hugging Face filesystem, or excessive Docker build cache.
---

# Intel CI: recover disk space

## Identify the full filesystem

On the affected host, compare the filesystem containing the failing path with
the root, Hugging Face and Docker filesystems:

```bash
df -h / /data/huggingface
df -i / /data/huggingface
sudo docker info --format '{{.DockerRootDir}}'
```

If Docker's data directory is on another mount, run `df -h` and `df -i` on
that directory too. Compare the filesystem names, not just the paths.

- **Separate `/data/huggingface` full:** inspect `sudo du -xhd1 /data/huggingface | sort -hr`.
  Coordinate model eviction with the cache owner. Pruning Docker on another
  filesystem will not free space here.
- **No free inodes:** use `sudo du --inodes -x -d1 / | sort -rn` on the
  affected mount (replace `/` as needed) to locate large numbers of files.
- **Docker filesystem low on bytes:** check build cache first.

## Reclaim unused Docker build cache

Run `sudo docker system df`. Check `RECLAIMABLE` in the `Build Cache` row,
not the total image size. If little is reclaimable, inspect the affected mount
with `sudo du -xhd1 / | sort -hr` (replace `/` as needed) instead.

If substantial space is reclaimable, confirm cleanup with the host owner,
wait for CI builds to finish, then run:

```bash
sudo docker builder prune -a
sudo docker system df
df -h
```

The command prompts before removing all unused build cache. Subsequent builds
may be slower. Verify free space on the affected mount and retry the job.
Disk pressure alone does not call for switching Docker storage backends.
