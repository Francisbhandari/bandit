# ssh can run commands

I just learned something interesting: `ssh` can execute a command on
the remote host immediately upon connecting, without dropping you
into an interactive shell.

```bash
ssh user@host "command"
```

```bash
ssh user@host "ls -la"
```

This connects, runs `ls -la` on the remote machine, prints the
output locally, and closes the connection. It is *not* quite the
same as logging in and typing `ls -la` yourself, since there's no
interactive session at all, just the one command's output, then
disconnect.

## Why quote it

```bash
ssh user@host ls          # works, single simple command
ssh user@host "ls | grep .txt"   # needs quoting
ssh user@host ls | grep .txt     # BUG: pipes to grep locally, not remotely
```

Without quotes, your *local* shell interprets special characters
(`|`, `>`, `&&`, wildcards) before SSH even runs. Quoting the whole
command as one string ensures it's sent to the remote shell intact,
to be interpreted there instead.

## Chaining commands

```bash
ssh user@host "cd /var/log && ls -la"
ssh user@host "whoami; hostname; uptime"
```

## Exit codes pass through

```bash
ssh user@host "test -f /etc/passwd" && echo "file exists"
```

The local `$?` reflects the *remote* command's exit status, which
makes this useful in scripts.

## When it isn't quite enough

Some commands expect an interactive terminal (TTY), like `sudo`
prompting for a password or a text editor. Force one with `-t`:

```bash
ssh -t user@host "sudo whoami"
```

## Why this matters

This turns SSH into a building block for automation: running a quick
check across many servers, scripting a deployment step, or piping
remote output straight into a local command:

```bash
ssh user@host "cat file" | grep pretty
```
