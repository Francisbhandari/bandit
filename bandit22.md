# Who is working?

Cron jobs run as whichever user owns the crontab, not necessarily the
user who happens to be logged in when the job fires. For a personal
crontab (`crontab -e`), that's simply your own user. For
`/etc/crontab` or `/etc/cron.d/` entries, it's whatever user is named
in that extra field (often `root`).

`whoami` is a simple way to confirm this, since it reports the
**effective user of the running process**, not something read from an
environment variable that might be stale or missing:

```bash
# crontab entry:
* * * * * whoami >> /tmp/whoami.log
```

Checking `/tmp/whoami.log` a minute later tells you exactly which
user cron actually ran the job as. This is especially useful when:

- **You're debugging unexpected behavior.** A script that works when
  you run it manually may fail under cron because it's running as a
  different user with different permissions, a different `PATH`, or a
  different home directory.
- **You're auditing privilege boundaries.** If you can influence a
  script that a root-owned cron job executes, having that script run
  `whoami` (or simply observing its effects) is how you confirm it
  actually executed with root's privileges, not just that the job
  ran at all.

A related gotcha: `whoami` and `$USER` usually agree, but not always.
`$USER` is an environment variable that can be unset, stale, or
inherited oddly depending on how the process was spawned. Cron
environments are minimal and don't always set it. `whoami` asks the
kernel directly, so it's the more reliable check when you need to be
certain.

```bash
echo "USER=$USER"
whoami
```

In a cron job's minimal environment, the first may print nothing or
something unexpected, while `whoami` is dependable.
