---
title: Flood resistance
description: How deadhop relay keeps serving its whitelisted keys under floods of connections, junk, spam requests and slow readers, and the limits you can tune.
---

# Flood resistance

A relay that serves one service has one job under attack: keep the service's own traffic moving. Each defence below costs an attacker more than it costs the relay, and none of them touches a connection that authenticated as a whitelisted key.

## At the door

| Defence | Default | Setting |
| --- | --- | --- |
| Request head size | 8 KiB | fixed |
| Time to send the request head | 5 s | `HANDSHAKE_SECS` |
| Open connections, all addresses | 512 | `MAX_CONNECTIONS` |
| Open connections per address (IPv4, or IPv6 /64) | 32 | `CONNECTIONS_PER_IP` |
| Open connections per IPv4 /24 | 128 | `CONNECTIONS_PER_V4_PREFIX` |
| Open connections per IPv6 /48 | 128 | `CONNECTIONS_PER_V6_PREFIX` |
| Half-open handshakes | `MAX_CONNECTIONS` + `RESERVED_CONNECTIONS` | fixed |
| Half-open handshakes per peer, without a proxy | 8 | `HANDSHAKES_PER_IP` |

A connection over any of these limits is not turned away at once: it goes on **probation**. It gets the AUTH challenge and has `AUTH_GRACE_SECS` (5 s) to prove a whitelisted key. If it does, it stays, with no limits. If it does not, it is closed. Its subscriptions wait for the AUTH. At most `RESERVED_CONNECTIONS` (32) connections are on probation at once, and at most 2 from any one address. Past that, the relay answers `503`.

The per-address limit leaves room for a service with many keys: deadhop opens one connection for each key, and two more for each relay check, all from the same address. Count them before you lower it, and add the other clients that share the address (a VPN or Tor exit is shared by many).

The prefix caps count every address in a block together, so renting a block of addresses buys 128 connections, not 256 × 32. Carrier-grade NAT puts many real customers behind one block, which is why the default is generous; set either cap to `0` to turn it off.

### When the relay is full

When every ordinary slot is taken, a newcomer that is within its own limits does not go on probation straight away: the relay closes the **weakest** connection it may evict and lets the newcomer in. Only when nothing is evictable does the newcomer go on probation, as above.

Never evicted:

- a connection authenticated as a whitelisted key;
- a connection on probation (it expires on its own);
- a connection over Tor, I2P or FIPS (each network keeps its own cap, and a newcomer never evicts across networks);
- a connection younger than `EVICT_MIN_AGE_SECS` (10 s), so every newcomer has time to authenticate and subscribe;
- a connection that has authenticated or subscribed, unless its address holds at least `EVICT_ACTIVE_MIN_CROWD` (16) connections. Customers sharing an address behind a NAT or VPN exit are safe up to that number, however many addresses an attacker uses. Quiet connections have no such protection.

The weakest goes first, and each rule only breaks the ties of the one before:

1. **Quiet** connections: no AUTH and no subscription, and either nothing sent at all or `QUIET_SECS` (10 s) gone by.
2. The address (or IPv6 /64) holding the **most** connections. A newcomer only evicts from an address that holds more connections than its own will once admitted, so an attacker who packs 32 sockets into an address goes before a customer who holds one, and a newcomer can never push out someone from an address no bigger than its own.
3. The longest silence since its last message.

Each address may cause at most `EVICTIONS_PER_MIN` (6) evictions a minute; past that its newcomers go on probation. The budget is per address, so N addresses together may evict N × 6 a minute. Set it to `0` to turn eviction off. The relay looks at up to 16 connections of each kind (quiet, active) when it chooses, so the choice stays cheap at any `MAX_CONNECTIONS`: it is exact up to 16 of each and close to it above.

So filling the ordinary slots from a few addresses no longer locks anyone out: their sockets make room for the next customer, whether they stay quiet or, with 16 or more per address, authenticate and subscribe. To hold every slot with quiet sockets, an attacker now needs `MAX_CONNECTIONS` addresses holding one connection each; with sockets that authenticate and subscribe, `MAX_CONNECTIONS` ÷ 15 addresses, rounded up (35 by default). Either way they must be spread over several /24s, because of the prefix cap. Before eviction, 16 addresses holding 32 were enough. The operator page shows *Evicted* and how many of those were quiet: mostly quiet means a saturation attack, mostly active means the relay is simply busy and `MAX_CONNECTIONS` should go up.

### Sizing the relay

Raise it to what your machine can hold; it is the cheapest defence there is.

- The relay needs about 17 KB of memory per idle connection, measured: it held 65,000 idle connections without trouble.
- A reverse proxy may need an order of magnitude more per connection (about 150 KB in one common proxy). Measure yours.
- On Linux, raise `nf_conntrack_max` above `MAX_CONNECTIONS` × 2 (each proxied client uses two tracked flows), plus headroom. A full connection-tracking table drops new connections to the whole host, SSH included.

## On each connection

| Defence | Default | Setting |
| --- | --- | --- |
| Message size | 128 KiB | `MAX_MESSAGE_BYTES` |
| Messages per second (burst of 3 seconds' worth) | 50 | `MESSAGES_PER_SEC` |
| Subscriptions | 8 | `MAX_SUBSCRIPTIONS` |
| Filters per subscription | 4 | `MAX_FILTERS` |
| Idle time before close (the relay pings first) | 300 s | `IDLE_SECS` |
| Outgoing queue | 1 MiB | `QUEUE_BYTES` |

Over the message rate, each message is answered `rate-limited:`. After 50 of those, the connection is closed.

## On each write

| Defence | Default | Setting |
| --- | --- | --- |
| Requests per address per minute | 600 | `PUBLIC_EVENTS_PER_MIN` |
| Size of a request (whitelisted keys may send up to `MAX_MESSAGE_BYTES`) | 32 KiB | `PUBLIC_MAX_EVENT_BYTES` |
| Requests while the service's queue is more than half full | refused | `TRUSTED_QUEUE_BYTES` |
| Oldest request accepted | 10 min | `MAX_EVENT_AGE_SECS` |
| Proof of work on requests (NIP-13) | off | `MIN_POW` |
| Relay health checks per minute, all addresses | 30 | `PROBES_PER_MIN` |

Every check runs before the signature check. Duplicates are answered from a list of recent ids, without checking the signature again.

## Behind a reverse proxy

Behind a proxy, every client seems to come from the proxy's address, and per-address limits would apply to everyone at once. List the proxy in `DEADHOP_RELAY_TRUSTED_PROXIES`: for connections from those addresses, the relay uses the **last** address in `X-Forwarded-For`, the one the proxy added. Earlier entries, and `X-Real-IP`, can come from the client and are ignored. Make sure your proxy appends to or overwrites `X-Forwarded-For` (Caddy and Traefik do by default; see [Deployment](./deployment.md) for nginx).

## What stays out of reach

- **Reading messages.** A request or a reply is delivered only to a connection authenticated as its recipient. Subscribing to a service's `#p`, or to a client's, without that AUTH gets nothing, so an attacker cannot watch when messages arrive or how big they are.
- **Amplification.** No message is copied to an attacker-chosen crowd: each one goes only to connections that proved its recipient, and replies only come from whitelisted keys.
- **Evicting replies.** Requests and replies have separate storage budgets.

## What it cannot stop

- **Floods bigger than the link.** A volumetric attack on the network fills the pipe before the relay sees it. Run a second relay elsewhere: deadhop sends each reply to every relay and uses whichever answers first.
- **Valid requests within budget.** A request that passes every check reaches the service. The service has its own limits: proof of work on invoices, and rate limits per key and overall. An attacker with thousands of addresses can send more than the service can read; the relay then refuses requests to it (legitimate ones too) until it catches up, rather than accepting and losing them. `MIN_POW` makes each address's requests costly.
- **Active sockets spread thinly.** An attacker whose sockets authenticate and subscribe, with fewer than `EVICT_ACTIVE_MIN_CROWD` (16) on each address, cannot be evicted: at `MAX_CONNECTIONS` 512 that takes 35 addresses. Your service still gets in on probation, but new customers do not. A lower value raises the number of addresses the attacker needs and protects fewer customers behind a shared one; `0` makes it `MAX_CONNECTIONS` addresses, and lets newcomers push out any customers sharing an address, one by one.
- **Crowded shared addresses.** An address with 16 or more active customers looks like a crowd: newcomers may evict from it while the relay is full, down to 15. Whitelisted keys are never evicted. If more of your customers than that share an address, raise `EVICT_ACTIVE_MIN_CROWD`.
- **Holding the door with many addresses.** Eviction makes room for newcomers when a few addresses hold the slots. An attacker with one connection on each of `MAX_CONNECTIONS` addresses (fewer if the sockets are active, as above), spread over enough /24s, is not evicted; your service still gets in on probation. And the handshake budget is shared: about 544 sockets that never send a request head block new connections for up to `HANDSHAKE_SECS` (on a direct deployment each peer holds at most `HANDSHAKES_PER_IP` of them; behind a proxy, the proxy reads the head first). A firewall or proxy limit on new connections per address (nftables, or your provider's) narrows both gaps.
