# If you shoot 1000 times, one is bound to hit the target

This is the philosophy I sometimes go with. Say I have a lot of ports
and no clue which one is right, or even whether the service speaks
plaintext or TLS. What to do?

Two stages: automate the elimination first, then apply judgment to
whatever's left.

## Stage 1: filter out the obvious misses

Ports that aren't listening throw a connection error. Loop over both
tools, checking whether each one actually succeeded rather than just
letting output print to the terminal:

```bash
for port in $(seq START END); do
    if nc -zv -w 2 example.com "$port" 2>/dev/null; then
        echo "nc: port $port is open"
    fi
    if echo "" | timeout 2 ncat --ssl example.com "$port" 2>/dev/null | grep -q .; then
        echo "ncat --ssl: port $port responded"
    fi
done
```

This doesn't tell you the answer, but it narrows a large range down
to a short list of ports that didn't immediately error out.

## Stage 2: manual inspection of what's left

Whatever remains, check by hand with both tools, since you still don't
know if it's plaintext or TLS. Sending a blank line first (as stage 1
does) can help, since some services wait for input before responding:

```bash
echo "" | nc example.com 1234
echo "" | ncat --ssl example.com 1234
```

See what each one actually returns, or whether it hangs.

## Is this a good approach?

Yes, with the caveat that it's a blunt instrument, best used when you
have no information to narrow the search otherwise:

- **It's not pure guessing.** You're filtering out certain failures
  (errors) before applying effort where it might pay off.
- **It scales badly.** It's fine for tens of ports, painful for
  thousands.
- **The manual step is where judgment lives.** Automation gets you to
  a short list, but a human still has to recognize the right answer
  when it appears, since "no error" doesn't always mean "correct".
- **Narrow the range first if you can.** Any clue that rules out part
  of the search space (a hint about the port count, a service name,
  documentation) saves real time.

## Well, all in all, how far could this approach take you?

Not very far on a large search space. You need a better tool.
`nmap` wins because it automates exactly the two things stage 1 and
stage 2 were doing by hand, but far faster and more precisely:

```bash
nmap -p- --open -T4 example.com      # find open ports in one pass
nmap -p PORTS -sV example.com        # identify the protocol on each
```

`-sV` performs service/version detection: it connects to each open
port, sends probes, and often reports directly whether a port is
plaintext or TLS-wrapped (e.g. `ssl/http`), removing the need to test
each one by hand with both `nc` and `ncat`.

## Takeaway

When you don't know where the answer is, don't manually check
everything, and don't blindly loop forever either. Automate the
elimination, apply judgment to the short list that's left, and once a
purpose-built tool exists for the job, prefer it over a hand-rolled
loop.

## Flag glossary

**`nc`**

| Flag | Meaning |
|---|---|
| `-z` | scan only, don't send data |
| `-v` | verbose output |
| `-w N` | give up after N seconds |

**`ncat`**

| Flag | Meaning |
|---|---|
| `--ssl` | wrap the connection in TLS |
| `-w N` | give up after N seconds |

**`nmap`**

| Flag | Meaning |
|---|---|
| `-p PORTS` | which port(s) to scan, e.g. `-p 1-1000` or `-p 22,80,443` |
| `-p-` | scan all 65535 ports |
| `--open` | show only ports found open |
| `-sV` | detect service and version on open ports |
| `-T4` | faster timing template (0 slowest/stealthiest, 5 fastest) |
| `--script ssl-enum-ciphers` | run a script that probes TLS specifically |

**Shell / general**

| Flag | Meaning |
|---|---|
| `seq START END` | generate a sequence of numbers |
| `2>/dev/null` | discard stderr (error messages) |
| `2>&1` | merge stderr into stdout |
| `$(...)` | capture a command's output into a variable |
| `timeout N cmd` | kill `cmd` if it runs longer than N seconds |
| `grep -q .` | silently check whether any (non-empty) output exists |
