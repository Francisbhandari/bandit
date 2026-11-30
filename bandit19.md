# Setuid, setgid, and sticky bit

Every file on Linux has permissions, visible with `ls -l`:

```
-rwxrwxrwx
```

That's 1 file-type character followed by 9 permission characters (3
sets of 3).

**Type** (first character): `-` regular file, `d` directory, `l`
symlink, `p` named pipe, `s` socket, `c`/`b` device files.

**The remaining 9** are grouped into three sets of three: owner,
group, others. Each set is `r` (read), `w` (write), `x` (execute).
A `-` means that permission isn't granted.

```
-rwxr-xr--
 ↑  ↑  ↑  ↑
 |  |  |  others: r-- (read only)
 |  |  group: r-x (read, execute)
 |  owner: rwx (read, write, execute)
 type: regular file
```

## Special bits

The execute position in each set can hold a special bit instead of
(or alongside) `x`. These only have meaning on executable files.

**Setuid** — owner's `x` becomes `s` or `S`:
```
-rwsr-xr-x
```
When the file is run, the process starts with the **owner's** UID,
not the UID of whoever ran it. Classic example: `/usr/bin/passwd` is
owned by root and has setuid set, so any user can run it, and it
briefly runs as root to edit `/etc/shadow`.

**Setgid** — group's `x` becomes `s` or `S`:
```
-rwxr-sr-x
```
The process runs with the file's **group**. On a directory, it means
new files created inside inherit that directory's group.

**Sticky bit** — others' `x` becomes `t` or `T`, used on directories:
```
drwxrwxrwt
```
Without it, anyone with write access to a directory can delete or
rename *any* file inside it, even ones they don't own. With it set,
only the file's owner (or root) can delete or rename it. `/tmp` is
the standard example: world-writable, but users can't delete each
other's files.

### Capital vs lowercase: a detail that matters

| Shown as | Means |
|---|---|
| lowercase `s` / `t` | special bit set, AND execute bit also set |
| uppercase `S` / `T` | special bit set, but execute bit NOT set |

Uppercase usually signals a misconfiguration: setuid without execute
permission does nothing useful, since the file can't be run in the
first place.

## Numeric notation

Permissions are also written as octal digits: `r=4, w=2, x=1` per
set. The special bits get a fourth, leading digit: `setuid=4,
setgid=2, sticky=1`.

```bash
chmod 4755 program    # setuid + rwxr-xr-x
chmod 2755 program    # setgid + rwxr-xr-x
chmod 1777 /some/dir  # sticky + rwxrwxrwx
```

## Why this matters

Setuid binaries are a classic privilege escalation target: if an
executable is setuid-root and has a flaw (or does something
exploitable, like running another program without a full path), a
regular user may be able to gain root through it. Finding all setuid
binaries on a system is a standard first step in a security review:

```bash
find / -perm -4000 -type f 2>/dev/null
```

`-perm -4000` matches files with the setuid bit set, regardless of
the other permission bits.
