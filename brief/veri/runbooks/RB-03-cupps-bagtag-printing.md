# RB-03: CUPPS bag tag printing failure

System: CUPPS
Keywords: bag tag, printer, driver, firmware, print service, crash loop, check-in island

## When to use

Bag tags cannot be printed on one check-in island while other islands work.

## Steps

1. Check whether the print service of the island is in a crash loop and read its first error.
2. List package deployments on the island in the last two hours, especially printer drivers.
3. Compare the driver version with a healthy island.
4. If a driver update correlates with the failure, roll back to the previous driver package.
5. Until printing is restored, move affected flights to a healthy island or use manual tags.

## Escalation

Notify the on-call workplace engineer before rolling back a package on production workstations.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
