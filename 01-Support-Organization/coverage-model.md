# Coverage and Shift Model

**Owner:** Product Support Manager · **Review:** Monthly and after contract changes

## Coverage statement

Three employees cannot sustainably staff three live 24×7 seats including rest, leave, training, and simultaneous incidents. Start with published business-hours staffed support and a primary/secondary on-call response arrangement for P1 only, subject to leadership approval, local labor rules, and an available resolver roster. Never advertise continuous staffing unless resourcing and signed contracts support it.

| Window | Mode | Handling |
|---|---|---|
| Published business hours | Staffed queue | Triage/progress by priority and applicable customer commitment |
| Outside hours, P1 | On-call response | Page primary; backup on missed acknowledgement; IC engages resolvers |
| Outside hours, P2–P4 | Contract/policy dependent | Follow each signed coverage schedule; do not extend P1 promise |
| Leave/training | Named backup | Manager verifies rota and handover in advance |

## P1 on-call workflow

1. Confirm trigger against the approved severity policy and create/link incident record.
2. Alert primary via approved paging tool with incident ID, impact summary, acknowledgement deadline.
3. If not acknowledged within the approved threshold, page secondary and notify Incident Commander. Any example threshold (e.g. 10 minutes) requires local approval and is not a contract.
4. IC assesses scope, engages DevOps/Engineering/Security as indicated, and sets update cadence.
5. Support maintains timeline and customer cases; only authorized responders change production.
6. Validate restoration, monitor, and complete incident review.

## Sustainability controls

Track page volume, after-hours time, missed acknowledgement, consecutive nights, leave coverage, and time-off under HR policy. Review monthly. Repeated overload, simultaneous critical events, or unmet commitments triggers staffing/scope decisions—not unlimited on-call burden. Keep contact trees private and run quarterly tabletops.

## Handover

- [ ] P1/P2 status, impact, incident lead, next action, next customer update.
- [ ] Cases nearing contractual deadlines and named owners.
- [ ] Pending evidence via secure channel only.
- [ ] Known issues, workarounds, changes, monitoring watch items.
- [ ] Incoming owner acknowledges active critical cases and timestamp/timezone.