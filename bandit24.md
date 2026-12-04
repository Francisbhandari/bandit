# Daemons. scary~

A daemon is a program that runs in the background, detached from any
terminal, typically started at boot or on demand, and kept running to
provide some ongoing service rather than doing one task and exiting.

## Naming convention

Many daemon names end in `d`: `sshd` (SSH server), `httpd`/`nginx`
(web servers), `crond` (cron's daemon form on some systems), `named`
(DNS server). Not universal, but a common hint.

## What makes something a daemon, in practice

- **No controlling terminal.** It isn't attached to the shell that
  started it, so closing that terminal doesn't kill it.
- **Runs continuously**, often listening on a socket or port, waiting
  for connections or events rather than running once and exiting.
- **Usually started by `init`/`systemd`**, not run manually by a user
  each time it's needed.

## Checking what's running

```bash
ps aux | grep sshd          # is a particular daemon running?
systemctl status sshd       # on systemd-based systems
ss -tlnp                    # what's listening on which ports, and by what process
```

## A daemon that listens on a port

A common pattern: a daemon binds to a TCP port, accepts connections,
and runs some protocol over that connection, reading input and
writing responses until the client disconnects or it decides to close
the connection itself. Interacting with one usually means opening a
connection (`nc`, `ncat`, a custom script) and following whatever
protocol it expects, which could be as simple as "send a line, get a
line back" or something more structured.

## Writing a tiny daemon-like loop yourself

Just to see the shape of it (not production code):

```bash
while true; do
    nc -l 9000
done
```

Each time a client disconnects, this immediately starts listening
again. Real daemons are more robust (handle multiple simultaneous
clients, log properly, detach themselves from the terminal with a
proper fork/setsid sequence), but the core idea (loop forever,
respond to events) is the same.

## Why this matters for security

- Daemons running as root are a common target, since a bug in one can
  be a path to root-level compromise.
- An unexpected daemon listening on a port you didn't expect is often
  the first sign of a backdoor or misconfiguration.
- Auditing "what's listening and as which user" is standard practice:
  ```bash
  sudo ss -tlnp
  ```


# The for loop

A `for` loop repeats a command once per item in a list. In security
and sysadmin work, it's usually the difference between checking one
thing by hand and checking a thousand things automatically.

## Basic syntax

```bash
for item in list; do
    command "$item"
done
```

## Common sources of the list

**A literal list:**
```bash
for name in alice bob carol; do
    echo "Hello, $name"
done
```

**A numeric range, via `seq`:**
```bash
for i in $(seq 1 10); do
    echo "Attempt $i"
done
```

**Zero-padded numbers**, useful when a target expects fixed-width
values (e.g. a 4-digit code):
```bash
for i in $(seq -w 0 9999); do
    echo "$i"          # 0000, 0001, ..., 9999
done
```

**The output of another command:**
```bash
for user in $(cut -f1 -d: /etc/passwd); do
    echo "$user"
done
```

**Files matching a pattern:**
```bash
for file in *.txt; do
    echo "Found: $file"
done
```

## C-style syntax (bash-specific)

```bash
for ((i=0; i<10; i++)); do
    echo "$i"
done
```

Useful when you want arithmetic control (custom step size, counting
down) rather than iterating over a pre-built list.

## Gotchas

- **Word splitting.** `for x in $(some_command)` splits on whitespace,
  which breaks if items contain spaces. Quote carefully, or use a
  `while read` loop with `IFS` set, for robustness:
  ```bash
  while IFS= read -r line; do
      echo "Line: $line"
  done < file.txt
  ```
- **`break` and `continue`** work as expected: `break` exits the loop
  entirely, `continue` skips to the next iteration.
- **A loop alone doesn't talk back and forth with anything.** It just
  repeats a command. If you need to send something, read a response,
  and decide what to send next (like talking to a daemon over a
  socket), a plain loop piping into a single command isn't enough on
  its own, since there's no point where the loop can react to what
  came back mid-stream. That's usually where a scripting language with
  proper read/write control over a connection becomes necessary.

## Why this matters

Nearly every brute-force, enumeration, or batch-checking technique
(port scanning by hand, checking many files, trying many values) boils
down to a `for` loop around a test. Recognizing when a simple loop is
enough, and when it isn't (see the daemon section above), is a useful
instinct to build.
