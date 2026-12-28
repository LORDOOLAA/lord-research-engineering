# Origin

**Sourced.** This folder is vendored verbatim from another project.

- Upstream: `HeshamFS/materials-simulation-skills`
- Commit: `cf0d9ef391bb`
- Licence: Apache-2.0 (full text in `LICENSE-UPSTREAM`)
- Path in that repo: `skills/verification-validation/benchmark-and-mms-planner`
- Vendored: 2026-12-28
- Modifications: none

Every upstream file below this folder is byte-for-byte as upstream at that commit, apart from
`ORIGIN.md` and `LICENSE-UPSTREAM`, which were added here. Nothing in this folder is original to
this repository, and nothing in it should be edited in place: send fixes upstream, or record a patch
and say so here.

To check the copy against upstream:

```bash
git clone https://github.com/HeshamFS/materials-simulation-skills /tmp/up && cd /tmp/up && git checkout cf0d9ef391bb
diff -r --exclude=.git --exclude=ORIGIN.md --exclude=LICENSE-UPSTREAM /tmp/up/skills/verification-validation/benchmark-and-mms-planner skills/verification-validation/benchmark-and-mms-planner
```
