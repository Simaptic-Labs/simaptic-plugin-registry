# simaptic-plugin-registry

The registry that Simaptic CE's plugin marketplace reads. `registry.yaml` on this
branch (`1.x`, schema 2) lists each plugin and module pack with its released versions.
The `main` branch holds the workflows that merge changes.

## How a version gets here

1. A pack's release workflow opens a PR against `1.x`.
2. Registry CI checks the entry, including that the released file matches it.
3. A maintainer approves the PR. Approving doesn't start the merge: the next reconcile
   run does. Reconcile runs daily and after each merge into `1.x`. To merge at once, run
   `gh workflow run gate.yml -R Simaptic-Labs/simaptic-plugin-registry -f pr=<number>`.

An owner merges any other PR, and the first version of a new pack.

A published version can't be changed or removed. Replace a bad one with a newer version.

## Checking a change

Registry CI (`.github/workflows/registry-ci.yml`) runs `registry-ci/check.py` from
[simaptic-pack-ci](https://github.com/Simaptic-Labs/simaptic-pack-ci). The workflow is a
copy of `registry-ci/workflow.yml` there; change it there first. To run the check
yourself, use a `simaptic-ce` checkout installed with `uv sync --locked` in its
`server/` folder:

```sh
uv run --project <simaptic-ce>/server --no-sync python <simaptic-pack-ci>/registry-ci/check.py \
  --base <registry.yaml on 1.x> --head <changed registry.yaml> --simaptic-ce <simaptic-ce>
```

If the change is to a private pack, set `SIMAPTIC_PLUGIN_MARKETPLACE__GITHUB__TOKEN` to a
token that can read it.
