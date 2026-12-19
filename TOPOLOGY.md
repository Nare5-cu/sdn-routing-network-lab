# Network Topology

## Core addressing

| Link | Subnet | Endpoints |
|---|---|---|
| R1 eth0 ↔ R2 eth0 | `10.84.0.0/30` | R1 `.1`, R2 `.2` |
| R2 eth1 ↔ R3 eth0 | `10.84.0.4/30` | R2 `.5`, R3 `.6` |
| R3 eth1 ↔ R4 eth0 | `10.84.0.8/30` | R3 `.9`, R4 `.10` |
| R4 eth1 ↔ R1 eth1 | `10.84.0.12/30` | R4 `.13`, R1 `.14` |
| R1 eth2 ↔ R3 eth2 | `10.84.0.16/30` | R1 `.17`, R3 `.18` |
| R1 eth3 ↔ OpenDaylight | `192.168.84.0/24` | R1 `.11`, ODL `.10` |

## Loopbacks

| Router | Loopback |
|---|---|
| R1 | `10.84.0.201/32` |
| R2 | `10.84.0.202/32` |
| R3 | `10.84.0.203/32` |
| R4 | `10.84.0.204/32` |

## Routing design

- IS-IS Level 2 runs across the router-to-router core links.
- Loopbacks are advertised into IS-IS.
- R1's `eth3` management interface is intentionally excluded from IS-IS.
- R1 forms an iBGP session to OpenDaylight using AS `65002`.
- OpenDaylight listens for BGP on TCP port `1790`.
