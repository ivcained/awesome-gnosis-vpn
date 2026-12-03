# Gnosis VPN on an OpenWrt router

The official client targets macOS and Debian. This port puts the same binaries on an aarch64 OpenWrt router so every device on the LAN exits through the mixnet without installing anything.

- Repository: [ivcained/gnosis-openwrt](https://github.com/ivcained/gnosis-openwrt)
- Maintained outside the official project. Not endorsed by Gnosis. Report issues in that repository.
- Packaged: client 1.3.1 (`gnosisvpn-1.3.1-r2.apk`), repacked from the official `.deb`. The feed rebuilds itself when upstream publishes; the filename above is the current one, and the signed index always names the latest build.
- Tested device: Cudy TR3000 v1, OpenWrt 25.12.6 (`mediatek/filogic`); the routing behaviour was verified with 1.2.0 and the binary set is the same.

## Install from the signed feed

On the router, as root:

```sh
wget -O /etc/apk/keys/gnosis-openwrt.pem \
  https://ivcained.github.io/gnosis-openwrt/gnosis-openwrt.pem
echo "https://ivcained.github.io/gnosis-openwrt/25.12/aarch64_cortex-a53/packages.adb" \
  >> /etc/apk/repositories.d/customfeeds.list
apk update && apk add gnosisvpn
```

Without the feed, install a single package and accept that it is unsigned:

```sh
wget -O /tmp/gnosisvpn.apk \
  https://ivcained.github.io/gnosis-openwrt/25.12/aarch64_cortex-a53/gnosisvpn-1.3.1-r2.apk
apk add --allow-untrusted /tmp/gnosisvpn.apk
```

Requirements: aarch64, OpenWrt 25.x or newer (apk-based), about 44 MB of overlay, and swap on 512 MB boards. The package pulls in `zram-swap` and enables it when RAM is under 640 MB, because the worker peaks near 190 MB anonymous RSS and the OOM killer otherwise takes it out mid-connect.

## Why it needs its own namespace

The client installs `0.0.0.0/1` and `128.0.0.0/1` on its WireGuard interface plus an nftables killswitch. On a laptop that is the point. On a router it removes the box's own uplink, so Tailscale, SSH, and the router's DNS uplink all die while the LAN still looks healthy.

So the package runs `gnosis_vpn-root` in its own network namespace on a veth pair, NATs inside it, and steers only `iif br-lan` into that namespace through routing table 100. The main table is never touched.

Steering only starts after two successful exit proofs 20 seconds apart, and a reply that equals the router's own WAN address is rejected as a proof. Without that check a down tunnel falls through to the host and returns the ISP address, and steering on that answer would move the LAN into a plaintext leak.

## Verify

```sh
gnosis-ctl status
# Ready (Node is running)

ip netns exec gvns curl -s https://api.ipify.org; echo
# exit node address, not the ISP address

curl -s https://api.ipify.org; echo
# the router's own uplink, unchanged

tailscale status | head -3
# the router stays online throughout
```

`fw4` rebuilds `inet fw4` from scratch on every reload, which is why the veth accepts ship as an `nftables.d` drop-in rather than an imperative `nft insert`. After a `fw4 reload` the accepts must still be present; if they are not, LAN internet drops while the router's own internet stays up.

## Limits

- IPv6 is not steered. If the uplink delegates a global prefix, LAN clients can still reach the internet outside the mixnet.
- DNS is not steered. LAN clients resolve through `dnsmasq` on the router, over the router's own uplink.
- Throughput is mixnet throughput, about 1-3 Mbit/s on a TR3000.
- Session setup depends on HOPR. On a weak uplink it fails for stretches; the scripts fail closed and leave the LAN on the direct path rather than leaking.
- The 39 MB `curvy-zk` proving key is fetched on first connect, not shipped.

## Build from source

In a matching OpenWrt SDK, copy the recipe to a package directory and build:

```sh
mkdir -p package/gnosisvpn
cp -r <checkout>/gnosisvpn/. package/gnosisvpn/
make package/gnosisvpn/compile V=s
```

The recipe downloads the released `arm64` `.deb`, verifies it by `PKG_HASH`, and repacks the three binaries plus `geoip.mmdb` xz-compressed. Nothing is cross-compiled from Rust.

## Upstream

Everything in this port wraps the official client: [gnosis/gnosis_vpn-client](https://github.com/gnosis/gnosis_vpn-client). Feature requests and client bugs belong upstream; router packaging bugs belong in [gnosis-openwrt](https://github.com/ivcained/gnosis-openwrt).