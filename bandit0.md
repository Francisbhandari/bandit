# Shhh! ssh is here

This one is very simple. I just have to use SSH to log in to a remote server.

Let's talk about what a server is. A server is a machine or a piece of software that hosts a service. If it's connected to the internet, it must have an IP address, which is how hosts are addressed on the internet. So our server has an IP address, and we'll use that to connect to it. But alas, we aren't given anything that resembles an IP address. We're given a name and told that it's the server. How do we make sense of that?

It makes sense once we know about DNS. DNS is the system that translates domain names into IP addresses. When we try to log in using a domain name, our machine asks a DNS resolver (usually run by our ISP or a public provider) to look up the matching IP address, and the resolver may query other DNS servers to find it. Once we have the IP address, the connection can be made.

Another thing to note is that TCP and UDP use port numbers to direct traffic to the right service on a host. Ports aren't physical, they're logical. Port 22 is the default for SSH, so if we run `ssh user@host`, the client assumes port 22. But this server listens on a non-default port, so we have to tell the client explicitly using the `-p` flag.

The general form looks like this (with made-up values):

    ssh alice@example.com -p 2222

On the first connection, SSH shows the server's host key fingerprint and asks us to confirm it. It's then saved in `~/.ssh/known_hosts`. If the key ever changes, SSH warns us, which could mean the server was rebuilt or that someone is intercepting the connection.


## Key-based authentication

Passwords can be guessed, phished, or reused. SSH keys are a stronger
alternative based on public-key cryptography.

- **Private key:** stays secret on your machine. It proves who you are.
- **Public key:** safe to share. The server stores it and uses it to
  verify that you hold the matching private key.

Your private key is never sent over the network. The server sends a
challenge, your client signs it with the private key, and the server
checks the signature against your public key.

### Creating a key pair

```bash
ssh-keygen -t ed25519 -C "alice@laptop"
```

This creates `~/.ssh/id_ed25519` (private) and `~/.ssh/id_ed25519.pub`
(public). Set a passphrase so a stolen key file isn't enough on its own.

### Installing the public key on a server

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@example.com
```

This appends your public key to `~/.ssh/authorized_keys` on the server.

### Logging in with a specific key

```bash
ssh -i ~/.ssh/id_ed25519 alice@example.com -p 2222
```

`-i` selects the private key (the "identity file"). Without it, SSH
tries default key locations and any keys loaded in an agent.

### Permissions matter

SSH refuses to use a private key that other users can read:

```
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for 'key' are too open.
```

Fix it with:

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh
```

### Conveniences

- **ssh-agent** holds decrypted keys in memory so you type the
  passphrase once: `eval "$(ssh-agent)"` then `ssh-add`.
- **`~/.ssh/config`** saves per-host settings:

  ```
  Host myserver
      HostName example.com
      User alice
      Port 2222
      IdentityFile ~/.ssh/id_ed25519
  ```

  Then `ssh myserver` is enough.

### Security notes

- Never share, email, or commit a private key. If one leaks, treat it
  as compromised: remove it from `authorized_keys` and generate a new
  one.
- Use one key per device so you can revoke access individually.
- Prefer Ed25519 (or RSA of 3072 bits or more). Avoid old DSA keys.
- Once keys work, administrators often disable password login with
  `PasswordAuthentication no` in `sshd_config`.
