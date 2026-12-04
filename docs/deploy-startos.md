---
title: Run it on StartOS
description: Sideload deadhop payments on StartOS 0.4, choose its Electrum server, set it up from the dashboard and Configure, and take your first payment to your own wallet.
---

# Run it on StartOS

deadhop payments runs on [StartOS](https://start9.com) 0.4 as a package from
[deadhop/deadhop-payments-startos](https://github.com/deadhop/deadhop-payments-startos). It runs two
daemons:

| Daemon | What it does | Network |
| --- | --- | --- |
| `server` | The payment service. Watch-only. | outbound only: relays and your Electrum server |
| `dashboard` | The dashboard, the package's **Dashboard** interface. | reached through StartOS |

**Payments go to your own wallet.** deadhop runs no wallet on StartOS: you give it your wallet's
account public key, and nothing on the server can spend what it receives. StartOS cannot keep one
container of a package off the network, so the generated offline wallet stays with
[Docker Compose](./deploy-compose.md) (see [Platform support](./install.md#platform-support)).

You need:

- StartOS 0.4, with **Fulcrum** or **Electrs** installed and synced, or an Electrum server
  elsewhere that you run.
- The **account public key** (xpub or zpub) of an account only deadhop uses: [Receive to your own wallet](./xpub/index.md).
- A browser that can make a passkey, or a Nostr extension: it is how you sign in.

## 1. Sideload it

1. Download `deadhop-payments_x86_64.s9pk` (or `_aarch64.s9pk` for an ARM server) from the
   [releases page](https://github.com/deadhop/deadhop-payments-startos/releases).
2. In StartOS: **Sideload**, then pick the file. Check that it is signed by
   `SHA256:JNnkNV7moc8G6sjCIecE0D/hbW7YsNqBxBq6DsaiFqM` (deadhop's package key), then **Install**.

## 2. Choose the indexer

The service page shows a required task, **Choose indexer**:

- **Fulcrum on this server** or **Electrs on this server**: StartOS starts deadhop once it is
  running.
- **External Electrum server (advanced):** host, port, TLS and its network. Use your own: the
  server learns which addresses are yours. Prefer TLS for anything off this machine.

Then **Start** the service.

## 3. Answer the setup page

Open the **Dashboard** interface over HTTPS (trust your server's Root CA first, as StartOS asks:
passkeys need a secure connection). With no operator yet, the service waits in **setup mode**, and
the dashboard shows a setup page. StartOS has set the Electrum server, so it asks for your account
key (and shows its first receive address to check), your operators (a passkey, a Nostr extension
or a pasted key) and the relays. Its last step lists the values for Configure.

## 4. Configure

In StartOS: **Actions & Config → Configure** (also offered as a task). Enter the values the setup page
listed and submit. StartOS restarts the service, and its health check turns to *Serving through
its relays*.

| Field | Setting |
| --- | --- |
| Account key (xpub or zpub) | `DEADHOP_XPUB`, required |
| Operators | `DEADHOP_ADMINS`: Nostr public keys, comma-separated |
| Let anyone create invoices | `DEADHOP_PUBLIC_INVOICING` |
| Relays | `DEADHOP_RELAYS` |
| Service name | `DEADHOP_NAME` |

These are the same settings the Umbrel app offers. The full list is in
[Configuration](./configuration.md).

## 5. Sign in and check

Reload the dashboard and sign in. Check that **Overview** says *Serving* and that the first receive
address is the one your wallet lists. Then the [Production checklist](./deployment.md).

StartOS backs up the service's database, its Nostr keys and the settings; your funds are in your
own wallet.

## Updating

Each deadhop release is followed by a package release, usually within a day and always within 7
days (the same day for a security fix). Sideload the new `.s9pk` over the installed one: settings
and data stay. Versions read `X.Y.Z:N`; a higher `N` is a packaging-only fix.

## Problems

- Installing, Configure or updates on StartOS: [deadhop-payments-startos issues](https://github.com/deadhop/deadhop-payments-startos/issues).
- Invoices, payments or the dashboard: [deadhop/server issues](https://github.com/deadhop/server/issues).

## Tested

On StartOS 0.4.2.1 with the package built by its CI: sideloaded, the external indexer pointed at a
regtest electrs, the setup page, Configure, sign-in, and an invoice created, paid and confirmed. Then
the next release, signed by the package key, was sideloaded over it: the service key, the settings and
the invoices stayed, and a passkey made at the `.local` interface signed in.
[Screenshots](https://github.com/deadhop/deadhop-payments-startos/tree/proofs/appliances).
