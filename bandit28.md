# I can see your past

Once you have a repository, the next question is usually "what
changed, and when." `git log` and `git show` are the two core tools
for that.

## git log: the commit history

```bash
git log
```

Shows commits newest-first, each with its hash, author, date, and
commit message.

```
commit 8f3a1c2b9e4d5f6a7b8c9d0e1f2a3b4c5d6e7f8a
Author: Alice <alice@example.com>
Date:   Mon Jan 12 10:15:00 2026 +0000

    Fix typo in README
```

### Useful flags

| Flag | Effect |
|---|---|
| `--oneline` | one line per commit, hash + message |
| `-n N` | show only the last N commits |
| `-p` or `--patch` | show the actual diff for each commit |
| `--stat` | show which files changed and by how many lines |
| `--graph` | ASCII graph of branches/merges |
| `--author="name"` | filter by author |
| `--since="2 weeks ago"` / `--until=...` | filter by date |
| `-- path/to/file` | only commits touching that file |

A commonly used combo:

```bash
git log --oneline --graph --all
```

Gives a compact visual overview of all branches and how they relate.

### Searching commit messages or content

```bash
git log --grep="fix"            # commits whose message matches
git log -S"functionName"        # commits that added/removed that string (the "pickaxe")
```

## git show: inspecting one specific commit

```bash
git show <commit-hash>
```

Shows full details of one commit: metadata plus the diff it
introduced. You don't need to type the whole hash, the first several
characters that uniquely identify it are enough:

```bash
git show 8f3a1c2
```

### Useful references instead of a hash

```bash
git show HEAD          # the current commit
git show HEAD~1        # one commit before HEAD
git show HEAD~3        # three commits before HEAD
git show branchname    # tip of a branch
git show v1.2          # a tag
```

`HEAD~N` is a common way to walk backward without needing to copy
hashes at all.

### Showing just one file as it was in a commit

```bash
git show <commit-hash>:path/to/file.txt
```

Prints that file's full contents exactly as they were at that commit,
without changing anything in your working directory. Useful for
glancing at an old version of a file without checking it out.

### Limiting the diff to specific files

```bash
git show <commit-hash> -- path/to/file.txt
```

Shows only the part of that commit's diff touching that one file,
handy when a commit changed many files but you only care about one.

## log vs show, in one line

`git log` is for browsing *which* commits exist and in what order.
`git show` is for inspecting *what actually changed* in one specific
commit. In practice you often use them together: scan with
`git log --oneline`, spot an interesting commit, then
`git show <hash>` to see exactly what it did.

## Why this matters

- Reviewing history is the normal way to understand *why* code looks
  the way it does, not just what it currently is.
- Auditing: if you suspect something was changed, removed, or quietly
  reverted, `git log -p` or `git log -S"string"` on the relevant file
  often reveals it, even if the current working copy looks
  unremarkable.
- Secrets sometimes get committed and later "removed," but still exist
  in history. Checking `git log -p` on sensitive files, or someone
  else's full commit history, is a standard thing to think about from
  a security perspective, both as something to search for and
  something to avoid doing yourself.
