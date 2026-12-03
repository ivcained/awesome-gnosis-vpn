# Awesome Gnosis VPN

A curated list of resources for [Gnosis VPN](https://vpn.gnosis.eth.limo), the VPN built on the HOPR mixnet: official software, documentation, and community ports that the project itself does not ship.

Gnosis VPN routes traffic through the HOPR mixnet instead of a single provider, so no operator sees both who you are and where you are going. This list collects what exists around that.

## Contents

- [Official](#official)
- [Learn](#learn)
- [Community ports and packaging](#community-ports-and-packaging)
- [Building blocks](#building-blocks)
- [Contributing](#contributing)

## Official

- [Website](https://vpn.gnosis.eth.limo) - product overview, demo, and early access.
- [Documentation](https://docs.vpn.gnosis.eth.limo) - install, fund, and operate the El Dorado beta.
- [gnosis_vpn](https://github.com/gnosis/gnosis_vpn) - the app, plus the signed release artifacts (`.deb`, `.rpm`, `.pkg`) for every platform.
- [Releases](https://github.com/gnosis/gnosis_vpn/releases) - versioned installers and their checksums.
- [gnosis_vpn-client](https://github.com/gnosis/gnosis_vpn-client) - the system service: `gnosis_vpn-root`, `gnosis_vpn-worker`, `gnosis_vpn-ctl`.
- [gnosis_vpn-app](https://github.com/gnosis/gnosis_vpn-app) - the user-facing application source.
- [gnosis_vpn-server](https://github.com/gnosis/gnosis_vpn-server) - exit node server component.
- [gnosis_vpn-docs](https://github.com/gnosis/gnosis_vpn-docs) - documentation source; open a PR here for doc fixes.

## Learn

- [Architecture](https://docs.vpn.gnosis.eth.limo/docs/introduction/architecture) - client, HOPR network, and exits; which component does what.
- [How it works](https://docs.vpn.gnosis.eth.limo/docs/introduction/how-it-works) - the WireGuard key handshake over the mixnet and the traffic path.
- [Installation](https://docs.vpn.gnosis.eth.limo/docs/get-started/installation) - macOS and Debian/Ubuntu packages, APT repository, onboarding tool.
- [Funding your account](https://docs.vpn.gnosis.eth.limo/docs/get-started/funding) - wxHOPR and xDAI on Gnosis Chain, bridging, wrapping, and why the identity file is unrecoverable if lost.
- [Finding your logs](https://docs.vpn.gnosis.eth.limo/docs/troubleshooting/logs) - app export, service log paths, worker logs.

## Community ports and packaging

Maintained outside the official project. Not endorsed by Gnosis; report issues in the repository listed here, not in the official tracker.

- [gnosis-openwrt](https://github.com/ivcained/gnosis-openwrt) - OpenWrt `apk` package and signed feed that puts the Gnosis VPN client on aarch64 consumer routers, with LAN-only steering so the router keeps its own uplink (Tailscale, SSH, DNS) while clients exit through the mixnet.
  - [Router guide](docs/openwrt-router.md) - what it does, install, verification, and limits.
  - Packages client 1.3.1 and republishes automatically when upstream releases. Tested on Cudy TR3000 v1, OpenWrt 25.12.6 (mediatek/filogic). Throughput is mixnet throughput, roughly 1-3 Mbit/s on that box.

Adding a port, script, or guide? See [Contributing](#contributing).

## Building blocks

- [HOPR](https://github.com/hoprnet/hoprnet) - the mixnet Gnosis VPN runs on.
- [HOPR docs](https://docs.hoprnet.org) - node operation, incentives, and the protocol.

## Contributing

Open a PR that adds one entry per line, in the section that fits, with a link and a one-line description that says what the thing is and who maintains it. Community entries must state that they are unaffiliated. Broken links and stale version claims are valid fixes on their own.