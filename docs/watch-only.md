---
title: Watch-only wallets
description: Why deadhop holds only an account public key, why that account should be deadhop's alone, and why your wallet needs a higher gap limit.
---

# Watch-only wallets

The payment service creates addresses for you but holds no key that can spend from them. This page explains how, and the one thing it asks of your wallet in return.

## One key, many addresses

A modern bitcoin wallet is a tree of keys grown from its recovery phrase (BIP-32). One branch of that tree is an **account**: for Native SegWit addresses, the branch at `m/84'/0'/0'` (BIP-84).

The account has a private half, which signs, and a public half, the **account public key**, written `xpub…` or `zpub…`. From the public half alone, anyone can work out every receive address of the account, in order: index 0, 1, 2, and so on. Nobody can sign with it.

That is all deadhop holds. Each invoice gets the next index, so each invoice has its own address, never reused (unless you turn on [address reuse](./configuration.md#address-reuse), which gives that up on purpose). The address tells deadhop which invoice a payment belongs to, and tells outsiders nothing about your other payments.

## An account of its own

Give deadhop an account that nothing else uses: not the account your everyday wallet receives on, and not one a phone wallet also hands out addresses from. Three reasons:

1. **Your own payments could pay invoices.** Your wallet hands out the first address it believes is unused. It cannot know that deadhop already gave that address to an invoice nobody has paid yet. If someone pays you there while that invoice is open, deadhop counts the money toward the invoice: the order shows as paid with money that was not the customer's.
2. **The server sees all of it.** The account public key shows every address of the account and every payment to it, from before deadhop and after. With an account of its own, a stolen server, or a curious Electrum server, learns about the shop's payments and nothing else.
3. **Spending links your coins.** A transaction that spends customer payments together with your own coins tells anyone who looks at the chain, customers included, that both belong to one owner. Separate accounts keep the shop's coins apart, and its books simple.

A second account on the recovery phrase you already have is enough: `m/84'/0'/1'` instead of `m/84'/0'/0'`. A new wallet with its own recovery phrase works too. Each [wallet guide](./xpub/index.md) shows how. Write down which account deadhop uses, next to your recovery phrase: a restored wallet finds an account by itself only once it has payments, and often only if the accounts before it have some too. The [generated wallet](./deploy-compose.md#_4-write-down-the-recovery-phrase) is an account of its own from the start.

What deadhop does by itself, and where that stops:

- An invoice ignores payments confirmed six or more blocks below the chain tip deadhop last saw when the invoice was made (invoices made before its first chain poll after a start count every payment). An account that was already in use does not pay deadhop's first invoices with its old payments.
- Soon after it starts, and every hour after that, it looks at the next 20 addresses it will hand out. If one of them already has a payment, another wallet is using the account, or an earlier deadhop database used this key (restore that database from its backup instead of starting over). The log says so, and so does the [privacy audit](./hide.md) on the dashboard, which takes 15 points off the score.
- Neither stops a payment from another wallet that arrives after an invoice was made. Only an account of its own does.

![The privacy audit on the dashboard: another wallet uses this account](/account/audit-shared-light.webp)

## What a stolen server gives away

Someone who takes over the server gets the account public key. With it they can list your addresses and see what you received, which is a privacy loss. They cannot move a single satoshi already received, because no signing key is there.

They could change where future invoices point only by changing the key, and the key cannot be changed remotely: it is set on the host, and a database that has handed out addresses refuses a different one.

## Where the key comes from

- **Your own wallet.** You copy its account public key into deadhop. [Receive to your own wallet](./xpub/index.md).
- **A generated wallet.** With Docker Compose, a separate container with no network makes a recovery phrase on first start, keeps it, and hands the service only the public key. You write the words down. It is meant for small balances, swept regularly to colder storage, by hand or by the [sweeping wallet](./wallet/index.md).

## The gap limit

When a wallet restores or refreshes, it checks addresses in order and stops after a run of unused ones, usually 20. That is the **gap limit**.

deadhop hands out an address for every invoice, paid or not. If 30 customers open an invoice and walk away, and the 31st pays, that payment sits past a gap of 30 unused addresses. A wallet with a gap limit of 20 does not look that far, and shows a balance that is too low. Nothing is lost: raise the limit and it appears.

So raise your wallet's gap limit. The dashboard's Overview shows the number it needs under **addresses created**, as *wallet gap limit*: the longest run of unpaid addresses before a paid one, or after the last paid one, counting only payments that have confirmed. Set the limit a little higher, so the next invoices fit too (100 more is plenty for most shops). The wallet guides show where. A service too old to show that line: use the number of addresses created, plus 20.

![The dashboard's totals: 31 addresses created, never reused, wallet gap limit at least 31](/gap/overview-gap-light.webp)

Write that number down with your recovery phrase, and update it now and then. A wallet restored from the phrase starts with a gap limit of 20 again, and shows a balance that is too low until you raise it.

A busy shop, or one that was flooded with invoices nobody paid, can need a gap of thousands without recycling. Some wallets cap it (the Blockstream app at 1000), and a large gap makes any wallet slower to load. Three ways out:

- The [sweeping wallet](./wallet/index.md) reads which addresses deadhop handed out, so it never misses a payment, and moves the balance to your own wallet, which then sees one payment at a time and no gap at all.
- [Address recycling](./configuration.md#address-recycling) gives the addresses of invoices nobody paid to later invoices. It is on for invoices made while the spam shield was up, so a flood no longer leaves a large gap; for every unpaid invoice it can be turned on.
- [Address reuse](./configuration.md#address-reuse) keeps the gap at the pool's size, at a real cost to privacy.

## Why one address type

deadhop makes Native SegWit (P2WPKH, `bc1q…`) addresses only. They are the cheapest common type to spend and every wallet supports them. The catch: an account public key does not say which address type it was made for. A key from a Nested SegWit or Taproot account is still accepted, and deadhop makes `bc1q` addresses from it that the wallet does not show. That is why every setup starts by comparing the first address.
