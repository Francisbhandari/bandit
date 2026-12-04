# more: a pager, and its escape hatches

`more` displays a file one screen at a time, which is the basic job
of any "pager."

```bash
more notes.txt
```

## Basic navigation

| Key | Action |
|---|---|
| Space | next page |
| Enter | next line |
| `b` | back one page |
| `q` | quit |
| `/pattern` | search forward |
| `h` | help |

## Running a shell command without leaving more

Pagers were designed for interactive terminal sessions, often with the
assumption that the user might want to glance at something else
without losing their place in the file. `more` supports this:

```
!command
```

Typed while viewing a file, `!` followed by a command runs that
command in a shell, shows its output, and returns you to `more`
afterward.

```
!ls
!whoami
```

A bare `!` with no command, or `!sh`/`!bash`, drops you into an
actual interactive shell, since there's nothing stopping the command
you type from being a shell itself rather than a one-shot command.


## Calling vim from within more

`more` has another escape hatch beyond `!command`: pressing

```
v
```

while viewing a file opens that same file in `vim`, at the current
position. This exists as a genuine convenience, if you're paging
through a file and want to actually edit something, you don't have to
quit `more` and reopen it in an editor separately.

The security-relevant consequence: once you're in `vim`, every escape
hatch `vim` has (covered below: `:!command`, `:shell`, `:sh`) is now
available to you too, even though you only had access to `more` to
begin with. So the practical chain is:

```
more file.txt
v           # opens the file in vim
:shell      # now an actual shell, from inside vim
```

This is worth remembering as its own pattern: a restricted program's
escape hatch doesn't have to lead directly to a shell. It's enough
that it leads to *another* program that itself has a shell escape.
Chains like this (`more` → `vim` → shell, or similar multi-hop paths
through other programs) are common enough that it's worth checking not
just "can this program run a shell directly" but also "can this
program open or hand off to another program that can."

## Why this matters

This is a specific case of a general pattern: **many interactive
terminal programs (pagers, editors, some REPLs) have a feature to
shell out**, precisely because they're interactive and historically
assumed a user might want that. If a restricted environment lets you
run one of these programs, the program's own shell-escape feature
isn't restricted by whatever limited your initial access, since the
restriction was on what you could run directly, not on what a program
you were allowed to run can do internally.

This is a classic category to check when trying to get a full,
unrestricted shell from a limited starting point.

# vim: the same idea, more deliberately

`vim` is a text editor, but it's really a small programming
environment with its own command language, and it has multiple ways
to run shell commands and start an actual shell session.

## Running one shell command from within vim

In normal mode:

```
:!command
```

```
:!ls
:!whoami
```

Runs the command, shows the output, and returns you to the editor,
same idea as `more`'s `!`.

## Filtering text through a shell command

```
:%!sort
```

Runs the entire buffer through `sort` and replaces the buffer with the
result. Combine a range with `!` to filter just part of the file:

```
:5,10!tr a-z A-Z
```

Pipes lines 5 through 10 through `tr`, replacing them with the
output.

## Dropping into an actual shell

```
:shell
```

or simply:

```
:sh
```

This suspends vim and gives you a real, interactive shell. Typing
`exit` returns you to vim exactly where you left off.

## Reading command output into the buffer

```
:r !date
```

Inserts the output of `date` directly into the file at the cursor.

## Why vim specifically matters

Vim is installed on an enormous number of systems by default, and its
shell-escape features are extremely well known. If a restricted shell
or sudo configuration allows running `vim` (or editors like `vi`,
`nano` in some configurations, or various pagers), that's one of the
first things worth checking, since `:shell` or `:!bash` may hand you a
fully unrestricted shell even though your starting point was heavily
limited.

This is exactly why privilege-escalation checklists (like GTFOBins)
exist: they catalog, for a huge number of common programs, which ones
have a built-in way to spawn a shell, run arbitrary commands, read or
write files you shouldn't otherwise be able to, or similar. Worth
knowing as a reference, not to memorize, but to recognize the pattern:
**any program that was ever designed to be used interactively by a
human is worth checking for a shell escape**, especially if it's
commonly whitelisted precisely because it "seems harmless."

## General takeaway

The theme across `more`, `vim`, and many other tools: software
written assuming an interactive human user often includes a
convenience feature to shell out, because that's genuinely useful for
legitimate work. The same feature becomes a security consideration the
moment that program is the only thing standing between a user and
commands they shouldn't be able to run directly.
