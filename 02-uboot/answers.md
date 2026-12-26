
- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?
- *Hint:* look at `--depth` and `--branch`. Build a known release
  (e.g. `v2024.10`), not random `master`.

- *Answer:* A shallow clone is a clone that contains only a subset of the commit
history and branches. The advantages of shallow cloning are reduced disk usage,
faster cloning and operations across the repository (searching, branching, etc).
  The disadvantages are that you get a limited history which can be a disadvantage
when investigating previous commits or trying to apply git operations that depend on
the commit history like rebasing.

```bash
git clone --depth 1 --branch v2026.10 https://source.denx.de/u-boot/u-boot.git
```


