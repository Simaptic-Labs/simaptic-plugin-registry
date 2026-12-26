# simaptic-plugin-registry

The registry that Simaptic CE's plugin marketplace reads. `registry.yaml` on this
branch (`1.x`, schema 2) lists each plugin and module pack with its released versions.
The `main` branch holds the automation that checks and merges changes.

## How a version gets here

1. A pack's release workflow opens a PR against `1.x`.
2. Registry CI checks the entry, including that the released file matches it.
3. A maintainer approves the PR, and the registry gate merges it.

The first version of a new pack is merged by an owner.

A published version can't be changed or removed. Replace a bad one with a newer version.

## Checking a change

Registry CI runs `registry-ci/check.py` from
[simaptic-pack-ci](https://github.com/Simaptic-Labs/simaptic-pack-ci). To run it
yourself, use a `simaptic-ce` checkout installed with `uv sync --locked` in its
`server/` folder:

```sh
uv run --project <simaptic-ce>/server --no-sync python <simaptic-pack-ci>/registry-ci/check.py \
  --base <registry.yaml on 1.x> --head <changed registry.yaml> --simaptic-ce <simaptic-ce>
```
