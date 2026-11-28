# I can translate now

I have a character, but I want it changed to something else. For
example, in the word `text`, I want to replace `x` with `s`.

The `tr` command (translate) does this:

```bash
echo text | tr x s      # test
```

Syntax:

```bash
tr [options] SET1 SET2
```

SET1 is the characters to change and SET2 is what they become. The
mapping is positional, so order matters:

```bash
echo abc | tr abc xyz   # xyz   (a→x, b→y, c→z)
echo abc | tr abc zyx   # zyx   (a→z, b→y, c→x)
```

`tr` works one character at a time, not on words. It can't replace
`cat` with `dog`. Use `sed` for that.

It only reads standard input and writes standard output, never filenames,
so use a pipe or redirection:

```bash
tr a-z A-Z < notes.txt
cat notes.txt | tr a-z A-Z
```

## Ranges and classes

```bash
tr a-z A-Z               # lower to upper
tr '[:lower:]' '[:upper:]'
tr '[:digit:]' '#'
```

Other classes: `[:alpha:]`, `[:alnum:]`, `[:space:]`, `[:punct:]`.
Escapes like `\n` and `\t` work too.

## Options

| Option | What it does | Sets |
|---|---|---|
| `-d` | delete characters in SET1 | 1 |
| `-s` | squeeze repeated adjacent characters into one | 1 (or 2) |
| `-c` | use the complement of SET1 (everything *not* in it) | with other options |
| `-t` | truncate SET1 to the length of SET2 | 2 |

```bash
echo 'a1b2c3' | tr -d '[:digit:]'     # abc
echo 'too    many   spaces' | tr -s ' '   # too many spaces
echo 'hello, world' | tr -cd '[:alpha:]'   # helloworld
```

If SET2 is shorter than SET1, GNU `tr` repeats SET2's last character.
Use `-t` to truncate SET1 instead.

## Note on locales

`tr` works on single characters, so multi-byte text (e.g. UTF-8
accents) may behave differently depending on your locale and `tr`
version.
