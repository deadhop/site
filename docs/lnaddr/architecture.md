---
title: Architecture
description: The two services, the ContextVM tools between them, the configuration layers, and why the work is split this way.
---

# Architecture

## The problem

LUD-16 makes a Lightning address an HTTPS endpoint on your domain. Two requests make up one payment.

1. `GET /.well-known/lnurlp/<name>` returns the address's parameters (amount range, metadata, callback URL).
2. `GET <callback>?amount=<msat>[&comment=…]` returns a BOLT11 invoice for that amount, whose description hash is the SHA-256 of the metadata from step 1.

Only step 2 needs the Lightning node. A node at home normally cannot be reached from the internet, and should not be.

A third request is optional. The callback's answer carries a LUD-21 `verify` URL, and `GET <verify>` says whether the invoice was paid.

## The split

| | `lnaddr-node` | `lnaddr-gateway` |
| --- | --- | --- |
| Runs | next to the Lightning node | on a public host, behind a reverse proxy |
| Listens on | nothing | one HTTP port or Unix socket (plus an optional admin port) |
| Holds | an invoice-only Lightning credential; its Nostr key | its Nostr key; optionally an admin key |
| Talks to | relays (outbound websockets); the Lightning backend | relays (outbound); wallets (inbound HTTP) |
| Decides | which keys may call; every bound on every invoice | which domains and names it serves; who it rate-limits |

The two meet only through Nostr relays. Each request is a ContextVM (MCP over Nostr) call, NIP-44 encrypted and gift-wrapped to the node's key, as an ephemeral event (kind 21059) that relays forward and do not store.

## The tools on the node

The node is an MCP server with one key for gateways and admins. Gateways are shown and may call the first three tools; admins may call all of them. The list is filtered by caller, so a gateway never sees the rest.

| Tool | Who | What |
| --- | --- | --- |
| `list_addresses` | gateways, admins | every address with its range, description, comment length and domains; the network; the Lightning key that signed the last invoice; whether the node answers `verify_invoice` and takes zap requests |
| `make_invoice` | gateways, admins | an invoice for `name@domain` and an amount, committing to the LUD-06 metadata, or to a NIP-57 zap request passed as `zap_request` |
| `verify_invoice` | gateways, admins | LUD-21: whether an invoice this node made for an address was paid; only `settled`, the preimage once paid, and the invoice |
| `list_invoices` | admins | the invoices this node made, oldest first, with each payer's comment: settled (the default), pending, expired or all, since a time, a page at a time |
| `lookup_invoice` | admins | one invoice this node made, by payment hash, with its comment and whether it was paid |
| `get_status` | admins | backend, counters, last error, uptime |
| `get_config` | admins | the configuration in effect, secrets shown as `(set)` |
| `set_address` / `remove_address` | admins | change the address table (when remote settings are on) |
| `set_limits` | admins | change invoice rates and expiry (when remote settings are on) |
| `get_info` | admins | what the node is, in the shape the network console reads at sign-in |
| `get_health` | admins | the node's key and relays, relay connections, proxies and routes in use, last relay checks |
| `get_network` / `update_network` / `reset_network` | admins | the relays and proxies, live and configured; change them; go back to the configuration (changes when remote settings are on) |
| `check_proxy`, `check_relays`, `get_relay_history`, `get_privacy_audit`, `resolve_i2p_name` | admins | the network engine's tools, as on the payment service |

Inputs refuse unknown fields; outputs have published JSON schemas.

## One payment, step by step

1. The wallet asks the gateway for `/.well-known/lnurlp/you`. The gateway answers **from its cache** of the node's `list_addresses`. Nothing crosses Nostr.
2. The wallet calls back with an amount. The gateway checks the name, domain, amount and comment against the cached values, rate-limits the client, and calls `make_invoice` on the node.
3. The node checks the caller's key, the request's timestamp, its **own** bounds and its own rate limits. It builds the metadata string itself, asks the backend for an invoice committing to its SHA-256, and checks the invoice it gets back.
4. The gateway checks the invoice again (amount, description hash, network, expiry and, if pinned, the signing node key) and returns it to the wallet, with a `verify` URL holding the invoice's payment hash.
5. Optionally, the wallet (or a page that showed the invoice) polls the `verify` URL. The gateway calls `verify_invoice` on the node, which asks the backend whether the invoice was paid, at most every 2 seconds per invoice. The gateway checks that the answer is for that payment hash, and that a preimage hashes to it, before passing it on.

Both sides build the metadata with the same function, so the string the wallet saw in step 1 is byte for byte the string the invoice commits to in step 3.

## Configuration layers

The node takes its settings from up to four layers, each later one winning.

1. Built-in TOML compiled into the binary (`LNADDR_NODE_BUILTIN` at build time).
2. A TOML file at `LNADDR_NODE_CONFIG` or `--config FILE`.
3. The environment, `LNADDR_NODE_*`.
4. Remote settings. Addresses and limits saved by an admin over ContextVM are kept in `remote.toml` in the data directory, and relays and proxies in `network.json`.

Any layer can switch a later source off with `sources = { file = false, env = false, remote = false }`, and nothing later can switch it back on. A binary built with every later source off runs on its built-in values only. Remote settings are off unless switched on. They can only ever touch addresses and limits, relays and proxies (proxies not at all with `proxy_locked`). They never touch the backend, the credential, the certificate pin, the allowed keys or the data directory. The configured relays and proxy stay the baseline that `reset_network` and the node's own fallbacks return to. The gateway has the first three layers, plus `network.json` for its relays and proxies when its remote settings are on. It serves the network tools, `get_info`, `get_health`, `get_network`, `update_network` and `reset_network` on its admin key, to the keys in its `admins` only.

## Why this shape

Calls are stateless. The gateway's ContextVM client answers the MCP handshake locally and sends each call as one request event. Neither side keeps a session, so a restarted node is usable at once and there is no session to go stale.

The node trusts nothing from the gateway, because the gateway is the box on the internet. The node enforces amounts, comments, domains and rates itself, so a compromised gateway can only ask for invoices the node would make anyway.

There is one public prefix. The callback and the verify URL live under the address's own path (`/.well-known/lnurlp/<name>/callback`, `/.well-known/lnurlp/<name>/verify/<payment hash>`), so a reverse proxy forwards one location and nothing else.

Payments are recorded where the money is. The node keeps the invoices it made, and the comment that came with each, in its own data directory. The gateway keeps nothing and asks the node each time.
