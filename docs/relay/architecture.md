---
title: How it works
description: The write and read rules of deadhop relay, how events fan out to subscribers, what it keeps in memory, and why nothing accepted is dropped.
---

# How it works

## Who may write what

Every `EVENT` is judged in order of cost. The cheap checks come first, so junk is refused before it costs a Schnorr signature check.

1. **Time.** More than 15 minutes in the future is refused.
2. **Announcements** (kinds 0, 10002, 11316–11320): only from a whitelisted key, or, in public mode, from any key at public limits (step 8).
3. **Other kinds:** only ContextVM messages (25910) and gift wraps (1059, 21059). Anything else is `blocked:`.
4. **Persistent gift wraps** (1059) from a whitelisted key, on a connection authenticated as one, or addressed to one: refused with `blocked:`, asking for kind 21059. Relays keep persistent gift wraps, and NIP-44 has no forward secrecy, so a kept copy could be decrypted if a key ever leaked. deadhop sends only ephemeral gift wraps (21059).
5. **From a whitelisted key**, or on a connection that authenticated as one (NIP-42): accepted. This is how replies get through: a gift-wrapped reply is signed by a random key, so the relay can only know it comes from the service by the connection it arrives on.
6. **To a whitelisted key** (a `p` tag): a request. It must be at most 32 KiB and at most 10 minutes old, fit within the sender's address budget, and carry proof of work if you require it (NIP-13). If the service's connection is backed up (its queue more than half full), the request is refused with `rate-limited:`; it is not accepted and then lost. `@deadhop/client` reports such a refusal as the service not being reachable, and the customer or dashboard can try again.
7. **deadhop's relay health check** (a fixed text to one random key): accepted within its own small budget, so the dashboard's relay check works. It is never stored.
8. **Public mode** (`DEADHOP_RELAY_PUBLIC=on`): anything else is accepted if it is at most `OPEN_MAX_EVENT_BYTES` (128 KiB) and 10 minutes old, fits within the sender's address budget, and carries any proof of work you require. Persistent gift wraps (1059) are allowed here, between keys that are not whitelisted. A message is read only by its recipient (below); an announcement, by anyone.
9. **Otherwise** it is refused: `auth-required:` without AUTH, `restricted:` with AUTH as a key that is not whitelisted.

Then duplicates are answered `duplicate:` (and not sent again), and the id and signature are checked.

## Who may read what

- Every filter must name `#p` or `authors`. There is no firehose.
- Every ContextVM message and gift wrap (kinds 25910, 1059 and 21059), request or reply, is delivered **only to connections that proved one of its `p` keys** with NIP-42 AUTH. A request reaches only the service it is addressed to, and a reply only the client it is addressed to.
- Any key may authenticate. A key that is not whitelisted earns only this: it may read the messages addressed to it. It cannot write as a whitelisted key, and gets none of a whitelisted key's privileges: no larger queue, no full history, no reserved connection.
- A subscription that could read gift wraps addressed to a key the connection has not proved, or that names a whitelisted key's `#p` without its AUTH, waits up to `AUTH_GRACE_SECS` (5 s) for AUTH. Without it, it is closed with `auth-required: reading messages to a key needs AUTH as that key`. Events that arrive meanwhile are held (ephemeral ones for `HOLD_SECS`) and delivered when the AUTH comes. deadhop's service and clients authenticate as soon as they are challenged, so in practice they never wait.
- Announcements, and the relay health check, go to any matching subscription.

So the costly path, one message copied to many readers, does not exist: a message has exactly one kind of reader, its recipient.

## Fan-out

Subscriptions are indexed by the keys they name. An event visits only the subscriptions of its author and its recipients, however many connections are open.

Each connection has a writer task and an outgoing queue measured in bytes: 1 MiB for ordinary connections, 64 MiB for connections authenticated as a whitelisted key. Fan-out never waits on a socket. An ordinary connection that stops reading and fills its queue is closed, and nobody else slows down. A whitelisted connection is never closed for that; writers to it are refused well before its queue is full.

Short-lived socket errors (the kernel out of buffers, a write that would block) are retried for up to 2 seconds. If a socket fails for good, the whole connection is closed, so the client reconnects instead of staying attached to a writer that is gone.

## What it keeps

Everything lives in memory. Nothing is written to disk.

| What | How long |
| --- | --- |
| Persistent gift wraps (1059), public mode only, between keys that are not whitelisted | `DEADHOP_RELAY_STORE_TTL_SECS` (1 hour) |
| Ephemeral messages (25910, 21059) | `DEADHOP_RELAY_HOLD_SECS` (30 s), so a reconnecting service still gets them; a connection authenticated as the recipient, when that is a whitelisted key, gets all of them back, not only the newest `MAX_LIMIT` |
| Announcements | the latest per key and kind, until replaced |
| Event ids | the last 200,000, to answer duplicates |

Writes from anyone and writes from whitelisted keys have separate budgets (`PUBLIC_STORE_MAX_EVENTS`, 1,000; `STORE_MAX_EVENTS`, 20,000), so a flood of requests can never push out a reply. In public mode, traffic between keys that are not whitelisted has a third budget (`OPEN_STORE_MAX_EVENTS`, 5,000), announcements included, so it can push out neither. The first is also the bound on what can be held for an absent service: if more than 1,000 requests arrive while it is away, the oldest are gone when it returns.

## Why nothing accepted is dropped

"Dropped" here means: the relay answered `OK true`, and a live subscription that may read the event never received it.

- An event is stored before it fans out, and a subscription is registered before it reads the store. Whatever the timing, a new subscription sees the event at least once.
- Fan-out queues without waiting, and whitelisted connections have room for 64 MiB of backlog.
- When the service cannot keep up, new requests to it are refused (`rate-limited:`), not accepted and lost. A refused request is the client's to retry; an accepted one is the relay's to deliver.
- If a connection's socket fails, the connection is closed. Its client reconnects and finds the messages held for it.
- The only way left to lose a delivery is an ordinary reader that stops reading until its queue overflows. That connection is closed, and the event is counted on the status pages as **Dropped**. In every benchmark run that count stayed at 0.
