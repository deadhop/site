---
title: Admin web and CLI
description: "Watch and manage deadhop lnaddr from the gateway's web interface or command line: change the node's addresses and read its payments over ContextVM."
---

# Admin web and CLI

Both are optional. The gateway serves wallets without either.

## The admin key

Changing a node from the gateway uses a separate **admin key**, not the gateway's invoice key:

```sh
lnaddr-gateway admin-pubkey      # creates admin.key in the data directory
npub1admin…
```

Add it to the node's `admins`. That is enough to read the node's status, configuration and payments; to change its addresses and limits, also switch on remote settings there (`LNADDR_NODE_REMOTE=on`). Without the admin key, the web interface is read only and the `node` commands refuse.

## Command line

```text
lnaddr-gateway status                       every node: reachable?, latency, addresses
lnaddr-gateway test NAME[@DOMAIN] [SATS]    a real invoice, fetched and checked as a wallet would
lnaddr-gateway node status [N]              the node's backend, counters, last error
lnaddr-gateway node config [N]              the node's configuration (no secrets)
lnaddr-gateway node set-address N NAME MIN_SATS MAX_SATS DESCRIPTION [COMMENT_CHARS]
lnaddr-gateway node remove-address N NAME
lnaddr-gateway node set-limits N PER_MINUTE PER_CALLER EXPIRY_SECS
lnaddr-gateway node invoices [N] [--status settled|pending|expired|all] [--since UNIX] [--limit N] [--cursor C]
lnaddr-gateway node invoice [N] PAYMENT_HASH
```

`N` is the node's position in the configuration, starting at 1. The commands talk to the node over ContextVM directly; the gateway does not have to be running.

```text
$ lnaddr-gateway node set-address 1 tips 1 50000 "Tips for you" 140
backend   lnd at https://127.0.0.1:8080 (credential (set), pin none)
network   bitcoin
…
address   tips             1–50000 sat  comments 140  Tips for you
address   you              1–1000000 sat  comments 0  Pay you
```

### Payments

`node invoices` prints the invoices the node made, one line each: the time in UTC (when it was paid in the list of paid ones, when it was made in the others), the address, the amount, its state and the payer's comment. Paid ones come by default; `--status` picks pending, expired or all of them, `--since` a Unix time, and `--limit` how many (100 unless you say, at most 1000). When the page is full, the last line is the cursor for the next one. `node invoice` prints one invoice in full, by its payment hash. A comment is the payer's own text, so newlines, control characters, direction marks and backslashes in it are printed escaped (`\n`, `\u{202e}`, `\\`) and an invoice stays on one line.

```text
$ lnaddr-gateway node invoices 1 --status all --limit 2
2026-11-28 14:34:31  alice@demo.example  21 sat  settled  coffee ☕
2026-11-28 14:34:31  alice@demo.example  21 sat  pending  <script>alert(1)</script>
next page: --cursor 2
$ lnaddr-gateway node invoices --status all --limit 2 --cursor 2
2026-11-28 14:34:31  alice@demo.example  21 sat  pending  line\ntwo\u{202e}evil
$ lnaddr-gateway node invoice aec9c2f1f9e7670002e097772dfb79236f9d0f3dec9777feba9e747a42153652
hash      aec9c2f1f9e7670002e097772dfb79236f9d0f3dec9777feba9e747a42153652
address   alice@demo.example
amount    21 sat
state     settled
made      2026-11-28 14:34:31
expires   2026-11-28 14:44:31
settled   2026-11-28 14:34:31
comment   coffee ☕
invoice   lnbcrt210n1…
preimage  8449b43c…
```

Pages follow the order the node saw payments in, so a payment it learns about late still comes after the cursor you have (see [invoices and payments](./node.md#invoices-and-payments)). Each listing makes the node check its open invoices with the backend, within its 30 lookups a minute. If the node is not recording invoices, the first line says why (`NOT RECORDING …`). A node that lists the admin key among its `gateways` but not its `admins` refuses with `admins only (unauthorized)`; one that lists it nowhere does not answer at all, and the command says the node did not answer in time.

## Web interface

Set `admin.listen` (for example `127.0.0.1:8081`) and sign in with the token from `lnaddr-gateway admin-token`. Reach it over SSH (`ssh -L 8081:127.0.0.1:8081 host`) or your VPN; do not publish it.

- **Overview**: invoices, lookups, failures, invoice latency (p50/p95), every node with its relays and latency, every address under every domain, recent failures.
- **Node**: the node's backend, network, counters, uptime and last error; its addresses with edit and remove; forms to add an address and to change limits. Changes are saved on the node and the gateway's cache refreshes at once.
- **Payments** (from each node's page): the invoices the node made, oldest first, with when (paid, in the paid tab; made, in the others), the address, amount, state, the payer's comment and the payment hash. Tabs for paid (the default), pending, expired and all; *Next page* and *First page* links follow the node's cursor, 50 to a page. A full last page still offers *Next page*, which then says *No more*. It is read only, and comments are shown as text: HTML in a comment is never run.

It uses no JavaScript and works under a strict Content-Security-Policy. See [security](./security.md#the-admin-web-interface) for sessions and CSRF.

## The node's relays and proxies

Neither the web interface nor the CLI changes the node's relays or proxies. The standalone network console does, signed in with a key listed in the node's `admins` (see [node configuration](./node.md#the-network-console)). Every change is recorded in the node's `audit.jsonl`.

The gateway's own relays and proxies are managed the same way: the console signs in to the gateway's admin key (`lnaddr-gateway admin-pubkey`) with a key listed in the gateway's `admins` (see [gateway configuration](./gateway.md#relays-and-proxies)). Changes are recorded in the gateway's `audit.jsonl`.
