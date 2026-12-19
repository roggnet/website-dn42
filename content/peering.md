+++
title = 'Peering'
desc = 'Open peering policy. Every session lands on a router running ggrt.'
+++

> **Auto-peering is coming.** You'll be able to sign in with your dn42 maintainer and get a session set up in under a minute, with no email round-trip. Until then, peering is by email and set up by hand.

## Our side

| | |
|---|---|
| ASN | `AS4242423930` |
| Prefixes | `172.23.211.0/27`, `fd0d:fbde:bca5::/48` |
| Open POP | **SEA1**, Seattle (AWS us-west-2) |
| Tunnel | WireGuard |
| BGP | MP-BGP over IPv6 link-local, IPv4 + IPv6 unicast |
| Routing | ggrt `ggbgpd` |

## Policy

- We are a **stub**: we announce only our own prefixes, never routes learned from other peers.
- We accept routes inside dn42 space (`172.20.0.0/14`, `172.31.0.0/16`, `10.0.0.0/8`, `fd00::/8`) and reject everything else.
- Low latency to Seattle is preferred, but not required.

## Request a session

Email [dn42@roggnet.com](mailto:dn42@roggnet.com?subject=Peering%20request) with:

1. Your ASN and maintainer
2. WireGuard endpoint (host:port) and public key
3. Your IPv6 link-local address for the tunnel (e.g. `fe80::1234`)

We'll reply with our endpoint, port and public key.
