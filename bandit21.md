# You will work when I tell you to

`cron` runs commands automatically on a schedule, without you needing
to be logged in or keep a terminal open.

## The crontab

Each user has their own crontab (cron table), a list of scheduled
jobs. Edit it with:

```bash
crontab -e      # edit your own crontab
crontab -l      # list your current jobs
crontab -r      # remove your crontab entirely (careful)
```

## Syntax

Each line is one job:

```
minute hour day-of-month month day-of-week   command
```

Each field accepts a number, a range, a list, a step, or `*` for
"every":

```
0 3 * * *      /path/to/backup.sh       # every day at 3:00 AM
*/15 * * * *   /path/to/check.sh         # every 15 minutes
0 9 * * 1-5    /path/to/standup.sh       # 9 AM, weekdays only
0 0 1 * *      /path/to/monthly.sh       # midnight on the 1st of each month
```

| Field | Range |
|---|---|
| minute | 0-59 |
| hour | 0-23 |
| day of month | 1-31 |
| month | 1-12 |
| day of week | 0-6 (0 = Sunday) |

`*/15` means "every 15 units", `1-5` means a range, `1,3,5` means a
list.

## System-wide cron

Besides per-user crontabs, the system has its own locations:

```
/etc/crontab
/etc/cron.d/
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

`/etc/crontab` and files in `/etc/cron.d/` include an extra field
specifying *which user* the job runs as, since they aren't tied to a
single user's crontab:

```
0 3 * * *   root   /path/to/backup.sh
```

The `cron.hourly` / `cron.daily` / etc. directories just contain
scripts; cron runs everything inside them on that schedule, no crontab
syntax needed.

## Logs and debugging

Cron jobs run with a minimal environment: no interactive shell config,
often a bare `PATH`, no terminal. A script that works fine when you
run it manually can fail silently under cron because it assumed
something from your shell environment that isn't there.

Good habits:

```bash
* * * * * /path/to/script.sh >> /var/log/myscript.log 2>&1
```

Redirect both stdout and stderr to a log file, otherwise cron emails
the output to the user (if mail is configured) or it vanishes.

Check system cron activity:

```bash
grep CRON /var/log/syslog        # Debian/Ubuntu
journalctl -u cron               # systemd-based systems
```

## Why this matters for security

- **Permissions on scripts cron runs matter a lot.** If a cron job run
  by root executes a script that a regular user can write to, that
  user can get code to run as root on the next scheduled run. This is
  a classic privilege escalation path.
- **Wildcards in cron scripts are dangerous.** A script like
  `tar -czf backup.tar.gz *` run in a directory an attacker can write
  to can be abused (crafted filenames starting with `-` can be
  interpreted as options to `tar`, similar to the filename issues we
  covered earlier).
- **Auditing cron is standard practice.** Check what's scheduled, as
  which user, and whether the files involved are writable by someone
  who shouldn't be able to influence them:

```bash
for user in $(cut -f1 -d: /etc/passwd); do
    crontab -u "$user" -l 2>/dev/null && echo "^ $user"
done
```

## Related: `at`

For a one-time scheduled job instead of a recurring one:

```bash
echo "/path/to/script.sh" | at 15:30
atq                               # list pending jobs
atrm JOBID                        # cancel one
```
