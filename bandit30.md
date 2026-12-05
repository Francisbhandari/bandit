# Git Tags

A tag is a fixed, named pointer to a specific commit, typically used
to mark release points (`v1.0`, `v2.3.1`) or other significant
milestones.

## How tags differ from branches

A branch moves forward automatically as you commit to it. A tag
doesn't move, it's a permanent label on one specific commit, chosen
deliberately rather than updated automatically.

## Listing tags

```bash
git tag
```

Lists all local tags, alphabetically, no extra detail by default.

```
v1.0
v1.1
v2.0-beta
```

## Listing tags from a remote

Like branches, tags exist on the remote too, and a plain `git tag`
only shows what your local clone already knows about. Fetch them
explicitly:

```bash
git fetch --tags
git tag
```

Or see them directly via `ls-remote` without fetching anything
locally:

```bash
git ls-remote --tags origin
```

## Two kinds of tags

**Lightweight**: just a name pointing at a commit, nothing more.

```bash
git tag v1.0
```

**Annotated**: a full object with its own message, author, and date,
stored in git's object database like a commit. Generally the
recommended kind for anything meant to be shared or treated as a real
release marker.

```bash
git tag -a v1.0 -m "First stable release"
```

## Inspecting a tag

```bash
git show v1.0
```

For an annotated tag, this shows the tag's own message/metadata
first, then the commit it points to, and (same as `git show` on a
commit) the diff.

For a lightweight tag, there's no separate tag metadata, so this is
effectively identical to `git show <the commit it points to>`.

```bash
git log -1 v1.0          # just the commit info, no diff
git show v1.0:path/to/file.txt   # file contents exactly as of that tag
```

That last one is the same `git show ref:path` pattern from the
branches and commits posts, just pointed at a tag instead of a branch
name or hash. Tags, branches, and commit hashes are all valid
"refs" you can use almost anywhere git expects one.

## Checking out a tag

```bash
git checkout v1.0
```

This puts you in a "detached HEAD" state: you're looking at exactly
that commit, but you're not on any branch. Fine for inspecting, but if
you want to make changes starting from a tag, create a branch from
it:

```bash
git checkout -b from-v1.0 v1.0
```

## Why this matters

- **Tags mark points someone considered significant.** When reviewing
  an unfamiliar repo, tags are a quick way to see "what did the
  maintainers actually call a release," which can be a useful map of
  the project's real history versus an endless commit list.
- **Old tags can point to old, insecure code.** A tag from years ago
  may reference a version with known vulnerabilities, worth being
  aware of if you ever check out or build from an old tag rather than
  the current default branch.
- **Annotated tags carry a message**, which occasionally includes
  context (why this was tagged, what changed) not obviously visible
  elsewhere, worth checking with `git show <tag>` rather than
  assuming a tag is just a bare pointer.
- Combined with `git branch -a` and `git log`, `git tag` (plus
  `git fetch --tags`) completes the picture of "everything this
  repository actually contains," not just what's on the currently
  checked-out branch.
