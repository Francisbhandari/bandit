# Base64

Base64 converts binary data (bits) into a set of 64 characters that can
safely travel as text. The characters are `A-Z`, `a-z`, `0-9`, `+`
and `/`, with `=` used as padding.

## How it works

It takes 3 bytes (24 bits) at a time, splits them into four 6-bit
groups, and maps each group to one of the 64 characters. Three bytes
become four characters, so the output is about 33% larger. If the
input doesn't divide evenly into 3-byte chunks, `=` pads the end.

## Why it exists

Many systems (email, JSON, URLs, HTML attributes) are built for text
and can corrupt raw bytes. Base64 lets you embed things like images or
keys in them.

## On the command line

```bash
echo -n 'Hello' | base64        # SGVsbG8=
echo 'SGVsbG8=' | base64 -d     # Hello
```

- Use `echo -n`, otherwise the trailing newline gets encoded too.
- GNU `base64` wraps output at 76 characters; `-w 0` turns that off.
- Spotting it: only those 64 characters, often ending in `=` or `==`,
  and the length is a multiple of 4.

## Encoding is not encryption

Base64 has no key and no secrecy. Anyone can decode it in one
command. Never treat base64-encoded passwords or tokens as protected.
Attackers and analysts both check for it routinely, and sensitive data
often hides in plain sight this way.

## Variant

base64url replaces `+` and `/` with `-` and `_` so the output is safe
inside URLs and filenames (used in JWTs).
