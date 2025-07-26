With `gluon-parker` we aim at bringing all features into mainline gluon (and other adjacent projects).
On this page we collect work packages for this effort.
Work packages are not given in any specific order.

# gluon (main repo)

## `gluon-radv-filterd` redirects traffic to the correct node

IPv6 clients may choose a random default gateway to send an IPv6 packet to.
But we want to forward traffic through wireguard. Thus the package needs to go through the correct gateway.

`gluon-radv-filterd` already has most of the information in place, so we extend it to add the needed `ebtables` rules.

## Allow IPv4 DNS servers in `site.conf`

In `gluon-parker` we use the site-setting `dns.servers` to determine which DNS-servers should be reported to the clients.
We also want to provide a IPv4 DNS server to the clients.
([Commit](https://github.com/ffbs/gluon-parker/commit/14c6563d16e3884c35575818da9effc6f3f14cd0))


## Drop `prefix6` and `prefix4` from `site.conf`

In parker a static IPv4 and IPv6 prefix for all nodes does not make sense anymore. So we drop these settings from `site.conf` and drop code that apply these (static) settings.
([Commit](https://github.com/ffbs/gluon-parker/commit/7c2d082a17032101559ccb70ea9ae3664cf1218a))

Afterwards we need to fix the local-node redirect in the status page.
([Commit](https://github.com/ffbs/gluon-parker/commit/d48a4c1c81e60d8db0ab3303a77b80b144baf888))

## radvd arguments

In parker we configure `radvd` in another way.
To archive this we rewrite the script generating the command line arguments.

## Show the wireguard pubkey on the status page

Parker identifies nodes by their wireguard pubkey.
So it's useful to show it to the user.
This could maybe be unified with `mesh-vpn-wireguard` from upstream.
([Commit](https://github.com/ffbs/gluon-parker/commit/a101f384647eeaa03fa560b540e9832d49f21067))

# packages

## Add `ebt-nat` to `ebtables-tiny`

Parker uses `dnat` with `ebtables`. Thus we have a [patch from Linus](https://github.com/freifunk-gluon/packages/pull/191/commits/633954d571cc6afb3d780c0069bde41418aa0346) on `packages`.
This has already been part of [this PR](https://github.com/freifunk-gluon/packages/pull/191) that has not been merged since there is already a PR that tries to [switch to nftables](https://github.com/freifunk-gluon/gluon/pull/2783).

# uradvd

We have a [changes](https://gitli.stratum0.org/ffbs/uradvd/-/commits/main?ref_type=HEADS) on top `uradvd`.
We mostly override defaults. These could probably been passed via command line.
(To apply our changes we also maintain a [fork of OpenWrt Packages](https://gitli.stratum0.org/ffbs/openwrt-packages).)