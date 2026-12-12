# git-worktrees-clean

Removes each git worktree whose branch's work has reached `origin`'s default branch, then deletes that branch. It uses git only, so it works the same on GitHub, GitLab or any other host.

## Install

With Homebrew:

```bash
brew install justinkek/tap/git-worktrees-clean
```

Without Homebrew, put the script in any folder on your `PATH`:

```bash
curl -fsSL https://raw.githubusercontent.com/justinkek/git-worktrees-clean/main/git-worktrees-clean -o ~/.local/bin/git-worktrees-clean && chmod +x ~/.local/bin/git-worktrees-clean
```

Git runs any `git-<name>` on your `PATH` as `git <name>`, so no alias is needed. It needs bash and git 2.38 or later.

## Use

```bash
git worktrees-clean
```

```bash
git worktrees-clean ../my-feature
```

```bash
git worktrees-clean --include-locked ../my-feature
```

```bash
git worktrees-clean --dry-run
```

```bash
git worktrees-clean --all-repos --dry-run
```

With no argument it checks every linked worktree of the current repository. With a path it checks only that worktree. `--include-locked` also removes that one worktree when it is locked, for a tool that locks its own worktrees while it works in them. Every other check still applies, and a worktree that is kept keeps its lock. It first fetches the default branch from `origin`, then prints what it did:

```
removed 2
  /code/app-feature-a (feature-a)
  /code/app-feature-b (feature-b) - directory was already gone
kept 2
  /code/app-feature-c (feature-c) - work not on origin/main
  /code/app-feature-d (feature-d) - uncommitted changes or untracked files
freed 1.6G
```

The last line is the space the removed worktrees took, measured with `du` just before removing them. A worktree that git would not remove is not counted.

`--dry-run` works with every form. It prints what would be removed, with each worktree's size and why, what would be kept and why, and the total size, and removes nothing. Its total matches what the run would free. A file hard-linked into several of the worktrees, as pnpm leaves them, counts once, under the first worktree that holds it. It still fetches the default branch so the answer is current, and runs `git status` without refreshing any index:

```
would remove 2
  /code/app-feature-a (feature-a) - 412M - merged into origin/main
  /code/app-feature-b (feature-b) - 1.2G - squash merged into origin/main
kept 1
  /code/app-feature-c (feature-c) - work not on origin/main
would free 1.6G
```

`--all-repos` checks every repository on the machine instead of the current one. It looks in:

- `~/Desktop/Repositories/<group>/<repo>`
- `~/Desktop/Repositories/<group>/<folder>/<repo>`, when `<folder>` is not itself a repository
- `~/dotfiles`
- `~/git-worktrees/<repo>` and `~/git-worktrees/<repo>/<worktree>`
- `<repo>/.claude/worktrees/<worktree>` of each of those

and checks every repository that owns one of them, once per repository. It never reads a folder whose name starts with a prefix in the excluded file, and drops a worktree whose `.git` file points into one before git looks at it. It does not ask for passwords while fetching, and a repository it cannot check is listed under `skipped` with the reason.

## Excluded folders

`~/.config/git-worktrees-clean/excluded`, or `$XDG_CONFIG_HOME/git-worktrees-clean/excluded` when `XDG_CONFIG_HOME` is set, lists folder-name prefixes that `--all-repos` never reads, one per line. Blank lines and lines starting with `#` are ignored. With no file, nothing is excluded. A run without `--all-repos` ignores the file: run from inside an excluded repository, or naming one of its worktrees, it checks and cleans it like any other. The file is local to the machine and is not part of this repository:

```
# a client's repositories
Client-Repo
```

## What counts as merged

| How the branch reached the default branch | Removed |
| --- | --- |
| Normal merge, rebase or fast-forward | yes |
| Squash merge | yes |
| Squash merge, then later commits changed the same lines | yes |
| Squash merge whose diff was edited while merging, then later commits changed the same lines | no, kept as "work not on origin/main" |
| Never merged | no |

A branch counts as merged when either check passes:

1. Merging it into `origin/<default>` would change nothing (`git merge-tree`).
2. A commit on `origin/<default>` since the branch started has the same diff as the whole branch (`git patch-id`). This finds squash merges.

## What keeps a worktree

1. The command runs from inside it, unless it was named as the path.
2. With `--all-repos`, its git index or HEAD changed in the last 24 hours, since an open session may still be using it.
3. It is locked (`git worktree lock`), unless it was named with `--include-locked`.
4. It has no branch checked out.
5. It has uncommitted changes or untracked files. Files matched by ignore rules, such as `node_modules/`, do not keep it.
6. Its branch's work is not on the default branch.

A worktree whose directory was already deleted has git's record of it pruned (`git worktree prune`). Its branch is deleted only if its work is on the default branch.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | finished. With a path: the worktree and its branch were removed, or with `--dry-run` would be |
| 1 | with a path: the worktree was kept, or with `--dry-run` would be, and the reason is printed |
| 2 | usage error, or the path is not a linked worktree of this repository |
| 3 | not in a git repository, `origin`'s default branch is missing, or git is older than 2.38. `--all-repos` lists such a repository under `skipped` and carries on |

## Test

```bash
bash tests/test-git-worktrees-clean.sh
```
