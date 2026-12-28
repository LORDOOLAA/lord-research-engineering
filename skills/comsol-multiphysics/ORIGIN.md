# Origin

**Sourced.** This folder is vendored verbatim from another project.

- Upstream: `Wangrunze166/comsol-agent-workflow`
- Commit: `d245cb5f240a`
- Licence: MIT (full text in `LICENSE-UPSTREAM`)
- Path in that repo: `skills/comsol-multiphysics`
- Vendored: 2026-12-28
- Modifications: none

Every upstream file below this folder is byte-for-byte as upstream at that commit, apart from
`ORIGIN.md` and `LICENSE-UPSTREAM`, which were added here. Nothing in this folder is original to
this repository, and nothing in it should be edited in place: send fixes upstream, or record a patch
and say so here.

To check the copy against upstream:

```bash
git clone https://github.com/Wangrunze166/comsol-agent-workflow /tmp/up && cd /tmp/up && git checkout d245cb5f240a
diff -r --exclude=.git --exclude=ORIGIN.md --exclude=LICENSE-UPSTREAM /tmp/up/skills/comsol-multiphysics skills/comsol-multiphysics
```
