# registry-8x

Local rehearsal copy of `Empire-Plugin-Registry-Sponsors` (`8.x`, schema 2). It starts empty. L.4/L.5 add entries during rehearsal; real `tar_url`s (`https://api.github.com/repos/BC-SECURITY/<repo>/releases/assets/<id>`) replace any local `file://` ones before S2. Check a change with `registry-ci/check.py` from `empire-pack-ci` (add `--local-rehearsal` while entries are `file://`).
