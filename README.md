# registry-8x

Local rehearsal copy of `simaptic-plugin-registry` (`8.x`, schema 2). It starts empty. L.4/L.5 add entries during rehearsal; real `tar_url`s (`https://api.github.com/repos/Simaptic-Labs/<repo>/releases/assets/<id>`) replace any local `file://` ones before S2. Check a change with `registry-ci/check.py` from `simaptic-pack-ci` (add `--local-rehearsal` while entries are `file://`).
