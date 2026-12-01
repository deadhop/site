---
title: Security
description: What deadhop relay protects, what it can see, what it trusts, and what it deliberately leaves to the deadhop service and to TLS.
---

# Security

## What the relay sees

ContextVM messages to deadhop are end-to-end encrypted (deadhop requires encryption; NIP-44, usually inside a NIP-59 gift wrap). The relay sees:

- the recipient of each message (its `p` tag);
- when it was sent, and how big it is;
- the address it came from;
- for a plain ContextVM message, the sender's key. For a gift wrap, the sender's key is a random key used once.

It never sees the content. The status page shows only totals. The operator page also shows the whitelisted keys and their message counts.

Other clients of the relay see less. Every message, request or reply, is delivered only to a connection that proved the key it is addressed to (NIP-42 AUTH), so nobody can subscribe to a service's key or a client's key and watch when its messages arrive or how big they are. Only announcements and the relay health check go to anyone who asks.

The relay's operator still sees everything in the list above. Running the relay yourself makes that operator you. Reaching it over Tor or I2P (see [Tor, I2P and FIPS](./networks.md)) keeps the IP addresses of the service and of the clients that connect that way from it as well.

## What it trusts

- **The whitelist.** Messages signed by a listed key, or sent on a connection that proved a listed key with NIP-42 AUTH, are trusted as the service's own.
- **The proxies you list** in `DEADHOP_RELAY_TRUSTED_PROXIES`, for clients' addresses: only the last `X-Forwarded-For` entry, which the proxy itself added.

An AUTH must name this relay, answer this connection's challenge, and be within 10 minutes of the relay's clock. "This relay" means one of `DEADHOP_RELAY_PUBLIC_URLS` when they are set. Only without them does the relay accept the host the client dialled: that name is the client's to choose, so another relay the service uses could otherwise pass this relay's challenge to the service and replay its answer here. Any key may authenticate, as NIP-42 expects. A key that is not whitelisted earns only the right to read the messages addressed to it; only a whitelisted key may write as the service.

## What it does not do

- **It does not replace deadhop's own checks.** Proof of work on invoices, rate limits per key, replay protection and operator permissions all live in the service. The relay passes a valid request through whether or not the service will accept it.
- **It does not terminate TLS.** Run it behind Caddy, nginx, Traefik or HAProxy. Plain `ws://` is fine on loopback and inside Tor, I2P or FIPS, which encrypt the path themselves.
- **The operator page has no sign-in.** It listens on loopback by default (`127.0.0.1:7448`). Do not publish it.
- **It keeps no persistent gift wraps for its keys.** Persistent gift wraps (kind 1059) from a whitelisted key, to one, or on a connection authenticated as one are refused with `blocked:` (`send kind 21059`). Relays keep persistent gift wraps, and NIP-44 has no forward secrecy, so a kept copy could be decrypted if a key ever leaked. Ephemeral ones (21059) are held for at most `HOLD_SECS`.
- **It keeps nothing across restarts.** Everything held in memory is gone after a restart. deadhop does not depend on stored messages: each request is answered while the client waits for it.

## Public mode

With `DEADHOP_RELAY_PUBLIC=on`, the relay carries ContextVM traffic for every key, not only whitelisted ones: messages between any two keys (kinds 25910, 1059 and 21059) and any key's announcements. It is still a ContextVM relay: other kinds are refused as before.

- **Keys that are not whitelisted run at public limits.** Their events count against the sender address's `PUBLIC_EVENTS_PER_MIN` and `MIN_POW`, are capped at `OPEN_MAX_EVENT_BYTES`, and must be at most `MAX_EVENT_AGE_SECS` old. A busy service behind a single address can reach the per-address limit: whitelist it, or raise the limit.
- **Their messages reach only their recipient,** as whitelisted keys' do: a message is delivered only to a connection that proved (NIP-42 AUTH) one of its `p` keys. Their announcements are public. Gift-wrapped content is end-to-end encrypted either way.
- **They may still use persistent gift wraps** (kind 1059) between themselves, kept for `STORE_TTL_SECS`. A persistent gift wrap to or from a whitelisted key is refused in public mode too.
- **Their traffic has its own store budget,** `OPEN_STORE_MAX_EVENTS`, announcements included. A flood of minted keys pushes out only other open events, never what whitelisted keys wrote or the requests waiting for them.
- **Authenticating as a key that is not whitelisted earns only reading:** the messages addressed to that key. No larger queue, no unlimited history, no reserved connection.

A whitelist is optional in public mode. Without one, the reserved connections are of no use to anyone, and every connection over the limits is closed after `AUTH_GRACE_SECS`.

## The health-check exception

deadhop's dashboard checks each relay by sending a test event from one random key to another and watching for it. Neither key is whitelisted. To keep that check meaningful, the relay accepts exactly that event: kind 25910 with the check's fixed text and a single `p` tag. It counts against the sender's per-address budget, then against `PROBES_PER_MIN` (30) across all addresses, and is never stored. Many addresses together can still use up the 30 a minute; the dashboard then shows this relay as rate-limiting, while the service itself is unaffected. Set `DEADHOP_RELAY_ALLOW_PROBE=false` to refuse it; the dashboard will then show this relay as not forwarding events, even though the service works.
