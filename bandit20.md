# tmux: terminal multiplexer

`tmux` lets you run multiple terminal sessions inside one window, and
critically, lets those sessions keep running even after you disconnect.

## The core problem it solves

If you SSH into a server and start a long-running command, closing
your laptop or losing your connection kills that command too, since it
was a child process of your now-dead SSH session. `tmux` detaches the
session from your terminal, so the processes inside it keep running on
the server regardless of whether you're connected.

## Starting a session

```bash
tmux                    # start a new session
tmux new -s mywork       # start a new, named session
```

## Detaching and reattaching

Inside tmux, the prefix key (default `Ctrl+b`) is pressed before every
tmux command.

```
Ctrl+b d     # detach, leaving everything running
```

Then later, even from a different SSH connection:

```bash
tmux ls                 # list running sessions
tmux attach              # reattach to the last one
tmux attach -t mywork    # reattach to a specific named session
```

This is the single most useful trick: start a task, detach, close your
laptop, come back hours later, reattach, and the task is still running
with all its output intact.

## Panes: splitting one window

```
Ctrl+b %     # split vertically (side by side)
Ctrl+b "     # split horizontally (stacked)
Ctrl+b arrow-key   # move between panes
Ctrl+b x     # close the current pane
```

Useful for watching logs in one pane while working in another, or
running a command and keeping an eye on `top` beside it.

## Windows: multiple tabs within a session

```
Ctrl+b c     # create a new window
Ctrl+b n     # next window
Ctrl+b p     # previous window
Ctrl+b 0-9   # jump to window by number
Ctrl+b ,     # rename the current window
```

A tmux "window" is like a browser tab; a "pane" is a split within one.

## Scrolling and copy mode

Normal terminal scrolling doesn't work inside tmux by default.

```
Ctrl+b [     # enter copy/scroll mode, use arrow keys or Page Up/Down
q            # exit copy mode
```

## Killing a session

```bash
tmux kill-session -t mywork
```

Detaching leaves it running; this actually ends it.

## A minimal cheat sheet

| Keys | Action |
|---|---|
| `Ctrl+b d` | detach |
| `Ctrl+b c` | new window |
| `Ctrl+b n` / `p` | next / previous window |
| `Ctrl+b %` | split vertical |
| `Ctrl+b "` | split horizontal |
| `Ctrl+b [` | scroll mode |
| `Ctrl+b x` | kill pane |
| `Ctrl+b ?` | list all keybindings |

## Why this matters

Beyond convenience, tmux is a staple on servers you access remotely:
long scans, compiles, monitored processes, or anything you don't want
to babysit in a connection that might drop. It's also common in CTF
and security work for keeping a reverse shell or listener alive in one
pane while working in another.

## Alternative: `screen`

`screen` does the same core job (detachable sessions) and predates
tmux, but tmux has largely replaced it due to better pane-splitting
and more active development. You'll still see `screen` on older
systems, so it's worth recognizing even if you default to tmux.
