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


## `git commit`
Saves a snapshot of your changes into your local history.

```bash
git commit -m "Modified the format of the readme file" readme.md
```
---
- Saves a snapshot of your changes into your local history.

## `git push`

```bash
git push -u origin main
```
- Uploads your local commits to GitHub.
- git push	Send commits to a remote
- -u	Short for --set-upstream: link your local main to origin/main permanently
- origin	Which remote: the nickname for your GitHub URL
- main	Which branch to push

## `git log`

```bash
git log --oneline --graph
```
- git log	List commits, newest first
- --oneline	One line per commit: short hash plus message, instead of the full author, date and message
- --graph	Draw the branch and merge lines (*, |, |\) on the left

## `git diff`

```bash
git diff day4/strings.py |colordiff
```
- git diff <filename>|colordiff
- --This will show the diff output to screen terminal coloured for clear visibility
