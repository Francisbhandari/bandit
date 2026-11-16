# Shhh! ssh is here

This one is very simple. I just have to use SSH to log in to a remote server.

Let's talk about what a server is. A server is a machine or a piece of software that hosts a service. If it's connected to the internet, it must have an IP address, which is how hosts are addressed on the internet. So our server has an IP address, and we'll use that to connect to it. But alas, we aren't given anything that resembles an IP address. We're given a name and told that it's the server. How do we make sense of that?

It makes sense once we know about DNS. DNS is the system that translates domain names into IP addresses. When we try to log in using a domain name, our machine asks a DNS resolver (usually run by our ISP or a public provider) to look up the matching IP address, and the resolver may query other DNS servers to find it. Once we have the IP address, the connection can be made.

Another thing to note is that TCP and UDP use port numbers to direct traffic to the right service on a host. Ports aren't physical, they're logical. Port 22 is the default for SSH, so if we run `ssh user@host`, the client assumes port 22. But this server listens on a non-default port, so we have to tell the client explicitly using the `-p` flag.

The general form looks like this (with made-up values):

    ssh alice@example.com -p 2222

On the first connection, SSH shows the server's host key fingerprint and asks us to confirm it. It's then saved in `~/.ssh/known_hosts`. If the key ever changes, SSH warns us, which could mean the server was rebuilt or that someone is intercepting the connection.
