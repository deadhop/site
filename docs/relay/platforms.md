---
title: Run the relay on Umbrel or StartOS
description: Install deadhop relay on umbrelOS or StartOS, tell it which deadhop service to carry, and choose the address your service and customers reach it at.
---

# Run the relay on Umbrel or StartOS

> **Beta.** deadhop relay is beta software. Keep another relay in deadhop until this one has proved itself.

On umbrelOS and StartOS the relay comes as an app. It carries one deadhop service, on the same machine or elsewhere, and needs no other app. It keeps nothing on disk.

## Install it

On umbrelOS, add deadhop's community app store (`https://github.com/deadhop/umbrel`) in the App Store, then install *deadhop relay*. On StartOS, sideload the `.s9pk` file for your machine from the [releases](https://github.com/deadhop/deadhop-relay-startos/releases).

## Say whose messages it carries

On StartOS, a form asks before the first start. If deadhop payments runs on the same server, choose it and the relay reads its public keys. Otherwise paste the keys of your service.

On umbrelOS, open the app. Until it has a key, its page shows what to do: copy the two public keys from the bottom of **Overview** in the deadhop dashboard, then enter them as `DEADHOP_RELAY_WHITELIST` in the app's settings (right-click the icon, then **Settings → Advanced → Environment variables**).

The admin key alone makes an admin-only relay.

## Choose an address

Open the app on umbrelOS, or the **Operator page** interface on StartOS. It lists the relay's addresses and who can use each one.

| Address | Who can use it | On umbrelOS | On StartOS |
| --- | --- | --- | --- |
| Public, `wss://relay.example.com` | everyone, customers' browsers included | point a tunnel app with your domain at `http://deadhop-relay_relay_1:7447`, then set `DEADHOP_RELAY_PUBLIC_URLS` | add a public domain to the **Relay** interface |
| Onion | the service, and clients that use Tor | turn on **Remote Tor access** in Umbrel's settings | install Tor, then add an onion address to the **Relay** interface |
| Local, `.local` | browsers on your network that trust the machine's certificate | there from the start | there from the start |

The service cannot use the local address. On mainnet it connects only to relays with a certificate from a public authority, or to onion addresses.

For an onion address, also turn on *Relays through Tor* in deadhop payments (`DEADHOP_USE_TOR` on umbrelOS, **Actions → Configure** on StartOS). Without it the service has no way to reach one. The setting sends all its relay connections through Tor. A service elsewhere needs [a Tor proxy](../hide.md) of its own.

Then add the address in the deadhop dashboard under **Network › Relays**. The key turns green on the operator page once the service is connected.

## What differs between the two

StartOS tells the relay who is connecting, so each client has its own limits. umbrelOS does not. There the limits apply to all clients together, and one busy client can use up what the others need. Connections stay reserved for your service either way. If many strangers will use the relay, run it on a [small server](./deployment.md) instead.

On umbrelOS the operator page is behind your Umbrel login. On StartOS it has no sign-in, so keep that interface private.
