# Netcat (nc)

`nc` reads and writes data over network connections. It's often
called the "Swiss Army knife" of networking because it works with raw
TCP and UDP, with no protocol layered on top. You type, it sends
exactly those bytes, and whatever comes back is printed.

## Connecting to a service

```bash
nc example.com 80
```

Anything you type is sent to port 80, and the server's replies appear
in your terminal. Try speaking HTTP by hand:

```
GET / HTTP/1.0

```

(finish with a blank line). This is a good way to see what protocols
look like underneath.

## Piping data in and out

`nc` reads stdin and writes stdout, so it combines with other tools:

```bash
echo 'hello' | nc localhost 5000      # send one line
nc localhost 5000 < input.txt         # send a file
nc localhost 5000 > reply.txt         # save the response
```

## Listening (acting as the server)

```bash
nc -l 5000          # OpenBSD nc
nc -l -p 5000       # traditional nc
```

Then from another terminal, `nc localhost 5000` connects to it. This
is handy for testing: you can see exactly what a client sends.

## Port scanning and checks

```bash
nc -zv example.com 22          # is the port open? (-z: no data, -v: verbose)
nc -zv example.com 20-100      # scan a range
```

Useful for quick checks, but `nmap` is the proper tool for scanning.

## Useful flags

| Flag | Meaning |
|---|---|
| `-l` | listen for incoming connections |
| `-v` | verbose output |
| `-z` | scan without sending data |
| `-u` | use UDP instead of TCP |
| `-w N` | timeout after N seconds |
| `-N` | close the connection on end of input (OpenBSD) |

## Versions differ

There are several implementations (OpenBSD `nc`, traditional `nc`,
`ncat` from Nmap), and their flags are not identical. Check
`man nc`, and don't assume a command copied from the internet will
behave the same on your system.

## Security notes

- Netcat is unencrypted. Anything sent is readable on the network.
  Use `ncat --ssl` or `openssl s_client` when you need TLS.
- Never expose a listening `nc` on a public interface.
- Because it can move data and pipe into other commands, it's a
  common tool for attackers and administrators alike, and
  firewalls and defenders watch for it.
