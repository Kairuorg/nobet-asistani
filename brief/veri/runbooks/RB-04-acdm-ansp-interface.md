# RB-04: A-CDM messages not reaching the ANSP

System: A-CDM
Keywords: TOBT, ANSP, TLS, certificate, expired, handshake, interface, queue

## When to use

TOBT or other A-CDM messages are queued and the ANSP reports missing updates.

## Steps

1. Read the first interface error. A TLS handshake error points to certificates, a timeout points to the network.
2. Check the validity dates of the active client certificate.
3. If the active certificate has expired and a valid backup certificate is present, prepare the switch to the backup slot.
4. After the interface is restored, replay the queued messages in order.
5. Inform the ANSP duty officer of the gap and of the replay.

## Escalation

This is a safety-relevant interface. Notify the on-call integration engineer immediately. Activating a certificate requires the on-call engineer.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
