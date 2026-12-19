# Lab Results

## IS-IS

All planned IS-IS adjacencies formed successfully and all four loopbacks were reachable through the dynamic routing domain.

## OpenDaylight / BGP

R1 successfully established an iBGP session with the OpenDaylight controller.

- AS: `65002`
- R1 BGP router ID: `10.84.0.201`
- OpenDaylight management IP: `192.168.84.10`
- R1 management IP: `192.168.84.11`
- BGP TCP port: `1790`
- Advertised prefix: `10.84.0.201/32`

The advertised R1 loopback was visible in the OpenDaylight BGP RIB.

## Controlled link failure

The diagonal R1-R3 link was disabled during the failure test.

### Before failure

The direct diagonal provided the lower-cost route toward R3.

### During failure

- The IS-IS topology reconverged over the remaining links.
- The route metric toward R3's loopback changed from 20 to 30.
- Traffic was redirected through R2 and/or R4.
- Approximately 24-27 seconds of ping loss were observed while the failed adjacency timed out.
- The OpenDaylight BGP session stayed established because the separate R1 management interface remained up.

### After restoration

The original lower-cost path returned after the link was restored and IS-IS reconverged.

## UDP performance test

An `iperf3` UDP test from R1 to R2 produced:

- 5 Mbit/s: no packet loss
- 10 Mbit/s: approximately 5-7% packet loss

The higher-rate loss corresponded with the receiver's UDP receive-buffer error counter.

## SNMP monitoring

SNMPv2c polling was used on two routers to inspect:

- Interface names
- Operational state
- Input/output counters
- Link-down/link-up behaviour

The SNMP community values used in the lab were isolated throw-away lab credentials.
