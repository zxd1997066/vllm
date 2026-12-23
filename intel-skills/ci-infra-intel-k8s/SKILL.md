---
name: ci-infra-intel-k8s
description: Use to maintain ci-infra xiangdong/k8s, debug Intel Buildkite job selection or resource_claim_template, verify generated GPU pods and shard labels, and separate fork-only changes before upstreaming.
---

# Intel CI: maintain the ci-infra K8s branch

Use this for pipeline generation and selection. For an already scheduled
pod, GPU allocation or fencing, see [ci-k8s-gpu](../ci-k8s-gpu/SKILL.md).

## 1. Identify what the build actually ran

The [validation fork](https://github.com/zxd1997066/ci-infra/tree/xiangdong/k8s)
and [upstream](https://github.com/vllm-project/ci-infra) are separate.
Run these read-only checks from the **ci-infra** checkout, not vLLM:

```bash
git status -sb
git remote -v
git ls-remote https://github.com/zxd1997066/ci-infra.git refs/heads/xiangdong/k8s
git ls-remote https://github.com/vllm-project/ci-infra.git refs/heads/main
```

Do not assume `origin` is the fork. For a reproducible comparison, the
validated branch tip was `ca92b888` and its upstream base was `c43eb6a3`.
If these objects exist locally, inspect the original changes with:

```bash
git log --oneline c43eb6a3..ca92b888
git diff --stat c43eb6a3...ca92b888
git diff c43eb6a3...ca92b888 -- buildkite/pipeline_generator/selector_gate.py
```

Check **two independent checkouts** in Buildkite:

1. Bootstrap installs `buildkite/pipeline_generator`. Inspect the install
   URL and resolved revision in the bootstrap log.
2. `buildkite/pipeline_generator/selector_gate.py` separately clones
   ci-infra to run `buildkite/ci_selector`. Upstream at the reference base
   uses `VLLM_CI_BRANCH` or `main` on the upstream repository. The validation
   commit pins both the fork and `xiangdong/k8s`, ignoring that variable.
   Changing the generator install URL alone does not switch the selector.

## 2. Diagnose unexpectedly selected Intel jobs

Open **Bootstrap → Artifacts** and download `.buildkite/ci_selector_decision.json`.
Save it under a distinct name per build. Use Bash and `jq` from the download
directory, substituting the actual filenames:

```bash
for f in before.json after.json; do
  jq '{build_number, base, head, changed_files, ci_infra_branch, ci_infra_commit,
       mode, applied, skipped, fallback, records, legacy_keys, selector_keys,
       selector_optional_dropped, scheduled_keys}' "$f"
  jq -r '.explain.steps | to_entries[]
    | select(.key | startswith("vllm_intel_ci:"))
    | [.value.key, .value.outcome, (.value.map_reasons | join("; "))] | @tsv' "$f"
done
```

Compare the same `base`, `head`, changed files and coverage records. Verify
`applied: true`, no fallback and the expected selector SHA. `selector.keys`
can include optional steps removed from `selector_keys`; `scheduled_keys`
also includes prerequisites. Do not count all pipelines in `explain.steps`
as scheduled Intel jobs.

Count the affected Intel steps and their overlap with final selections:

```bash
jq '.selector_keys as $keys
    | [.explain.steps | to_entries[]
       | select(.key | startswith("vllm_intel_ci:"))
       | select(any(.value.map_reasons[]; contains("unknown step field")
                    and contains("resource_claim_template")))
       | .value.key] as $forced
    | {build_number, flagged: ($forced | length),
       flagged_and_selected: ([$forced[] | select(. as $k | $keys | index($k) != null)] | length),
       selected: ($keys | length), scheduled: (.scheduled_keys | length)}' \
    before.json after.json
```

Reference: same vLLM commit `72b5e995`, only `tests/utils_/test_numa_utils.py`
changed. These are step counts, not measured GPU time savings.

| Intel build | Selector SHA | Flagged | Flagged and selected | Selected | Scheduled |
| --- | --- | ---: | ---: | ---: | ---: |
| [21725](https://buildkite.com/vllm/intel-ci/builds/21725) | `c43eb6a3` | 40 | 31 | 32 | 33 |
| [21729](https://buildkite.com/vllm/intel-ci/builds/21729) | `ca92b888` | 0 | 0 | 1 | 2 |

In 21729, `async-engine-inputs-utils-worker` matched the diff and
`image-build-xpu` was its prerequisite. `quantization-extended-intel` was
flagged for a dangling pytest target, then dropped as optional. Investigate
that separately rather than disabling preflight.

## 3. Check the generated step before changing YAML

Inspect the bootstrap artifact `.buildkite/pipeline.yaml` for the target
step. Compare it with `.buildkite/intel_jobs/` in the **vLLM** checkout.
At the reference revision:

- **Selection:** `ci_selector/handwritten.py` lists `resource_claim_template`
  in `KNOWN_STEP_FIELDS`. Without it the parser records an unknown field and
  preflight forces that step. Preserve the YAML field. Only recognize a new
  field after checking whether it affects which tests execute.
- **Resources:** `plugin/k8s_plugin.py` maps `intel_gpu_k8s` to a pod using
  `b70-{num_devices}` (default one). The queue is `intel-gpu-k8s`. The YAML
  claim field does **not** override the generated template. Per GPU, expect
  CPU request/limit 8/32, memory 32/64 GiB and 8 GiB shared memory.
- **Discovery:** `buildkite_step.py` adds `xpu-smi discovery` for single-node
  Intel K8s jobs with setup profile `none`, excluding Docker and `no_plugin`
  steps. Missing or failed discovery warns; it is not a health gate.
- **Shards:** the Intel parallelism label fallback adds `Shard %N/%t` when
  `parallelism > 1` and the label lacks `%N` and `%n`. It does not split
  tests. Check the actual shard arguments and job count separately.
- **Caches:** `VLLM_ASSETS_CACHE=/data/vllm-assets` is a node-local hostPath,
  separate from `HF_HOME=/data/huggingface`. The pod no longer forces
  `VLLM_DISABLE_COMPILE_CACHE=1`. Neither change implies a shared registry
  mirror or a warm cache on another node.
- **Temporary capability:** the fork adds `SYS_PTRACE`. Do not carry this
  into an unrelated fix or treat it as a default cluster requirement.

## 4. Validate and isolate the upstream change

From ci-infra with the generator test dependencies installed:

```bash
PYTHONPATH="$PWD/buildkite/pipeline_generator" python -m pytest -q \
  buildkite/tests/pipeline_generator/test_intel_k8s.py \
  buildkite/tests/pipeline_generator/test_selector_gate.py
```

On Linux with `uv`, set `VLLM_REPO` to the matching vLLM checkout before
running the selector parser tests. The suite uses `fcntl`.

```bash
(
  cd buildkite/ci_selector || exit 1
  VLLM_REPO="${VLLM_REPO:?Set the absolute vLLM checkout path}" \
    uv run --locked pytest -q tests/test_buildkite.py \
    -k 'intel_resource_claim_template or no_unknown_step_fields_at_head'
)
```

Passing parser tests does not prove which selector Buildkite used. Repeat
section 2 after deployment. After a rebase, check the new diff and rerun
tests rather than relying on old commit IDs.

**Do not cherry-pick `ca92b888` wholesale for the selector fix.** It also
changes the selector checkout. Compare only the two intended files against
current upstream, and skip the change if it has already landed:

```bash
git diff ca92b888^ ca92b888 -- \
  buildkite/ci_selector/ci_selector/handwritten.py \
  buildkite/ci_selector/tests/test_buildkite.py
```

Keep the fork URL and branch pin out of upstream. Do not switch a shared
bootstrap to a fork without CI owner approval.
