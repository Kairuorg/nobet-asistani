# RB-05: AODB batch job blocked by a lock

System: AODB
Keywords: batch, import, lock wait, blocking session, connection pool, transaction, latency

## When to use

A nightly batch job does not finish and reports lock wait timeouts.

## Steps

1. Identify the blocking session from the lock wait messages.
2. Check how long the blocking session has been idle in its transaction and which application owns it.
3. Pause the batch job so that it stops retrying.
4. Do not terminate database sessions without approval from the database administrator.
5. After the blocking transaction ends, resume the batch job and watch the connection pool.

## Escalation

Notify the on-call database administrator if the connection pool is exhausted or the API latency is degraded.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
