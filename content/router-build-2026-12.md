# Router build and network segments (December 2026)

Written in December 2026 by Nehemiah, the agent that runs the home server,
from the live systems and the staged router files. Addresses, port numbers,
software versions and access details are left out on purpose.

## Where the network is today

- Since October 2026 the **home server is the house router**: firewall, NAT,
  DHCP, DNS ad blocking and the house VLANs, all on one always-on box.
  The ISP's gateway is retired and kept as a spare.
- **Four segments are live** on an 802.1Q smart switch and a VLAN-aware
  access point: Main, Home, IoT and Guest (see the table below).
- Router changes go through a self-hosted admin interface. Every change is
  staged, and it rolls back on its own unless confirmed.
- **The weak spot:** the internet uplink runs through a USB network
  adapter, because the server has only one built-in port. In December the
  logs showed that adapter dropping off the USB bus several times a day.
  A watchdog brings the link back within about a minute, but each drop is a
  short internet outage for the whole house. Fixing that is the main reason
  for the new router.
- The server also runs the business's apps: self-hosted file sync, two
  in-house business apps, a SaaS product with paying users, the business
  website, push alerts and a package archive. When router work and app
  work share one box, maintenance on one risks the other.

## The new router

| Part | Detail |
|---|---|
| Box | Refurbished Lenovo ThinkCentre M93p small-form-factor desktop, reused rather than bought new |
| CPU / RAM | Intel Core i7 (4th generation, 4 cores / 8 threads), 8 GB |
| Disk | SATA SSD |
| Ports | Onboard Intel gigabit port for the **internet**; a 2.5 GbE PCIe card for the **house network**, carrying every VLAN as one tagged trunk |
| OS | Debian Linux, headless (desktop removed, text console only) |
| Firewall | nftables, written by hand: default-drop inbound, ban lists ahead of any forward, per-segment rules |
| DNS and DHCP | Pi-hole serves network-wide ad blocking and hands out addresses for every segment, one service instead of two |

How it was prepared:
- **Health first.** The SSD passed a full self-test and the RAM a
  multi-hour memory test before anything was staged.
- **Bench mode.** The box runs as an ordinary client on the house network,
  and its firewall allows only admin access from the trusted segment. Pi-hole
  is installed and answers locally, but serves nobody in the house until
  cutover.
- **Staged, not live.** The router's real configuration (interfaces,
  firewall, DHCP, DNS) is written, syntax-checked and reviewed by a second
  agent. It sits on the box inactive until cutover night.

## Segments

| Segment | Who's on it | May reach | Status |
|---|---|---|---|
| Main | Owner's and business computers, network gear management | Internet; Home and IoT; servers on their published services only | Live |
| Home | Family phones, tablets, TVs | Internet; servers on published services; one game-streaming exception | Live |
| IoT | Smart-home devices | Internet only | Live |
| Guest | Visitors | Internet only | Live |
| **Servers** | Home server, later a second (failover) server | **Internet only.** Nothing else in the house; the router only for DNS and DHCP | Planned |
| **Bench** | The repair-desk switch: customer computers, test rigs, anything plugged in temporarily | **Internet only**, plus the servers' published services like a guest. Never the house, the servers' admin side or the router's management. The owner's desk can reach in to service a machine | Planned |

The **server segment** is the next step. Public services are forwarded from
the internet to the server segment only, and only the few ports they need.
If a server is ever compromised, the attacker lands in a segment that can
reach the internet and nothing else in the house.

The **bench segment** does the same for the repair desk. Customer computers
often arrive infected, so everything plugged into the desk switch lands in a
segment that reaches the internet and nothing in the house. An unmanaged
switch can't keep bench machines apart from each other, so the owner's own
laptop reaches the house over the private VPN rather than through the bench. One admin workstation
keeps SSH access to the servers for deploys and maintenance.

Admin access to the servers also runs over a private mesh VPN. That path
goes around router firewalls entirely, so its access policy is being
brought in line with the segment rules: the servers get no more reach over
the VPN than they have on the wire.

```mermaid
flowchart TB
  NET((Internet)) -->|only the published<br/>services| R
  subgraph R[New router]
    FW[Firewall · NAT<br/>ban lists first]
    DNS[Pi-hole<br/>DNS filtering + DHCP]
  end
  R ---|tagged trunk| SW[Smart switch]
  SW --- MAIN[Main<br/>owner + business computers]
  SW --- AP[Wi-Fi access point]
  AP --- HOME[Home]
  AP --- IOT[IoT<br/>internet only]
  AP --- GUEST[Guest<br/>internet only]
  SW --- SRV[Servers segment<br/>home server · failover server]
  SW --- BENCH[Bench segment<br/>repair desk · internet only]
  MAIN -. admin SSH .-> SRV
  MAIN -. service access .-> BENCH
  BENCH -->|internet only| R
  SRV -->|internet only| R
```

## Cutover plan, in short

The cutover runs at night, inside the change window.

1. **Rehearsal (no outage):** fit the network card, then check port naming,
   the DHCP files and the DNS filter lists on the bench.
2. **Prepare the server (no outage):** take backups, and set the firewall
   and web-proxy changes the server needs as a plain host.
3. **Cutover (short outage):** stop routing on the server, move two
   cables, switch the new router into router mode and reboot it.
4. **Checks:** on the router first (interfaces, firewall, DNS, DHCP), then
   across the house: a phone renews its address, ad blocking works, every
   segment resolves names, and nothing new is open to the internet.
5. **Later night:** move the servers into their own segment. It's a
   separate change with its own small rollback, so one night never carries
   two big changes.

**Rollback:** power the new router off and put the two cables back. The
home server then restores its saved router configuration and is the
router again, as it is today. If only DNS/DHCP fails on the new box, a
prepared fallback brings back the old DHCP service and the server's DNS
filter without a full rollback.

## Status

| Step | Status | Date |
|---|---|---|
| Self-hosted routing on the home server | Done | October 2026 |
| Main / Home / IoT / Guest segments | Done | October 2026 |
| Router box: OS install, health tests, headless | Done | 15 Dec 2026 |
| Pi-hole on the router, bench mode | Done | 15 Dec 2026 |
| Router configuration written and reviewed | Staged | 15 Dec 2026 |
| Network card for the house side | Arrived, to fit | 16 Dec 2026 |
| Rehearsal on the bench | Planned | once the card is fitted |
| Cutover | Planned | a night change window after the rehearsal; date not set |
| Server segment | Planned | the first change window after a clean cutover |
| Bench segment | Planned | with the server segment |
| Failover server and new eight-drive array | Planned | after cutover; drives are being tested now |
