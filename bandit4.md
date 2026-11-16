# I am dyslexic... Oh wait, the files are just unreadable

Not every file is meant to be read by humans. Text files hold
characters we can read; binary files (programs, images, archives)
hold raw bytes. Running `cat` on a binary file prints gibberish and can
even mess up your terminal.

So before opening an unfamiliar file, ask what it is:

```bash
file filename
```

`file` doesn't trust the extension. It inspects the contents (the
"magic bytes" at the start, plus structure) and reports its best
guess. Typical output:

```
notes.txt:  ASCII text
song.mp3:   Audio file with ID3 version 2.4.0
tool:       ELF 64-bit LSB executable, x86-64
mystery:    data
```

Text types appear as `ASCII text`, `UTF-8 Unicode text`, or a script
type. `data` means it couldn't identify the format, which usually
means binary.

Related tools for inspecting non-text files:
```bash
strings filename   # pull printable text out of a binary
xxd filename | head   # hex dump of the first bytes
```

Habit worth building: `file` first, then decide how to open it.
