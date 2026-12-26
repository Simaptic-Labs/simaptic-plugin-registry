# simaptic-plugin-registry

The registry that Simaptic CE's plugin marketplace reads.

- **[`1.x`](https://github.com/Simaptic-Labs/simaptic-plugin-registry/tree/1.x)** holds
  the registry itself, `registry.yaml`. Send changes there.
- **`main`** (this branch) holds the automation: the registry gate, which merges an
  approved PR, and the daily reconcile, which runs the gate on waiting PRs and follows
  up on merged releases.
  Both workflows are copies of the ones in
  [simaptic-pack-ci](https://github.com/Simaptic-Labs/simaptic-pack-ci/tree/main/registry-ci).
  Change them there first.
