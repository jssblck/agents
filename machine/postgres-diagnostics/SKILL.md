---
name: postgres-diagnostics
description: "Diagnose a live PostgreSQL database with the read-only pgbot CLI: slow queries, load, locks and waits, missing or unused indexes, disk use, bloat, vacuum and wraparound, replication slots, and server configuration."
---

# PostgreSQL diagnostics

`pgbot` reads statistics views and reports findings worst-first. Start with:

```sh
umask 077; report=$(mktemp -t pgbot)
pgbot inspect --json --no-store > "$report"
```

Exit 0 is clean, 1 is warnings, 2 is critical findings, 3 is a failed run. Then
follow the finding: `queries`, `tables`, `indexes`, `vacuum`, `activity`, `waits`,
`tune`, and `why --duration 10s` for "why is it slow right now". Flags differ by
command, so check `--help`.

## Connection

Confirm the host, database, and role before a live read. Use a role with
`pg_monitor` and no write grants. Supply `DATABASE_URL` through the project's
secret wrapper or a libpq service file (`DATABASE_URL='service=NAME'`), and leave
the connection argument off: arguments show up in process listings. Keep the
password in a password file rather than in the URL. A missing extension or
permission means that section is unavailable; it isn't a reason to widen the
role's grants.

## Reports are sensitive

pgbot's docs call its output free of personal data. It isn't: server settings such
as `archive_command` and `primary_conninfo` pass through unscrubbed and can hold
credentials, and table, column, and role names are always included. Versions before
0.9.0 also leave SQL comments in. Read the fields you need from the file, redact
before showing anything, and delete it after. Avoid `--raw-query-text`, and review
`logs` output before quoting it. Keep `--no-store` unless you need history for
`diff`.

`pgbot ask` and `pgbot explain` send the report to an outside model, and skip the
confirmation when there's no terminal. Run them only when Jess asks for them.

## Reading the results

- Counters are measurements. Findings, planner costs, and `advise` are estimates.
- Order by risk before size: wraparound, a replication slot holding WAL, or a
  filling disk come before a slow query, and a slow query usually comes before
  reclaiming an unused index.
- Index scan counts are per node and reset with statistics. Check replicas and the
  stats window before calling an index unused.
- `EXPLAIN` is safe. `EXPLAIN ANALYZE` runs the statement, so don't point it at a
  production write or an expensive query.
- Ship a fix as a migration through the project's normal process, not by hand
  against production.
