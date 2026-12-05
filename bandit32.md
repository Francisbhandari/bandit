# Shells

A shell is the program that reads what you type, interprets it as
commands, and runs them, it's the layer between you and the operating
system. `bash`, `sh`, `zsh`, and `fish` are all shells. They differ in
syntax details and features, but the core job is the same: read a
line, figure out what command it names, run it, show the result.

A shell can run **interactively** (you type, it responds, back and
forth) or **as a script** (it reads a whole file of commands,
top to bottom, without waiting for you between lines). Either way,
the same shell program is doing the interpreting.

## $0: how the current process was invoked

`$0` holds the name (or path) used to invoke the currently running
script or shell, specifically, argument zero of the process, which by
convention is the program's own name/path rather than a "real"
argument.

```bash
echo $0
```

Run directly in an interactive bash session, this usually prints
`bash` or `-bash` (the leading `-` conventionally marks a login
shell). Inside a script, it prints the path the script was invoked
with:

```bash
#!/bin/bash
echo $0
```
```
./myscript.sh
```

**Key property: `$0` reflects how *this specific process* was
started, not what shell you generally use or what's configured as
your default.** A process can be started as literally anything,
`$0` just reports whatever name was used at invocation.

## $SHELL: an environment variable, not live process info

`$SHELL` is an ordinary environment variable, typically set once at
login, pointing to the path of your **configured default login
shell** (what's listed for your user in `/etc/passwd`).

```bash
echo $SHELL
```
```
/bin/bash
```

**Key property: `$SHELL` does not necessarily reflect what shell
you're actually running right now.** It's just inherited environment
state, set once, and carried along unless something explicitly
changes it. You can be sitting inside `zsh`, `sh`, or anything else,
while `$SHELL` still reports `/bin/bash`, if that's what your account
was configured with at login and nothing updated the variable since.


## Why the distinction matters

`$SHELL` tells you what the *system thinks* your shell is. `$0` (or
better, `ps -p $$` for the actual running process) tells you what's
*actually* running right now. They can easily disagree, for instance
right after manually launching a different shell than your login
default, and conflating the two is a common source of confusion when
debugging unexpected behavior in scripts or restricted environments.

```bash
ps -p $$        # the most reliable check: asks the kernel directly
                 # what process is actually running, not an env var
```

## sh
`sh` is the traditional Unix shell, and the name is also used more
generally for "whatever shell is providing POSIX-standard behavior."
On most modern Linux systems, `/bin/sh` is actually a symlink to
another shell running in a compatibility mode, commonly `dash`
(Debian/Ubuntu) or `bash` (some other distros), rather than a
separate standalone program. Scripts starting with `#!/bin/sh` are
asking for this baseline, portable behavior rather than any particular
shell's extra features, which is why `sh` scripts tend to avoid
bash-specific syntax.

## error format in sh shell

When `sh` can't find or run a command at all, it reports the failure
itself, in the form `sh: N: command: not found`. This is different
from a program that *did* start running and then hit its own error
(like `cat: file: No such file or directory`), since in that case the
program launched successfully and is reporting a problem in its own
words, whereas `sh: ... not found` means nothing ever ran.

## sh shell counts the commands

```
$ h
sh: 1: h: not found
$ e
sh: 2: e: not found
$ l
sh: 3: l: not found
$ ls
file1.txt  file2.txt
$ o
sh: 5: o: not found
```

A few things worth noticing:

- The number increments each time (1, 2, 3...), confirming it's a
  running count of commands attempted in this session, not tied to a
  script file at all here, since there is no script, just an
  interactive prompt.
- **The counter keeps incrementing even for a command that
  succeeds.** `ls` was the 4th command attempted, it ran fine and
  printed its normal output with no "sh: ..." line at all, since
  nothing went wrong, there's nothing for the shell to report.
- The very next failure after that is numbered `5`, not `4`, proving
  the count tracks *every* command attempted, successful or not, not
  just the failures. If you only ever see the error lines, it's easy
  to mistakenly assume the numbering only counts failures, this
  example shows that's not the case.

The counter keeps incrementing for the entirety of the current `sh`
process. If another `sh` process is started (a new terminal, a
subshell, a script run in its own process), it keeps its own separate
count, starting from 1 again, independent of any other shell process
running elsewhere.
