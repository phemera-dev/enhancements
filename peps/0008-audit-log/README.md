---
pep: 0008
title: The audit log
status: draft
authors:
  - "@The127"
approvers:
  - "@phemera-dev/maintainers"
tracking-issue: https://github.com/phemera-dev/enhancements/issues/15
created: 2026-12-22
last-updated: 2026-12-22
replaces: []
superseded-by: []
---

# PEP-0008: The audit log

## Summary

phemera gets an audit log: an append-only record of who did what and when. Operators use it to detect misuse and to answer questions such as who signed in with a local password or who opened a session to a host.

The authority is the only component that creates audit events. The session-gateway and the ssh-proxy never write to the log. They call the authority to do their work, for example to obtain a target credential, and the authority derives the events from those calls and from its own actions. The authority writes each event to the log in the same transaction as the action it describes.

An event describes an action by a user or a component, not a change to a database row.

## Motivation

phemera decides who reaches production systems, so operators and auditors need a record of those decisions. Component logs can't serve as that record, because they are neither complete nor retained nor intended as evidence.

[PEP-0002](../0002-architecture/README.md), [PEP-0003](../0003-data-model/README.md) and [PEP-0005](../0005-gateway-sessions/README.md) list what the audit log must record, including every sign-in with a local password, every change to a role or binding, and the start and end of every session. [PEP-0006](../0006-authority-storage/README.md) defers the audit log to its own PEP. None of them defines how the log works. Every feature that changes access produces events, so the log must be designed before those features.

Auditable actions happen in several components. Users sign in at the authority. Sessions run through the session-gateway and the ssh-proxy. The authority runs as multiple replicas. The design must produce a single log across all of them whose content a reader can trust.

### Goals

- Only the authority creates audit events. No other component can write to the log.
- An action in the authority and its event are persisted atomically.
- No session starts without a recorded start event.
- All events share a common set of fields, so operators can filter the log and alert on it.
- No event contains a password, token or key.
- The log can move out of the authority's database later without changes to the logic that creates events.
- Tamper evidence can be added later without changing stored events.

### Non-goals

- Tamper evidence. PEP-0002 and [PEP-0004](../0004-scope-and-assumptions/README.md) state that the log is tamper-evident. This PEP doesn't define how yet. See [Unresolved questions](#unresolved-questions).
- Export to external systems such as a SIEM. PEP-0002 plans this for later.
- Recording the content of a session. Session recording gets its own PEP.
- Component logs. They are unchanged.

## Proposal

### The authority is the only source of events

The authority decides every access question, so every auditable action either happens in the authority or passes through it. The session-gateway and the ssh-proxy call the authority to redeem an admission ticket, to obtain a target credential and to report that a session has ended. The authority's logic determines from each call what happened and creates the event.

No other component creates events or writes to the log. The user, asset and target login in an event come from the authority's own data, not from a claim by another component. A component can cause an event only through a call that the authority exposes.

### Atomicity

The authority writes each event to the log in the same transaction as the action. An action and its event are therefore persisted atomically. If the event can't be written, the transaction rolls back and the action doesn't take effect. An event is in the log from the moment its action is committed.

### Sessions

- Start: the ssh-proxy can't authenticate to a target without the credential, and only the authority issues it. The authority records the session start when it issues the credential. If the event can't be persisted, the authority issues no credential and the session doesn't start.
- End: the session-gateway relays the connection between the user and the ssh-proxy. A session ends when the relay stops, either because the authority terminates it or because one side closes the connection. The session-gateway reports the end to the authority, and the authority records it. The recorded end doesn't depend on the ssh-proxy.

If the session-gateway can't reach the authority when a session ends, it buffers the report in memory and retries until the authority accepts it. If the session-gateway terminates first, the report is lost.

This assumes that the authority is deployed with multiple replicas, or can be, and is normally reachable. Short outages are handled by retrying, not by an additional mechanism.

### Guarantees

- Append-only. Events are never modified. How long they are kept is open, see [Unresolved questions](#unresolved-questions).
- Total order. The log assigns each event a position when it stores the event. Positions define a single order.
- At least once. Every committed action has an event. A call that a component retries after a failure can leave a second event for the same occurrence.

### User stories

- An operator alerts on every sign-in with a local password, because these accounts are for emergencies. Each such sign-in produces an event, and so does an attempt with a wrong password.
- An auditor asks who opened a session to a host last week. The session start events name the user, the asset and the target login. The matching end events give the time each session ended.
- An administrator assigns a role to a user. The binding and its event are committed in one transaction.
- The authority is unreachable for a minute. A user who tries to open a session during that time is refused, because the authority issues no admission ticket and no credential.

### Risks and mitigations

- No sessions while the authority is unreachable. This is intended: refusing a session is better than running one that can't be accounted for.
- Lost end reports. The session-gateway can lose an end report if it terminates at the wrong moment. In the log, such a session can't be distinguished from an active one. The leases from PEP-0005 can close this gap later. The ssh-proxy must renew each session's lease with the authority and must close a session whose lease it can't renew. When a lease expires, the authority can create the end event itself. Such an event is marked as inferred from lease expiry, and its time is the expiry time. If the reported end arrives later, the log contains both.

## Design details

### Event fields

| Field | Set by | Description |
|---|---|---|
| Event ID | authority | Unique identifier. |
| Time | authority | When the action occurred. |
| Position | log | Position in the log's order. |
| Actor | authority | Who performed the action. How an event identifies the actor is open, see [Unresolved questions](#unresolved-questions). |
| Kind | authority | The event type, one of a predefined set, for example `session.start`. |
| Outcome | authority | One of succeeded, denied or failed. |
| Details | authority | A JSON payload whose structure the kind defines. |

Event kinds are predefined, and each kind defines the JSON payload of its details. A new kind must be defined before an event of that kind can be recorded. For example, a session start has the asset and the target login, and a new binding has the role, the user and the project.

Failed attempts are not a separate kind of event. An attempt to sign in with a wrong password is a sign-in event with the outcome "denied".

### Storage

The log is initially stored in the authority's database. The log assigns the position when it stores an event.

### Changes to other PEPs

PEP-0006 stated that audit events are generated from the rows a transaction writes, and that an event holds the table, the ID and the kind of write. Under this PEP, an event describes an action and is created by the logic that performs the action. PEP-0006 is changed together with this PEP: the method that performs an action adds the audit event to its transaction, and the open question about turning a transaction's rows into events is removed.

PEP-0002 and PEP-0005 have the worker report the end of a session. Under this PEP, the session end event comes from the session-gateway's report.

## Security considerations

- Trust boundaries: the log trusts the authority and its database, as PEP-0004 assumes. It doesn't trust the session-gateway or the ssh-proxy for the content of events, because they create none. It depends on the session-gateway for the time at which a session ends.
- Privilege: events grant no access. Reading the log reveals who did what, which is personal data. PEP-0003 defines reading the audit log as a permission of an organization role.
- Credentials and secrets: events never contain a password, token, key or a digest of one. Each kind's payload is predefined, so a new field is reviewed before it can appear in the log.
- Audit: every action listed in PEP-0002, PEP-0003 and PEP-0005 produces an event, except a session end whose report is lost. An event is committed with its action or not at all. The log is append-only but not yet tamper-evident: anyone with write access to the database can modify or delete events without detection.
- Failure behavior: the design fails closed where possible. An action in the authority doesn't take effect if its event can't be persisted, and this includes issuing a target credential. The end of a session is the exception, because there is nothing left to refuse.
- Threat model: a network attacker, a compromised session-gateway and a compromised ssh-proxy can't write events, because only the authority can. A compromised ssh-proxy can't fabricate a session or attribute one to another user. A compromised ssh-proxy can reuse a stored password or key outside a recorded session, and can keep a connection to a target open after the recorded end. A compromised session-gateway can report a wrong end time for a session it relays, or no end. Someone with database access can alter the log until it is tamper-evident.

## Compatibility and upgrade

phemera has no release and no audit log, so there is nothing to migrate. The common fields and the event kinds with their payloads become a contract for every reader of the log. After the first release, changes are additive: new kinds, and new fields in existing payloads.

## Test plan

- Logic tests verify that each action creates its event.
- Database tests verify that an action and its event are committed atomically and that a failed transaction persists neither.
- Tests verify that no component other than the authority can store an event.
- Session tests verify that the authority issues no credential when the start event can't be persisted, and that the session-gateway retries an end report after a failure.
- A test per event kind verifies that its payload contains no password, token or key.

## Drawbacks

- The authority needs a call for every auditable action that another component performs. A component can't record anything by itself.
- No session starts while the authority is unreachable, which makes the authority's availability more critical.

## Alternatives

- Every component writes its own events. The ssh-proxy would report session start and end directly to the log. The log would then have to validate claims from other components, for example which user a session belongs to. With the authority as the only source, this problem doesn't arise.
- Deliver events through a transactional outbox: persist the event with the action and deliver it to the log asynchronously. This is only needed when the log is not in the authority's database. It adds delivery lag, and the log has to detect events that are delivered twice. It can be introduced if the log moves.
- Generate events from the rows a transaction writes. This needs no work per action, and no write can be forgotten. But row changes record what the database stored, and an audit log has to record who did what and whether it was allowed. The two differ in both directions. Much of what an access system has to audit changes no row: a denied request, an access decision, an attempt to sign in with a wrong password. And the same row change can come from different actions: a binding is removed by an administrator, by its expiry or with its project, and the row doesn't say which. Row-based events would also make the database schema part of the log's contract, so every migration would change what readers of the log see.

## Unresolved questions

- Tamper evidence. PEP-0002 and PEP-0004 state that the log is tamper-evident. A hash chain over the events in order of position can be added to this design. It doesn't protect against someone who can write to the database and recompute the chain, so it needs a key or an anchor outside the database. Which one, and where does the key come from?
- Should an event name the components involved, such as the session-gateway and the ssh-proxy of a session? If so, as a common field or in the details of the relevant kinds?
- How does an event identify the actor? Is the actor always a user, and what does an event hold for an action that no user performed, for example the authority removing an expired binding? Should an event store the user's name at that time next to the user's ID? An ID alone is meaningless after the user is deleted.
- Which event kinds does the first version define, and what is the payload of each? PEP-0003 and PEP-0005 list what must be recorded.
- How do users read the log, and can project administrators read their project's events? PEP-0003 defines the read permission only at the organization level.
- How long are events retained, and how does an operator configure that? PEP-0004 leaves retention to the operator.
- How is the log exported to an external system such as a SIEM? The positions give such a system a cursor to resume from.
- Must positions be gapless and match the order in which events become visible to readers? A database sequence doesn't guarantee that when several replicas store events concurrently. A hash chain and an export would both depend on it.

## Implementation history

- 2026-12-22: First draft.
