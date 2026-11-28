# Hexdumps, Archives and Compression

`xxd`, `gzip`, `bzip2`, `tar`

## Archive vs compression

- **Archive** (`tar`): bundles many files and directories into one file,
  keeping paths and permissions. It doesn't make anything smaller.
- **Compression** (`gzip`, `bzip2`): shrinks a single file or stream.
- Combined: `.tar.gz` / `.tgz`, `.tar.bz2`.

## Hex dumps with xxd

A hex dump shows bytes as hexadecimal, with offsets and an ASCII
column. Useful for inspecting binary files and magic bytes.

```bash
echo 'Hi there' | xxd
# 00000000: 4869 2074 6865 7265 0a                   Hi there.
echo 'Hi there' | xxd | xxd -r    # back to the original bytes
```

`xxd -r` reverses a dump, so you can edit the hex and rebuild the
file. `xxd -p` gives plain hex with no offsets.

## gzip

```bash
gzip notes.txt          # creates notes.txt.gz, removes the original
gzip -k notes.txt       # keep the original
gzip -d notes.txt.gz    # decompress (same as gunzip)
```

## bzip2

```bash
bzip2 notes.txt         # creates notes.txt.bz2
bzip2 -d notes.txt.bz2  # decompress (same as bunzip2)
```

Usually smaller output than gzip but slower.

## tar

```bash
tar -cf docs.tar docs/       # create
tar -tf docs.tar             # list contents without extracting
tar -xf docs.tar             # extract
tar -xf docs.tar -C /tmp/out # extract into a directory
tar -czf docs.tar.gz docs/   # create with gzip
tar -cjf docs.tar.bz2 docs/  # create with bzip2
```

Modern `tar` detects the compression itself when extracting, so
`tar -xf` is usually enough.

## Don't trust extensions

Names are only labels. To find out what a file really is:

```bash
file mystery
xxd mystery | head -1
```

Magic bytes: gzip `1f 8b`, bzip2 `BZh`, ZIP `PK`, tar has `ustar` at
offset 257.

## Notes

- Compression is not encryption.
- Never extract untrusted archives blindly: paths like `../../` can
  write outside the target directory.
