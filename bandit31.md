# .gitignore

`.gitignore` tells git which files or patterns to **not** track, so
they don't show up in `git status` as untracked, and aren't
accidentally added with a careless `git add .`.

## Basic syntax

A `.gitignore` file is just a list of patterns, one per line:

```
*.log
build/
.env
secrets.txt
```

| Pattern | Matches |
|---|---|
| `*.log` | any file ending in `.log`, anywhere in the repo |
| `build/` | a directory named `build`, anywhere |
| `.env` | a file named exactly `.env` |
| `/config.yml` | `config.yml` only at the repo root, not in subdirectories |
| `**/temp` | a `temp` file/folder at any depth |
| `!important.log` | un-ignores a specific file that an earlier pattern would otherwise exclude |

## Where it applies

A `.gitignore` file affects the directory it's in, and everything
below it. A repo can have multiple `.gitignore` files in different
subdirectories, each adding rules scoped to that part of the tree.

## Checking why a file is ignored

```bash
git check-ignore -v path/to/file
```

Shows exactly which `.gitignore` line (and which file) is responsible
for a given file being ignored, useful when a file you expected to see
tracked mysteriously isn't.

## The crucial limitation: .gitignore only affects the future

This is the single most important thing to understand about
`.gitignore`, and it's a common point of confusion:

**`.gitignore` only prevents *new, untracked* files from being added.
It does nothing to a file that's already tracked.**

If a file was committed *before* it was added to `.gitignore`, it
remains fully tracked, fully present in history, and fully visible to
anyone who clones the repo or looks at an earlier commit, regardless
of what `.gitignore` currently says.

```bash
git log --all --full-history -- path/to/file    # does it appear in history at all?
git log -p -- path/to/file                      # see its content at each point it changed
```

Adding a file to `.gitignore` *today* does not retroactively remove it
from commits made *yesterday*.

## If a tracked file needs to stop being tracked

```bash
git rm --cached path/to/file
echo "path/to/file" >> .gitignore
git commit -m "Stop tracking file"
```

`--cached` removes it from git's tracking without deleting it from
your disk. But note: this still doesn't erase it from **history**,
anyone can still check out an earlier commit and see it. Actually
purging something from all of history requires rewriting history
(`git filter-repo`, or the older `git filter-branch`/BFG tools), which
is invasive, rewrites every commit hash downstream, and is a much
bigger operation than just adding a `.gitignore` line.

## Why this matters

- **A `.gitignore` entry is itself informative.** Seeing `secrets.txt`
  or `.env` listed in `.gitignore` tells you such a file *exists* (or
  existed) in that project's structure, even if the file itself isn't
  tracked. It's worth reading `.gitignore` deliberately, not skipping
  past it.
- **"It's gitignored" does not mean "it's safe" or "it was never
  committed."** A very common real-world mistake: someone commits a
  secret (API key, password, credential file), realizes the mistake,
  adds it to `.gitignore`, and considers the problem solved. It isn't.
  The secret is still sitting in history, retrievable by anyone with
  access to the repo, via `git log -p` or just checking out the
  specific commit where it was added.
- When reviewing an unfamiliar repository, checking whether any
  currently-ignored filename shows up anywhere in
  `git log --all --full-history` is a reasonable, concrete thing to
  check, since it directly tests for exactly this mistake.
