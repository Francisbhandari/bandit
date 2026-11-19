# No! I want the rarest of the rarest

Duplicate lines are a headache in any data. `uniq` is a solution,
though maybe not an entire one.

`uniq` collapses *adjacent* identical lines into one. Say we have
`alice.txt`:

```
hello
bye
bye bye
hello
hello
```

```bash
uniq alice.txt
```

```
hello
bye
bye bye
hello
```

Only the two adjacent `hello` lines were merged. The first `hello`
survived because it isn't next to the others. (`bye` and `bye bye` are
different lines, since `uniq` compares whole lines.) My headache
didn't subside.

So how do we remove duplicates that aren't adjacent? We make them
adjacent. `sort` orders the lines, so identical ones end up next to
each other:

```bash
sort alice.txt | uniq
```

```
bye
bye bye
hello
```

Yay, no more redundancy. (`sort -u alice.txt` does the same in one
step.)

## Useful flags

| Flag | Meaning |
|---|---|
| `-c` | prefix each line with its count |
| `-d` | show only lines that are duplicated |
| `-u` | show only lines that are not repeated |
| `-i` | ignore case when comparing |

**Important:** every `uniq` option compares only *adjacent* lines. On
unsorted input, `-c`, `-d` and `-u` all give misleading results, so
sort first.

## A classic idiom: frequency count

```bash
sort alice.txt | uniq -c | sort -rn
```

```
      3 hello
      1 bye bye
      1 bye
```

Count each distinct line, then sort by count, highest first. It's
handy for log files (most common IPs, most frequent errors).

## Sort gotchas

- Default sorting is text-based: `10` comes before `2`. Use `sort -n`
  for numbers.
- Sort order depends on your locale settings.
