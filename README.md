# SDN Routing Network Lab

A practical **network engineering and SDN lab** built with **GNS3, VyOS, Ubuntu and OpenDaylight** to demonstrate dynamic routing, controller integration, monitoring, performance testing and network failure recovery.

I designed, configured, tested and documented the lab as part of **NSS370S (GA1, 2026)** Computer Engineering coursework.

## What I built

- Four-router VyOS topology in GNS3
- IS-IS Level 2 dynamic routing across the core
- Point-to-point routed links and loopback addressing
- iBGP peering between R1 and OpenDaylight
- RESTCONF interaction with OpenDaylight
- BGP RIB verification
- Controlled link-failure and route-recovery testing
- UDP performance testing with `iperf3`
- SNMPv2c interface monitoring
- Routing, connectivity and platform troubleshooting

## Technologies

`GNS3` · `VyOS` · `IS-IS` · `BGP` · `OpenDaylight` · `RESTCONF` · `Linux` · `SNMP` · `iperf3` · `VirtualBox`

## Network topology

```text
          R2
        /    \
       /      \
     R1 ------ R3
       \      /
        \    /
          R4

R1 also connects to an Ubuntu/OpenDaylight VM using a separate
192.168.84.0/24 management network.
```

The core consists of a four-router ring with an additional R1-R3 diagonal link.

See [`TOPOLOGY.md`](TOPOLOGY.md) for the full addressing plan.

## Key results

- All planned IS-IS adjacencies reached **Up**
- All four router loopbacks were reachable
- The R1-to-OpenDaylight BGP session reached **Established**
- R1's `10.84.0.201/32` loopback appeared in the OpenDaylight BGP RIB
- A controlled R1-R3 link failure triggered IS-IS reconvergence over the remaining topology
- The route metric toward R3 changed from **20 to 30** during failure
- The separate OpenDaylight BGP session remained established during the core-link failure
- Approximately **24-27 seconds** of ping loss were observed while the failed IS-IS adjacency timed out
- UDP testing showed **0% loss at 5 Mbit/s** and approximately **5-7% loss at 10 Mbit/s**
- SNMP polling was used to observe interface state and traffic counters

Detailed observations are in [`RESULTS.md`](RESULTS.md).

## Repository structure

```text
configs/
└── vyos/
    ├── R1.txt
    ├── R2.txt
    ├── R3.txt
    └── R4.txt

docs/
├── lab-runbook.html
└── GA1_Demo_Command_Sheet.pdf

README.md
TOPOLOGY.md
RESULTS.md
EVIDENCE.md
PROJECT_CREDITS.md
```

## Example VyOS configuration

R1 runs IS-IS across the routed core and establishes iBGP with OpenDaylight:

```text
set protocols isis level 'level-2'
set protocols isis metric-style 'wide'

set protocols bgp system-as '65002'
set protocols bgp parameters router-id '10.84.0.201'
set protocols bgp neighbor 192.168.84.10 remote-as '65002'
set protocols bgp neighbor 192.168.84.10 port '1790'
```

Full router configurations are available in [`configs/vyos`](configs/vyos).

## OpenDaylight integration

The Ubuntu VM hosted OpenDaylight with:

- RESTCONF on TCP 8181
- BGP listener on TCP 1790
- OpenDaylight BGPCEP functionality
- RESTCONF queries used to verify the received route in the controller RIB

OpenDaylight acted as a BGP peer and route observer rather than directly controlling the four-router topology.

## Failure-recovery test

The R1-R3 diagonal link (`10.84.0.16/30`) was deliberately disabled.

I compared:

1. Routing state before failure
2. IS-IS neighbour state during failure
3. Route changes and reachability
4. BGP session state
5. Packet-loss behaviour
6. Routing after the link was restored

The test demonstrated dynamic routing convergence while the controller-facing management path remained available.

## Skills demonstrated

**Network Engineering · Routing Protocols · IS-IS · BGP · SDN · OpenDaylight · GNS3 · VyOS · Linux · RESTCONF · SNMP · Network Troubleshooting · Performance Testing · Failure Analysis**

## Project ownership

**Primary author and implementer:** Nare Mashiachidi

I completed the network design, virtual lab build, router configuration, protocol setup, testing, troubleshooting, result verification and project evidence.

**AI assistance:** Claude AI contributed approximately **10%**, limited to planning support, troubleshooting suggestions and wording/formatting assistance. All technical configurations, commands and reported results were implemented and verified by me.

See [`PROJECT_CREDITS.md`](PROJECT_CREDITS.md) for the full attribution statement.

## Academic context

**Module:** NSS370S  
**Project:** GA1  
**Year:** 2026  
**Field:** Computer Engineering

The repository is presented as a practical portfolio version of the lab, with the implemented configurations, topology, tests and observed results separated into recruiter-friendly files.
