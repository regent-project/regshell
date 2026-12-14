# Release v0.4.0

## What's Changed

- Updated to regent-sdk v0.31.1 (from v0.27.0). In that version a desired
  state holds attributes and **actions**, and `Command` is an action.
- Fix: `lineinfile` removing a line from the middle of a file no longer
  reports a failure although the line was deleted.
- The `command` module builds an action that runs every time it is typed,
  as in ansible-console: `command cmd="uptime"`.
- New `exec` module for a command guarded by a check (regent-sdk's `Exec`
  attribute): `exec cmd="/opt/app/migrate" creates=/opt/app/.migrated`, or
  `unless="<command that succeeds when done>"`. It runs only when the guard
  says the work is not done.
- After a `command`, each host shows `ran` or `failed`.
