# RB-06: PBB telemetry loss

System: PBB
Keywords: boarding bridge, telemetry, switch port, flapping, CRC, cable, docking guidance

## When to use

Telemetry from one passenger boarding bridge is missing while neighbouring bridges report normally.

## Steps

1. Check the state of the switch port that serves the bridge controller. Look for flapping and CRC errors.
2. Run a cable test on the port.
3. If the cable or the port is faulty and a spare port in the same VLAN is available, plan the move to the spare port.
4. Check when the next arrival at the gate is scheduled. Without docking guidance data the gate needs a marshaller.

## Escalation

Notify the on-call network engineer. Inform apron control if the gate has an arrival within 90 minutes.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
