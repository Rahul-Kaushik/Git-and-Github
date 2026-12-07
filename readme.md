# Git Commands – Notes

## `git status`
Shows the current state of the repository in a **human-friendly** format.

- Groups files into sections: *staged*, *modified (not staged)*, *untracked*
- Shows which branch you are on and whether it is ahead/behind the remote
- Suggests the next command to run (hints) and uses color

```bash
git status
```

---

## `git ls-files`
Lists the files Git is **tracking** (files in the index / staging area).

- A **plumbing** (low-level) command: output is a plain list of file paths
- No colors or tips – easy to pipe into tools like `grep`, `xargs`, or scripts

```bash
git ls-files
```

### Useful options

| Option | Long form | Shows |
|---|---|---|
| `-o` | `--others` | **Untracked** files (not yet added to Git) |
| `-m` | `--modified` | **Tracked** files changed in the
