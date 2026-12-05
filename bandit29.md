# Git Branches

A git repository can have multiple branches, parallel lines of
development that diverge from a common history and may later merge
back together, or never merge at all.

## git branch: local branches

```bash
git branch
```

Lists branches that exist **locally** in your clone. The current one
is marked with `*`.

```
  feature-x
* main
  old-experiment
```

## git branch -a: all branches, including remote-tracking ones

```bash
git branch -a
```

Shows local branches **and** remote-tracking branches, the ones your
local clone knows about because the remote has them, even if you
haven't checked them out yourself.

```
  feature-x
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/origin/old-experiment
  remotes/origin/staging
```

Anything prefixed `remotes/origin/...` exists on the remote, and your
local clone is aware of it, but you don't have a local working copy of
it yet.

## Why -a matters

A plain `git clone` only checks out one branch (usually the default,
often `main`) into your working directory. It does **not** mean other
branches don't exist, it just means you haven't looked. `git branch`
alone will only show you the one branch you're on, which can make it
seem like that's the whole story.

`git branch -a` is how you discover that there's more going on:
old feature branches, abandoned experiments, staging branches, that
aren't visible unless you explicitly ask.

## A note on branch names

Don't assume the most "interesting-sounding" branch name is the one
that matters, and don't assume a plain-sounding name (`staging`,
`old-experiment`) is boring just because it sounds routine. Names are
chosen by humans and don't reliably predict content. When auditing an
unfamiliar repo, it costs little to check every branch `-a` reveals
with `git log --oneline` and `git show`, rather than guessing based on
naming alone.

## Switching to or inspecting another branch

Once you've spotted a branch of interest via `-a`, there are two
levels of engagement: just looking, or actually checking it out.

### Just looking, without switching

```bash
git log origin/staging --oneline
git show origin/staging:path/to/file.txt
```

Same `git show` trick from before, just pointed at a remote branch
reference instead of a commit hash. Nothing in your working directory
changes, you're reading history/content directly from the
remote-tracking ref.

### Actually switching to it

```bash
git checkout staging
```

If `staging` doesn't exist locally yet but a matching
`remotes/origin/staging` does, modern git is smart enough to create a
local branch that tracks it automatically, this is effectively
shorthand for:

```bash
git checkout -b staging origin/staging
```

Newer git versions prefer the `switch` command for this, which is less
overloaded than `checkout`:

```bash
git switch staging
```

Either way, your working directory now reflects that branch's actual
files, not just its history, so if what you're looking for is a file
that only exists in `staging` and not in `main`, checking out the
branch is what actually makes the file appear in your working
directory for you to `cat`, `grep`, etc.

### Confirming which branch you're on

```bash
git branch
```

(no `-a` needed) shows your local branches again, with `*` marking
the one you're currently on, a quick sanity check after switching.

### Quick comparison: looking vs switching

| | `git show origin/staging:file` | `git checkout staging` |
|---|---|---|
| Changes your working directory | No | Yes |
| Good for | A quick peek at one file/commit | Working with the whole branch as it stands |
| Undo | Nothing to undo | `git checkout main` (or whatever you started on) to go back |
