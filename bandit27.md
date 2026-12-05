# Git

Git is a distributed version control system: it tracks changes to
files over time, lets multiple people work on the same codebase, and
keeps a full history of every change as commits. "Distributed" means
every clone has the complete history, not just a snapshot.

## Cloning

`git clone` copies a repository (and its full history) from a remote
location to your local machine.

```bash
git clone <url>
```

The URL's format determines which protocol git uses to talk to the
remote: HTTPS or SSH are the two you'll see most often.

## Cloning over HTTPS

```bash
git clone https://example.com/user/repo.git
```

- Works out of the box, no key setup required.
- Authentication (for private repos) typically happens via username
  and password, or more commonly today, a personal access token in
  place of a password.
- Easier for one-off clones or CI environments, but less convenient
  for frequent pushes, since you may be prompted for credentials
  repeatedly unless you set up a credential helper.

## Cloning over SSH

```bash
git clone git@example.com:user/repo.git
```

Notice the syntax difference from a normal URL: no `ssh://`, no
double slash, just `user@host:path`. This is actually a shorthand git
recognizes; the full form also works:

```bash
git clone ssh://git@example.com/user/repo.git
```

- Requires an SSH key pair, with your public key added to the remote
  account.
- No password prompt once your key is set up, SSH handles
  authentication via the key.
- The usual choice for repeated work on the same repo (frequent
  pushes/pulls) since there's nothing to re-enter each time.

## Setting up the SSH key git needs

If you don't already have a key pair, generate one:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

This creates a private key (`~/.ssh/id_ed25519`, keep secret) and a
public key (`~/.ssh/id_ed25519.pub`, safe to share).

Add the **public** key to wherever the repo is hosted (a settings page
on GitHub/GitLab/etc., or `~/.ssh/authorized_keys` on a bare server
you control directly).

Test the connection before cloning:

```bash
ssh -T git@example.com
```

Many git hosts respond with a friendly confirmation message (not an
actual shell) when the key is recognized correctly, which is a quick
way to check your setup before attempting a clone.

If you use a **non-default key location or filename**, or need git to
use a specific key among several, point git's SSH calls at it via
your SSH config rather than fumbling with git-specific flags:

```
# ~/.ssh/config
Host example.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    Port 2222
```

With this in place, `git clone git@example.com:user/repo.git` picks
up the right key and port automatically, without needing the longer
`ssh://` form at all.

## When the SSH port isn't the default (22)

If the remote server's SSH service listens on a non-standard port,
the shorthand `user@host:path` form has **no way to specify a port**.
Either use the `~/.ssh/config` approach above (recommended, since it's
reusable), or the full `ssh://` URL form, which allows a port inline:

```bash
git clone ssh://git@example.com:2222/user/repo.git
```

Note the port goes right after the hostname, before the path, same
place it would go in any URL. This is a common trip-up: people try to
jam a port into the shorthand form (`git@example.com:2222:user/repo.git`)
and it fails, since the shorthand's colon is already reserved for
separating host from path, not host from port.

## Quick comparison

| | HTTPS | SSH |
|---|---|---|
| Setup | None | Key pair required |
| Auth | Password / token | Key |
| Non-default port | `https://example.com:PORT/...` | `~/.ssh/config`, or `ssh://user@host:PORT/path` |
| Good for | Quick/one-off clones, CI | Repeated work, no repeated prompts |

## Checking or changing a clone's remote later

```bash
git remote -v                                    # see current remote URL(s)
git remote set-url origin git@example.com:user/repo.git   # switch protocol
```

Useful if you cloned over HTTPS and want to switch to SSH (or vice
versa) without re-cloning.
