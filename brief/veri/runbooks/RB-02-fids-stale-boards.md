# RB-02: FIDS boards show stale data

System: FIDS
Keywords: stale boards, render, consumer lag, queue depth, out of memory, config push, batch size

## When to use

Boards in one or more halls stop updating while the flight data feed itself is healthy.

## Steps

1. Check the consumer lag and the depth of the queue fids.updates.
2. Check whether the render service for the affected hall is restarting. Look for out-of-memory errors.
3. List configuration pushes in the last two hours. A change that correlates with the first error is the first suspect.
4. Roll back the suspect configuration push, then restart the render service once.
5. Verify that the boards update and that the queue depth falls.

## Escalation

Notify the on-call application engineer if boards are stale for more than 15 minutes in any departure hall.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
