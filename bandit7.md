# I wanna search through a file

There comes a time in everyone's life when they need to find a word
or pattern in a file, or in a whole pile of files, and scrolling
through them by eye isn't an option.

Thus, one must equip themselves with `grep`.

`grep` searches input for a pattern and prints every line that
contains a match.

Say we have a file `alice.txt`:

```
hello bob
hello cob
hello dob
```

To find the line with `cob`:

```bash
grep cob alice.txt
```

Output:

```
hello cob
```

`grep` prints whole lines, not just the matching word. The pattern is
a regular expression, so characters like `.` (any character), `^`
(start of line), and `$` (end of line) have special meaning:

```bash
grep '^hello' alice.txt    # lines that start with "hello"
grep 'o.b' alice.txt       # "o", any one character, then "b"
```

Quote patterns so the shell doesn't interpret them first.

## Grep and pipes

`grep` becomes far more useful with a pipe (`|`), which feeds one
command's output into another's input. For example, to filter a
directory listing:

```bash
ls | grep 'abc'
```

This is fine for quick checks, but parsing `ls` breaks on awkward
filenames. For serious filename searches, use
`find . -name '*abc*'` instead.

## Useful flags

| Flag | Meaning |
|---|---|
| `-i` | ignore case (matching is case-sensitive by default) |
| `-v` | invert: show lines that do NOT match |
| `-n` | show line numbers |
| `-c` | count matching lines |
| `-w` | match whole words only |
| `-o` | print only the matching part |
| `-r` | search directories recursively |
| `-l` | list only the names of files that match |
| `-A n` / `-B n` | show n lines after / before each match |
| `-E` | extended regex (`+`, `?`, `\|`, `()` without backslashes) |

Example combining a few:

```bash
grep -rin 'error' /var/log 2>/dev/null
```

Searches recursively, ignoring case, with line numbers, and hides
permission errors.

When `grep` searches several files, it prefixes each match with the
filename. It also exits with status 0 if it found something and 1 if
not, which makes it handy in scripts.
