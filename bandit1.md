# When - no longer mean subtraction

Sometimes I feel adventurous and name my files starting with a hyphen,
like `-file` or `-report`.

Troubling, because most Linux programs treat an argument starting with
`-` as an option, and many treat a lone `-` as "read from standard
input". Note that it's the *program* that decides this, not the shell.
The shell only expands wildcards and passes the results along as
plain arguments.

That's also why a wildcard doesn't save me:

```bash
cat *
```

The shell expands `*` into the filenames first, so with a file called
`-file` in the directory, `cat` receives `-file` and tries to parse it
as an option. Try it and see the error.

But I'm a man of files. I have more than I can handle, and I want a
solution that works for all my adventures. There are two:

```bash
cat ./-file                 # relative path
cat /home/alice/docs/-file  # full path
```

Once the argument starts with `./` or `/`, it no longer looks like an
option, so the program treats it as a filename. There's also the `--`
convention, which means "no more options after this":

```bash
cat -- -file
```

Most commands support `--`, but not all, while the path trick works
everywhere. When scripting, prefer `./*` over `*` for this reason.
