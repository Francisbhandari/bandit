# Ugh... so many files

When working with files, you're bound to have more than you can count,
and finding a particular one is like looking for a needle in a
haystack.

No problem. Linux comes with `find`, which searches a directory tree
for files matching characteristics you specify.

```bash
find /path/to/search [tests] [actions]
```

GNU `find` defaults to the current directory if you omit the path, but
other versions require it, so it's good practice to always write it
(e.g. `find .`).

## Useful tests

| Test | Meaning | Example |
|---|---|---|
| `-name` | match filename (quote the pattern) | `find . -name '*.txt'` |
| `-type` | `f` file, `d` directory, `l` symlink | `find . -type d` |
| `-size` | `c` bytes, `k` KiB, `M` MiB, `G` GiB; `+` more than, `-` less than | `find . -size +20M` |
| `-executable` | current user can execute it | `find . -type f -executable` |
| `-user` / `-group` | owned by a user or group | `find / -user alice` |
| `-perm` | exact permission bits | `find . -perm 644` |
| `-mtime` | modified N days ago | `find . -mtime -7` |

Tests combine with an implicit AND. Negate one with `!`:

```bash
find . -type f ! -executable
```

Note that `-size` rounds up to the unit, so `-size 1M` doesn't mean
"about 1 MB". Use `c` when you need exact byte sizes.

## Doing something with the results

```bash
find . -name '*.log' -exec file {} +    # batch: one `file` run for many results
find . -name '*.log' -exec file {} \;   # once per result
```

`{}` is the placeholder for the found filename. `+` is faster because
it batches.

## Quieting errors

Searching large trees as a normal user prints lots of "Permission
denied". Redirect stderr to hide it:

```bash
find / -name '*.conf' 2>/dev/null
```

Well, now that we have `find`, it feels like using a magnet to look for the needle.
