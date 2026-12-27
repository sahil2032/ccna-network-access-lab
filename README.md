# CCNA Network Access Lab

## Objective

This lab covers the entire CCNA 200-301 Network Access domain (Section 2.0, topics 2.1-2.5):
- 2.1: VLANs spanning multiple switches
- 2.2: Interswitch connectivity (802.1Q trunking, native VLAN)
- 2.3: Layer 2 discovery (CDP)
- 2.4: EtherChannel (LACP)
- 2.5: Rapid PVST+ Spanning Tree (PortFast, BPDU Guard)

## Topology Diagram

![Network Topology](topology.png)

## Configuration Summary

Key commands used:
- Created VLANs 10 (Sales), 20 (HR), 30 (IT), 99 (NativeVLAN) on both switches
- Assigned access ports with `switchport mode access` and `switchport access vlan`
- Bundled Fa0/23-24 into Port-Channel1 using `channel-group 1 mode active` (LACP)
- Hardened trunk with `switchport trunk native vlan 99` and explicit allowed VLAN list
- Enabled `spanning-tree portfast` and `spanning-tree bpduguard enable` on access ports

## Verification Results

See [verification-outputs.txt](verification-outputs.txt) for full CLI output from both switches.

Key results:
- `show etherchannel summary`: Po1(SU) with Fa0/23(P) and Fa0/24(P)
- `show interfaces trunk`: Port-Channel1 trunking with native VLAN 99
- `show cdp neighbors`: SW2 visible from SW1 on Port-Channel1
- Cross-switch pings successful within each VLAN
- Inter-VLAN pings fail (no router, confirming proper segmentation)

## What I Learned

Add your own reflections here about what you found most interesting or challenging.
