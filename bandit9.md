# Is it alien language?

Sometimes you run `cat` on a file and get something akin to an alien
language: symbols, beeps, a garbled terminal. (If your terminal is
left scrambled, type `reset`.) The file is probably binary, and
`file mystery.bin` will confirm it. Yet treasure may lie in there.

In the midst of these chaotic symbols are runs of readable characters:
error messages, file paths, URLs, library names. `strings` extracts
them. It reads the file and prints every sequence of printable
characters, one per line. "Printable" means characters you can display
(letters, digits, punctuation, spaces), not just English ones.

```bash
strings mystery.bin
```

By default it ignores sequences shorter than 4 characters, since short
runs are usually noise. Change that with `-n`:

```bash
strings -n 2 mystery.bin    # sequences of 2 or more
strings -n 8 mystery.bin    # fewer, longer results
```

## Useful flags

| Flag | Meaning |
|---|---|
| `-n N` | minimum sequence length |
| `-a` | scan the whole file |
| `-t x` | show each string's byte offset (in hex) |
| `-e l` | look for 16-bit little-endian (UTF-16) text, common in Windows files |

## Pairing with other tools

The output can be long, so filter it with a pipe:

```bash
strings mystery.bin | grep -i 'http'
```

## Why this matters

Anything stored as plain text inside a program can be read this way,
including URLs, hardcoded credentials, and API keys. Compiling
something doesn't hide it. Analysts use `strings` as one of the
first steps when examining an unknown binary.
