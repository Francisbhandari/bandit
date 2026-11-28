# Encrypted connections with ncat --ssl

Plain `nc` sends everything in cleartext. `ncat` (from the Nmap project)
works like netcat but adds TLS support, so the same "type and see what
comes back" workflow works on encrypted services.

## Connecting over TLS

```bash
ncat --ssl example.com 8443
```

`--ssl` performs a TLS handshake before any data is exchanged. After
that, it behaves like `nc`: stdin is sent, replies go to stdout.

```bash
echo 'hello' | ncat --ssl example.com 8443
```

## Why the port matters

A service speaks either TLS or plain text on a given port, not both.

- Plain `nc` to a TLS port: you'll see gibberish, or the connection
  drops, because the server expects a handshake.
- `ncat --ssl` to a plain-text port: the handshake fails, often with
  an SSL error or a hang.

If one fails, try the other, or check which one the service uses.

## What TLS gives you

- **Confidentiality:** traffic can't be read in transit.
- **Integrity:** tampering is detected.
- **Authentication:** the server proves its identity with a certificate
  (if you verify it, see below).

It doesn't hide that a connection happened, or who it's with.

## Certificate verification

By default, `ncat --ssl` encrypts but does **not** verify the server's
certificate, so it's protected against eavesdropping but not against
someone impersonating the server. To verify:

```bash
ncat --ssl-verify example.com 8443
ncat --ssl-verify --ssl-trustfile ca.pem example.com 8443
```

Self-signed certificates (common in labs and internal tools) fail
verification unless you supply the certificate as a trusted file.

## Listening with TLS

```bash
ncat -l --ssl 8443                                  # temporary cert
ncat -l --ssl --ssl-cert cert.pem --ssl-key key.pem 8443
```

Without a cert and key, ncat generates a temporary one, which is fine
for testing but won't be trusted by clients.

## Alternative: openssl s_client

```bash
openssl s_client -connect example.com:8443
```

Also shows certificate details, protocol version, and cipher, so it's
better for diagnosing TLS problems.

## Notes

- `ncat` flags differ from OpenBSD `nc`. Check `man ncat`.
- If a connection hangs after sending, the server may be waiting for a
  newline, or may not close the connection. Try `-w` for a timeout.
- Unverified TLS is still better than plain text, but don't treat it as
  proof you're talking to the right server.
